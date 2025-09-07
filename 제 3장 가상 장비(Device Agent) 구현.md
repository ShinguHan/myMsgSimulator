# SECS 시뮬레이터 상세 개발 가이드 (3/10)

## 제 3장: 가상 장비(Device Agent) 구현

이 장에서는 시뮬레이션의 핵심 실행 주체인 `DeviceAgent` 클래스를 구현한다. 각 `DeviceAgent` 인스턴스는 하나의 가상 설비를 나타내며, 독립된 IP 주소와 포트에서 Host의 연결을 수신하고, 외부로부터 받은 명령에 따라 SECS 메시지를 전송하는 역할을 담당한다. 이 모든 과정은 `asyncio`를 통해 효율적인 비동기 방식으로 처리된다.

### 3.1. `DeviceAgent`의 역할과 책임

- **독립적인 서버 운영**: 각 Agent는 지정된 IP와 포트에서 TCP 서버를 실행하여 Host의 HSMS 연결 요청을 상시 대기한다. (Passive Mode)
    
- **상태 관리**: 자신의 현재 상태(`Stopped`, `Listening`, `Connected`, `Selected`)를 관리하고, 상태 변경 시 상위 관리자에게 보고한다.
    
- **비동기 명령 처리**: 외부(Orchestrator)로부터 "S1F1 메시지를 보내라"와 같은 명령을 비동기적으로 수신하고 처리할 수 있는 명령 큐(Queue)를 내장한다.
    
- **메시지 송수신**: `HsmsConnection` (2장에서 구현)을 통해 실제 메시지 송수신을 수행한다.
    

### 3.2. `DeviceAgent` 클래스 구현

**`/secs-gem-simulator/secs_simulator/engine/device_agent.py`** 파일을 생성하고 아래 코드를 작성한다. 이 코드는 `asyncio`의 서버 및 큐를 활용하여 `DeviceAgent`의 생명주기와 통신을 관리한다.

