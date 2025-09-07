# SECS 시뮬레이터 상세 개발 가이드 (A-4/5)

## 부록 A: 고급 메시지 편집 기능 구현

### 제 4장: 동적 타입 변경과 값 유효성 검사

지금까지 우리는 메시지의 구조를 바꾸는 아이템 '추가'와 '삭제' 기능을 구현했다. 이번 4장에서는 고급 편집 기능의 마지막 핵심 요소인 **'타입 변경'** 로직을 완성한다. 이 기능은 시나리오를 만들 때 엄청난 유연성을 제공하지만, 동시에 가장 까다로운 문제를 안고 있다. 예를 들어, `{'type': 'A', 'value': 'Error'}` 라는 아이템의 타입을 `U4` (4바이트 정수)로 변경한다면, 기존 값인 'Error'는 더 이상 유효하지 않게 된다.

이 장에서는 이러한 데이터 충돌 문제를 어떻게 해결하고, 타입이 변경된 후에도 데이터 모델의 무결성을 항상 보장할 수 있는지에 대한 전략과 구체적인 구현 방법을 다룬다.

### A4.1. 타입 변경 전략: '기본값으로의 초기화'

호환되지 않는 타입 간의 변환을 시도할 때 발생할 수 있는 데이터 손상이나 프로그램 오류를 원천적으로 차단하기 위해, 우리는 **'기본값으로의 초기화(Reset to Default)'** 전략을 채택한다.

- **전략**: 아이템의 타입이 변경되면, `value`는 **새로운 타입을 기준으로 한 가장 안전하고 기본적인 값으로 초기화된다.**
    
    - `L` (List): 빈 리스트 `[]`가 된다. 만약 기존 아이템이 `L`이 아니었다면, 가지고 있던 값은 버려진다.
        
    - `A` (ASCII), `B` (Binary): 빈 문자열 `''`이 된다.
        
    - `U1`, `U2`, `U4`, `I1`, `I2`, `I4`, `F4`, `F8` (모든 숫자 타입): 숫자 `0`이 된다.
        

이 전략을 통해, 사용자가 타입을 `A`에서 `U4`로 바꾸면 `value`는 `'Error'`에서 `0`으로 자동 변경된다. 이로써 데이터 모델은 항상 유효한 상태를 유지하게 되며, 사용자는 타입 변경 후 새로운 값을 직접 입력하면 된다.

### A4.2. `_change_type_action` 메소드 구현

이 전략을 바탕으로 `PropertyEditor`의 `_change_type_action` 메소드를 구현한다.

1. **새 타입 입력받기**: `QInputDialog.getItem`을 사용해 사용자에게 변경할 새로운 타입을 목록에서 선택하게 한다.
    
2. **데이터 모델 직접 수정**: 선택된 아이템의 데이터(`dict`)에서 `'type'` 키의 값을 새로운 타입으로 변경한다.
    
3. **값 초기화**: 위에서 정의한 '기본값 초기화' 전략에 따라 `'value'` 키의 값을 변경한다.
    
4. **UI 새로고침**: `_refresh_ui_from_model()`을 호출하여 변경된 데이터 모델을 UI에 즉시 반영한다.
    

**`/secs-gem-simulator/secs_simulator/ui/scenario_editor/property_editor.py`** 파일을 수정한다.

```
# /secs-gem-simulator/secs_simulator/ui/scenario_editor/property_editor.py
# ...

class PropertyEditor(QWidget):
    # ...

    def _remove_item_action(self, selected_item):
        # ... (이전 장에서 구현한 코드)
        pass
    
    def _change_type_action(self, selected_item):
        """'타입 변경' 액션을 처리한다."""
        selected_item_data = selected_item.data(0, Qt.ItemDataRole.UserRole)
        if not selected_item_data:
            return

        current_type = selected_item_data.get('type')
        SECS_TYPES = ['L', 'A', 'B', 'U1', 'U2', 'U4', 'I1', 'I2', 'I4', 'F4', 'F8']
        
        # 1. 사용자로부터 새로운 타입을 선택받는다.
        try:
            current_index = SECS_TYPES.index(current_type)
        except ValueError:
            current_index = 0 # 현재 타입을 찾을 수 없으면 기본값으로 시작

        new_type, ok = QInputDialog.getItem(self, "Change Item Type", 
                                            "Select new type:", SECS_TYPES, 
                                            current_index, False)
        
        if not ok or new_type == current_type:
            return

        # 2. 데이터 모델의 'type'을 직접 수정한다.
        selected_item_data['type'] = new_type

        # 3. '기본값 초기화' 전략에 따라 'value'를 수정한다.
        if new_type == 'L':
            # 기존 타입이 리스트가 아니었던 경우에만 빈 리스트로 초기화한다.
            # 이미 리스트였다면 하위 아이템들을 보존해야 한다.
            if not isinstance(selected_item_data.get('value'), list):
                selected_item_data['value'] = []
        elif new_type in ['A', 'B']:
            selected_item_data['value'] = ''
        else:  # 모든 숫자 타입
            selected_item_data['value'] = 0
            
        # 4. 변경된 데이터 모델을 기반으로 UI를 완전히 새로고침한다.
        self._refresh_ui_from_model()
        
    # ...
```

### A4.3. 실행 흐름 검증

이제 사용자가 타입이 `A`이고 값이 `'Hello'`인 아이템을 우클릭하고 "Change Type"을 선택하면,

1. `_change_type_action`이 실행된다.
    
2. SECS 타입 목록을 보여주는 `QInputDialog`가 나타난다.
    
3. 사용자가 `U2`를 선택하고 'OK'를 누른다.
    
4. `selected_item_data` 딕셔너리가 `{'type': 'A', 'value': 'Hello'}` 에서 `{'type': 'U2', 'value': 0}` 으로 직접 수정된다. **데이터 모델 변경이 완료된다.**
    
5. `_refresh_ui_from_model()`이 호출되어, UI가 변경된 데이터에 맞춰 새로 그려진다. 화면에는 `U2 | 0` 이라고 표시된 아이템이 나타날 것이다.
    

이것으로 메시지 Body를 자유자재로 편집하기 위한 세 가지 핵심 기능(추가, 삭제, 타입 변경)의 구현을 모두 마쳤다. 우리는 '데이터 모델 우선'이라는 일관된 설계 원칙 아래, 복잡한 요구사항을 안정적이고 예측 가능하게 구현하는 방법을 학습했다.

**다음 장 예고: 부록 A - 제 5장: 최종 리팩토링 및 사용자 경험 개선**

> 마지막 장에서는 지금까지 구현한 기능들을 최종적으로 다듬는다. 중복되는 코드를 정리하고, 사용자가 실수할 수 있는 엣지 케이스(e.g., `L` 타입에 직접 값을 입력하려는 시도)를 방지하는 등, 실제 사용자가 이 기능을 사용하면서 겪을 수 있는 불편함을 최소화하고 더 직관적인 경험을 제공하기 위한 마무리 작업을 진행한다.

준비되셨으면 마지막 장으로 진행하겠습니다.