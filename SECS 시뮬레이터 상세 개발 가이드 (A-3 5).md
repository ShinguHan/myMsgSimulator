# SECS 시뮬레이터 상세 개발 가이드 (A-3/5)

## 부록 A: 고급 메시지 편집 기능 구현

### 제 3장: 아이템 삭제 및 데이터 무결성 유지

이전 장에서 우리는 '데이터 모델 우선' 원칙에 따라 메시지 Body에 새로운 아이템을 동적으로 추가하는 기능을 성공적으로 구현했다. 이번 3장에서는 그와 쌍을 이루는 핵심 기능인 **'아이템 삭제'** 로직을 완성한다. 아이템 삭제는 데이터를 영구적으로 제거하는 되돌릴 수 없는 작업이므로, 단순히 리스트에서 원소를 제거하는 것 이상의 세심한 접근이 필요하다. 우리는 사용자에게 삭제 의사를 재확인하는 안전장치를 마련하고, 어떤 아이템이 삭제되더라도 데이터 모델의 무결성이 유지되도록 견고하게 기능을 구현할 것이다.

### A3.1. 아이템 삭제의 기본 흐름

아이템 삭제 로직 또한 '데이터 모델 우선' 원칙을 철저히 따른다. UI(`QTreeWidgetItem`)를 직접 삭제하는 대신, UI에 연결된 실제 데이터(Python `dict`)를 부모 리스트에서 제거한 뒤, 변경된 데이터 모델을 기준으로 UI 전체를 새로고침한다.

1. **사용자 액션**: 사용자가 특정 아이템을 우클릭하고 "Remove Selected Item"을 선택한다.
    
2. **의사 확인**: 정말로 삭제할 것인지 사용자에게 확인받는 대화상자를 띄운다.
    
3. **데이터 모델 조작**: 사용자가 'Yes'를 선택하면, 선택된 아이템에 연결된 `dict` 데이터를 부모의 `value` 리스트에서 찾아 제거(`remove`)한다.
    
4. **UI 새로고침**: 데이터 모델이 변경되었으므로, `_refresh_ui_from_model` 함수를 호출하여 `QTreeWidget`의 내용을 최신 상태로 완전히 다시 그린다.
    

### A3.2. 안전장치: `QMessageBox`를 이용한 사용자 확인

사용자가 실수로 중요한 아이템(특히 하위 아이템이 많은 `L` 타입)을 삭제하는 것을 방지하기 위해, `QMessageBox.question`을 사용하여 삭제 전에 확인을 받는다. 이 대화상자는 사용자에게 'Yes' 또는 'No' 버튼을 제공하며, 'Yes'를 선택했을 때만 실제 삭제 로직이 진행되도록 한다.

### A3.3. `_remove_item_action` 메소드 구현

이제 `PropertyEditor` 클래스에 `_remove_item_action`의 실제 로직을 채워 넣는다. 이 함수는 선택된 아이템의 부모를 찾고, 부모의 데이터 리스트에서 해당 아이템을 제거한 후 UI를 갱신하는 역할을 담당한다.

**`/secs-gem-simulator/secs_simulator/ui/scenario_editor/property_editor.py`** 파일을 수정한다.

```
# /secs-gem-simulator/secs_simulator/ui/scenario_editor/property_editor.py
from PySide6.QtWidgets import (QWidget, QVBoxLayout, QLabel, QFormLayout, 
                               QComboBox, QDoubleSpinBox, QTreeWidget, QTreeWidgetItem,
                               QPushButton, QMenu, QInputDialog, QMessageBox) # QMessageBox 임포트
# ...

class PropertyEditor(QWidget):
    # ...

    def _add_item_action(self, selected_item):
        # ... (이전 장에서 구현한 코드)
        pass

    def _remove_item_action(self, selected_item):
        """'아이템 삭제' 액션을 처리한다."""
        # 최상위 아이템(message body 자체)은 삭제할 수 없도록 방지
        parent_item = selected_item.parent()
        if not parent_item:
            QMessageBox.warning(self, "Action Denied", "Cannot remove the root message body.")
            return

        # 1. 사용자에게 삭제 여부를 재확인 받는다.
        reply = QMessageBox.question(self, "Confirm Removal",
                                     f"Are you sure you want to remove the item '{selected_item.text(0)}' and all its children?",
                                     QMessageBox.StandardButton.Yes | QMessageBox.StandardButton.No,
                                     QMessageBox.StandardButton.No)

        if reply == QMessageBox.StandardButton.No:
            return

        # 2. 부모 아이템의 데이터 리스트를 가져온다.
        parent_data = parent_item.data(0, Qt.ItemDataRole.UserRole)
        if not parent_data or parent_data.get('type') != 'L':
            # 이 경우는 발생하면 안되지만, 안전을 위한 방어 코드
            logger.error("Attempted to remove item from a non-list parent.")
            return
        parent_data_list = parent_data['value']

        # 3. 데이터 모델에서 해당 아이템을 제거한다.
        selected_item_data = selected_item.data(0, Qt.ItemDataRole.UserRole)
        try:
            parent_data_list.remove(selected_item_data)
        except ValueError:
            logger.warning(f"Could not find item to remove in the data model: {selected_item_data}")
            return # 데이터 모델에 아이템이 없으면 아무것도 하지 않음

        # 4. 변경된 데이터 모델을 기반으로 UI를 완전히 새로고침한다.
        self._refresh_ui_from_model()
    
    def _change_type_action(self, selected_item):
        # ... (4장에서 구현 예정)
        pass
        
    # ...
```

### A3.4. 실행 흐름 검증

이제 사용자가 특정 아이템을 우클릭하고 "Remove Selected Item"을 선택하면 다음과 같은 과정이 진행된다.

1. `_show_context_menu`가 호출되고, 사용자가 메뉴를 클릭하면 `_remove_item_action`이 실행된다.
    
2. `QMessageBox`가 나타나 사용자에게 정말로 삭제할 것인지 묻는다. 사용자가 'No'를 누르면 함수는 즉시 종료된다.
    
3. 사용자가 'Yes'를 누르면, 선택된 `QTreeWidgetItem`의 부모 아이템을 찾는다.
    
4. 부모 아이템의 `UserRole` 데이터에서 `value` 리스트(실제 데이터 모델)를 가져온다.
    
5. 선택된 아이템의 `UserRole` 데이터를 `remove()` 메소드를 이용해 부모의 `value` 리스트에서 제거한다.
    
6. `_refresh_ui_from_model()`이 호출되어, 변경된 데이터 모델을 기준으로 UI가 다시 그려진다.
    

이로써 우리는 메시지 구조를 동적으로 편집하는 두 가지 핵심 기능(추가, 삭제)을 모두 구현했다. '데이터 모델 우선' 원칙과 'UI 새로고침' 전략 덕분에, 복잡해 보일 수 있는 기능이 매우 명확하고 안정적인 코드로 완성되었다.

**다음 장 예고: 부록 A - 제 4장: 동적 타입 변경과 값 유효성 검사**

> 다음 장에서는 마지막 고급 편집 기능인 '타입 변경'을 구현한다. 사용자가 아이템의 타입을 'A'(ASCII)에서 'U4'(Unsigned 4 Byte Integer)로 변경할 때, 기존의 값("Hello")을 새로운 타입(숫자)으로 변환할 수 없으므로 어떻게 처리해야 할지, 즉 데이터 타입 변경 시 발생할 수 있는 값의 충돌 문제를 해결하고 데이터의 유효성을 유지하는 방법을 다룬다.

준비되셨으면 4장으로 진행하겠습니다.