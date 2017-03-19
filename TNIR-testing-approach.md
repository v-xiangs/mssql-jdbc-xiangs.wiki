tested with a software called [clumsy](https://jagt.github.io/clumsy/) to control network

Host is an Azure SQL.

set lag on all receiving packets: delay 2000ms.

with old TNIR implementation:
* by defualt ==> 15s login timeout, Default TNIR (true with Azure): connection fails
* default 15s login timeout, set TNIR to true: connection fails
* default 15s login timeout, set TNIR to false: connection successes


with new TNIR implementation:
* by defualt ==> 15s login timeout, Default TNIR (false with Azure): connection successes.
* default 15s login timeout, set TNIR to true: connection fails
* default 15s login timeout, set TNIR to false: connection successes


The implementation does not fix the situation when TNIR is set to true:
during parrallel connection, Selector.open() fails all the time, since no timeout is used there.