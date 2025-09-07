# SECS 시뮬레이터 상세 개발 가이드 (B-3/5)

## 부록 B: 단위/통합 테스트 코드 작성

### 제 3장: 비동기 로직 단위 테스트 (`DeviceAgent`)

2장에서 우리는 외부 의존성이 없는 순수 로직(`SecsBuilder`)을 성공적으로 테스트했다. 하지만 대부분의 실용적인 코드는 네트워크, 데이터베이스, 파일 시스템 등 외부 세계와 상호작용한다. `DeviceAgent`가 바로 그런 경우다. `DeviceAgent`는 `asyncio`를 통해 실제 네트워크 연결을 생성하고 데이터를 주고받기 때문에, 테스트하기가 훨씬 더 까다롭다.

테스트를 실행할 때마다 실제 TCP/IP 서버를 띄우고 연결을 시도하는 것은 매우 느리고, 불안정하며, 테스트 환경을 복잡하게 만든다. 이번 장에서는 이러한 외부 의존성을 '격리'하고 오직 `DeviceAgent`의 로직 자체에만 집중하여 테스트하는 강력한 기법인 **모킹(Mocking)**을 배운다.

### B3.1. 네트워크 테스트의 어려움과 모킹(Mocking)

**모킹**이란 테스트하려는 코드(SUT, System Under Test)가 의존하는 객체를 '가짜(Mock)' 객체로 대체하는 기술이다. 이 가짜 객체는 실제 객체처럼 보이지만, 우리가 원하는 대로 정확하게 동작하도록 프로그래밍할 수 있다.

`DeviceAgent` 테스트에서, 우리는 `asyncio`의 네트워크 함수들(`asyncio.start_server` 등)을 Mock 객체로 대체할 것이다. 이를 통해 우리는 다음과 같은 이점을 얻는다.

- 실제 네트워크 포트를 사용하지 않아 테스트가 빨라지고 안정적이 된다.
    
- Host가 특정 메시지를 보냈을 때 `DeviceAgent`가 어떻게 반응하는지 시뮬레이션할 수 있다.
    
- `DeviceAgent`가 메시지를 보낼 때, 정확한 내용을 네트워크로 전달하려고 '시도'했는지 검증할 수 있다.
    

### B3.2. `unittest.mock`을 이용한 비동기 객체 모킹

Python의 내장 라이브러리인 `unittest.mock`은 모킹을 위한 강력한 도구를 제공한다. 특히 비동기 코드를 테스트하기 위해서는 `AsyncMock`을 사용해야 한다. `AsyncMock`은 `await` 키워드와 함께 사용될 수 있는 가짜 객체를 만들어준다.

1. **테스트 파일 생성**: `secs_simulator/agents/device_agent.py`에 대응하는 `tests/agents/test_device_agent.py` 파일을 생성한다.
    
    ```
    secs-gem-simulator/
    └── tests/
        ├── agents/                # New directory
        │   ├── __init__.py
        │   └── test_device_agent.py # New file
        └── ...
    ```
    
2. **필요 라이브러리 임포트**: `AsyncMock`과, 특정 객체를 테스트 중에 동적으로 교체할 수 있게 해주는 `patch`를 임포트한다.
    
    **`/secs-gem-simulator/tests/agents/test_device_agent.py`**
    
    ```
    import pytest
    import asyncio
    from unittest.mock import patch, AsyncMock
    
    from secs_simulator.agents.device_agent import DeviceAgent
    
    # pytest-asyncio가 모든 테스트를 비동기 모드로 실행하도록 설정
    pytestmark = pytest.mark.asyncio
    ```
    
    - `pytestmark = pytest.mark.asyncio`는 파일 내의 모든 `test_` 함수가 비동기 테스트임을 `pytest-asyncio`에 알려준다.
        

### B3.3. `DeviceAgent`의 서버 시작 로직 테스트

`DeviceAgent.start()` 메소드가 내부적으로 `asyncio.start_server`를 올바른 인자(host, port)로 호출하는지 테스트한다.

**`/secs-gem-simulator/tests/agents/test_device_agent.py`**

```
# ... (파일 상단에 이어서)

async def test_device_agent_start():
    """
    DeviceAgent.start()가 asyncio.start_server를 올바르게 호출하는지 테스트한다.
    """
    agent = DeviceAgent("test_device", "localhost", 5000)

    # 'asyncio.start_server'를 AsyncMock으로 교체(patch)한다.
    with patch('asyncio.start_server', new_callable=AsyncMock) as mock_start_server:
        await agent.start()

        # start_server가 한 번 호출되었는지 확인
        mock_start_server.assert_awaited_once()

        # 호출될 때 사용된 host와 port가 올바른지 확인
        args, kwargs = mock_start_server.call_args
        assert kwargs['host'] == 'localhost'
        assert kwargs['port'] == 5000
```

