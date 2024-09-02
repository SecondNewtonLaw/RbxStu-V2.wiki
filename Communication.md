### RbxStu V2's  Communication
RbxStu V2 uses WebSockets to communicate with any wrapper that may want to interact with it to edit its internal configurations or to execute Luau code. The packets are undocumented due to being in early development, but soon enough the C++ will be documented to match up with the Wiki.

The protocol uses JSON as its language to communicate, any payload should contain at least two fields.
`packet_id`, which describes the Identifier of the packet, an `uint32`, and `packet_flags` a `uint64` which may identify a special meaning for the packet, sometimes, it being all the packet needs (To make them smaller and simpler!).