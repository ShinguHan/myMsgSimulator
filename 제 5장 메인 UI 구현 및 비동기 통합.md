# SECS 시뮬레이터 상세 개발 가이드 (5/10)

## 제 5장: 메인 UI 구현 및 비동기 통합

지금까지 우리는 `asyncio`를 기반으로 비동기적으로 동작하는 강력한 시뮬레이션 엔진(`DeviceAgent`, `Orchestrator`)을 만들었다. 이 장에서는 사용자가 이 엔진을 제어할 수 있도록 PySide6를 사용해 그래픽 사용자 인터페이스(GUI)를 구축한다. 가장 중요한 핵심 과제는 서로 다른 두 개의 이벤트 루프(PySide6와 `asyncio`)를 매끄럽게 통합하여, 백엔드의 비동기 작업이 UI를 멈추지 않게(Non-blocking) 만드는 것이다.

### 5.1. 핵심 과제: `asyncio`와 `PySide6`의 이벤트 루프 통합

PySide6 애플리케이션은 자체적인 이벤트 루프(`app.exec()`)를 통해 사용자 입력(클릭, 키보드 등)을 처리한다. 반면, 우리가 만든 시뮬레이션 엔진은 `asyncio`의 이벤트 루프 위에서 동작한다. 이 두 루프를 동시에 실행할 수는 없으므로, 둘을 통합해 줄 특별한 라이브러리가 필요하다.

**해결책**: `qasync` 라이브러리를 사용한다. `qasync`은 `asyncio` 이벤트 루프가 PySide6의 이벤트 루프를 구동하도록 만들어, 두 시스템이 완벽하게 함께 작동하도록 해준다.

### 5.2. `qasync` 설치

먼저, 프로젝트의 가상 환경에 `qasync`을 설치한다.

```
pip install qasync
```

### 5.3. UI 컴포넌트 설계 및 구현

#### 5.3.1. 장비 상태 위젯 (`device_status_widget.py`)

메인 화면에서 각 가상 장비의 상태를 개별적으로 보여주는 재사용 가능한 위젯을 만든다.

**`/secs-gem-simulator/secs_simulator/ui/device_status_widget.py`** 파일을 생성하고 아래 코드를 작성한다.

```
# /secs-gem-simulator/secs_simulator/ui/device_status_widget.py
from PySide6.QtWidgets import QWidget, QVBoxLayout, QHBoxLayout, QLabel, QFrame
from PySide6.QtCore import Qt

class DeviceStatusWidget(QFrame):
    """개별 장비의 상태를 표시하는 UI 위젯."""

    def __init__(self, device_id: str, host: str, port: int, parent=None):
        super().__init__(parent)
        self.device_id = device_id
        
        self.setFrameShape(QFrame.Shape.StyledPanel)
        self.setObjectName("statusCard")
        self.setStyleSheet("""
            #statusCard {
                background-color: #f0f0f0;
                border: 1px solid #ccc;
                border-radius: 5px;
            }
        """)

        layout = QVBoxLayout(self)
        
        title_label = QLabel(f"<b>{device_id}</b>")
        title_label.setAlignment(Qt.AlignmentFlag.AlignCenter)
        layout.addWidget(title_label)
        
        info_layout = QHBoxLayout()
        self.status_indicator = QLabel()
        self.status_indicator.setFixedSize(16, 16)
        
        self.status_label = QLabel("Stopped")
        self.status_label.setWordWrap(True)

        info_layout.addWidget(self.status_indicator)
        info_layout.addWidget(self.status_label, 1)
        layout.addLayout(info_layout)
        
        address_label = QLabel(f"{host}:{port}")
        address_label.setStyleSheet("color: gray; font-size: 9pt;")
        layout.addWidget(address_label)
        
        self.update_status("Stopped")

    def update_status(self, status: str):
        """위젯의 텍스트와 상태 표시등 색상을 업데이트한다."""
        self.status_label.setText(status)
        
        color = "gray" # Default (Stopped)
        if "Listening" in status:
            color = "orange"
        elif "Connected" in status or "Sent" in status:
            color = "green"
        elif "Error" in status:
            color = "red"
            
        self.status_indicator.setStyleSheet(
            f"background-color: {color}; border-radius: 8px;"
        )
```

#### 5.3.2. 메인 윈도우 (`main_window.py`)

이제 모든 UI 요소를 담는 메인 윈도우를 만든다. 이 클래스는 `Orchestrator`를 제어하고, 그 결과를 사용자에게 보여주는 역할을 한다.

**`/secs-gem-simulator/secs_simulator/ui/main_window.py`** 파일을 생성하고 아래 코드를 작성한다.

