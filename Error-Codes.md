# Error codes
## Separated based on app

### General
Code | Key | Description
-- | -- | --
0x1F01 | UNKNOWN | Unknown error. (Shown when no mapping is found.)
0x1101 | CONNECT_FAILED | Generic connection failure.
0x1201 | ADDR_INVALID | Provided Bluetooth address is invalid.
0x1202 | ADDR_EMPTY | No Bluetooth address was provided.
0x1003 | NO_DEVICES_FOUND | No devices were found during scan.

### Windows / WinSock Mappings
Code | WSA # | Meaning
-- | -- | --
0x1310 | 10044 | Invalid socket type (WSAESOCKTNOSUPPORT)
0x1311 | 10047 | Address family not supported (WSAEAFNOSUPPORT)
0x1312 | 10043 | Protocol not supported (WSAEPROTONOSUPPORT)
0x1313 | 10049 | Address not available (WSAEADDRNOTAVAIL)
0x1314 | 10013 | Permission denied / access denied (WSAEACCES)
0x1315 | 10060 | Connection timed out (WSAETIMEDOUT)
0x1316 | 10061 | Connection refused (WSAECONNREFUSED)
0x1317 | 10051 | Network unreachable (WSAENETUNREACH)
0x1318 | 10065 | Host unreachable (WSAEHOSTUNREACH)

