# SECS 시뮬레이터 상세 개발 가이드 (2/10)

## 제 2장: SECS/HSMS Core Engine 개발

이 장에서는 시뮬레이터의 가장 핵심적인 저수준(low-level) 통신 기능을 구현한다. 1장에서 설계한 `/secs_simulator/core` 디렉터리에 위치할 이 엔진은, SECS-II 메시지를 바이너리 데이터로 변환하는 **메시지 빌더**와 HSMS 프로토콜에 따라 통신하는 **HSMS 커넥션 관리자**로 구성된다.

### 2.1. 기존 자산 활용: `secs_parser.py`

`myLogMaster` 프로젝트에서 이미 검증된 `universal_parser.py` 파일의 SECS-II 파싱 로직을 재사용한다.

1. `myLogMaster`의 `universal_parser.py` 파일을 복사한다.
    
2. 새 프로젝트의 `secs-gem-simulator/secs_simulator/core/` 디렉터리에 `secs_parser.py` 라는 이름으로 붙여넣는다.
    
3. 파일 최상단에 `import struct` 와 `from types import SimpleNamespace` 를 추가하고, 파싱 함수들만 남도록 정리한다. (CSV 처리 로직 등은 불필요하므로 제거)
    

> **참고**: 이 가이드에서는 `_parse_body_recursive` 함수가 `secs_parser.py`에 존재한다고 가정하고 진행한다.

### 2.2. SECS-II 메시지 빌더 구현 (`secs_builder.py`)

메시지 빌더는 파서와 정반대의 역할을 수행한다. 즉, Python 딕셔너리 형태로 정의된 메시지 구조를 장비로 전송할 수 있는 `bytes` 데이터로 변환(인코딩)한다.

**`secs-gem-simulator/secs_simulator/core/secs_builder.py`** 파일을 생성하고 아래 코드를 작성한다.

```
# /secs-gem-simulator/secs_simulator/core/secs_builder.py
import struct

# SECS-II Data Item Format Codes (Type -> Code)
# Key: Type Character, Value: 2-bit format code
FORMAT_CODES = {
    'L':    0b00, 'A':    0b01, 'B':    0b00,
    'BOOL': 0b00, 'I1':   0b01, 'I2':   0b10,
    'I4':   0b11, 'U1':   0b01, 'U2':   0b10,
    'U4':   0b11, 'F4':   0b10, 'F8':   0b01,
}

# SECS-II Data Item Format Codes (Type -> Code)
# Key: Type Character, Value: 6-bit type code
TYPE_CODES = {
    'L':    0b000000, 'A':    0b010000, 'B':    0b001000,
    'BOOL': 0b001001, 'I1':   0b011001, 'I2':   0b011010,
    'I4':   0b011100, 'U1':   0b101001, 'U2':   0b101010,
    'U4':   0b101011, 'F4':   0b100100, 'F8':   0b100001,
}

def build_message_body(data_obj: list) -> bytes:
    """
    Builds a complete SECS-II message body from a list of Python objects.
    e.g., [{'type': 'L', 'value': [{'type': 'A', 'value': 'TEST'}]}]
    """
    if not isinstance(data_obj, list):
        raise TypeError("SECS message body must be a list of items.")

    body_parts = [_build_item(item['type'], item['value']) for item in data_obj]
    return b''.join(body_parts)

def _build_item(item_type: str, item_value) -> bytes:
    """Builds a single SECS-II item (format byte, length bytes, value bytes)."""
    item_type_upper = item_type.upper()
    if item_type_upper not in TYPE_CODES:
        raise ValueError(f"Unknown SECS data type: {item_type}")

    # 1. Encode the value first to determine its length
    if item_type_upper == 'L':
        value_bytes = build_message_body(item_value)
        length = len(item_value) # For lists, length is the number of elements
    elif item_type_upper == 'A':
        value_bytes = str(item_value).encode('ascii')
        length = len(value_bytes)
    elif item_type_upper in ['I1', 'I2', 'I4', 'U1', 'U2', 'U4', 'F4', 'F8', 'B', 'BOOL']:
        # For simplicity, we handle single numeric values, not arrays.
        format_str, size = {
            'I1': ('>b', 1), 'I2': ('>h', 2), 'I4': ('>i', 4),
            'U1': ('>B', 1), 'U2': ('>H', 2), 'U4': ('>I', 4),
            'F4': ('>f', 4), 'F8': ('>d', 8),
            'B': ('>B', 1), 'BOOL': ('>?', 1)
        }[item_type_upper]
        value_bytes = struct.pack(format_str, item_value)
        length = size
    else:
        value_bytes = b''
        length = 0

    # 2. Determine length bytes
    if length <= 255:
        length_bytes = length.to_bytes(1, 'big')
        num_length_bytes = 1
    elif length <= 65535:
        length_bytes = length.to_bytes(2, 'big')
        num_length_bytes = 2
    elif length <= 16777215:
        length_bytes = length.to_bytes(3, 'big')
        num_length_bytes = 3
    else:
        raise ValueError("Item length exceeds the maximum of 16,777,215 bytes.")

    # 3. Construct the format byte
    # Bits 8-3 are the type code, Bits 2-1 are the number of length bytes
    format_byte = (TYPE_CODES[item_type_upper] << 2) | num_length_bytes
    
    return format_byte.to_bytes(1, 'big') + length_bytes + value_bytes

```

