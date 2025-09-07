# SECS 시뮬레이터 상세 개발 가이드 (B-4/5)

## 부록 B: 단위/통합 테스트 코드 작성

### 제 4장: 통합 테스트 1 (`Orchestrator`와 `DeviceAgent`)

2장과 3장에서 우리는 `SecsBuilder`와 `DeviceAgent`라는 개별 부품들이 각각 설계대로 동작함을 단위 테스트를 통해 증명했다. 자동차로 비유하자면, 엔진과 바퀴가 각각 훌륭하다는 것을 확인한 셈이다. 이제는 엔진을 차체에 얹고 바퀴를 연결했을 때, 전체 자동차가 앞으로 잘 나아가는지를 확인해야 한다. 이것이 바로 **통합 테스트(Integration Test)**다.

이번 장에서는 시뮬레이션의 두뇌인 `Orchestrator`와 실행 유닛인 `DeviceAgent`를 함께 묶어 테스트한다. 테스트의 목표는 **`Orchestrator`가 시나리오에 따라 여러 `DeviceAgent`들을 올바르게 지휘하는가?**를 검증하는 것이다. 이를 위해 `DeviceAgent` 자체를 모킹(Mocking)하여, 실제 네트워크 동작 없이 두 클래스 간의 상호작용에만 집중한다.

### B4.1. 통합 테스트의 접근 방식

`Orchestrator`는 `DeviceAgent` 객체들을 직접 생성하고, 이들의 `start`, `send_message`, `get_message`, `stop` 메소드를 호출한다. 따라서 우리의 테스트 전략은 다음과 같다.

1. `Orchestrator`가 사용할 `DeviceAgent` 클래스를 가짜 `Mock` 클래스로 대체한다.
    
2. 이 가짜 클래스는 실제 `DeviceAgent`인 척하는 가짜 인스턴스들을 생성한다.
    
3. `Orchestrator`가 시나리오를 실행하도록 한 뒤,
    
4. `Orchestrator`가 이 가짜 인스턴스들의 메소드(e.g., `send_message`)를 정확한 인자와 함께 올바른 순서로 호출했는지 검증한다.
    

### B4.2. 테스트 파일 및 Fixture 준비

1. **테스트 파일 생성**: `secs_simulator/core/orchestrator.py`에 대응하는 `tests/core/test_orchestrator.py` 파일을 생성한다.
    
2. **pytest Fixture를 이용한 테스트 준비**: `pytest`의 Fixture는 여러 테스트에서 반복적으로 사용되는 객체나 설정을 미리 준비해두는 매우 유용한 기능이다. 우리는 `Orchestrator`를 테스트하기 전에 항상 필요한 모의 `DeviceAgent`들을 Fixture로 생성할 것이다.
    
    **`/secs-gem-simulator/tests/core/test_orchestrator.py`**
    
    ```
    # /secs-gem-simulator/tests/core/test_orchestrator.py
    import pytest
    from unittest.mock import patch, AsyncMock
    from secs_simulator.core.orchestrator import Orchestrator
    
    pytestmark = pytest.mark.asyncio
    
    @pytest.fixture
    def mock_device_agents(self):
        """
        Orchestrator가 사용할 가짜 DeviceAgent 객체들을 생성하는 Fixture.
        patch를 이용해 DeviceAgent 클래스를 Mock으로 대체한다.
        """
        # AsyncMock을 Agent 클래스처럼 동작하도록 설정
        mock_agent_class = AsyncMock()
    
        # Agent 클래스가 호출될 때(인스턴스 생성 시) 반환할 가짜 인스턴스들을 미리 생성
        mock_agent_instance1 = AsyncMock()
        mock_agent_instance1.name = "EQP1"
    
        mock_agent_instance2 = AsyncMock()
        mock_agent_instance2.name = "EQP2"
    
        # side_effect를 사용하면 클래스가 호출될 때마다 다른 값을 반환하게 할 수 있음
        mock_agent_class.side_effect = [mock_agent_instance1, mock_agent_instance2]
    
        # 'secs_simulator.core.orchestrator' 모듈이 import하는 'DeviceAgent'를
        # 우리가 만든 가짜 클래스로 교체한다.
        with patch('secs_simulator.core.orchestrator.DeviceAgent', new=mock_agent_class):
            # patch가 적용된 상태에서 테스트를 진행하도록 mock 인스턴스들을 yield
            yield {"EQP1": mock_agent_instance1, "EQP2": mock_agent_instance2}
    
    ```
    