```
# /secs-gem-simulator/secs_simulator/ui/main_window.py
import asyncio
from PySide6.QtWidgets import (QMainWindow, QWidget, QVBoxLayout, QHBoxLayout,
                               QPushButton, QGridLayout, QTextEdit, QScrollArea)
from PySide6.QtCore import Signal, Slot

from ..engine.orchestrator import SimulationOrchestrator
from .device_status_widget import DeviceStatusWidget

class MainWindow(QMainWindow):
    # 백엔드(asyncio) 스레드에서 UI를 안전하게 업데이트하기 위한 Signal
    # str, str -> device_id, status_message
    agent_status_updated = Signal(str, str)

    def __init__(self, orchestrator: SimulationOrchestrator):
        super().__init__()
        self.orchestrator = orchestrator
        self.device_widgets = {}

        self.setWindowTitle("SECS/HSMS Multi-Device Simulator")
        self.setGeometry(100, 100, 1200, 800)

        # Signal과 Slot을 연결
        self.agent_status_updated.connect(self.on_agent_status_update)

        self._init_ui()

    def _init_ui(self):
        # --- 전체 레이아웃 ---
        main_widget = QWidget()
        self.setCentralWidget(main_widget)
        main_layout = QHBoxLayout(main_widget)

        # --- 왼쪽: 장비 상태 패널 ---
        left_panel = QWidget()
        left_layout = QVBoxLayout(left_panel)
        
        # 제어 버튼
        control_layout = QHBoxLayout()
        self.start_button = QPushButton("Start All Agents")
        self.start_button.clicked.connect(self.start_agents)
        self.stop_button = QPushButton("Stop All Agents")
        self.stop_button.clicked.connect(self.stop_agents)
        self.stop_button.setEnabled(False)
        control_layout.addWidget(self.start_button)
        control_layout.addWidget(self.stop_button)
        left_layout.addLayout(control_layout)
        
        # 스크롤 가능한 장비 상태 위젯 영역
        scroll_area = QScrollArea()
        scroll_area.setWidgetResizable(True)
        scroll_content = QWidget()
        self.device_grid_layout = QGridLayout(scroll_content)
        scroll_area.setWidget(scroll_content)
        left_layout.addWidget(scroll_area)
        
        # --- 오른쪽: 로그 및 시나리오 패널 ---
        right_panel = QWidget()
        right_layout = QVBoxLayout(right_panel)
        self.log_display = QTextEdit()
        self.log_display.setReadOnly(True)
        
        scenario_button = QPushButton("Run Scenario (Placeholder)")
        # TODO: 6장에서 파일 다이얼로그 및 시나리오 실행 로직 연결
        
        right_layout.addWidget(self.log_display)
        right_layout.addWidget(scenario_button)

        main_layout.addWidget(left_panel, 1)
        main_layout.addWidget(right_panel, 2)

    def populate_device_widgets(self, device_configs: dict):
        """Orchestrator로부터 장비 설정을 받아와 위젯을 생성한다."""
        for device_id, config in device_configs.items():
            widget = DeviceStatusWidget(
                device_id, config['host'], config['port']
            )
            self.device_widgets[device_id] = widget
            # 그리드 레이아웃에 추가 (2열로 배치)
            row, col = divmod(len(self.device_widgets) - 1, 2)
            self.device_grid_layout.addWidget(widget, row, col)

    @Slot(str, str)
    def on_agent_status_update(self, device_id: str, status: str):
        """Signal을 통해 전달받은 상태 정보로 UI를 업데이트하는 Slot."""
        log_message = f"[{device_id}] {status}"
        self.log_display.append(log_message)
        
        if device_id in self.device_widgets:
            self.device_widgets[device_id].update_status(status)

    def start_agents(self):
        self.log_display.append("--- Starting all agents... ---")
        # asyncio.create_task를 사용하여 비동기 함수를 백그라운드에서 실행
        asyncio.create_task(self.orchestrator.start_all_agents())
        self.start_button.setEnabled(False)
        self.stop_button.setEnabled(True)

    def stop_agents(self):
        self.log_display.append("--- Stopping all agents... ---")
        asyncio.create_task(self.orchestrator.stop_all_agents())
        self.start_button.setEnabled(True)
        self.stop_button.setEnabled(False)

    def closeEvent(self, event):
        """윈도우가 닫힐 때 모든 에이전트를 확실히 종료시킨다."""
        self.stop_agents()
        # 짧은 지연을 주어 비동기 stop 작업이 완료될 시간을 확보
        loop = asyncio.get_event_loop()
        loop.run_until_complete(asyncio.sleep(0.1))
        event.accept()

```

### 5.4. 애플리케이션 진입점 수정 (`main.py`)

이제 `qasync`을 사용하여 애플리케이션의 진입점을 설정하고, 지금까지 만든 모든 조각들을 하나로 조립한다.

**`/secs-gem-simulator/main.py`** 파일의 내용을 아래 코드로 **전체 교체**한다.

```
# /secs-gem-simulator/main.py
import sys
import asyncio
import qasync

from PySide6.QtWidgets import QApplication

from secs_simulator.engine.orchestrator import SimulationOrchestrator
from secs_simulator.ui.main_window import MainWindow

# Orchestrator가 UI를 업데이트하기 위해 호출할 콜백 함수
# 이 함수는 메인 스레드가 아닌 asyncio 루프에서 실행되므로,
# UI를 직접 건드리지 않고 Signal을 emit해야 한다.
async def status_update_callback(window: MainWindow, device_id: str, status: str):
    window.agent_status_updated.emit(device_id, status)

async def main():
    """애플리케이션의 메인 비동기 로직."""
    
    # 1. Orchestrator 인스턴스 생성
    #    lambda를 사용하여 콜백 함수에 window 인자를 미리 바인딩
    orchestrator = SimulationOrchestrator(
        status_callback=lambda dev_id, msg: status_update_callback(window, dev_id, msg)
    )

    # 2. 장비 설정 파일 로드
    #    (실제로는 파일 경로를 설정 파일 등에서 관리해야 함)
    device_configs = orchestrator.load_device_agents_from_config('devices.json')

    # 3. 메인 윈도우 생성 및 장비 위젯 채우기
    window = MainWindow(orchestrator)
    # Orchestrator가 파싱한 설정 정보를 UI에 전달
    window.populate_device_widgets(device_configs) 
    window.show()

    # qasync 이벤트 루프가 계속 실행되도록 Future를 반환
    await asyncio.get_event_loop().create_future()

if __name__ == "__main__":
    app = QApplication(sys.argv)

    # qasync를 사용하여 asyncio 이벤트 루프를 설정
    loop = qasync.QEventLoop(app)
    asyncio.set_event_loop(loop)

    try:
        # main() 코루틴을 실행
        loop.run_until_complete(main())
    except KeyboardInterrupt:
        loop.close()
```

### 5.5. 작동 원리 (UI 관점)

1. `main.py`가 실행되면, `qasync.QEventLoop`가 생성되어 `asyncio`의 기본 이벤트 루프로 설정된다.
    
2. `main()` 코루틴이 시작되고, `Orchestrator`와 `MainWindow` 인스턴스가 생성된다.
    
3. `Orchestrator`를 생성할 때 `status_update_callback` 함수가 콜백으로 등록된다. 이 콜백은 `MainWindow`의 `agent_status_updated` 시그널을 `emit`하는 역할을 한다.
    
4. 사용자가 'Start All' 버튼을 클릭하면, `MainWindow.start_agents` 메소드가 `asyncio.create_task(self.orchestrator.start_all_agents())`를 호출한다. 이는 UI를 멈추지 않고 백그라운드에서 모든 Agent를 시작시킨다.
    
5. Agent의 상태가 바뀔 때마다 (`start`, `stop`, `_on_client_connected` 등), Agent는 `Orchestrator`에 등록된 `_agent_status_callback`을 호출한다.
    
6. `Orchestrator`는 이 호출을 받아 다시 `main.py`에서 등록한 `status_update_callback`을 호출한다.
    
7. `status_update_callback`은 `window.agent_status_updated.emit(..)`을 실행하여 PySide의 시그널을 발생시킨다. 이 시그널은 스레드에 안전(thread-safe)하므로, 비동기 루프에서 UI 스레드로 안전하게 데이터를 전달할 수 있다.
    
8. `MainWindow`에 연결된 `on_agent_status_update` 슬롯이 시그널을 받아, 메인 UI 스레드에서 `QTextEdit`과 `DeviceStatusWidget`을 안전하게 업데이트한다.
    

드디어 시뮬레이터가 눈에 보이는 형태를 갖추게 되었다! 이제 사용자는 버튼 클릭만으로 여러 가상 장비를 동시에 켜고 끌 수 있으며, 각 장비의 상태를 실시간으로 확인할 수 있다.

**다음 장 예고: 제 6장 - 시나리오/메시지 관리 기능 구현**

> 다음 장에서는 5장에서 버튼만 만들어 두었던 '시나리오 실행' 기능을 실제로 구현한다. 파일 다이얼로그를 열어 마스터 시나리오와 메시지 라이브러리를 로드하고, 파싱하여 Orchestrator가 실행할 수 있는 형태로 만드는 과정을 다룬다.

준비되셨으면 다음 장으로 진행하겠습니다.