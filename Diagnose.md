## Show HTTP(S) traffic going over the GRE tunnel 

``` bash
diagnose sniffer packet toNetsweeper 'port 443 or 80'
```
## Show Radius accounting packets going to Netsweeper 

``` bash
diagnose sniffer packet wan2 'host 185.222.115.101 and port 1813'
```
## Show Radius accounting packets

``` bash
diagnose sniffer packet internal 'port 1813 and udp'
```

## Diagnose - IPSEC VPN 

``` bash
diagnose vpn ike log-filter clear
diagnose vpn ike log-filter dst-addr4 xxx.xxx.xxx.xxx
diagnose debug console timestamp enable
diagnose debug application ike -1
diagnose debug enable
```