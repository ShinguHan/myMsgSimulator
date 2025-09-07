# SECS 시뮬레이터 상세 개발 가이드 (4/10)

## 제 4장: 시뮬레이션 지휘자(Orchestrator) 구현

이 장에서는 3장에서 구현한 여러 `DeviceAgent` 인스턴스들을 총괄 지휘하는 `SimulationOrchestrator` 클래스를 개발한다. Orchestrator는 마스터 시나리오를 읽어 그에 명시된 순서와 시간에 맞춰 각 Device Agent에게 메시지 전송 명령을 내리는 역할을 수행한다. 즉, 시뮬레이션의 전체 흐름을 제어하는 중앙 통제 시스템이다.

### 4.1. Orchestrator의 역할과 책임

- **에이전트 관리**: 설정 파일(`devices.json`)을 기반으로 여러 `DeviceAgent`를 생성하고, 이들의 시작/중지를 관리한다.
    
- **시나리오 실행**: 마스터 시나리오 파일을 로드하여, 정의된 스텝(step)들을 순차적으로 실행한다.
    
- **명령 전달**: 시나리오의 각 스텝에 명시된 `deviceId`를 식별하여, 해당하는 `DeviceAgent`의 명령 큐로 메시지 전송 명령을 전달한다.
    
- **시간 제어**: 스텝 사이에 정의된 `delay`를 `asyncio.sleep`을 통해 정확하게 제어하여 시나리오의 타이밍을 맞춘다.
    
- **상태 취합**: 각 에이전트로부터 보고받는 상태 정보를 상위(UI 계층)로 전달하는 콜백 역할을 수행한다.
    

### 4.2. 데이터 구조 설계: 장비 설정 파일

Orchestrator가 어떤 장비들을 관리할지 정의하기 위해, 간단한 JSON 설정 파일을 사용한다.

**프로젝트 루트에 `devices.json` 파일을 생성하고 아래 예시 내용을 작성한다.**

```
{
    "CV_01": {
        "host": "127.0.0.1",
        "port": 5001,
        "type": "CV"
    },
    "CV_02": {
        "host": "127.0.0.1",
        "port": 5002,
        "type": "CV"
    },
    "STK_01": {
        "host": "127.0.0.1",
        "port": 5003,
        "type": "Stocker"
    }
}
```

### 4.3. `SimulationOrchestrator` 클래스 구현

**`/secs-gem-simulator/secs_simulator/engine/orchestrator.py`** 파일을 생성하고 아래 코드를 작성한다.

