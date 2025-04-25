### Description of Test:

DHCP1 and DHCP2 should provide DHCP services to your LAN. They should also be redundant. Turn off DHCP1 or 2 and ipconfig/release and /renew from W1


***

### Test:

1. Power off DHCP1 _**or**_ DHCP2

                `shutdown -h now`

2. From W1 -

               `ipconfig /release`

               `ipconfig /renew`


***

### Video:

