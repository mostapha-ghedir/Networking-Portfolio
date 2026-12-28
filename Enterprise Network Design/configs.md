# Device configurations

Paste each block in the device CLI. Passwords are for this lab simulation only.

## R-ISP

```text
enable
configure terminal
hostname R-ISP
interface g0/0
 ip address 203.0.113.1 255.255.255.248
 no shutdown
interface g0/1
 ip address 8.8.8.1 255.255.255.0
 no shutdown
end
write memory
```

## R-EDGE

```text
enable
configure terminal
hostname R-EDGE
no ip domain-lookup
service password-encryption
service timestamps log datetime msec
enable secret Lab@Enable123
username admin privilege 15 secret Lab@Admin123
ip domain-name company.local
crypto key generate rsa general-keys modulus 2048
ip ssh version 2
banner motd #Authorized Access Only#
access-list 10 permit 192.168.40.0 0.0.0.255
line console 0
 logging synchronous
 login local
line vty 0 4
 login local
 transport input ssh
 access-class 10 in
exit
interface g0/0
 description TO-CORE
 ip address 10.0.0.1 255.255.255.252
 ip nat inside
 no shutdown
interface g0/1
 description TO-ISP
 ip address 203.0.113.2 255.255.255.248
 ip nat outside
 no shutdown
exit
ip route 0.0.0.0 0.0.0.0 203.0.113.1
router ospf 1
 router-id 1.1.1.1
 network 10.0.0.0 0.0.0.3 area 0
 default-information originate
exit
access-list 1 permit 192.168.0.0 0.0.255.255
ip nat inside source list 1 interface g0/1 overload
ip nat inside source static tcp 192.168.60.10 80 203.0.113.2 80
ip access-list extended OUTSIDE-IN
 permit tcp any host 203.0.113.2 eq 80
 permit tcp any host 203.0.113.2 established
 permit icmp any host 203.0.113.2 echo-reply
 deny ip any any
interface g0/1
 ip access-group OUTSIDE-IN in
ntp server 192.168.60.13
logging 192.168.60.13
end
write memory
```

## CORE-SW

