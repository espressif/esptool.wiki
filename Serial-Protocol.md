**NOTE: This page predates esptool becoming an official Espressif project and is not up to date, and probably missing a lot of detail. See [this issue](https://github.com/espressif/esptool/issues/248).**

# Serial Protocol

This is technical documentation for the serial protocol used by the bootloader in the ESP8266 ROM.

The bootloader protocol uses [SLIP](http://en.wikipedia.org/wiki/SLIP) framing.
Each packet begin and end with `0xC0`, all occurrences of `0xC0` and `0xDB` inside the packet
are replaced with `0xDB 0xDC` and `0xDB 0xDD`, respectively.

Inside the frame, the packet consists of a header and a variable-length body.
All multi-byte fields are little-endian.

## Request

Byte   | Name		| Comment
-------|----------------|-------------------------------
0      | Direction	| Always `0x00` for requests
1      | Command	| Requested operation, according to separate table
2-3    | Size		| Size of body
4-7    | Checksum	| XOR checksum of payload, only used in block transfer packets
8..n   | Body		| Depends on operation

## Response

Byte   | Name		| Comment
-------|----------------|-------------------------------
0      | Direction	| Always `0x01` for responses
1      | Command	| Same value as in the request packet that trigged the response
2-3    | Size		| Size of body, normally 2
4-7    | Value		| Response data for some operations
8..n   | Body		| Depends on operation
8      | Status		| Status flag, success (`0`) or failure (`1`)
9      | Error		| Last error code, not reset on success

Reading ESP8266 response should be done with some timeout until response command code matches one from request.

## Opcodes

### Supported by ESP8266

Byte   | Name			| Input		| Output
-------|------------------------|---------------|------------------------
`0x02` | Flash Download Start	| total size, number of blocks, block size, offset	|
`0x03` | Flash Download Data	| size, sequence number, data. checksum in value field. |
`0x04` | Flash Download Finish	| reboot flag? |
`0x05` | RAM Download Start	| total size, number of packets, data size in one packet, memory offset |
`0x06` | RAM Download Finish	| execute flag, entry point |
`0x07` | RAM Download Data	| Four 32-bit words: size, sequence numer, zero, zero, then data. Checksum in dedicated field. |
`0x08` | Sync Frame		| `0x07 0x07 0x12 0x20`, `0x55` 32 times |
`0x09` | Write register		| Four 32-bit words: address, value, mask and delay (in microseconds) | Body is `0x00 0x00` if successful
`0x0a` | Read register		| Address as 32-bit word | Read data as 32-bit word in `value` field

### Introduced in ESP32 and ESP8266 with stub

Byte   | Name			| Input		| Output
-------|------------------------|---------------|------------------------
`0x0b` | Configure SPI params	| Six 32-bit words: id, total size in bytes, block size, sector size, page size, status mask. All except total size have hardcoded values. |
`0x0d` | Attach SPI | 32-bit word and 4 bytes: 
`0x0f` | Change Baud rate | Two 32-bit words: new baud rate, `0`
`0x10` | Begin deflate data transfer | Four 32-bit words: uncompressed size, number of block transfers, block transfer size, starting offset.<br>On stub bootloaders uncompressed size is exact byte count to be written, whereas on ROM bootloader it is rounded up to block size.
`0x11` | Send deflate data chunk | Four 32-bit words: data size, sequence number, `0`, `0`, then data. Checksum field should contain only checksum of data bytes. | Error code `0xC1` on checksum error.
`0x12` | End deflate data transfer | One 32-bit word: `0` to reboot, `1` to stay
`0x13` | Check flash MD5 | Four 32-bit words: address, size, `0`, `0` | Body contains 16 raw bytes or 32 hex-coded ASCII of calculated MD5

### Commands exclusive to 8266 software bootloader stubs

Byte   | Name			| Input		| Output
-------|------------------------|---------------|------------------------
`0xd0` | Erase flash
`0xd1` | Erase flash region
`0xd2` | Read flash
`0xd3` | Run user code

## Checksum
Each byte in the payload is XOR'ed together, as well as the magic number `0xEF`.
The result is stored as a zero-padded byte in the 32-bit checksum field in the header.

## Protocol flow

- After putting ESP in bootloader mode, the first packet to send is sync (`0x08`). This packet should be sent a couple of times until ESP starts responding.
- Then goes writing updated bootloader code to chip's RAM.
  - After successfully uploading data to RAM stub uploader will respond using "OHAI" packet (`0xC0 0x4F 0x48 0x41 0x49 0xC0`)