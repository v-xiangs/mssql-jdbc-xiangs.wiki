Since 6.1.2, the Microsoft JDBC Driver for SQL Server starts to support socket timeout setting on connection.

There are two ways to setup socket timeout:
 * connection URL ``
 * SQLServerDataSource object `SQLServerDataSource#setSocketTimeout(int)`

| Property | Type| Default | Description |
| ------ | ------ | ------ | ----- |
|  socketTimeout | int | 0 | connection is closed and SocketTimeoutException is thrown when a timeout is occurred on a socket read or accept. The default value is 0, which means infinite timeout. |