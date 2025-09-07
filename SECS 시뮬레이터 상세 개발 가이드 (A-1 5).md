# SECS 시뮬레이터 상세 개발 가이드 (A-1/5)

## 부록 A: 고급 메시지 편집 기능 구현

### 제 1장: 상세 편집의 개념과 UI 기반 다지기

본편 가이드에서 우리는 메시지 라이브러리에서 가져온 메시지의 개별 값(Value)을 수정하는 수준의 편집 기능을 구현했다. 하지만 실제 테스트 환경에서는 더 복잡한 요구사항이 발생한다. 예를 들어, 장비의 특정 에러 상황을 재현하기 위해 일부러 아이템이 누락된 리스트(L)를 보내거나, 새로운 사양에 맞춰 메시지 구조 자체를 동적으로 변경해야 할 필요가 있다.

이 부록에서는 SECS 메시지의 구조를 자유자재로 편집하는 **'고급 편집기'** 기능을 5단계에 걸쳐 구현한다. 이번 1장에서는 그 첫걸음으로, 상세 편집의 개념을 정립하고 이를 구현하기 위한 UI의 기초를 다진다.

### A1.1. 왜 상세 편집이 필요한가?

- **엣지 케이스 테스트**: 명세서에는 정의되어 있지만 자주 사용하지 않는 데이터 아이템을 추가하여 장비의 반응을 테스트할 수 있다.
    
- **오류 상황 재현**: 의도적으로 아이템을 빼거나, 데이터 타입을 맞지 않게 보내 Host 시스템의 예외 처리 로직이 올바르게 동작하는지 검증할 수 있다.
    
- **신규 메시지 정의**: 아직 라이브러리에 없는 새로운 메시지나 임시 메시지를 즉석에서 구성하여 프로토타이핑 할 수 있다.
    
- **유연한 시나리오 작성**: 하나의 기본 메시지를 가져와 필요에 따라 아이템을 추가/삭제하며 다양한 파생 시나리오를 손쉽게 생성할 수 있다.
    

### A1.2. 핵심 설계: 데이터 모델 중심 접근

가장 중요한 설계 원칙은 **'모든 변경은 데이터 모델에서 먼저 일어난다'**는 것이다. `QTreeWidget`에 보이는 화면(View)은 실제 데이터(Model)를 시각적으로 보여주는 껍데기에 불과하다. 사용자가 UI에서 '아이템 추가'를 클릭하면, 우리는 `QTreeWidget`을 직접 조작하는 것이 아니라, `PropertyEditor`가 관리하는 파이썬 `list`와 `dict`로 구성된 데이터 모델을 변경한다. 그 후, 변경된 데이터 모델을 기반으로 `QTreeWidget`의 내용을 **처음부터 다시 그린다.** 이 방식은 UI 상태와 데이터 상태를 항상 일치시켜 복잡성을 크게 낮춘다.

```
graph TD
    A[사용자 입력 (e.g., 아이템 추가 클릭)] --> B{PropertyEditor};
    B --> C[데이터 모델 변경 (Python List/Dict)];
    C --> D[QTreeWidget 전체 내용 삭제];
    D --> E[변경된 데이터 모델로 QTreeWidget 다시 그리기];
```

### A1.3. UI/UX 설계: 컨텍스트 메뉴 (우클릭)

상세 편집 기능은 마우스 우클릭 시 나타나는 **'컨텍스트 메뉴'**를 통해 제공하는 것이 가장 직관적이다. `message_body_tree` 위젯에서 특정 아이템을 우클릭하면, 해당 아이템에 수행할 수 있는 작업 목록이 나타난다.

- **컨텍스트 메뉴 구성**
    
    - `아이템 추가 (Add Item)`: 선택된 아이템 아래에 새로운 데이터 아이템(A, U1, L 등)을 추가한다.
        
    - `아이템 삭제 (Remove Item)`: 선택된 아이템과 그 하위 아이템들을 모두 삭제한다.
        
    - `타입 변경 (Change Type)`: 선택된 아이템의 데이터 타입(e.g., 'A' -> 'U2')을 변경한다.
        

### A1.4. `PropertyEditor` 코드 기초 작업

