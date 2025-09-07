# SECS 시뮬레이터 상세 개발 가이드 (B-2/5)

## 부록 B: 단위/통합 테스트 코드 작성

### 제 2장: 핵심 로직 단위 테스트 (`SecsBuilder`)

1장에서 `pytest`라는 강력한 테스트 환경을 구축했다. 이제 이 환경을 활용하여 우리 프로젝트의 핵심 로직에 대한 첫 번째 단위 테스트(Unit Test)를 작성할 차례다. 단위 테스트란, 소프트웨어의 가장 작은 단위(함수, 메소드, 클래스 등)가 개별적으로 올바르게 동작하는지를 검증하는 것을 말한다.

이번 장의 테스트 대상은 `SecsBuilder` 클래스다. 이 클래스는 외부 통신이나 UI와 같은 의존성이 전혀 없는 순수한 데이터 처리 로직이므로, 단위 테스트의 첫 대상으로 가장 이상적이다. 우리는 이 테스트를 통해 "주어진 데이터 구조를 `SecsBuilder`가 항상 정확한 바이너리 데이터로 변환하는가?"라는 질문에 대한 확신을 얻게 될 것이다.

### B2.1. 테스트 파일 및 기본 구조 설정

먼저, `SecsBuilder`를 테스트하기 위한 새로운 파일을 생성한다. 소스 코드의 구조를 테스트 코드에서도 그대로 따라가는 것이 좋다.

1. **테스트 파일 생성**: `secs_simulator/core/secs_builder.py`에 대응하는 `tests/core/test_secs_builder.py` 파일을 생성한다.
    
    ```
    secs-gem-simulator/
    └── tests/
        ├── core/                  # New directory
        │   ├── __init__.py
        │   └── test_secs_builder.py # New file
        └── ...
    ```
    
2. **기본 코드 작성**: 테스트에 필요한 `SecsBuilder`와 `pytest`를 임포트하고, 테스트 대상 클래스의 인스턴스를 생성하는 기본 구조를 작성한다.
    
    **`/secs-gem-simulator/tests/core/test_secs_builder.py`**
    
    ```
    # /secs-gem-simulator/tests/core/test_secs_builder.py
    import pytest
    from secs_simulator.core.secs_builder import SecsBuilder
    
    def test_secs_builder_instantiation():
        """SecsBuilder 객체가 정상적으로 생성되는지 확인한다."""
        builder = SecsBuilder()
        assert isinstance(builder, SecsBuilder)
    
    ```
    

### B2.2. `pytest.mark.parametrize`를 활용한 다중 케이스 테스트

`SecsBuilder`는 다양한 데이터 타입과 구조를 처리해야 한다. ASCII, 정수, 부동소수점, 리스트 등 각 타입별로 테스트 함수를 하나씩 만드는 것은 비효율적이다. `pytest`의 강력한 기능인 `parametrize`를 사용하면, 하나의 테스트 함수에 여러 개의 다른 입력값과 기대 결과값을 전달하여 반복적으로 테스트할 수 있다.

우리는 이 기능을 사용하여 다양한 SECS-II 메시지 Body에 대한 변환 결과를 하나의 함수로 검증할 것이다.

**`/secs-gem-simulator/tests/core/test_secs_builder.py`** 파일에 다음 테스트 함수를 추가한다.

