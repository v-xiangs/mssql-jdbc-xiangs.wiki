On Windows, we tested with a software called [clumsy](https://jagt.github.io/clumsy/) to control network.
* set lag on specific IP address (ip.DstAddr == xxxx or ip.SrcAddr == xxxx) and set delay as 1000ms.

On Linux (Ubuntu), we tested with `tc qdisc` command to control network.
* the command is: `tc qdisc add dev enp0s3 root netem delay 2000ms`

Host is an Azure SQL.

We found consistent results regarding to connection time.

with default connection settings, connection establish performance increases with new implementation:
* ~14 seconds with old implementation
* ~11 seconds with new implementation

with MultiSubnetFailover = true and TransparentNetworkIPResolution = false:
* ~15 seconds with old implementation
* ~15 seconds with new implementation

with TransparentNetworkIPResolution = true:
* ~14 seconds with old implementation
* ~14 seconds with new implementation

with TransparentNetworkIPResolution = false:
* ~11 seconds with old implementation
* ~11 seconds with new implementation