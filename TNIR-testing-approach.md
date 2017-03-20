On Windows, we tested with a software called [clumsy](https://jagt.github.io/clumsy/) to control network.
* set lag on specific IP address (ip.DstAddr == xxxx or ip.SrcAddr == xxxx) and set delay as 1000ms.

On Linux (Ubuntu), we tested with `tc qdisc` command to control network.
* the command is: `tc qdisc add dev enp0s3 root netem delay 2000ms`

Host is an Azure SQL.

We found consistent results regarding to connection time.


| | default connection settings | MultiSubnetFailover = true and TransparentNetworkIPResolution = false | TransparentNetworkIPResolution = true | TransparentNetworkIPResolution = false |
|--------------------------|--------------------------|--------------------------|--------------------------|--------------------------|
|Old implementation| 14 seconds | 15 seconds | 14 seconds | 11 seconds |
|New implementation| 11 seconds | 15 seconds | 14 seconds | 11 seconds |