```
# /secs-gem-simulator/secs_simulator/engine/device_agent.py

import asyncio
from typing import Callable, Awaitable

# 2장에서 만든 hsms, secs_builder를 임포트
from ..core.hsms import HsmsConnection, HsmsMessageType
from ..core.secs_builder import build_message_body

class DeviceAgent:
    """하나의 가상 설비 인스턴스. 독립적인 HSMS 서버로 동작한다."""

    def __init__(self, device_id: str, host: str, port: int, status_callback: Callable[[str, str], Awaitable]):
        """
        Args:
            device_id (str): 이 장비의 고유 ID (e.g., "CV_01")
            host (str): 서버를 실행할 호스트 주소 (e.g., "127.0.0.1")
            port (int): 서버가 리슨할 포트 번호
            status_callback (Callable): 상태 변경 시 호출할 비동기 콜백 함수
        """
        self.device_id = device_id
        self.host = host
        self.port = port
        self.status_callback = status_callback

        self._server: asyncio.AbstractServer | None = None
        self._connection: HsmsConnection | None = None
        self._command_queue = asyncio.Queue()
        self._command_processor_task: asyncio.Task | None = None

    async def start(self):
        """에이전트의 HSMS 서버를 시작하고 명령 처리 루프를 가동한다."""
        if self._server:
            print(f"Agent '{self.device_id}' is already running.")
            return

        try:
            # 1. asyncio.start_server를 사용하여 TCP 서버를 시작한다.
            #    클라이언트가 접속하면 _on_client_connected 콜백이 실행된다.
            self._server = await asyncio.start_server(
                self._on_client_connected, self.host, self.port
            )
            
            # 2. 명령을 처리하는 백그라운드 태스크를 생성한다.
            self._command_processor_task = asyncio.create_task(self._command_processor())

            await self.update_status(f"Listening on {self.host}:{self.port}")
        except Exception as e:
            await self.update_status(f"Error starting server: {e}")

    async def stop(self):
        """에이전트의 서버와 모든 태스크를 안전하게 중지한다."""
        if self._server:
            self._server.close()
            await self._server.wait_closed()
            self._server = None
        
        if self._command_processor_task:
            self._command_processor_task.cancel()
            self._command_processor_task = None
            
        if self._connection:
            self._connection.writer.close()
            await self._connection.writer.wait_closed()
            self._connection = None

        await self.update_status("Stopped")

    async def send_secs_message(self, s: int, f: int, w_bit: bool, body_obj: list | None = None):
        """
        외부(Orchestrator)에서 호출하는 API.
        명령 큐에 메시지 전송 요청을 넣는다.
        """
        command = {
            "action": "send", "s": s, "f": f, 
            "w_bit": w_bit, "body": body_obj or []
        }
        await self._command_queue.put(command)

    async def update_status(self, status: str):
        """상태 변경을 상위 관리자(UI, Orchestrator)에게 알린다."""
        if self.status_callback:
            await self.status_callback(self.device_id, status)
        print(f"Agent '{self.device_id}': {status}")

    async def _on_client_connected(self, reader: asyncio.StreamReader, writer: asyncio.StreamWriter):
        """Host가 접속했을 때 호출되는 콜백 함수."""
        await self.update_status("Host Connected")
        self._connection = HsmsConnection(reader, writer)
        try:
            # HsmsConnection의 handle_connection을 실행하여 메시지 수신/처리를 시작한다.
            await self._connection.handle_connection()
        finally:
            self._connection = None
            await self.update_status(f"Listening on {self.host}:{self.port}")

    async def _command_processor(self):
        """명령 큐를 감시하고, 명령이 들어오면 처리하는 메인 루프."""
        while True:
            try:
                command = await self._command_queue.get()
                
                if command['action'] == 'send':
                    if self._connection:
                        body_bytes = build_message_body(command['body'])
                        system_bytes = self._connection._get_next_system_bytes()
                        
                        await self._connection.send_message(
                            msg_type=HsmsMessageType.DATA_MESSAGE,
                            s=command['s'], f=command['f'],
                            w_bit=command['w_bit'],
                            system_bytes=system_bytes,
                            body=body_bytes
                        )
                        await self.update_status(f"Sent S{command['s']}F{command['f']}")
                    else:
                        await self.update_status("Cannot send message: Not connected")
                
                self._command_queue.task_done()
            except asyncio.CancelledError:
                break # 태스크가 취소되면 루프 종료
            except Exception as e:
                await self.update_status(f"Error in command processor: {e}")

```

### 3.3. 비동기 모델의 이해

- **`asyncio.start_server`**: 이 함수는 TCP 서버를 시작하지만, 프로그램의 다른 부분을 멈추지 않는다. 내부적으로 이벤트 루프에 서버 소켓을 등록하고, 새로운 연결이 들어올 때마다 지정된 콜백(`_on_client_connected`)을 실행하도록 예약한다.
    
- **`asyncio.Queue`**: 여러 비동기 태스크 간에 데이터를 안전하게 주고받을 수 있는 통로이다. `Orchestrator`가 `send_secs_message`를 호출하면, 메시지 정보가 큐에 저장된다. `_command_processor` 태스크는 큐에 항목이 들어올 때까지 `await self._command_queue.get()`에서 비동기적으로 대기하다가, 항목이 들어오면 깨어나서 작업을 처리한다.
    
- **`asyncio.create_task`**: `_command_processor`와 같은 코루틴을 백그라운드에서 동시에 실행하도록 예약한다. 이를 통해 서버는 연결을 기다리는 동시에, 큐에 들어오는 명령도 처리할 수 있다.
    

이제 우리는 스스로 동작하는 독립적인 가상 장비를 만들었다. 이 Agent는 외부의 명령을 받아 Host와 통신할 준비가 되었다.

**다음 장 예고: 제 4장 - 시뮬레이션 지휘자(Orchestrator) 구현**

> 다음 장에서는 여러 `DeviceAgent` 인스턴스를 생성하고, 마스터 시나리오 파일에 따라 이들을 총괄 지휘하는 `SimulationOrchestrator` 클래스를 구현한다. Orchestrator는 시뮬레이션의 시작과 중지, 그리고 전체 흐름을 제어하는 '지휘자' 역할을 수행하게 된다.

준비되셨으면 다음 장으로 진행하겠습니다.