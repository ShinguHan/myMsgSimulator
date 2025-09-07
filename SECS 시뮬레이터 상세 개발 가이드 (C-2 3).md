# SECS 시뮬레이터 상세 개발 가이드 (C-2/3)

## 부록 C: 자동화된 테스트 리포팅

### 제 2장: Jinja2를 이용한 동적 HTML 리포트 생성

1장에서 우리는 시뮬레이션의 모든 실행 과정을 `TestReport`라는 데이터 객체에 꼼꼼하게 담았다. 이제 이 데이터를 '원재료'로 사용하여, 사람이 읽기 좋은 최종 결과물, 즉 **HTML 보고서**를 만들어낼 시간이다.

이번 장에서는 Python에서 가장 널리 쓰이는 템플릿 엔진인 **Jinja2**를 사용하여 이 과정을 자동화한다. Jinja2를 사용하면, HTML의 디자인 구조와 보고서에 채워질 데이터를 완전히 분리할 수 있어, 향후 리포트 디자인을 변경하거나 데이터 항목을 추가하는 작업이 매우 쉬워진다.

### C2.1. Jinja2 설치 및 기본 개념

Jinja2는 텍스트 기반 템플릿 언어다. 미리 정해진 양식(템플릿)에 변수나 제어문(반복, 조건문)을 삽입해두면, Python 데이터를 전달하여 동적으로 최종 텍스트 파일(우리의 경우 HTML)을 생성해준다.

1. **설치**:
    
    ```
    pip install Jinja2
    ```
    
2. **핵심 개념**:
    
    - `{{ variable }}`: Python의 변수 값을 출력한다. (예: `{{ report.scenario_name }}`)
        
    - `{% for item in items %}` ... `{% endfor %}`: 리스트를 순회하며 반복한다.
        
    - `{% if condition %}` ... `{% else %}` ... `{% endif %}`: 조건에 따라 다른 내용을 보여준다.
        

### C2.2. 리포트 HTML 템플릿 작성

먼저 리포트의 뼈대가 될 HTML 템플릿 파일을 만든다. 이 파일은 데이터가 어떻게 표시될지에 대한 '설계도' 역할을 한다.

1. **신규 파일 생성**: `secs_simulator/reporting/templates/` 디렉토리를 만들고, 그 안에 `report_template.html` 파일을 생성한다.
    
    **`/secs-gem-simulator/secs_simulator/reporting/templates/report_template.html`**
    
    ```
    <!DOCTYPE html>
    <html lang="en">
    <head>
        <meta charset="UTF-8">
        <title>SECS Test Report: {{ report.scenario_name }}</title>
        <style>
            /* (보고서 스타일링을 위한 CSS 코드 - 아래 내용 참조) */
            body { font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif; margin: 0; padding: 2em; background-color: #f9f9f9; color: #333; }
            .container { max-width: 1200px; margin: auto; background: white; padding: 2em; box-shadow: 0 0 10px rgba(0,0,0,0.05); }
            h1, h2 { color: #2c3e50; border-bottom: 2px solid #ecf0f1; padding-bottom: 10px; }
            table { width: 100%; border-collapse: collapse; margin-top: 20px; }
            th, td { border: 1px solid #ddd; padding: 12px; text-align: left; }
            th { background-color: #ecf0f1; }
            .status-PASS { background-color: #d4edda; color: #155724; font-weight: bold; }
            .status-FAIL, .status-TIMEOUT { background-color: #f8d7da; color: #721c24; font-weight: bold; }
            .summary-grid { display: grid; grid-template-columns: 150px 1fr; gap: 10px 20px; }
            pre { background: #2d2d2d; color: #f1f1f1; padding: 1em; border-radius: 5px; white-space: pre-wrap; word-wrap: break-word; }
            .toggle-raw { cursor: pointer; color: #3498db; text-decoration: underline; font-size: 0.9em; }
        </style>
    </head>
    <body>
        <div class="container">
            <h1>SECS 시뮬레이션 테스트 결과 보고서</h1>
    
            <h2>1. 종합 요약</h2>
            <div class="summary-grid">
                <b>시나리오:</b> <span>{{ report.scenario_name }}</span>
                <b>시작 시간:</b> <span>{{ report.start_time.strftime('%Y-%m-%d %H:%M:%S') }}</span>
                <b>종료 시간:</b> <span>{{ report.end_time.strftime('%Y-%m-%d %H:%M:%S') }}</span>
                <b>총 소요 시간:</b> <span>{{ "%.2f"|format(report.total_duration) }} 초</span>
                <b>최종 결과:</b> <span class="status-{{ report.overall_status }}">{{ report.overall_status }}</span>
            </div>
    
            <h2>2. 참여 장비</h2>
            <ul>
            {% for device_name, device_info in report.devices.items() %}
                <li><b>{{ device_name }}</b> (Type: {{ device_info.type }})</li>
            {% endfor %}
            </ul>
    
            <h2>3. 상세 실행 로그</h2>
            <table>
                <thead>
                    <tr>
                        <th>No.</th>
                        <th>Step Name</th>
                        <th>Device</th>
                        <th>Action</th>
                        <th>Result</th>
                        <th>Duration (s)</th>
                        <th>Details</th>
                    </tr>
                </thead>
                <tbody>
                {% for step in report.steps %}
                    <tr>
                        <td>{{ step.step_index }}</td>
                        <td>{{ step.name }}</td>
                        <td>{{ step.device }}</td>
                        <td>{{ step.action }}</td>
                        <td class="status-{{ step.status }}">{{ step.status }}</td>
                        <td>{{ "%.3f"|format(step.duration) }}</td>
                        <td>
                            {{ step.details }}
                            {% if step.raw_message %}
                                <div class="toggle-raw" onclick="toggleRaw(this)">Show/Hide Raw Message</div>
                                <pre style="display:none;">{{ step.raw_message | tojson(indent=4) }}</pre>
                            {% endif %}
                        </td>
                    </tr>
                {% endfor %}
                </tbody>
            </table>
        </div>
        <script>
            function toggleRaw(element) {
                var pre = element.nextElementSibling;
                pre.style.display = pre.style.display === 'none' ? 'block' : 'none';
            }
        </script>
    </body>
    </html>
    ```
    