```text
enable
configure terminal
hostname CORE-SW
no ip domain-lookup
service password-encryption
service timestamps log datetime msec
enable secret Lab@Enable123
username admin privilege 15 secret Lab@Admin123
ip domain-name company.local
crypto key generate rsa general-keys modulus 2048
ip ssh version 2
banner motd #Authorized Access Only#
access-list 10 permit 192.168.40.0 0.0.0.255
line console 0
 logging synchronous
 login local
line vty 0 15
 login local
 transport input ssh
 access-class 10 in
exit
ip routing
vlan 10
 name ADMIN
vlan 20
 name HR
vlan 30
 name FINANCE
vlan 40
 name IT
vlan 50
 name SALES
vlan 60
 name SERVERS
vlan 70
 name GUEST
vlan 99
 name MGMT
vlan 998
 name NATIVE
vlan 999
 name UNUSED
exit
spanning-tree mode rapid-pvst
spanning-tree vlan 1,10,20,30,40,50,60,70,99,998 root primary
interface range fa0/1-2
 description TO-SW-ADMIN
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 10,70,99,998
 channel-group 1 mode active
interface port-channel 1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 10,70,99,998
interface range fa0/3-4
 description TO-SW-HR
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 20,99,998
 channel-group 2 mode active
interface port-channel 2
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 20,99,998
interface range fa0/5-6
 description TO-SW-FIN
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 30,99,998
 channel-group 3 mode active
interface port-channel 3
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 30,99,998
interface range fa0/7-8
 description TO-SW-IT
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 40,99,998
 channel-group 4 mode active
interface port-channel 4
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 40,99,998
interface range fa0/9-10
 description TO-SW-SALES
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 50,99,998
 channel-group 5 mode active
interface port-channel 5
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 50,99,998
interface range fa0/11-12
 description TO-SW-SRV
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 60,99,998
 channel-group 6 mode active
interface port-channel 6
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 60,99,998
interface g0/1
 description TO-R-EDGE
 no switchport
 ip address 10.0.0.2 255.255.255.252
 no shutdown
interface vlan 10
 ip address 192.168.10.1 255.255.255.0
 no shutdown
interface vlan 20
 ip address 192.168.20.1 255.255.255.0
 no shutdown
interface vlan 30
 ip address 192.168.30.1 255.255.255.0
 no shutdown
interface vlan 40
 ip address 192.168.40.1 255.255.255.0
 no shutdown
interface vlan 50
 ip address 192.168.50.1 255.255.255.0
 no shutdown
interface vlan 60
 ip address 192.168.60.1 255.255.255.0
 no shutdown
interface vlan 70
 ip address 192.168.70.1 255.255.255.0
 no shutdown
interface vlan 99
 ip address 192.168.99.1 255.255.255.0
 no shutdown
interface range fa0/13-24, g0/2
 switchport mode access
 switchport access vlan 999
 shutdown
exit
router ospf 1
 router-id 2.2.2.2
 passive-interface default
 no passive-interface g0/1
 network 10.0.0.0 0.0.0.3 area 0
 network 192.168.0.0 0.0.255.255 area 0
exit
ip dhcp excluded-address 192.168.10.1 192.168.10.20
ip dhcp excluded-address 192.168.20.1 192.168.20.20
ip dhcp excluded-address 192.168.30.1 192.168.30.20
ip dhcp excluded-address 192.168.40.1 192.168.40.20
ip dhcp excluded-address 192.168.50.1 192.168.50.20
ip dhcp excluded-address 192.168.70.1 192.168.70.20
ip dhcp pool ADMIN
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
 dns-server 192.168.60.11
ip dhcp pool HR
 network 192.168.20.0 255.255.255.0
 default-router 192.168.20.1
 dns-server 192.168.60.11
ip dhcp pool FINANCE
 network 192.168.30.0 255.255.255.0
 default-router 192.168.30.1
 dns-server 192.168.60.11
ip dhcp pool IT
 network 192.168.40.0 255.255.255.0
 default-router 192.168.40.1
 dns-server 192.168.60.11
ip dhcp pool SALES
 network 192.168.50.0 255.255.255.0
 default-router 192.168.50.1
 dns-server 192.168.60.11
ip dhcp pool GUEST
 network 192.168.70.0 255.255.255.0
 default-router 192.168.70.1
 dns-server 192.168.60.11
ip access-list extended HR-IN
 permit udp any eq 68 any eq 67
 permit icmp 192.168.20.0 0.0.0.255 host 192.168.20.1
 permit icmp 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255 echo-reply
 permit icmp 192.168.20.0 0.0.0.255 192.168.40.0 0.0.0.255 echo-reply
 permit tcp 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255 established
 permit tcp 192.168.20.0 0.0.0.255 192.168.40.0 0.0.0.255 established
 permit udp 192.168.20.0 0.0.0.255 host 192.168.60.11 eq 53
 permit tcp 192.168.20.0 0.0.0.255 host 192.168.60.10 eq 80
 permit tcp 192.168.20.0 0.0.0.255 host 192.168.60.10 eq 443
 permit tcp 192.168.20.0 0.0.0.255 host 192.168.60.12 eq 25
 permit tcp 192.168.20.0 0.0.0.255 host 192.168.60.12 eq 110
 permit icmp 192.168.20.0 0.0.0.255 192.168.60.0 0.0.0.255
 deny ip any 192.168.0.0 0.0.255.255
 deny ip any 10.0.0.0 0.0.0.255
 permit ip 192.168.20.0 0.0.0.255 any
ip access-list extended FINANCE-IN
 permit udp any eq 68 any eq 67
 permit icmp 192.168.30.0 0.0.0.255 host 192.168.30.1
 permit icmp 192.168.30.0 0.0.0.255 192.168.10.0 0.0.0.255 echo-reply
 permit icmp 192.168.30.0 0.0.0.255 192.168.40.0 0.0.0.255 echo-reply
 permit tcp 192.168.30.0 0.0.0.255 192.168.10.0 0.0.0.255 established
 permit tcp 192.168.30.0 0.0.0.255 192.168.40.0 0.0.0.255 established
 permit udp 192.168.30.0 0.0.0.255 host 192.168.60.11 eq 53
 permit tcp 192.168.30.0 0.0.0.255 host 192.168.60.10 eq 80
 permit tcp 192.168.30.0 0.0.0.255 host 192.168.60.10 eq 443
 permit tcp 192.168.30.0 0.0.0.255 host 192.168.60.12 eq 25
 permit tcp 192.168.30.0 0.0.0.255 host 192.168.60.12 eq 110
 permit icmp 192.168.30.0 0.0.0.255 192.168.60.0 0.0.0.255
 deny ip any 192.168.0.0 0.0.255.255
 deny ip any 10.0.0.0 0.0.0.255
 permit ip 192.168.30.0 0.0.0.255 any
ip access-list extended SALES-IN
 permit udp any eq 68 any eq 67
 permit icmp 192.168.50.0 0.0.0.255 host 192.168.50.1
 permit icmp 192.168.50.0 0.0.0.255 192.168.10.0 0.0.0.255 echo-reply
 permit icmp 192.168.50.0 0.0.0.255 192.168.40.0 0.0.0.255 echo-reply
 permit tcp 192.168.50.0 0.0.0.255 192.168.10.0 0.0.0.255 established
 permit tcp 192.168.50.0 0.0.0.255 192.168.40.0 0.0.0.255 established
 permit udp 192.168.50.0 0.0.0.255 host 192.168.60.11 eq 53
 permit tcp 192.168.50.0 0.0.0.255 host 192.168.60.10 eq 80
 permit tcp 192.168.50.0 0.0.0.255 host 192.168.60.10 eq 443
 permit tcp 192.168.50.0 0.0.0.255 host 192.168.60.12 eq 25
 permit tcp 192.168.50.0 0.0.0.255 host 192.168.60.12 eq 110
 permit icmp 192.168.50.0 0.0.0.255 192.168.60.0 0.0.0.255
 deny ip any 192.168.0.0 0.0.255.255
 deny ip any 10.0.0.0 0.0.0.255
 permit ip 192.168.50.0 0.0.0.255 any
ip access-list extended GUEST-IN
 permit udp any eq 68 any eq 67
 permit udp 192.168.70.0 0.0.0.255 host 192.168.60.11 eq 53
 deny ip any 192.168.0.0 0.0.255.255
 deny ip any 10.0.0.0 0.0.0.255
 permit ip 192.168.70.0 0.0.0.255 any
ip access-list extended ADMIN-IN
 permit udp any eq 68 any eq 67
 deny ip any 192.168.99.0 0.0.0.255
 deny ip any 10.0.0.0 0.0.0.255
 permit ip 192.168.10.0 0.0.0.255 any
interface vlan 10
 ip access-group ADMIN-IN in
interface vlan 20
 ip access-group HR-IN in
interface vlan 30
 ip access-group FINANCE-IN in
interface vlan 50
 ip access-group SALES-IN in
interface vlan 70
 ip access-group GUEST-IN in
ntp server 192.168.60.13
logging 192.168.60.13
end
write memory
```