### B4.3. 단일 장비 메시지 전송 시나리오 테스트

가장 간단한 통합 테스트: `Orchestrator`가 시나리오를 읽고, `EQP1`에게 정확한 메시지를 보내도록 지시하는지 검증한다.

**`/secs-gem-simulator/tests/core/test_orchestrator.py`**

```
# ... (파일 하단에 이어서)

async def test_orchestrator_sends_message_to_single_agent(mock_device_agents):
    """
    Orchestrator가 단일 장비에게 메시지를 보내는 시나리오를 올바르게 실행하는지 테스트한다.
    """
    # 1. 테스트용 시나리오 정의
    scenario = {
        'devices': {'EQP1': {'type': 'tester'}},
        'steps': [
            {'action': 'send', 'device': 'EQP1', 'message': {'s': 1, 'f': 13}}
        ]
    }
    
    # 2. Orchestrator 생성 (이때 내부적으로 mock_device_agents가 사용됨)
    orchestrator = Orchestrator()
    await orchestrator.load_scenario(scenario)
    
    # 3. 시나리오 실행
    await orchestrator.run_simulation()
    
    # 4. 검증: EQP1의 send_message 메소드가 올바른 인자와 함께 호출되었는지 확인
    eqp1_agent = mock_device_agents['EQP1']
    expected_message = {'s': 1, 'f': 13}
    
    eqp1_agent.send_message.assert_awaited_once_with(expected_message)
```

### B4.4. 다중 장비 상호작용 시나리오 테스트

조금 더 복잡한 테스트: `Orchestrator`가 `EQP1`의 응답을 기다렸다가(`wait_recv`), 그 후에 `EQP2`에게 메시지를 보내는지 검증한다.

**`/secs-gem-simulator/tests/core/test_orchestrator.py`**

```
# ... (파일 하단에 이어서)

async def test_orchestrator_handles_wait_and_send_sequence(mock_device_agents):
    """
    Orchestrator가 'wait_recv' 이후 'send'를 순차적으로 실행하는지 테스트한다.
    """
    # 1. 테스트용 시나리오 정의
    scenario = {
        'devices': {'EQP1': {'type': 'tester'}, 'EQP2': {'type': 'tester'}},
        'steps': [
            {'action': 'wait_recv', 'device': 'EQP1', 'match': {'s': 2, 'f': 50}},
            {'action': 'send', 'device': 'EQP2', 'message': {'s': 5, 'f': 1}}
        ]
    }
    
    eqp1_agent = mock_device_agents['EQP1']
    eqp2_agent = mock_device_agents['EQP2']
    
    # 2. 설정: EQP1의 get_message가 호출되면, 시나리오의 match 조건과 일치하는 메시지를 반환하도록 설정
    eqp1_agent.get_message.return_value = {
        'header': {'s': 2, 'f': 50},
        'body': []
    }
    
    # 3. Orchestrator 생성 및 실행
    orchestrator = Orchestrator()
    await orchestrator.load_scenario(scenario)
    await orchestrator.run_simulation()
    
    # 4. 검증
    # EQP1의 get_message가 호출되었는지 확인
    eqp1_agent.get_message.assert_awaited_once()
    
    # 그 이후에 EQP2의 send_message가 올바른 인자와 함께 호출되었는지 확인
    expected_message = {'s': 5, 'f': 1}
    eqp2_agent.send_message.assert_awaited_once_with(expected_message)

```

### B4.5. 테스트 실행 및 결론

다시 `pytest`를 실행한다.

```
pytest
```