# SECS 시뮬레이터 상세 개발 가이드 (D-2/3)

## 부록 D: 성능 및 부하 테스트

### 제 2장: `asyncio`를 이용한 동시 실행 및 성능 측정 고도화

1장에서 우리는 `LoadTester`의 기본 골격을 만들었다. 하지만 현재의 순차 실행 방식은 한계가 명확하다. 만약 시나리오 하나를 실행하는 데 2초가 걸린다면, 아무리 목표 TPS를 100으로 설정해도 실제 TPS는 0.5(1회/2초)를 넘을 수 없다. 이는 실제 공장에서 수많은 장비가 동시에 요청을 보내는 상황과는 거리가 멀다.

이번 장에서는 이 한계를 극복하기 위해 **`asyncio`를 활용하여 수많은 시나리오를 동시에 실행**하도록 `LoadTester`를 완전히 재설계한다. Python의 비동기 능력을 최대로 활용하여, 우리는 목표 TPS에 맞는 부하를 정확하게 생성하고 Host 시스템의 실제 처리 능력을 한계까지 시험할 수 있는 강력한 엔진을 구축할 것이다.

### D2.1. 순차 실행에서 동시 실행으로의 전환

우리의 새로운 전략은 'Semaphore'나 'Worker Pool' 같은 복잡한 개념 대신, `asyncio`가 제공하는 가장 기본적이고 강력한 도구들을 사용하는 것이다.

1. **`asyncio.create_task()`**: 이 함수는 코루틴(우리의 경우, 단일 시나리오 실행)을 즉시 백그라운드에서 실행하도록 '예약'한다. 메인 코드는 이 작업이 끝날 때까지 기다리지 않고 바로 다음 로직을 실행할 수 있다.
    
2. **`asyncio.sleep()`**: 정확한 시간 간격으로 작업을 생성하기 위해 사용한다. `time.sleep()`과 달리, `asyncio.sleep()`은 다른 비동기 작업들이 실행되는 것을 막지 않는다.
    

### D2.2. 단일 시나리오 실행을 위한 '워커' 코루틴

먼저, `Orchestrator`를 생성하고 시나리오를 한 번 실행한 뒤 결과를 반환하는 독립적인 '워커(worker)' 함수를 만든다. 이렇게 하면 메인 루프가 훨씬 깔끔해진다.

**`/secs-gem-simulator/secs_simulator/performance/load_tester.py`** (수정)

```
# /secs-gem-simulator/secs_simulator/performance/load_tester.py
# ... (기존 import 및 LoadTestResult 클래스)

class LoadTester:
    def __init__(self, scenario: Dict[str, Any]):
        self.scenario = scenario
        self.is_running = False

    async def _run_single_iteration(self) -> tuple[float, bool]:
        """
        Orchestrator를 생성하여 시나리오를 1회 실행하고,
        (소요 시간, 성공 여부)를 반환하는 워커 코루틴.
        """
        orchestrator = Orchestrator()
        # Orchestrator의 로그 콜백을 비활성화하여 성능 테스트 중 콘솔이 어지러워지는 것을 방지
        orchestrator.log_callback = lambda msg: None
        
        await orchestrator.load_scenario(self.scenario)
        report = await orchestrator.run_and_get_report()
        
        success = report and report.overall_status == "PASS"
        duration = report.total_duration if report else 0
        return duration, success

    # ... run_test와 stop 메소드는 아래에서 완전히 재작성됩니다 ...
```

### D2.3. `run_test` 메소드 재설계: 동시성 제어 루프

이제 `run_test` 메소드를 새로운 동시 실행 방식으로 완전히 재작성한다. 이 메소드는 더 이상 직접 시나리오를 실행하지 않고, `_run_single_iteration` 태스크를 생성하고 관리하는 '지휘 본부' 역할을 한다.

**`/secs-gem-simulator/secs_simulator/performance/load_tester.py`** (수정)

```
# ... (LoadTester 클래스 내부)
    async def run_test(self, target_tps: int, duration_seconds: int) -> LoadTestResult:
        self.is_running = True
        result = LoadTestResult()
        
        start_time = time.monotonic()
        
        tasks = []
        interval = 1.0 / target_tps

        while (time.monotonic() - start_time) < duration_seconds:
            if not self.is_running:
                print("부하 테스트 중단됨.")
                break
            
            # 워커 코루틴을 백그라운드 태스크로 생성
            task = asyncio.create_task(self._run_single_iteration())
            tasks.append(task)
            
            # 다음 태스크 생성까지 목표 TPS에 맞춰 대기
            await asyncio.sleep(interval)
        
        # 생성된 모든 태스크가 완료될 때까지 기다림
        all_results = await asyncio.gather(*tasks)

        # 결과 집계
        for duration, success in all_results:
            result.total_runs += 1
            if success:
                result.successful_runs += 1
                result.latencies.append(duration)
            else:
                result.failed_runs += 1
        
        end_time = time.monotonic()
        result.total_duration = end_time - start_time
        self.is_running = False
        return result

    def stop(self):
        self.is_running = False
```