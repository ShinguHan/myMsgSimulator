# SECS 시뮬레이터 상세 개발 가이드 (A-2/5)

## 부록 A: 고급 메시지 편집 기능 구현

### 제 2장: 데이터 모델과 UI 실시간 연동 (아이템 추가)

1장에서 우리는 고급 편집 기능을 위한 UI의 기초를 마련하고 '데이터 모델 중심 접근'이라는 핵심 설계 원칙을 세웠다. 이번 2장에서는 이 원칙을 실제 코드로 구현하는 첫 단계를 밟는다. 사용자가 컨텍스트 메뉴에서 "Add Item Below"를 선택했을 때, 실제 데이터 모델(Python 리스트)을 조작하고, 그 변경 사항을 즉시 UI(`QTreeWidget`)에 반영하는 '실시간 동기화' 로직을 완성한다.

### A2.1. 데이터와 UI 아이템 연결하기

가장 먼저 해결해야 할 과제는 `QTreeWidget`에 보이는 특정 줄(QTreeWidgetItem)이 데이터 모델의 어느 부분에 해당하는지를 알아내는 것이다. 이를 위해, 각 `QTreeWidgetItem`을 만들 때마다 해당 아이템이 표현하는 실제 데이터(Python `dict`)에 대한 참조를 저장해두는 방식을 사용한다. Qt의 `setData` 메소드는 이런 용도로 사용하기에 안성맞춤이다.

**`/secs-gem-simulator/secs_simulator/ui/scenario_editor/property_editor.py`** 파일의 `_populate_message_tree` 메소드를 수정한다.

```
# /secs-gem-simulator/secs_simulator/ui/scenario_editor/property_editor.py
# ...
    def _populate_message_tree(self, parent_item, data_list):
        for i, item_data in enumerate(data_list):
            if isinstance(item_data, dict) and 'type' in item_data:
                item_type = item_data.get('type')
                item_value = item_data.get('value')
                
                tree_item = None
                if item_type == 'L':
                    tree_item = QTreeWidgetItem(parent_item, [f"L[{len(item_value)}]"])
                    self._populate_message_tree(tree_item, item_value)
                else:
                    tree_item = QTreeWidgetItem(parent_item, [item_type, str(item_value)])
                    tree_item.setFlags(tree_item.flags() | Qt.ItemIsEditable)

                if tree_item:
                    # ✅ 핵심: tree_item에 실제 데이터 조각(dict)을 저장한다.
                    tree_item.setData(0, Qt.ItemDataRole.UserRole, item_data)
# ...
```

### A2.2. 데이터 모델 조작 로직 구현

이제 사용자가 "Add Item Below"를 클릭했을 때, `_add_item_action` 함수가 실제로 데이터 모델을 변경하도록 구현한다.

1. **클릭된 아이템 찾기**: `selected_item`과 그 부모 `parent_item`을 찾는다.
    
2. **부모 데이터 찾기**: `parent_item`에 저장된 데이터(`setData`로 저장해 둔)를 가져온다. 이 데이터는 반드시 리스트(L) 타입이어야 한다. (`'value': [...]` 형태)
    
3. **위치 계산**: 부모의 `value` 리스트에서 `selected_item`의 데이터가 몇 번째 인덱스에 있는지 찾는다.
    
4. **새 아이템 정보 받기**: 사용자에게 추가할 아이템의 타입과 기본값을 입력받는다.
    
5. **데이터 삽입**: 계산된 위치 바로 다음에 새로운 아이템의 데이터를 삽입(`insert`)한다.
    
6. **UI 새로고침**: 데이터 모델이 변경되었으므로, 이 모델을 기준으로 UI 전체를 다시 그린다.
    

**`/secs-gem-simulator/secs_simulator/ui/scenario_editor/property_editor.py`** 파일을 계속해서 수정한다.