```
# /secs-gem-simulator/secs_simulator/engine/orchestrator.py

import asyncio
import json
from typing import Callable, Awaitable, Dict, Any

from .device_agent import DeviceAgent

class SimulationOrchestrator:
    """여러 DeviceAgent를 관리하고 시나리오에 따라 제어하는 지휘자 클래스."""

    def __init__(self, status_callback: Callable[[str, str], Awaitable]):
        """
        Args:
            status_callback (Callable): UI로 에이전트의 상태를 전달하기 위한 콜백.
        """
        self._agents: Dict[str, DeviceAgent] = {}
        self._ui_status_callback = status_callback
        self._is_running_scenario = False
        self._scenario_task: asyncio.Task | None = None

    def load_device_agents_from_config(self, config_path: str):
        """설정 파일로부터 DeviceAgent들을 생성하고 등록한다."""
        try:
            with open(config_path, 'r', encoding='utf-8') as f:
                config = json.load(f)

            for device_id, settings in config.items():
                agent = DeviceAgent(
                    device_id=device_id,
                    host=settings['host'],
                    port=settings['port'],
                    status_callback=self._agent_status_callback
                )
                self._agents[device_id] = agent
            print(f"Loaded {len(self._agents)} agents from '{config_path}'")
            return list(self._agents.keys())
        except Exception as e:
            print(f"Error loading device config: {e}")
            return []

    async def start_all_agents(self):
        """등록된 모든 에이전트의 서버를 시작한다."""
        print("Starting all device agents...")
        # asyncio.gather를 사용하여 모든 에이전트의 start()를 동시에 실행
        await asyncio.gather(*(agent.start() for agent in self._agents.values()))

    async def stop_all_agents(self):
        """등록된 모든 에이전트를 중지한다."""
        print("Stopping all device agents...")
        if self._scenario_task and not self._scenario_task.done():
            self._scenario_task.cancel()
        await asyncio.gather(*(agent.stop() for agent in self._agents.values()))

    def run_scenario(self, scenario_data: Dict[str, Any]):
        """
        주어진 시나리오를 실행하는 백그라운드 태스크를 시작한다.

        Args:
            scenario_data (Dict): 파싱된 마스터 시나리오 JSON 데이터.
        """
        if self._is_running_scenario:
            print("Scenario is already running.")
            return

        print(f"Starting scenario: {scenario_data.get('scenario_name', 'Unnamed')}")
        self._is_running_scenario = True
        self._scenario_task = asyncio.create_task(self._scenario_executor(scenario_data))

    async def _scenario_executor(self, scenario_data: Dict[str, Any]):
        """실제로 시나리오의 각 스텝을 순차적으로 실행하는 코루틴."""
        try:
            for step in scenario_data.get('steps', []):
                device_id = step.get('device_id')
                action = step.get('action')
                
                if not device_id or not action:
                    continue

                target_agent = self._agents.get(device_id)
                if not target_agent:
                    print(f"Scenario Warning: Device '{device_id}' not found.")
                    continue

                if action == 'send':
                    message = step.get('message', {})
                    await target_agent.send_secs_message(
                        s=message.get('s', 0),
                        f=message.get('f', 0),
                        w_bit=message.get('w_bit', False),
                        body_obj=message.get('body')
                    )

                # 스텝 실행 후 지연
                delay_ms = step.get('delay_after_ms', 0)
                if delay_ms > 0:
                    await asyncio.sleep(delay_ms / 1000.0)
        
        except asyncio.CancelledError:
            print("Scenario execution was cancelled.")
        except Exception as e:
            print(f"An error occurred during scenario execution: {e}")
        finally:
            self._is_running_scenario = False
            print("Scenario finished.")
            # 시나리오 종료 상태를 UI에 알릴 수 있음
            await self._ui_status_callback("Orchestrator", "Scenario Finished")


    async def _agent_status_callback(self, device_id: str, status: str):
        """DeviceAgent로부터 상태 보고를 받아 UI 콜백으로 전달한다."""
        await self._ui_status_callback(device_id, status)
```

### 4.4. 작동 원리

1. 애플리케이션이 시작되면 `SimulationOrchestrator` 인스턴스가 생성된다.
    
2. `load_device_agents_from_config`가 호출되어 `devices.json`에 명시된 모든 장비에 대한 `DeviceAgent` 인스턴스를 생성하고 내부 딕셔너리(`self._agents`)에 저장한다.
    
3. `start_all_agents`가 호출되면, `asyncio.gather`를 통해 모든 `DeviceAgent`의 `start()` 메소드가 동시에 실행된다. 이제 각 가상 장비는 지정된 포트에서 Host의 연결을 기다리는 상태가 된다.
    
4. 사용자가 UI에서 특정 시나리오 실행을 요청하면, `run_scenario` 메소드가 호출된다.
    
5. `run_scenario`는 시나리오를 실제로 실행할 `_scenario_executor` 코루틴을 백그라운드 태스크로 생성하여 즉시 제어권을 UI에 반환한다 (UI 멈춤 없음).
    
6. `_scenario_executor`는 시나리오의 스텝을 하나씩 순회하며, 각 스텝에 맞는 `DeviceAgent`를 찾아 `send_secs_message`를 호출한다. 이 호출은 Agent의 명령 큐에 작업을 넣고 즉시 다음으로 진행된다.
    
7. Agent의 `_command_processor` 루프는 큐에 들어온 명령을 감지하고, 실제 `HsmsConnection`을 통해 메시지를 전송한다.
    

이제 여러 가상 장비를 조율하고, 시나리오에 따라 자동으로 통신을 수행하는 중앙 지휘 시스템이 완성되었습니다. 논리적인 부분은 거의 다 준비되었으며, 남은 것은 이 강력한 엔진을 사용자가 쉽게 제어할 수 있는 인터페이스를 만드는 것입니다.

**다음 장 예고: 제 5장 - 메인 UI 구현 및 비동기 통합**

> 다음 장에서는 PySide6를 사용하여 시뮬레이터의 메인 윈도우를 만든다. 이 UI는 Orchestrator를 제어하여 시뮬레이션을 시작/중지하고, 각 DeviceAgent의 상태를 실시간으로 표시하는 등, 지금까지 만든 모든 백엔드 기능을 사용자에게 제공하는 역할을 담당한다. 특히, PySide6의 이벤트 루프와 `asyncio`의 이벤트 루프를 통합하는 핵심 기술을 다룬다.

준비되시면 다음 장으로 진행하겠습니다.