## SW-ADMIN

```text
enable
configure terminal
hostname SW-ADMIN
no ip domain-lookup
service password-encryption
service timestamps log datetime msec
enable secret Lab@Enable123
username admin privilege 15 secret Lab@Admin123
ip domain-name company.local
crypto key generate rsa general-keys modulus 2048
ip ssh version 2
banner motd #Authorized Access Only#
access-list 10 permit 192.168.40.0 0.0.0.255
line console 0
 logging synchronous
 login local
line vty 0 15
 login local
 transport input ssh
 access-class 10 in
exit
vlan 10
 name ADMIN
vlan 70
 name GUEST
vlan 99
 name MGMT
vlan 998
 name NATIVE
vlan 999
 name UNUSED
exit
spanning-tree mode rapid-pvst
interface range fa0/23-24
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 10,70,99,998
 channel-group 1 mode active
interface port-channel 1
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 10,70,99,998
interface range fa0/1-10
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 spanning-tree bpduguard enable
interface fa0/20
 description ACCESS-POINT
 switchport mode access
 switchport access vlan 70
 spanning-tree portfast
 spanning-tree bpduguard enable
interface range fa0/11-19, fa0/21-22, g0/1-2
 switchport mode access
 switchport access vlan 999
 shutdown
interface vlan 99
 ip address 192.168.99.11 255.255.255.0
 no shutdown
exit
ip default-gateway 192.168.99.1
ip dhcp snooping
ip dhcp snooping vlan 10,70
no ip dhcp snooping information option
interface range fa0/23-24
 ip dhcp snooping trust
 ip arp inspection trust
interface port-channel 1
 ip dhcp snooping trust
 ip arp inspection trust
interface range fa0/1-10
 switchport port-security
 switchport port-security maximum 2
 switchport port-security mac-address sticky
 switchport port-security violation restrict
 ip dhcp snooping limit rate 15
exit
ip arp inspection vlan 10,70
ntp server 192.168.60.13
logging 192.168.60.13
end
write memory
```

## SW-HR

