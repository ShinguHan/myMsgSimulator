# SECS 시뮬레이터 상세 개발 가이드 (B-5/5)

## 부록 B: 단위/통합 테스트 코드 작성

### 제 5장: 최종 E2E 테스트와 테스트 커버리지

지금까지 우리는 프로젝트의 핵심 부품들을 개별적으로(단위 테스트), 그리고 서로 조립하여(통합 테스트) 검증했다. 이로써 코드의 내부 로직 대부분이 의도대로 동작한다는 강한 확신을 얻었다. 이제 테스트의 마지막 여정으로, 두 가지 전문가 수준의 활동을 통해 프로젝트의 품질을 한 단계 더 끌어올릴 것이다.

1. **테스트 커버리지(Test Coverage) 분석**: 우리가 작성한 테스트 코드가 전체 소스 코드 중 얼마나 많은 부분을 실행하고 검증하는지 측정한다. 이를 통해 테스트가 미치지 못하는 '사각지대'를 발견하고 보완할 수 있다.
    
2. **End-to-End (E2E) 테스트**: 사용자의 관점에서 애플리케이션의 전체 흐름이 정상적으로 동작하는지 확인하는 최상위 레벨의 테스트 개념을 알아본다.
    

이 장을 마치면, 우리는 기능의 정확성뿐만 아니라 테스트의 완전성까지 확보하여, 누가 보아도 신뢰할 수 있는 프로젝트를 완성하게 된다.

### B5.1. 테스트 커버리지란 무엇인가?

테스트 커버리지는 소스 코드가 테스트 스위트에 의해 얼마나 많이 실행되었는지를 나타내는 지표다. 예를 들어, 커버리지가 85%라면, 전체 코드 라인 중 85%가 테스트 중에 한 번 이상 실행되었고, 나머지 15%는 전혀 실행되지 않았다는 의미다.

**왜 중요한가?**

- **숨겨진 버그 발견**: 커버리지가 낮은 부분은 테스트되지 않은 로직이 많다는 뜻이며, 이곳에 버그가 숨어있을 확률이 높다.
    
- **리팩토링에 대한 자신감**: 높은 커버리지는 코드의 대부분이 검증되고 있음을 의미하므로, 안심하고 기존 코드를 개선(리팩토링)할 수 있는 기반이 된다.
    
- **품질의 객관적 척도**: 프로젝트의 품질과 신뢰도를 가늠할 수 있는 객관적인 수치를 제공한다.
    

### B5.2. `pytest-cov`를 이용한 커버리지 측정

`pytest-cov`는 `pytest`와 완벽하게 통합되어 테스트 커버리지를 손쉽게 측정해주는 플러그인이다.

1. **설치**:
    
    ```
    pip install pytest-cov
    ```
    
2. **커버리지 측정 실행**: `pytest`를 실행할 때 `--cov` 옵션을 추가하면 된다. 값으로는 커버리지를 측정할 소스 코드 패키지나 디렉토리 이름을 지정한다.
    
    ```
    pytest --cov=secs_simulator
    ```
    
3. **결과 분석**: 테스트가 모두 실행된 후, 다음과 같은 커버리지 리포트가 터미널에 출력된다.
    
    ```
    ----------- coverage: platform win32, python 3.10.4 -----------
    Name                                           Stmts   Miss  Cover
    ------------------------------------------------------------------
    secs_simulator/__init__.py                         0      0   100%
    secs_simulator/agents/__init__.py                  0      0   100%
    secs_simulator/agents/device_agent.py             35      5    86%  <-- 5줄이 테스트되지 않음
    secs_simulator/core/__init__.py                    0      0   100%
    secs_simulator/core/orchestrator.py               42      8    81%  <-- 8줄이 테스트되지 않음
    secs_simulator/core/secs_builder.py               28      0   100%
    ------------------------------------------------------------------
    TOTAL                                            105     13    88%
    
    ========================= 12 passed in 0.15s =========================
    ```
    
    - **Stmts**: 전체 실행 가능한 코드 라인 수
        
    - **Miss**: 테스트 중에 실행되지 않은 코드 라인 수
        
    - **Cover**: 커버리지 비율 (Stmts - Miss) / Stmts
        
    
    위 리포트를 통해 우리는 `SecsBuilder`는 100% 완벽하게 테스트되었지만, `DeviceAgent`와 `Orchestrator`에는 아직 테스트되지 않은 코드가 일부 존재함을 명확히 알 수 있다.
    

### B5.3. HTML 리포트로 상세 분석하기

