!! Work in Progress !!

# Overview

When programming or "talking" a KONNEKTING Device, the programming tool has to follow a special workflow, which is described here.

There are several use cases when talking to a KONNEKTING Device:

1. Program individual address
2. Program all: individual address + commobject/groupaddresses + parameters
3. Program partially: commobject/groupaddresses + parameters
4. Reset: reboot a device
5. Replace address: replace individual address of an existing device

# Program individual address

# Program all

see "Program individual address" 
 

<table>
  <tr>
    <th>What</th>
    <th>Tool</th>
    <th>Direction/Message</th>
    <th>Device</th>
  </tr>
  <tr>
    <td>Write Individual address, application is asking for button-press in device</td>
    <td>ReadDeviceInfo<br>
        Expects: AnswerDeviceInfo</td>
    <td align="center">ReadDeviceInfo &gt;&gt;&gt;</td>
    <td></td>
  </tr>
  <tr>
    <td>Write Individual address, application is asking for button-press in device</td>
    <td></td>
    <td align="center">ReadDeviceInfo &gt;&gt;&gt;</td>
    <td></td>
  </tr>
</table>  

# Program partially

# Reset

# Replace address