- `@patch('asyncio.start_server', ...)`: `with` 블록 안에서 `asyncio.start_server`를 `mock_start_server`라는 가짜 객체로 대체한다. `with` 블록이 끝나면 원래대로 돌아온다.
    
- `assert_awaited_once()`: `mock_start_server`가 `await`와 함께 정확히 한 번 호출되었는지 검증한다.
    

### B3.4. Host로부터 메시지 수신 및 전송 시나리오 테스트

이제 조금 더 복잡한 시나리오를 테스트한다. 가짜 Host가 접속해서 메시지를 보내면, `DeviceAgent`가 이를 수신하고 응답 메시지를 전송하는 흐름을 검증한다.

이를 위해 `asyncio.start_server`가 반환해야 하는 가짜 `server`, `reader`, `writer` 객체를 모두 `AsyncMock`으로 만든다.

**`/secs-gem-simulator/tests/agents/test_device_agent.py`**

```
# ... (파일 하단에 이어서)

async def test_agent_handles_connection_and_messages():
    """
    가짜 Host가 접속하고 메시지를 보냈을 때 Agent가 응답하는 전체 흐름을 테스트한다.
    """
    agent = DeviceAgent("test_device", "localhost", 5001)

    # 가짜 asyncio.StreamReader와 StreamWriter 객체 생성
    mock_reader = AsyncMock()
    mock_writer = AsyncMock()

    # reader.read()가 미리 정해진 HSMS 메시지를 반환하도록 설정
    # HSMS 메시지: Length(4bytes) + Header(10bytes) + Body
    hsms_message = (
        b'\x00\x00\x00\x0c'  # Length = 12 bytes
        b'\x00\x01'          # Device ID
        b'\x81\x01'          # S1F1, W=1
        b'\x00\x00'          # PType
        b'\x00\x00\x00\x01'  # System Bytes
        b'\x01\x00'          # Body: L[0]
    )
    mock_reader.read.return_value = hsms_message

    # asyncio.start_server가 호출되면, 우리가 만든 가짜 reader/writer를
    # _handle_connection 콜백 함수에 전달하도록 모의(mock) 서버를 설정
    async def server_callback(client_handler, host, port):
        # 실제 서버가 하는 것처럼, 접속이 들어오면 핸들러를 호출
        await client_handler(mock_reader, mock_writer)
        return AsyncMock() # 가짜 server 객체 반환

    with patch('asyncio.start_server', side_effect=server_callback) as mock_start_server:
        # Agent 서버 시작
        await agent.start()

        # 메시지 수신을 잠시 기다림
        await asyncio.sleep(0.01)

        # Agent가 메시지를 수신하고 входящий 큐에 넣었는지 확인
        received = await agent.get_message()
        assert received is not None
        assert received['header']['s'] == 1
        assert received['header']['f'] == 1

        # Agent의 исходящий 큐에 응답 메시지를 넣음
        response_msg = {'s': 1, 'f': 2, 'body': []} # S1F2
        await agent.send_message(response_msg)
        
        # 메시지 전송을 잠시 기다림
        await asyncio.sleep(0.01)

        # Agent가 StreamWriter를 통해 응답 메시지를 네트워크로 보냈는지 확인
        mock_writer.write.assert_called_once()
        mock_writer.drain.assert_awaited_once()

        # Agent 종료
        agent.stop()
```

### B3.5. 테스트 실행 및 결론

다시 `pytest`를 실행하여 `DeviceAgent`에 대한 테스트 결과를 확인한다.

```
pytest
```

모든 테스트가 통과했다면, 우리는 실제 네트워크 없이도 `DeviceAgent`의 핵심 비동기 통신 로직이 의도대로 동작함을 증명한 것이다. 모킹은 이처럼 복잡한 의존성을 가진 코드를 격리하여 테스트할 수 있게 해주는 필수적인 기술이다.

**다음 장 예고: 부록 B - 제 4장: 통합 테스트 1 (`Orchestrator`와 `DeviceAgent`)**

> 지금까지 우리는 각 부품(`SecsBuilder`, `DeviceAgent`)을 개별적으로 테스트했다. 다음 장에서는 이 부품들을 조립하여 함께 잘 동작하는지 확인하는 '통합 테스트(Integration Test)'를 시작한다. `Orchestrator`가 여러 개의 모의 `DeviceAgent`에게 시나리오에 따라 정확하게 명령을 내리고, 상태를 관리하는지 검증할 것이다.