```
# ... (파일 상단에 이어서)

# 테스트할 데이터: (테스트 이름, 입력 딕셔너리, 예상 결과 바이트) 튜플의 리스트
SECS_BODY_TEST_CASES = [
    (
        "Simple_ASCII",
        [{'type': 'A', 'value': 'TEST'}],
        b'\x41\x04TEST'  # Format: A, Length: 4, Value: 'TEST'
    ),
    (
        "Simple_U4_Integer",
        [{'type': 'U4', 'value': 256}],
        b'\xac\x04\x00\x00\x01\x00' # Format: U4, Length: 4, Value: 256 (big-endian)
    ),
    (
        "Empty_List",
        [{'type': 'L', 'value': []}],
        b'\x01\x00' # Format: L, Length: 0
    ),
    (
        "Nested_List_with_Multiple_Types",
        [
            {'type': 'L', 'value': [
                {'type': 'A', 'value': 'ITEM1'},
                {'type': 'U2', 'value': 100},
                {'type': 'L', 'value': [
                    {'type': 'B', 'value': b'\x01\x02'}
                ]}
            ]}
        ],
        # L[3] (A'ITEM1', U2'100', L[1] (B'\x01\x02'))
        b'\x01\x0e' +                      # L, total length 14
        b'\x41\x05ITEM1' +                 # A, len 5, 'ITEM1'
        b'\xa9\x02\x00\x64' +              # U2, len 2, 100
        b'\x01\x03' +                      # L, len 3
        b'\x21\x02\x01\x02'                # B, len 2, 0x01, 0x02
    ),
]

@pytest.mark.parametrize("test_name, body_list, expected_bytes", SECS_BODY_TEST_CASES)
def test_build_secs_body(test_name, body_list, expected_bytes):
    """
    다양한 SECS Body 구조가 정확한 바이너리로 변환되는지 테스트한다.
    """
    builder = SecsBuilder()
    actual_bytes = builder.build_body(body_list)
    assert actual_bytes == expected_bytes

```

### B2.3. 예외 상황 테스트

좋은 테스트는 정상적인 경우뿐만 아니라, 잘못된 입력이 들어왔을 때 의도한 대로 오류를 발생시키는지도 검증해야 한다. `pytest.raises`를 사용하면 특정 예외가 발생하는지를 간편하게 테스트할 수 있다.

`SecsBuilder`에 유효하지 않은 데이터 타입이 입력되었을 때 `ValueError`가 발생하는지 테스트하는 코드를 추가한다.

**`/secs-gem-simulator/tests/core/test_secs_builder.py`** 파일에 다음 내용을 추가한다.

```
# ... (파일 하단에 이어서)

def test_build_body_with_invalid_type():
    """
    지원하지 않는 데이터 타입을 사용했을 때 ValueError가 발생하는지 테스트한다.
    """
    builder = SecsBuilder()
    invalid_body = [{'type': 'INVALID_TYPE', 'value': 'some_value'}]
    
    with pytest.raises(ValueError) as excinfo:
        builder.build_body(invalid_body)
    
    # 예외 메시지에 'Unsupported'라는 단어가 포함되어 있는지 확인
    assert "Unsupported" in str(excinfo.value)
```

### B2.4. 테스트 실행

이제 다시 프로젝트 최상위 디렉토리에서 `pytest`를 실행하면, `SecsBuilder`에 대한 우리의 모든 검증 절차가 자동으로 수행된다.

```
pytest
```

**예상 결과**:

```
============================= test session starts ==============================
...
collected 7 items

tests/core/test_secs_builder.py .....                                    [ 71%]
tests/test_placeholder.py ..                                             [100%]

============================== 7 passed in 0.02s ===============================
```

"7 passed" 결과는 `SecsBuilder`가 우리가 정의한 모든 정상 및 예외 상황에 대해 완벽하게 동작함을 의미한다. 이제 우리는 이 모듈을 안심하고 사용할 수 있으며, 향후 `SecsBuilder`의 내부 로직을 개선하더라도 이 테스트만 통과하면 기존 기능이 유지된다는 것을 보장받을 수 있다.

**다음 장 예고: 부록 B - 제 3장: 비동기 로직 단위 테스트 (`DeviceAgent`)**

> 다음 장에서는 한 단계 더 나아가, 비동기(`asyncio`)와 네트워크 통신 로직을 포함하는 `DeviceAgent`를 테스트한다. 실제 네트워크 연결 없이도 통신 로직을 테스트할 수 있게 해주는 '모킹(Mocking)' 기법과, `pytest-asyncio` 플러그인을 사용하여 비동기 함수를 테스트하는 방법을 배울 것이다.

준비되셨으면 부록 B의 3장으로 진행하겠습니다.