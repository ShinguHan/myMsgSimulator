# SECS 시뮬레이터 상세 개발 가이드 (C-3/3)

## 부록 C: 자동화된 테스트 리포팅

### 제 3장: 리포트 고도화 (차트 추가 및 자동 열기)

2장에서 우리는 Jinja2를 이용해 데이터가 채워진 깔끔한 HTML 보고서를 만드는 데 성공했다. 하지만 숫자로만 가득 찬 테이블은 전체적인 성능 추이나 병목 구간을 한눈에 파악하기 어렵다는 한계가 있다. 이번 마지막 장에서는 이 보고서에 **생명을 불어넣는 두 가지 핵심적인 개선 작업**을 진행한다.

첫째, 데이터 시각화: plotly 라이브러리를 사용하여 각 스텝별 소요 시간을 직관적인 막대그래프로 표현하고, 이를 리포트에 삽입하여 성능 분석을 용이하게 한다.

둘째, 사용자 경험(UX) 개선: 테스트가 끝나고 보고서가 저장되면, 사용자가 직접 파일을 찾아 더블클릭할 필요 없이 자동으로 기본 웹 브라우저에서 열리도록 만든다.

이 장을 마치면, 우리의 시뮬레이터는 단순한 결과 기록을 넘어, 분석적 인사이트까지 제공하는 전문가 수준의 리포팅 시스템을 갖추게 될 것이다.

### C3.1. Plotly 라이브러리 설치 및 연동

Plotly는 인터랙티브한 고품질 차트를 손쉽게 만들 수 있는 강력한 Python 라이브러리다. Plotly로 생성된 차트는 HTML 파일 안에 완벽하게 내장(embed)될 수 있어 우리 프로젝트에 안성맞춤이다.

1. **설치**:
    
    ```
    pip install plotly pandas
    ```
    
    > `pandas`는 Plotly가 데이터를 다루기 위해 내부적으로 사용하므로, 명시적으로 설치해주는 것이 좋다.
    
2. **`HtmlReporter` 수정**: Plotly 차트를 생성하고 템플릿에 전달하는 로직을 추가한다.
    
    **`/secs-gem-simulator/secs_simulator/reporting/html_reporter.py`** (수정)
    
    ```
    # /secs-gem-simulator/secs_simulator/reporting/html_reporter.py
    import os
    from jinja2 import Environment, FileSystemLoader
    from .report_models import TestReport
    import plotly.express as px
    import pandas as pd
    
    class HtmlReporter:
        def __init__(self):
            template_dir = os.path.join(os.path.dirname(__file__), 'templates')
            self.env = Environment(loader=FileSystemLoader(template_dir))
    
        def _generate_duration_chart(self, report_data: TestReport) -> str:
            """스텝별 소요 시간을 막대그래프로 생성하여 HTML div 문자열로 반환한다."""
            if not report_data.steps:
                return ""
    
            # 차트에 사용할 데이터프레임 생성
            df_data = {
                "Step": [f"#{s.step_index}. {s.name}" for s in report_data.steps],
                "Duration (s)": [s.duration for s in report_data.steps]
            }
            df = pd.DataFrame(df_data)
    
            # Plotly Express로 막대 차트 생성
            fig = px.bar(
                df, 
                x="Step", 
                y="Duration (s)", 
                title="시나리오 스텝별 소요 시간",
                labels={"Step": "시나리오 스텝", "Duration (s)": "소요 시간(초)"}
            )
            # 차트 레이아웃 미세 조정
            fig.update_layout(
                xaxis_title="", 
                yaxis_title="소요 시간(초)",
                title_x=0.5 # 제목 중앙 정렬
            )
    
            # 차트를 HTML div로 변환 (JavaScript 라이브러리는 포함하지 않음)
            chart_html = fig.to_html(full_html=False, include_plotlyjs=False)
            return chart_html
    
        def generate(self, report_data: TestReport) -> str:
            """
            TestReport 객체를 받아 차트를 포함한 HTML 문자열을 생성한다.
            """
            template = self.env.get_template('report_template.html')
    
            # 차트 HTML 생성
            duration_chart_div = self._generate_duration_chart(report_data)
    
            # 템플릿에 'report' 객체와 'duration_chart' 변수를 함께 전달
            html_content = template.render(
                report=report_data, 
                duration_chart=duration_chart_div
            )
            return html_content
    ```
    

### C3.2. HTML 템플릿에 차트 공간 확보

이제 `HtmlReporter`가 전달해 줄 차트 HTML을 표시할 공간을 템플릿에 만들어야 한다.

**`/secs-gem-simulator/secs_simulator/reporting/templates/report_template.html`** (수정)

```
<!DOCTYPE html>
<html lang="en">
<head>
    <!-- ... 기존 head 내용 ... -->
    <!-- Plotly 차트를 렌더링하기 위한 JavaScript 라이브러리 추가 -->
    <script src="[https://cdn.plot.ly/plotly-latest.min.js](https://cdn.plot.ly/plotly-latest.min.js)"></script>
</head>
<body>
    <div class="container">
        <!-- ... 기존 h1, h2, summary-grid, device list ... -->

        <!-- ✅ 새로운 섹션: 성능 차트 -->
        <h2>4. 성능 분석</h2>
        <div id="duration-chart">
            {{ duration_chart | safe }}
        </div>
        
        <!-- 상세 로그 섹션 번호를 5번으로 변경 -->
        <h2>5. 상세 실행 로그</h2>
        <table>
            <!-- ... 기존 table 내용 ... -->
        </table>
    </div>
    <!-- ... 기존 script 내용 ... -->
</body>
</html>
```

> **핵심 변경점**:
> 
> 1. Plotly의 JavaScript 라이브러리를 CDN을 통해 `<head>`에 추가했다.
>     
> 2. 새로운 "성능 분석" 섹션을 만들고, 그 안에 `{{ duration_chart | safe }}` 라는 플레이스홀더를 추가했다. `| safe` 필터는 Jinja2에게 이 변수의 HTML 태그를 있는 그대로 렌더링하라고 알려주는 역할을 한다.
>     

### C3.3. 보고서 자동 열기 기능 구현

마지막으로, 사용자가 파일을 저장하면 곧바로 그 결과물을 확인할 수 있도록 `main_window.py`에 자동 열기 기능을 추가한다. Python의 내장 `webbrowser` 모듈을 사용하면 이 기능은 매우 간단하게 구현할 수 있다.

**`/secs-gem-simulator/ui/main_window.py`** (수정)

```
# ...
import webbrowser
import os
from PySide6.QtWidgets import QFileDialog
from secs_simulator.reporting.html_reporter import HtmlReporter

class MainWindow(QMainWindow):
    # ...
    def on_simulation_finished(self, report_data):
        # ...
        if report_data:
            html = self.reporter.generate(report_data)
            default_path = os.path.abspath(f"./test_report_{report_data.start_time.strftime('%Y%m%d_%H%M%S')}.html")
            
            filePath, _ = QFileDialog.getSaveFileName(self, "Save Test Report", default_path, "HTML Files (*.html)")
            
            if filePath:
                try:
                    with open(filePath, 'w', encoding='utf-8') as f:
                        f.write(html)
                    self.log_message(f"테스트 리포트가 성공적으로 저장되었습니다: {filePath}")
                    
                    # ✅ 보고서 저장 후 자동으로 브라우저에서 열기
                    webbrowser.open(f'file://{os.path.realpath(filePath)}')
                    
                except Exception as e:
                    self.log_message(f"리포트 저장 또는 열기 실패: {e}")
```