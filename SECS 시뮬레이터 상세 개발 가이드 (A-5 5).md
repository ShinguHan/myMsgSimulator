# SECS 시뮬레이터 상세 개발 가이드 (A-5/5)

## 부록 A: 고급 메시지 편집 기능 구현

### 제 5장: 최종 리팩토링 및 사용자 경험 개선

지난 네 개의 장에 걸쳐 우리는 SECS 메시지의 구조를 동적으로 생성하고 수정하는 강력한 편집기의 핵심 기능(추가, 삭제, 타입 변경)을 모두 구현했다. 이제 기능 구현을 넘어, 실제 사용자의 입장에서 이 도구를 더욱 편리하고 안정적으로 만들기 위한 마지막 '다듬기' 과정에 들어간다.

이번 5장에서는 코드의 품질을 높이는 리팩토링을 진행하고, 사용자가 실수하기 쉬운 부분에 안전장치를 추가하며, 비직관적인 동작을 개선하여 전반적인 사용자 경험(UX)을 향상시키는 데 집중한다. 이 과정을 통해 우리의 고급 편집기는 단순한 '기능의 집합'이 아닌, 잘 만들어진 '하나의 완성된 제품'으로 거듭날 것이다.

### A5.1. 사용자 경험 개선 1: `L` 타입 값 직접 편집 방지

현재 우리 편집기는 `L[3]`과 같이 리스트의 길이를 보여주는 아이템도 더블클릭하면 값을 수정할 수 있도록 되어 있다. 하지만 이 값은 하위 아이템의 개수에 따라 자동으로 계산되어야 하는 값이므로, 사용자가 직접 편집할 수 있어서는 안 된다. 이는 사용자에게 혼란을 줄 수 있는 대표적인 비직관적 동작이다.

`_populate_message_tree` 메소드에서 `L` 타입 아이템에 대해서는 `ItemIsEditable` 플래그를 설정하지 않도록 수정하여 이 문제를 간단히 해결할 수 있다.

```
# /secs-gem-simulator/secs_simulator/ui/scenario_editor/property_editor.py

# _populate_message_tree 메소드 내 수정
# ...
                if item_type == 'L':
                    tree_item = QTreeWidgetItem(parent_item, [f"L[{len(item_value)}]"])
                    self._populate_message_tree(tree_item, item_value)
                    # ✅ UX 개선: L 타입 아이템은 값(value) 컬럼이 없으므로 편집 불가 처리
                    # tree_item.setFlags(tree_item.flags() | Qt.ItemIsEditable) <- 이 라인 제거 또는 주석 처리
                else:
                    tree_item = QTreeWidgetItem(parent_item, [item_type, str(item_value)])
                    tree_item.setFlags(tree_item.flags() | Qt.ItemIsEditable) # L이 아닌 타입만 편집 가능
# ...
```

### A5.2. 사용자 경험 개선 2: 값 편집 시 실시간 유효성 검사

사용자가 숫자 타입(`U4`, `F8` 등)의 값을 편집할 때, 실수로 문자열("abc")을 입력할 수 있다. 현재 구조에서는 이 값이 그대로 데이터 모델에 문자열로 저장되어, 나중에 메시지를 바이너리로 빌드할 때 심각한 오류를 발생시킨다.

`QTreeWidget`의 `itemChanged` 시그널을 활용하여, 사용자가 값 편집을 마치는 순간 입력된 값이 해당 데이터 타입에 유효한지 검사하고, 유효하지 않으면 원래 값으로 되돌리거나 안전한 값으로 변환하는 로직을 추가한다.

**`/secs-gem-simulator/secs_simulator/ui/scenario_editor/property_editor.py`** 파일을 수정한다.

