# SECS 시뮬레이터 상세 개발 가이드 (C-1/3)

## 부록 C: 자동화된 테스트 리포팅

### 제 1장: 리포트 설계 및 데이터 수집

지금까지 우리는 시뮬레이션의 실행 결과를 UI의 실시간 로그를 통해 확인했다. 이는 즉각적인 디버깅에는 유용하지만, 테스트 결과를 공식적으로 기록하고 공유하기에는 부족하다. 이번 부록에서는 시뮬레이션이 끝난 후, 누가 보아도 명확하게 이해할 수 있는 정형화된 **테스트 결과 보고서**를 자동으로 생성하는 기능을 구현한다.

그 첫 단계인 이번 장에서는 최종 결과물이 될 리포트의 구조를 먼저 설계하고, 시뮬레이션 엔진의 핵심인 `Orchestrator`가 이 구조에 맞춰 필요한 모든 데이터를 수집하도록 내부 로직을 확장하는 작업을 진행한다.

### C1.1. 최종 리포트 구조 설계

우리의 목표는 단 한 장의 HTML 파일로 모든 테스트 정보를 담는 것이다. 최종 리포트는 다음과 같은 섹션으로 구성될 것이다.

1. **종합 요약 (Summary)**
    
    - **시나리오 이름**: 실행된 마스터 시나리오 파일명
        
    - **테스트 일시**: 시뮬레이션 시작 및 종료 시간
        
    - **총 소요 시간**: 전체 테스트에 걸린 시간
        
    - **최종 결과**: `PASS` / `FAIL`
        
2. **시뮬레이션 장비 (Simulated Devices)**
    
    - 시나리오에 참여한 모든 가상 장비의 목록과 각 장비의 타입.
        
3. **상세 실행 로그 (Execution Log)**
    
    - 시나리오의 각 스텝(Step)이 순서대로 나열된 테이블.
        
    - **항목**: No., 스텝 이름, 대상 장비, 동작(Action), 결과(성공/실패/타임아웃), 소요 시간, 상세 내용(주고받은 메시지 요약), Raw Data(실제 메시지 전문)
        

### C1.2. 리포트 데이터를 담을 `TestReport` 클래스

수집할 데이터의 구조가 정해졌으니, 이 데이터를 체계적으로 담을 그릇이 필요하다. `dataclasses`를 사용하여 깔끔한 데이터 전용 클래스를 만든다.

1. **신규 파일 생성**: `secs_simulator/reporting/` 디렉토리를 만들고, 그 안에 `report_models.py` 파일을 생성한다.
    
    **`/secs-gem-simulator/secs_simulator/reporting/report_models.py`**
    
    ```
    # /secs-gem-simulator/secs_simulator/reporting/report_models.py
    from dataclasses import dataclass, field
    from datetime import datetime
    from typing import List, Dict, Any
    
    @dataclass
    class StepResult:
        """시나리오의 각 스텝 실행 결과를 저장하는 데이터 클래스"""
        step_index: int
        name: str
        device: str
        action: str
        start_time: datetime
        end_time: datetime = None
        duration: float = 0.0
        status: str = "PENDING"  # PENDING, PASS, FAIL, TIMEOUT
        details: str = ""
        raw_message: Dict[str, Any] = None
    
    @dataclass
    class TestReport:
        """전체 테스트 실행 결과를 종합하는 데이터 클래스"""
        scenario_name: str
        start_time: datetime = field(default_factory=datetime.now)
        end_time: datetime = None
        total_duration: float = 0.0
        overall_status: str = "RUNNING" # RUNNING, PASS, FAIL
        devices: Dict[str, Dict] = field(default_factory=dict)
        steps: List[StepResult] = field(default_factory=list)
    
        def finalize(self):
            """시뮬레이션 종료 시 호출되어 최종 상태를 계산하는 메소드"""
            self.end_time = datetime.now()
            self.total_duration = (self.end_time - self.start_time).total_seconds()
    
            # 모든 스텝이 PASS이면 최종 PASS, 하나라도 FAIL/TIMEOUT이면 FAIL
            if all(step.status == "PASS" for step in self.steps):
                self.overall_status = "PASS"
            else:
                self.overall_status = "FAIL"
    ```
    

### C1.3. `Orchestrator` 로직 수정: 실행하며 기록하기

이제 `Orchestrator`가 시나리오를 실행하는 과정에서 `TestReport` 객체에 모든 흔적을 남기도록 수정한다.

1. **`__init__` 수정**: `TestReport` 객체를 저장할 인스턴스 변수를 추가한다.
    
    **`/secs-gem-simulator/secs_simulator/core/orchestrator.py`** (일부 수정)
    
    ```
    # ...
    from secs_simulator.reporting.report_models import TestReport, StepResult
    from datetime import datetime
    
    class Orchestrator:
        def __init__(self):
            # ... 기존 코드 ...
            self.report: TestReport = None
    ```
    
2. **`run_simulation` 수정**: 시뮬레이션 시작 시 `TestReport` 객체를 생성하고, 각 스텝의 시작과 끝에서 결과를 기록하도록 로직을 추가한다.
    
    **`/secs-gem-simulator/secs_simulator/core/orchestrator.py`** (일부 수정)
    
    ```
    # ...
    class Orchestrator:
        # ...
        async def run_simulation(self):
            if not self.scenario:
                self.log_callback("시나리오가 로드되지 않았습니다.")
                return
    
            self.report = TestReport(
                scenario_name=self.scenario.get('name', 'Untitled Scenario'),
                devices=self.scenario.get('devices', {})
            )
    
            self.log_callback(f"'{self.report.scenario_name}' 시나리오 시뮬레이션을 시작합니다.")
    
            for i, step in enumerate(self.scenario.get('steps', [])):
                if not self.is_running:
                    self.log_callback("사용자에 의해 시뮬레이션이 중단되었습니다.")
                    break
    
                step_result = StepResult(
                    step_index=i + 1,
                    name=step.get('name', f'Step {i+1}'),
                    device=step.get('device'),
                    action=step.get('action'),
                    start_time=datetime.now()
                )
                self.report.steps.append(step_result)
    
                try:
                    # ... 기존의 await self._execute_step(step) 로직 ...
                    await self._execute_step(step)
    
                    step_result.status = "PASS"
                    step_result.details = f"Action '{step_result.action}' completed successfully."
    
                except asyncio.TimeoutError:
                    step_result.status = "TIMEOUT"
                    step_result.details = f"Action timed out after {step.get('timeout', self.default_timeout)} seconds."
                except Exception as e:
                    step_result.status = "FAIL"
                    step_result.details = f"An error occurred: {e}"
    
                step_result.end_time = datetime.now()
                step_result.duration = (step_result.end_time - step_result.start_time).total_seconds()
    
                # raw_message 등 추가 정보 로깅 (향후 _execute_step에서 채워넣을 예정)
    
                self.log_callback(f"[Step {step_result.step_index}] {step_result.name}: {step_result.status}")
    
            self.report.finalize()
            self.log_callback(f"시뮬레이션 종료. 최종 결과: {self.report.overall_status}")
            # 이제 self.report 객체에 모든 결과가 담겨 있음
    ```