터미널 리포트는 전체적인 현황을 보여주지만, '어떤' 라인이 테스트되지 않았는지 알려주지는 않는다. `--cov-report=html` 옵션을 사용하면, 상세한 내용을 담은 시각적인 HTML 리포트를 생성할 수 있다.

1. **HTML 리포트 생성**:
    
    ```
    pytest --cov=secs_simulator --cov-report=html
    ```
    
2. **리포트 확인**: 위 명령을 실행하면 프로젝트 루트에 `htmlcov/` 디렉토리가 생성된다. 그 안의 `index.html` 파일을 웹 브라우저로 열면, 각 파일별 커버리지 현황과 함께 어떤 라인이 누락되었는지(빨간색으로 표시됨) 직관적으로 확인할 수 있다.
    

### B5.4. 커버리지 개선하기 (예시)

HTML 리포트를 보니, `Orchestrator`의 `load_scenario` 메소드에서 시나리오 파일에 'devices' 키가 없을 경우 `ValueError`를 발생시키는 예외 처리 구문이 테스트되지 않았다고 가정해보자.

```
# secs_simulator/core/orchestrator.py
# ...
    async def load_scenario(self, scenario_data: dict):
        if 'devices' not in scenario_data:
            raise ValueError("Scenario must contain a 'devices' section.") # <-- 이 라인이 'Miss'로 표시됨
        # ...
```

이 부분을 테스트하기 위해 `tests/core/test_orchestrator.py`에 새로운 테스트 케이스를 추가한다.

```
# /secs-gem-simulator/tests/core/test_orchestrator.py
# ...

async def test_orchestrator_load_scenario_with_missing_devices_raises_error():
    """'devices' 키가 없는 시나리오를 로드할 때 ValueError가 발생하는지 테스트한다."""
    orchestrator = Orchestrator()
    invalid_scenario = {
        'steps': [{'action': 'send', 'device': 'EQP1', 'message': {'s': 1, 'f': 1}}]
    }
    
    with pytest.raises(ValueError) as excinfo:
        await orchestrator.load_scenario(invalid_scenario)
        
    assert "'devices' section" in str(excinfo.value)
```

이제 다시 커버리지 측정을 실행하면, `Orchestrator`의 커버리지가 상승하고 누락되었던 라인이 사라진 것을 확인할 수 있다.

### B5.5. End-to-End (E2E) 테스트의 개념

E2E 테스트는 사용자가 애플리케이션을 사용하는 방식 그대로, 전체 시스템을 관통하는 테스트를 의미한다. SECS 시뮬레이터의 경우, 이상적인 E2E 테스트 시나리오는 다음과 같다.

1. 애플리케이션을 실행한다.
    
2. (프로그램으로) 'Load Scenario' 버튼을 클릭하고 시나리오 파일을 선택한다.
    
3. 'Run Simulation' 버튼을 클릭한다.
    
4. 시뮬레이션 로그 뷰에 "Simulation finished successfully" 메시지가 표시되는지 확인한다.
    
5. 애플리케이션을 종료한다.
    

`pytest-qt`와 같은 플러그인을 사용하면 Qt 애플리케이션의 UI 요소를 프로그래밍 방식으로 제어하여 이러한 E2E 테스트를 자동화할 수 있다. 이는 매우 강력하지만 설정이 복잡하고 테스트 코드가 UI 구조에 강하게 의존하게 되는 단점이 있다.

이 가이드에서는 E2E 테스트의 개념을 이해하는 것으로 마무리하지만, 프로젝트의 중요도가 매우 높다면 전담 QA 엔지니어와 함께 E2E 테스트 자동화를 구축하는 것을 고려해볼 수 있다.

**부록 B를 마치며**

축하합니다! 우리는 `pytest`를 사용하여 프로젝트의 품질을 보장하는 자동화된 테스트 스위트를 성공적으로 구축했다. 단위 테스트로 각 부품의 성능을 보장했고, 통합 테스트로 부품들이 함께 잘 동작함을 확인했으며, 테스트 커버리지 분석을 통해 우리의 노력이 코드의 얼마나 많은 부분을 보호하고 있는지 객관적으로 측정하는 방법까지 배웠다.

이제 이 프로젝트는 새로운 기능을 추가하거나 코드를 개선할 때마다, 이 테스트 스위치를 실행하는 것만으로 기존 기능이 망가질 위험을 크게 줄일 수 있는, **전문적이고 지속 가능한 소프트웨어**로 거듭났다.