먼저 `PropertyEditor`의 `message_body_tree`가 컨텍스트 메뉴를 가질 수 있도록 설정하고, 메뉴를 보여주는 기본 로직을 추가한다.

**`/secs-gem-simulator/secs_simulator/ui/scenario_editor/property_editor.py`** 파일을 수정한다.

```
# /secs-gem-simulator/secs_simulator/ui/scenario_editor/property_editor.py
from PySide6.QtWidgets import (QWidget, QVBoxLayout, QLabel, QFormLayout, 
                               QComboBox, QDoubleSpinBox, QTreeWidget, QTreeWidgetItem,
                               QPushButton, QMenu, QInputDialog) # QMenu, QInputDialog 임포트
from PySide6.QtGui import QAction # QAction 임포트
from PySide6.QtCore import Qt, Signal
# ...

class PropertyEditor(QWidget):
    # ...
    def __init__(self, device_configs: dict, parent=None):
        # ...
        self.message_body_tree = QTreeWidget()
        self.message_body_tree.setHeaderLabels(["Name", "Value"])
        # 컨텍스트 메뉴 정책 설정
        self.message_body_tree.setContextMenuPolicy(Qt.ContextMenuPolicy.CustomContextMenu)
        self.message_body_tree.customContextMenuRequested.connect(self._show_context_menu)

        # ...
        # 위젯 값 변경 시그널 연결
        self.device_id_combo.currentTextChanged.connect(self._update_step_data)
        self.delay_spinbox.valueChanged.connect(self._update_step_data)
        self.message_body_tree.itemChanged.connect(self._update_message_body_data)

    # 아래 메소드들을 새로 추가
    def _show_context_menu(self, position):
        """트리 위젯에서 우클릭 시 컨텍스트 메뉴를 표시한다."""
        selected_item = self.message_body_tree.currentItem()
        if not selected_item:
            return

        menu = QMenu()
        add_action = menu.addAction("Add Item Below")
        remove_action = menu.addAction("Remove Selected Item")
        change_type_action = menu.addAction("Change Type")

        # 메뉴를 현재 마우스 위치에 표시하고 사용자의 선택을 기다림
        action = menu.exec(self.message_body_tree.mapToGlobal(position))

        # 선택된 액션에 따라 각기 다른 함수 호출
        if action == add_action:
            self._add_item_action(selected_item)
        elif action == remove_action:
            self._remove_item_action(selected_item)
        elif action == change_type_action:
            self._change_type_action(selected_item)

    def _add_item_action(self, selected_item):
        """'아이템 추가' 액션을 처리하는 placeholder."""
        print(f"DEBUG: Add item requested for '{selected_item.text(0)}'")
        # 2장에서 구현 예정

    def _remove_item_action(self, selected_item):
        """'아이템 삭제' 액션을 처리하는 placeholder."""
        print(f"DEBUG: Remove item requested for '{selected_item.text(0)}'")
        # 3장에서 구현 예정
        
    def _change_type_action(self, selected_item):
        """'타입 변경' 액션을 처리하는 placeholder."""
        print(f"DEBUG: Change type requested for '{selected_item.text(0)}'")
        # 4장에서 구현 예정

    # ... 기존 다른 메소드들 ...
```

이것으로 고급 편집 기능을 구현하기 위한 첫 단추를 꿰었다. 우리는 왜 이 기능이 필요한지 이해했으며, 데이터 모델 중심의 접근법을 채택했다. 또한, 사용자와의 상호작용을 위한 컨텍스트 메뉴의 기본 틀을 `PropertyEditor`에 추가했다.

**다음 장 예고: 부록 A - 제 2장: 데이터 모델과 UI 실시간 연동**

> 다음 장에서는 `_add_item_action` 함수를 실제로 구현한다. 사용자가 새 아이템의 타입을 선택하면, `PropertyEditor` 내부의 파이썬 데이터 모델(리스트/딕셔너리)을 직접 수정하고, 그 즉시 변경된 데이터 모델을 기반으로 `QTreeWidget`을 새로고침하여 UI에 변경사항이 실시간으로 나타나도록 하는 핵심 로직을 개발한다.

준비되셨으면 다음 장으로 진행하겠습니다.