```text
enable
configure terminal
hostname SW-HR
no ip domain-lookup
service password-encryption
service timestamps log datetime msec
enable secret Lab@Enable123
username admin privilege 15 secret Lab@Admin123
ip domain-name company.local
crypto key generate rsa general-keys modulus 2048
ip ssh version 2
banner motd #Authorized Access Only#
access-list 10 permit 192.168.40.0 0.0.0.255
line console 0
 logging synchronous
 login local
line vty 0 15
 login local
 transport input ssh
 access-class 10 in
exit
vlan 20
 name HR
vlan 99
 name MGMT
vlan 998
 name NATIVE
vlan 999
 name UNUSED
exit
spanning-tree mode rapid-pvst
interface range fa0/23-24
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 20,99,998
 channel-group 2 mode active
interface port-channel 2
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 20,99,998
interface range fa0/1-10
 switchport mode access
 switchport access vlan 20
 spanning-tree portfast
 spanning-tree bpduguard enable
interface range fa0/11-22, g0/1-2
 switchport mode access
 switchport access vlan 999
 shutdown
interface vlan 99
 ip address 192.168.99.12 255.255.255.0
 no shutdown
exit
ip default-gateway 192.168.99.1
ip dhcp snooping
ip dhcp snooping vlan 20
no ip dhcp snooping information option
interface range fa0/23-24
 ip dhcp snooping trust
 ip arp inspection trust
interface port-channel 2
 ip dhcp snooping trust
 ip arp inspection trust
interface range fa0/1-10
 switchport port-security
 switchport port-security maximum 2
 switchport port-security mac-address sticky
 switchport port-security violation restrict
 ip dhcp snooping limit rate 15
exit
ip arp inspection vlan 20
ntp server 192.168.60.13
logging 192.168.60.13
end
write memory
```

## SW-FIN

```text
enable
configure terminal
hostname SW-FIN
no ip domain-lookup
service password-encryption
service timestamps log datetime msec
enable secret Lab@Enable123
username admin privilege 15 secret Lab@Admin123
ip domain-name company.local
crypto key generate rsa general-keys modulus 2048
ip ssh version 2
banner motd #Authorized Access Only#
access-list 10 permit 192.168.40.0 0.0.0.255
line console 0
 logging synchronous
 login local
line vty 0 15
 login local
 transport input ssh
 access-class 10 in
exit
vlan 30
 name FINANCE
vlan 99
 name MGMT
vlan 998
 name NATIVE
vlan 999
 name UNUSED
exit
spanning-tree mode rapid-pvst
interface range fa0/23-24
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 30,99,998
 channel-group 3 mode active
interface port-channel 3
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 30,99,998
interface range fa0/1-10
 switchport mode access
 switchport access vlan 30
 spanning-tree portfast
 spanning-tree bpduguard enable
interface range fa0/11-22, g0/1-2
 switchport mode access
 switchport access vlan 999
 shutdown
interface vlan 99
 ip address 192.168.99.13 255.255.255.0
 no shutdown
exit
ip default-gateway 192.168.99.1
ip dhcp snooping
ip dhcp snooping vlan 30
no ip dhcp snooping information option
interface range fa0/23-24
 ip dhcp snooping trust
 ip arp inspection trust
interface port-channel 3
 ip dhcp snooping trust
 ip arp inspection trust
interface range fa0/1-10
 switchport port-security
 switchport port-security maximum 2
 switchport port-security mac-address sticky
 switchport port-security violation restrict
 ip dhcp snooping limit rate 15
exit
ip arp inspection vlan 30
ntp server 192.168.60.13
logging 192.168.60.13
end
write memory
```

## SW-IT