### 2.3. HSMS 통신 기초 구현 (`hsms.py`)

HSMS는 TCP/IP 위에서 SECS-II 메시지를 교환하기 위한 표준 프로토콜이다. 여기서는 `asyncio`를 사용하여 비동기 소켓 통신을 처리하는 `HsmsConnection` 클래스의 뼈대를 만든다.

**`secs-gem-simulator/secs_simulator/core/hsms.py`** 파일을 생성하고 아래 코드를 작성한다.

```
# /secs-gem-simulator/secs_simulator/core/hsms.py
import asyncio
import struct
from enum import IntEnum

# Placeholder for actual parser and builder
# from .secs_parser import _parse_body_recursive
# from .secs_builder import build_message_body

# HSMS Control Message Types from SEMI E37 standard
class HsmsMessageType(IntEnum):
    DATA_MESSAGE = 0
    SELECT_REQ = 1
    SELECT_RSP = 2
    DESELECT_REQ = 3
    DESELECT_RSP = 4
    LINKTEST_REQ = 5
    LINKTEST_RSP = 6
    REJECT_REQ = 7
    SEPARATE_REQ = 9

class HsmsConnection:
    """Manages a single HSMS connection for a device agent."""

    def __init__(self, reader: asyncio.StreamReader, writer: asyncio.StreamWriter):
        self.reader = reader
        self.writer = writer
        self.peername = writer.get_extra_info('peername')
        self._is_selected = False
        self._system_bytes_counter = 0 # Simple counter for System Bytes

    async def handle_connection(self):
        """The main loop for reading and processing incoming HSMS messages."""
        print(f"HSMS: New connection from {self.peername}")
        try:
            while True:
                # 1. Read the 4-byte message length
                length_bytes = await self.reader.readexactly(4)
                message_length = int.from_bytes(length_bytes, 'big')

                # 2. Read the rest of the message (header + body)
                message_payload = await self.reader.readexactly(message_length)
                
                # 3. Process the message
                await self._process_message(message_payload)
        except asyncio.IncompleteReadError:
            print(f"HSMS: Connection closed by peer {self.peername}")
        except Exception as e:
            print(f"HSMS: Error on connection {self.peername}: {e}")
        finally:
            self.writer.close()
            await self.writer.wait_closed()

    async def _process_message(self, payload: bytes):
        """Parses the message header and routes to the appropriate handler."""
        header = payload[:10]
        body = payload[10:]
        
        # Unpack the 10-byte HSMS header
        # PType (Presentation Type) and SType (Session Type) are combined in the second byte.
        _, stype, s, f, _, system_bytes = struct.unpack('>HBBHHI', header)
        msg_type = HsmsMessageType(stype)

        print(f"HSMS RECV ({self.peername}): Type={msg_type.name} S{s}F{f} SystemBytes={system_bytes}")

        if msg_type == HsmsMessageType.SELECT_REQ:
            await self._handle_select_req(system_bytes)
        elif msg_type == HsmsMessageType.DATA_MESSAGE:
            # Here you would parse the SECS body
            # parsed_body = _parse_body_recursive(io.BytesIO(body))
            # For now, just acknowledge it
            await self.send_message(HsmsMessageType.DATA_MESSAGE, s, 0, False, system_bytes)
        # Add other handlers (Deselect, Linktest) as needed

    async def _handle_select_req(self, system_bytes: int):
        """Handles a Select.req and responds with Select.rsp."""
        print(f"HSMS: Responding to Select.req with Select.rsp")
        # Status 0 = Selected
        await self.send_message(HsmsMessageType.SELECT_RSP, 0, 0, False, system_bytes)
        self._is_selected = True

    async def send_message(self, msg_type: HsmsMessageType, s: int, f: int, w_bit: bool, system_bytes: int, body: bytes = b''):
        """Constructs and sends a full HSMS message."""
        stype = msg_type.value
        stream_function = (s << 8 | f)
        if w_bit:
            stream_function |= 0x8000 # Set the most significant bit for W-bit

        header = struct.pack('>HBBHHI', 0xFFFF, stype, stream_function, 0, 0, system_bytes)
        
        message_payload = header + body
        message_length = len(message_payload).to_bytes(4, 'big')
        
        self.writer.write(message_length + message_payload)
        await self.writer.drain()
        print(f"HSMS SENT ({self.peername}): Type={msg_type.name} S{s}F{f} SystemBytes={system_bytes}")

    def _get_next_system_bytes(self) -> int:
        """Generates a unique System Bytes value for a new transaction."""
        self._system_bytes_counter += 1
        return self._system_bytes_counter

```

이 장에서는 시뮬레이터의 통신 근간이 되는 두 가지 핵심 컴포넌트를 만들었다. `secs_builder`는 우리가 원하는 메시지를 만들 수 있는 '제조 공장'이며, `hsms` 모듈은 그 메시지를 실어 나르는 '수송 시스템'의 기초가 된다.

**다음 장 예고: 제 3장 - 가상 장비(Device Agent) 구현**

> 다음 장에서는 2장에서 만든 Core Engine을 사용하여, Host와 실제로 상호작용하는 개별 가상 장비인 `DeviceAgent` 클래스를 구현한다. 각 Agent는 독립적인 HSMS 연결을 관리하고, 외부로부터 명령을 받아 메시지를 전송하는 역할을 수행하게 된다.

준비되시면 다음 장으로 넘어가겠습니다.