```
# /secs-gem-simulator/secs_simulator/ui/scenario_editor/property_editor.py
# ...
    def _show_context_menu(self, position):
        # ... 기존 코드 ...

    def _add_item_action(self, selected_item):
        """'아이템 추가' 액션을 처리한다."""
        # 1. 추가할 새 아이템의 타입과 기본값을 사용자로부터 입력받는다.
        SECS_TYPES = ['L', 'A', 'B', 'U1', 'U2', 'U4', 'I1', 'I2', 'I4', 'F4', 'F8']
        item_type, ok = QInputDialog.getItem(self, "Add SECS Item", "Select item type:", SECS_TYPES, 0, False)
        if not ok:
            return

        # 새 아이템의 기본 데이터 구조 생성
        new_item_data = {}
        if item_type == 'L':
            new_item_data = {'type': 'L', 'value': []}
        else:
            # 숫자 타입은 0, 문자 타입은 빈 문자열로 초기화
            default_value = 0 if item_type not in ['A', 'B'] else ''
            new_item_data = {'type': item_type, 'value': default_value}

        # 2. 선택된 아이템의 부모와 데이터 모델 내 위치를 찾는다.
        parent_item = selected_item.parent()
        if not parent_item:  # 최상위 아이템인 경우
            # 최상위 리스트는 self.current_item['message']['body']
            parent_data_list = self._get_current_message_body()
        else:
            parent_data = parent_item.data(0, Qt.ItemDataRole.UserRole)
            # 부모가 리스트가 아니면 아이템을 추가할 수 없음 (예외 처리)
            if parent_data.get('type') != 'L':
                QMessageBox.warning(self, "Error", "Items can only be added to a List (L).")
                return
            parent_data_list = parent_data['value']

        # 3. 데이터 모델에 새 아이템을 삽입한다.
        selected_item_data = selected_item.data(0, Qt.ItemDataRole.UserRole)
        try:
            insert_index = parent_data_list.index(selected_item_data) + 1
            parent_data_list.insert(insert_index, new_item_data)
        except ValueError:
            # 혹시 모를 오류에 대비해 리스트 맨 뒤에 추가
            parent_data_list.append(new_item_data)

        # 4. 변경된 데이터 모델을 기반으로 UI를 완전히 새로고침한다.
        self._refresh_ui_from_model()

    def _remove_item_action(self, selected_item):
        # ... 3장에서 구현 예정 ...
    
    def _change_type_action(self, selected_item):
        # ... 4장에서 구현 예정 ...

    # 아래 두 헬퍼 메소드를 새로 추가
    def _get_current_message_body(self):
        """현재 편집 중인 메시지의 body 리스트를 안전하게 가져온다."""
        if not self.current_item: return None
        
        data_source = {}
        # current_item이 ScenarioStepItem 객체인지, dict인지에 따라 다르게 처리
        if isinstance(self.current_item, ScenarioStepItem):
            data_source = self.current_item.step_data
        elif isinstance(self.current_item, dict):
            data_source = self.current_item
        
        return data_source.get("message", {}).get("body")

    def _refresh_ui_from_model(self):
        """현재 데이터 모델을 기준으로 트리 뷰를 다시 그린다."""
        self._is_updating = True # 재귀적 신호 발생 방지
        
        message_body = self._get_current_message_body()
        if message_body is None: return

        self.message_body_tree.clear()
        self._populate_message_tree(self.message_body_tree, message_body)
        self.message_body_tree.expandAll()
        
        self._is_updating = False
        
        # UI 변경 후, 최종 데이터 모델을 step_data에 다시 반영
        self._update_step_data()
```

### A2.3. 로직 실행 흐름

이제 사용자가 `L` 타입 아이템을 우클릭하고 "Add Item Below"를 선택하면, 다음과 같은 과정이 순식간에 일어난다.

1. `_show_context_menu`가 호출되고, 사용자가 메뉴를 클릭하면 `_add_item_action`이 실행된다.
    
2. `QInputDialog`가 나타나 사용자에게 추가할 아이템 타입을 묻는다.
    
3. `_add_item_action`은 선택된 `QTreeWidgetItem`의 부모를 찾아, 부모의 데이터(`UserRole`에 저장된 `dict`)를 얻는다.
    
4. 부모의 `value` 리스트에서 선택된 아이템의 위치를 찾아, 바로 그 다음에 새로운 아이템의 `dict`를 `insert`한다. 이로써 **데이터 모델의 변경이 완료된다.**
    
5. `_refresh_ui_from_model`이 호출된다.
    
6. 이 함수는 `message_body_tree`를 깨끗이 비운 뒤, 변경된 최신 데이터 모델을 `_populate_message_tree`에 전달하여 **UI를 처음부터 다시 그린다.**
    
7. 마지막으로 `_update_step_data`가 호출되어, 변경된 데이터 모델이 `ScenarioStepItem`의 `step_data`에 최종적으로 저장된다.
    

데이터 모델을 먼저 수정하고, 그 결과를 UI에 '투영'하는 이 패턴은 복잡한 UI 상태를 관리하는 가장 효과적이고 검증된 방법이다. 우리는 이 패턴을 아이템 삭제 및 타입 변경 기능에도 동일하게 적용할 것이다.

**다음 장 예고: 부록 A - 제 3장: 아이템 삭제 및 데이터 무결성 유지**

> 다음 장에서는 `_remove_item_action` 함수를 구현한다. 리스트에서 아이템을 삭제하는 것은 간단하지만, 사용자가 실수로 중요한 아이템을 삭제하는 것을 방지하고, 삭제 후에도 데이터 구조가 깨지지 않도록 하는 안정성 장치에 대해 알아본다.

준비되셨으면 3장으로 진행하겠습니다.