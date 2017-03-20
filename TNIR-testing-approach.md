On Windows, we tested with a software called [clumsy](https://jagt.github.io/clumsy/) to control network.
* set lag base on the IP address of the host (ip.DstAddr == xxxx or ip.SrcAddr == xxxx) and set delay as 1000ms.

On Linux (Ubuntu), we tested with `tc qdisc` command to control network.
* the command is: `tc qdisc add dev enp0s3 root netem delay 2000ms`

The host that we used for testing is an Azure SQL.

## Test Data
We found consistent results regarding to connection time.

| | default connection settings | MultiSubnetFailover = true and TransparentNetworkIPResolution = false | TransparentNetworkIPResolution = true | TransparentNetworkIPResolution = false |
|--------------------------|--------------------------|--------------------------|--------------------------|--------------------------|
|Old implementation| 14 seconds | 15 seconds | 14 seconds | 11 seconds |
|New implementation| 11 seconds | 15 seconds | 14 seconds | 11 seconds |

| | set delay to 1100ms | set delay to 1150ms | set delay to 1200ms |
|--------------------------|--------------------------|--------------------------|--------------------------|
|Old implementation| success | fail at SSL handshake | fail at SSL handshake |
|New implementation| success | success | fail at SSL handshake |

## Summary
* With new implementation, the connection is faster with default connection settings.
* The new implementation does not improve connection success rate on high latency network very well for JDBC, since it may fail at SSL handshake within high latency network.