```
# /secs-gem-simulator/secs_simulator/ui/scenario_editor/property_editor.py
# ...

class PropertyEditor(QWidget):
    def __init__(self, parent=None):
        # ...
        self.message_body_tree.itemChanged.connect(self._on_item_value_changed)
        # ...

    # ... (기존 메소드들)

    # ✅ UX 개선: 값 편집 시 유효성 검사를 수행하는 메소드 추가
    def _on_item_value_changed(self, item, column):
        """트리 아이템의 값이 사용자에 의해 변경되었을 때 호출된다."""
        if self._is_updating or column != 1:  # 값(value) 컬럼이 아니면 무시
            return

        item_data = item.data(0, Qt.ItemDataRole.UserRole)
        if not item_data or item_data.get('type') == 'L':
            return

        new_value_str = item.text(1)
        item_type = item_data.get('type')
        current_value = item_data.get('value')
        new_value = current_value

        try:
            # 타입에 맞게 값 변환 시도
            if item_type in ['A', 'B']:
                new_value = new_value_str
            elif item_type in ['U1', 'U2', 'U4', 'I1', 'I2', 'I4']:
                new_value = int(new_value_str)
            elif item_type in ['F4', 'F8']:
                new_value = float(new_value_str)
            
            # 변환 성공 시 데이터 모델 업데이트
            item_data['value'] = new_value

        except (ValueError, TypeError):
            # 변환 실패 시, 사용자에게 알리지 않고 조용히 이전 값으로 되돌림
            self._is_updating = True
            item.setText(1, str(current_value))
            self._is_updating = False

        # 모델 -> step_data 동기화
        self._update_step_data()
```

### A5.3. 최종 코드 및 부록 A 결론

지금까지의 모든 개선 사항이 적용된 `property_editor.py`의 최종 모습은 다음과 같다. 우리는 이제 구조적으로 복잡한 SECS 메시지를 매우 직관적이고 안정적으로 생성하고 편집할 수 있는 강력한 UI 컴포넌트를 완성했다.

최종 코드: /secs-gem-simulator/secs_simulator/ui/scenario_editor/property_editor.py

(전체 코드는 이전 장들의 내용을 종합하여 완성됩니다. 여기서는 변경된 부분을 중심으로 요약)

```
# property_editor.py 최종 요약

class PropertyEditor(QWidget):
    # ... __init__ 에서 itemChanged 시그널 연결
    
    def _populate_message_tree(self, parent_item, data_list):
        # ... 'L' 타입 아이템에 ItemIsEditable 플래그 제거
        pass

    def _on_item_value_changed(self, item, column):
        # ... 타입별 값 유효성 검사 로직 구현
        pass

    def _add_item_action(self, selected_item):
        # ... 구현 완료
        pass

    def _remove_item_action(self, selected_item):
        # ... 구현 완료
        pass
    
    def _change_type_action(self, selected_item):
        # ... 구현 완료
        pass
    
    # ... 그 외 헬퍼 메소드들
```

이것으로 **부록 A: 고급 메시지 편집 기능 구현**의 모든 과정을 마쳤다. 우리는 PySide6의 `QTreeWidget`과 '데이터 모델 우선' 설계 패턴을 결합하여, 전문가 수준의 복잡한 요구사항을 체계적이고 안정적으로 해결하는 방법을 학습했다.

**다음 부록 예고: 부록 B - 단위/통합 테스트 코드 작성**

> 지금까지 우리는 눈으로 확인하며 많은 기능을 개발했다. 하지만 프로젝트가 커질수록, 작은 코드 수정 하나가 예상치 못한 곳에서 버그를 일으킬 수 있다. **부록 B**에서는 `pytest` 프레임워크를 사용하여 우리 시뮬레이터의 핵심 두뇌인 `SecsBuilder`, `DeviceAgent`, `Orchestrator`의 로직을 자동으로 검증하는 '단위 테스트'와 '통합 테스트' 코드를 작성하는 방법을 알아본다. 이를 통해 우리는 언제든 자신감을 갖고 코드를 수정하고 기능을 추가할 수 있는 '안전망'을 구축하게 될 것이다.

준비되셨으면 부록 B의 첫 장으로 넘어가겠습니다.