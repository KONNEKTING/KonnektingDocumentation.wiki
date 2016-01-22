# Protocol Definition

The programming protocol uses group telegrams with the mostly unused group address 15/7/255. Those telegrams use DPT 60000, which is ureserved for manufacturer specific extensions. The used Property Data Type is PDT_GENERIC_14, wich is 14 bytes of raw data.

## Telegram overview

| Telegram byte no# | Description |
| ----------------- | ----------- |
| 0..1              | Header, 2 bytes |
| 2..13             | Body, 12 bytes |

## Header

| Telegram byte no# | Description |
| ----------------- | ----------- |
| 0                 | Protocolversion |
| 1                 | Message-Type-ID |

## Body

| Telegram byte no# | Description |
| ----------------- | ----------- |
| 2..13             | Depends in Header:Message-Type-ID |

## Message Types for Protocol-Version 0x00

There are several message types for all kind of purposes. As we have one byte for the Message-Type-ID, we have up to 256 possible messages. That should be enough for our purposes.

### Acknowledge

**Message Name:** Acknowledge  
**MsgID:** 0 dec / 0x00 hex  
**Description:** Acknowledge a previous received WRITE message  
**Requires Programming Mode:** no (in principle not required, but ACK happens on WRITE commands in prog mode and without prog mode)

| Telegram byte no# | Description |
| ----------------- | ----------- |
| 2                 | 0x00 == ACK; 0xFF=NACK |
| 3                 | **Error Code** (only NACK) |
| 4                 | **Affected Index** (only NACK and if index is known) |
| 5..13             | unused, 0x00 |

Error Code:

| Value | Description |
| ----- | ----------- |
| 0x00  | parameter length mismatch |
| 0x01  | parameter id mismatch |
| 0x02  | comobject id mismatch |

Affected Index:

| Value | Description |
| ----- | ----------- |
| 0x00..0xFE  | affected index |
| 0xff  | no relevant index information available |

### ReadDeviceInfo

**Message Name:** ReadDeviceInfo  
**MsgID:** 1 dec / 0x01 hex  
**Description:** Initiates reading general device information    
**Requires Programming Mode:** no

| Telegram byte no# | Description |
| ----------------- | ----------- |
| 2                 | IndividualAddress HI |
| 3                 | IndividualAddress LO |
| 4..13             | unused, 0x00 |

### AnswerDeviceInfo

**Message Name:** AnswerDeviceInfo  
**MsgID:** 2 dec / 0x02 hex  
**Description:** Answers a ReadDeviceInfo message  
**Requires Programming Mode:** no

| Telegram byte no# | Description |
| ----------------- | ----------- |
| 2                 | Manufacturer-ID HI |
| 3                 | Manufacturer-ID LO |
| 4                 | Device-ID |
| 5                 | Revision-UD |
| 6                 | Device Flags |
| 7                 | IndividualAddress HI |
| 8                 | IndividualAddress LO |
| 9..13             | unused, 0x00 |

### Restart

**Message Name:** Restart  
**MsgID:** 9 dec / 0x09 hex  
**Description:** Restart device (device reboot, no memory reset)  
**Requires Programming Mode:** no

| Telegram byte no# | Description |
| ----------------- | ----------- |
| 2                 | IndividualAddress HI |
| 3                 | IndividualAddress LO |
| 4..13             | unused, 0x00 |

### WriteProgrammingMode

**Message Name:** WriteProgrammingMode  
**MsgID:** 10 dec / 0x0A hex  
**Description:** Sets/Unsets Programming-Mode for device with given individual address. Device will respond with a "Acknowledge" message.  
**Requires Programming Mode:** no

| Telegram byte no# | Description |
| ----------------- | ----------- |
| 2                 | IndividualAddress HI |
| 3                 | IndividualAddress LO |
| 4                 | Mode: 0x00 = OFF; 0x01 = ON |
| 4..13             | unused, 0x00 |

### ReadProgrammingMode

**Message Name:** ReadProgrammingMode  
**MsgID:** 11 dec / 0x10 hex  
**Description:** Reads current programming mode of all listening devices. If more than one device is in programming-mode, you will get more then one AnswerProgrammingMode messages.    
**Requires Programming Mode:** no

| Telegram byte no# | Description |
| ----------------- | ----------- |
| 2..13             | unused, 0x00 |

### AnswerProgrammingMode

**Message Name:** AnswerProgrammingMode  
**MsgID:** 12 dec / 0x11 hex  
**Description:** Answers a ReadDeviceInfo message with the device's individual address.  
**Requires Programming Mode:** no

| Telegram byte no# | Description |
| ----------------- | ----------- |
| 2                 | IndividualAddress HI |
| 3                 | IndividualAddress LO |
| 4..13             | unused, 0x00 |

----

| Telegram byte no# | Description |
| ----------------- | ----------- |
| 2                 |  |
| 3                 |  |
| 4                 |  |
| 5                 |  |
| 6                 |  |
| 7                 |  |
| 8                 |  |
| 9                 |  |
| 10                |  |
| 11                |  |
| 12                |  |
| 13                |  |




!!! It's required that no other device is using this address. Otherwise it may conflict with KONNEKTING Devices!