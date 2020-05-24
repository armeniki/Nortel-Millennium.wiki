### The Basics
It would be easiest to think of the Millennium Payphone as a payphone that is like a dummy terminal.  If it is powered up without a connection to the NCC (discussed below), it will not function and display a message indicating "Out of Service" on its display, if equipped with one.  This is because the firmware installed in the payphone needs to be configured with certain information to allow it to function.  For example, calling rates, accepted payment types and so on.  The only exception is if the unit is equipped with "demo" firmware which allows the payphone to function without being configured by the NCC, however, such operation is very limited.  Most payphones that have been sold on the market were pulled from service, therefore it is likely they are equipped with standard firmware.  

### Network Control Centre
The NCC, commonly referred to as the _Millennium Manager_, is the software platform which is used to administer the Millennium payphone.  It is heavily dependant on a properly designed database and must be able to run hundreds of processing threads at any given time.

Payphones connect to the NCC using modems via a telephone number.  This telephone number will vary depending on the telephone company operator.  Likewise, the payphone's telephone number must also be configured in the NCC database as part of the operator's payphone network.  This is to ensure an operator's payphone does not inadvertently connect to another operator's NCC service account.

### Payphone
The Millennium payphone must be configured to connect to the NCC before it can operate.  Payphones access the NCC via modems which are built-in to their PCP board.  The connection is made at 1200 baud with 8 data bits, 1 start bit and no parity set.  The telephone number used is programmed into the payphone during the installation procedure.  

There is a protocol which is used to transfer data between the NCC and the payphone, it utilises sequence numbers and checksum bytes.  Configuration data is uploaded to the payphone in the form of "Tables" and the payphone requests such data in the form of "messages".  During normal operation, the payphone can be configured to routinely connect to the NCC and provide data such as call statistics, coin vault contents and other information.