### C2.3. `HtmlReporter` 클래스 구현

이제 Python 코드와 HTML 템플릿을 연결해 줄 `HtmlReporter` 클래스를 만든다.

1. **신규 파일 생성**: `secs_simulator/reporting/` 디렉토리 안에 `html_reporter.py` 파일을 생성한다.
    
    **`/secs-gem-simulator/secs_simulator/reporting/html_reporter.py`**
    
    ```
    # /secs-gem-simulator/secs_simulator/reporting/html_reporter.py
    import os
    from jinja2 import Environment, FileSystemLoader
    from .report_models import TestReport
    
    class HtmlReporter:
        def __init__(self):
            # 템플릿 파일이 있는 디렉토리를 Jinja2에 알려준다.
            template_dir = os.path.join(os.path.dirname(__file__), 'templates')
            self.env = Environment(loader=FileSystemLoader(template_dir))
    
        def generate(self, report_data: TestReport) -> str:
            """
            TestReport 객체를 받아 HTML 문자열을 생성하여 반환한다.
            """
            template = self.env.get_template('report_template.html')
            # 템플릿에 데이터를 전달하여 렌더링
            html_content = template.render(report=report_data)
            return html_content
    ```
    

### C2.4. 메인 UI에 '리포트 저장' 기능 연동

마지막으로, 시뮬레이션이 끝났을 때 이 리포터를 호출하여 사용자에게 결과 파일을 저장할 수 있도록 UI에 기능을 추가한다.

1. **`main_window.py` 수정**: 시뮬레이션이 끝나면 리포트를 저장할지 묻는 로직을 추가한다.
    
    **`/secs-gem-simulator/ui/main_window.py`** (일부 수정)
    
    ```
    # ...
    from PySide6.QtWidgets import QFileDialog
    from secs_simulator.reporting.html_reporter import HtmlReporter
    
    class MainWindow(QMainWindow):
        def __init__(self):
            # ...
            self.reporter = HtmlReporter()
            # ...
            # 기존 on_simulation_finished 연결을 새로운 메소드로 변경
            self.controller.simulation_finished.connect(self.on_simulation_finished)
    
        # ...
    
        def on_simulation_finished(self, report_data):
            """시뮬레이션이 종료되었을 때 컨트롤러로부터 호출되는 슬롯"""
            self.run_button.setText("Run Simulation")
            self.stop_button.setEnabled(False)
    
            if report_data:
                # 리포트 생성 및 저장
                html = self.reporter.generate(report_data)
                default_path = f"./test_report_{report_data.start_time.strftime('%Y%m%d_%H%M%S')}.html"
    
                filePath, _ = QFileDialog.getSaveFileName(self, "Save Test Report", default_path, "HTML Files (*.html)")
    
                if filePath:
                    try:
                        with open(filePath, 'w', encoding='utf-8') as f:
                            f.write(html)
                        self.log_message(f"테스트 리포트가 성공적으로 저장되었습니다: {filePath}")
                    except Exception as e:
                        self.log_message(f"리포트 저장 실패: {e}")
    ```