```text
enable
configure terminal
hostname SW-IT
no ip domain-lookup
service password-encryption
service timestamps log datetime msec
enable secret Lab@Enable123
username admin privilege 15 secret Lab@Admin123
ip domain-name company.local
crypto key generate rsa general-keys modulus 2048
ip ssh version 2
banner motd #Authorized Access Only#
access-list 10 permit 192.168.40.0 0.0.0.255
line console 0
 logging synchronous
 login local
line vty 0 15
 login local
 transport input ssh
 access-class 10 in
exit
vlan 40
 name IT
vlan 99
 name MGMT
vlan 998
 name NATIVE
vlan 999
 name UNUSED
exit
spanning-tree mode rapid-pvst
interface range fa0/23-24
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 40,99,998
 channel-group 4 mode active
interface port-channel 4
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 40,99,998
interface range fa0/1-10
 switchport mode access
 switchport access vlan 40
 spanning-tree portfast
 spanning-tree bpduguard enable
interface range fa0/11-22, g0/1-2
 switchport mode access
 switchport access vlan 999
 shutdown
interface vlan 99
 ip address 192.168.99.14 255.255.255.0
 no shutdown
exit
ip default-gateway 192.168.99.1
ip dhcp snooping
ip dhcp snooping vlan 40
no ip dhcp snooping information option
interface range fa0/23-24
 ip dhcp snooping trust
 ip arp inspection trust
interface port-channel 4
 ip dhcp snooping trust
 ip arp inspection trust
interface range fa0/1-10
 switchport port-security
 switchport port-security maximum 2
 switchport port-security mac-address sticky
 switchport port-security violation restrict
 ip dhcp snooping limit rate 15
exit
ip arp inspection vlan 40
ntp server 192.168.60.13
logging 192.168.60.13
end
write memory
```

## SW-SALES

```text
enable
configure terminal
hostname SW-SALES
no ip domain-lookup
service password-encryption
service timestamps log datetime msec
enable secret Lab@Enable123
username admin privilege 15 secret Lab@Admin123
ip domain-name company.local
crypto key generate rsa general-keys modulus 2048
ip ssh version 2
banner motd #Authorized Access Only#
access-list 10 permit 192.168.40.0 0.0.0.255
line console 0
 logging synchronous
 login local
line vty 0 15
 login local
 transport input ssh
 access-class 10 in
exit
vlan 50
 name SALES
vlan 99
 name MGMT
vlan 998
 name NATIVE
vlan 999
 name UNUSED
exit
spanning-tree mode rapid-pvst
interface range fa0/23-24
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 50,99,998
 channel-group 5 mode active
interface port-channel 5
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 50,99,998
interface range fa0/1-10
 switchport mode access
 switchport access vlan 50
 spanning-tree portfast
 spanning-tree bpduguard enable
interface fa0/20
 description ACCESS-POINT
 switchport mode access
 switchport access vlan 50
 spanning-tree portfast
 spanning-tree bpduguard enable
interface range fa0/11-19, fa0/21-22, g0/1-2
 switchport mode access
 switchport access vlan 999
 shutdown
interface vlan 99
 ip address 192.168.99.15 255.255.255.0
 no shutdown
exit
ip default-gateway 192.168.99.1
ip dhcp snooping
ip dhcp snooping vlan 50
no ip dhcp snooping information option
interface range fa0/23-24
 ip dhcp snooping trust
 ip arp inspection trust
interface port-channel 5
 ip dhcp snooping trust
 ip arp inspection trust
interface range fa0/1-10
 switchport port-security
 switchport port-security maximum 2
 switchport port-security mac-address sticky
 switchport port-security violation restrict
 ip dhcp snooping limit rate 15
exit
ip arp inspection vlan 50
ntp server 192.168.60.13
logging 192.168.60.13
end
write memory
```

## SW-SRV

```text
enable
configure terminal
hostname SW-SRV
no ip domain-lookup
service password-encryption
service timestamps log datetime msec
enable secret Lab@Enable123
username admin privilege 15 secret Lab@Admin123
ip domain-name company.local
crypto key generate rsa general-keys modulus 2048
ip ssh version 2
banner motd #Authorized Access Only#
access-list 10 permit 192.168.40.0 0.0.0.255
line console 0
 logging synchronous
 login local
line vty 0 15
 login local
 transport input ssh
 access-class 10 in
exit
vlan 60
 name SERVERS
vlan 99
 name MGMT
vlan 998
 name NATIVE
vlan 999
 name UNUSED
exit
spanning-tree mode rapid-pvst
interface range fa0/23-24
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 60,99,998
 channel-group 6 mode active
interface port-channel 6
 switchport mode trunk
 switchport trunk native vlan 998
 switchport trunk allowed vlan 60,99,998
interface range fa0/1-4
 switchport mode access
 switchport access vlan 60
 spanning-tree portfast
 spanning-tree bpduguard enable
interface range fa0/5-22, g0/1-2
 switchport mode access
 switchport access vlan 999
 shutdown
interface vlan 99
 ip address 192.168.99.16 255.255.255.0
 no shutdown
exit
ip default-gateway 192.168.99.1
ntp server 192.168.60.13
logging 192.168.60.13
end
write memory
```
