### RbxStu V2's  Communication
RbxStu V2 uses WebSockets to communicate with any wrapper that may want to interact with it to edit its internal configurations or to execute Luau code. The packets are undocumented due to being in early development, but soon enough the C++ will be documented to match up with the Wiki.

The protocol uses JSON as its language to communicate, any payload should contain at least two fields.
`packet_id`, which describes the Identifier of the packet, an `uint32`, and `packet_flags` a `uint64` which may identify a special meaning for the packet, sometimes, it being all the packet needs (To make them smaller and simpler!).

In short, the base packet for ANY request is as follows.
```json
{
   "packet_id": 0,
   "packet_flags": 0
}
```
`packet_id`    -> Identifies the packet.<br/>
`packet_flags` -> Used to identify some special property on a package.

# Available Packets

The packets are defined in Luau types, numbers are _explicitly_ marked on what they are, `Int64`, `Int32`, `Int16`, etc.

If a packet requires/uses `packet_flags`, the flags will be shown on top of the code snippet.

## Packet Remarks:
  - `⚠️ Unsafe`: The packet may lead to memory corruption/crashes. Use with care.
  - `🛡️ Security`: This function affects the security of the user. Use with care.
  - `🛜 Sent On Connect`: This packet is sent by RbxStu when a connection is estabilished.
  - `🧊 Read Only`: The packet is for reading only, sending it to RbxStu will lead to the packet being dropped.

---

### PacketBase
```luau
type PacketBase = {
    packet_id: number,   -- UInt32
    packet_flags: number -- UInt64
}
```

---

### HelloPacket 

`🛜 Sent On Connect`, `🧊 Read Only`

```luau
local ExecutionDataModels = {
    --- DataModel used when editing a place.
    Edit = 0x0,
    --- DataModel used when playing as a Client.
    Client = 0x1,
    --- DataModel used when playing as a Server.
    Server = 0x2,
    --- DataModel used by Roblox Studio for the Place and stuff (Using this may result in risky behaviour!)
    MainMenuStandalone = 0x3,
}

type HelloPacket = PacketBase & {
    --- Whether safe mode is enabled. Safe Mode protects the user from potentially malicious scripts!
    is_safe_mode_enabled: boolean,
    --- Whether Luau's native code generation is enabled when loading Luau code.
    is_codegen_enabled: boolean,
    --- The RBX::DataModel instance in which execution will occur. Client by default.
    current_execution_datamodel: number -- Int32, accepts any value in `ExecutionDataModels`
    --- The Fingerprint which will contain the hardware ID when sending HTTP requests via HttpGet or the UNC request function. 
    http_fingerprint_header: string
}
```

---

### SetFastVariablePacket

`⚠️ Unsafe`

```luau
local SetFastVariablePacketFlags = {
    --- The Fast Variable value will be deserialized as a boolean.
    Boolean = 0x0,      -- 0b0
    --- The Fast Variable value will be deserialized as an integer.
    Integer = 0x1,      -- 0b1
    --- The Fast Variable value will be deserialized as a string.
    String = 0x2,       -- 0b10
    --- The Fast Variable value will have a stub value of '???'.
    Unassigned = 0x4,   -- 0b100
}

type SetFastVariablePacket = PacketBase & {
    --- The actual value for the fast variable.
    fast_variable: string | number | boolean, -- If number, it will be an Int32.
    --- The name of the fast variable, if the name is not found, the fast flag will not be set.
    fast_variable_name: string
}
```

---

### SetFunctionBlockStatePacket

`🛡️ Security`

```luau
local SetFunctionBlockStatePacketFlags = {
    --- If set, the function will be added to the blocked list.
    Block = 0x0,      -- 0b0
    --- If set, the function will be removed from the blocked list.
    Allow = 0x1,      -- 0b1
}

type SetFunctionBlockStatePacket = PacketBase & {
    --- The name of the function to set its state of.
    function_name: string
}
```

---

### SetRequestFingerprintPacket

```luau
type SetRequestFingerprintPacket = PacketBase & {
    --- The new fingerprint header which will contain the HWID of the client, used by Luarmor and other authentication systems!
    new_http_fingerprint: string
}
```

---


### SetSafeModePacket

`🛡️ Security`

```luau
type SetSafeModePacket = PacketBase & {
    --- Whether RbxStu will enable Safe Mode.
    enable_safe_mode: boolean
}
```

---

### SetExecutionDataModelPacket

`🛡️ Security` `⚠️ Unsafe`

```luau
local SetExecutionDataModelPacketFlags = {
    --- DataModel used when editing a place. (Using this DataModel may result in potential security risks, avoid using this DataModel)
    Edit = 0x0,         -- 0b0
    --- DataModel used when playing as a Client.
    Client = 0x1,       -- 0b1
    --- DataModel used when playing as a Server.
    Server = 0x2,       -- 0b10
    --- DataModel used by Roblox Studio for the Place and stuff (Using this DataModel may result in potential security risks, avoid using this DataModel)
    Standalone = 0x4,   -- 0b100
}

type SetExecutionDataModelPacket = PacketBase & {}
```

---

### ResponseStatusPacket

`Remark`: This packet is sent in any operation not marked as `🧊 Read Only` 

```luau
local ResponseStatusPacketFlags = {
    --- Sent when an operation fails.
    Failure = 0x0,       -- 0b0
    --- Sent when an operation succeeds.
    Success = 0x1,       -- 0b1
}

type ResponseStatusPacket = PacketBase & {
    --- Contains the text representing the status of the previous sent packet
    status_text: string
}
```

---

### ScheduleLuauPacket

```luau
type ScheduleLuauPacket = PacketBase & {
    --- Contains the Luau code to be ran through RbxStu's Scheduler.
    luau_code: string,
    --- The unique identifier for the Scheduled Luau code, used for reporting the status of the execution request.
    _id: string
}
```

---

### ScheduleLuauResponsePacket

```luau
local ScheduleLuauResponsePacketFlags = {
    Failure = 0x0,      -- 0b0
    Success = 0x1,      -- 0b1
}

type ScheduleLuauResponsePacket = PacketBase & {
    --- Contains the error (if any), at the top of the lua stack returned by luau_load (or luau_compile). Use flags to assert if this value is present.
    result: string?,
    --- The unique identifier that corresponds to the sent ScheduleLuauPacket
    _id: string
}
```

---

### SetScriptSourceAccessPacket

`🛡️ Security`

```luau
local SetScriptSourceAccessPacketFlags = {
    DisallowSourceAccess = 0x0,     -- 0b0
    AllowSourceAccess = 0x1,        -- 0b1
}

type SetScriptSourceAccessPacket = PacketBase & {}
```


Those are all documented packets for RbxStu V2.

