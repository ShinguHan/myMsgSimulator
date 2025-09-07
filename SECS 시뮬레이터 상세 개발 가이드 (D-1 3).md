# SECS 시뮬레이터 상세 개발 가이드 (D-1/3)

## 부록 D: 성능 및 부하 테스트

==**주의**: `Orchestrator`의 `__init__`에 `self.is_running = False`를 추가해야 한다.==

### 제 1장: 부하 테스트의 기초와 실행 엔진 설계

지금까지 우리의 시뮬레이터는 시나리오가 '기능적으로' 올바르게 동작하는지 검증하는 데 초점을 맞췄다. 하지만 실제 공장 환경에서 Host 시스템은 수십, 수백 대의 장비로부터 쏟아지는 메시지를 동시에 처리해야 하는 극한의 상황에 놓인다. 과연 Host는 이런 대규모 요청을 지연이나 오류 없이 안정적으로 처리할 수 있을까?

이번 부록에서는 이 질문에 답하기 위해, 시뮬레이터에 **성능 및 부하 테스트(Performance & Load Test)** 기능을 추가한다. 목표는 가상의 장비들이 일제히 Host에게 특정 시나리오를 반복적으로 요청하는 상황을 시뮬레이션하여, Host 시스템의 한계 성능과 안정성을 측정하는 것이다.

그 첫 단계인 이번 장에서는 부하 테스트의 핵심 개념을 정의하고, 테스트를 지휘할 `LoadTester` 클래스의 기본 구조를 설계하고 구현한다.

### D1.1. 무엇을 측정할 것인가? (핵심 성능 지표)

부하 테스트는 막연히 '시스템을 바쁘게 만드는 것'이 아니다. 명확한 목표와 측정 지표가 있어야 한다. 우리는 다음 세 가지 핵심 지표(KPI)에 집중할 것이다.

1. **TPS (Transactions Per Second)**: 초당 처리된 트랜잭션(시나리오)의 수. 시스템의 순수한 처리량을 나타내는 가장 중요한 지표다.
    
2. **응답 시간 (Response Time)**: 트랜잭션 하나를 시작해서 완료하는 데 걸리는 평균 시간. 사용자나 시스템이 느끼는 '속도'를 의미한다.
    
3. **에러율 (Error Rate)**: 전체 트랜잭션 중 실패(타임아웃 포함)한 비율. 시스템의 안정성을 나타낸다.
    

### D1.2. `LoadTester` 클래스 설계

`LoadTester`는 `Orchestrator`를 '실행 유닛'으로 사용하여, 주어진 조건(TPS, 테스트 시간)에 맞춰 시나리오를 반복 실행하고 그 결과를 집계하는 역할을 한다.

- **입력**: 실행할 시나리오, 목표 TPS, 총 테스트 지속 시간
    
- **프로세스**:
    
    1. 목표 TPS와 지속 시간에 맞춰 총 실행 횟수와 실행 간격을 계산한다.
        
    2. `Orchestrator` 인스턴스를 필요한 만큼 생성한다.
        
    3. 정해진 간격에 맞춰 `Orchestrator.run_simulation()`을 반복적으로, 그리고 동시에 호출한다.
        
    4. 각각의 실행 결과를(성공/실패, 소요 시간) 수집한다.
        
- **출력**: 테스트가 끝난 후 종합된 성능 지표 (평균 TPS, 평균 응답 시간, 에러율)
    

### D1.3. `LoadTester` 기본 구현

1. **신규 파일 생성**: `secs_simulator/performance/` 디렉토리를 만들고, 그 안에 `load_tester.py` 파일을 생성한다.
    
    **`/secs-gem-simulator/secs_simulator/performance/load_tester.py`**
    
    ```
    # /secs-gem-simulator/secs_simulator/performance/load_tester.py
    import asyncio
    import time
    from typing import Dict, Any
    from secs_simulator.core.orchestrator import Orchestrator
    
    class LoadTestResult:
        """부하 테스트 결과를 저장하는 데이터 클래스"""
        def __init__(self):
            self.total_runs = 0
            self.successful_runs = 0
            self.failed_runs = 0
            self.total_duration = 0
            self.latencies = []
    
        @property
        def average_latency(self) -> float:
            return sum(self.latencies) / len(self.latencies) if self.latencies else 0
    
        @property
        def actual_tps(self) -> float:
            return self.successful_runs / self.total_duration if self.total_duration > 0 else 0
    
        @property
        def error_rate(self) -> float:
            return self.failed_runs / self.total_runs if self.total_runs > 0 else 0
    
    class LoadTester:
        """시나리오 기반 부하 테스트를 실행하고 결과를 집계하는 클래스"""
    
        def __init__(self, scenario: Dict[str, Any]):
            self.scenario = scenario
            self.is_running = False
    
        async def run_test(self, target_tps: int, duration_seconds: int) -> LoadTestResult:
            self.is_running = True
            result = LoadTestResult()
    
            start_time = time.monotonic()
    
            # 우선 간단한 순차 실행으로 기본 로직 구현
            # (다음 장에서 동시 실행으로 개선 예정)
            total_iterations = target_tps * duration_seconds
            interval = 1.0 / target_tps
    
            for i in range(total_iterations):
                if not self.is_running:
                    print("부하 테스트 중단됨.")
                    break
    
                iteration_start_time = time.monotonic()
    
                orchestrator = Orchestrator()
                await orchestrator.load_scenario(self.scenario)
                report = await orchestrator.run_and_get_report() # Orchestrator에 이 메소드 추가 필요
    
                result.total_runs += 1
                if report and report.overall_status == "PASS":
                    result.successful_runs += 1
                    result.latencies.append(report.total_duration)
                else:
                    result.failed_runs += 1
    
                # 목표 TPS를 맞추기 위한 대기 시간 계산
                elapsed = time.monotonic() - iteration_start_time
                await asyncio.sleep(max(0, interval - elapsed))
    
            end_time = time.monotonic()
            result.total_duration = end_time - start_time
            self.is_running = False
            return result
    
        def stop(self):
            self.is_running = False
    
    ```
    
2. **`Orchestrator` 수정**: `run_simulation`을 실행하고 최종 `TestReport` 객체를 반환하는 헬퍼 메소드를 추가한다.
    
    **`/secs-gem-simulator/secs_simulator/core/orchestrator.py`** (추가)
    
    ```
    # ... (파일 하단에 추가)
        async def run_and_get_report(self):
            """시뮬레이션을 실행하고, 종료 후 TestReport 객체를 반환한다."""
            self.is_running = True # is_running 플래그 추가 필요
            await self.run_simulation()
            return self.report
    ```