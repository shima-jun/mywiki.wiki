# Network
## 要件
- OSPF
- RIP
- OSPF認証
- static、default root

![](https://user-images.githubusercontent.com/85203970/122326168-d0b3f300-cf66-11eb-8641-82c945d51630.jpg)

### R1設定
```

interface Loopback0
 ip address 1.1.1.1 255.255.255.255
!
interface Ethernet0/0
 ip address 192.168.1.254 255.255.255.0
!
interface Ethernet0/1
 ip address 192.168.2.1 255.255.255.252
!
interface Ethernet0/2
 ip address 192.168.3.1 255.255.255.252
!
interface Ethernet0/3
 no ip address
 shutdown
!
router ospf 1
 router-id 1.1.1.1
 passive-interface Ethernet0/0
 network 192.168.1.0 0.0.0.255 area 0
 network 192.168.2.0 0.0.0.3 area 0
 network 192.168.3.0 0.0.0.3 area 0
```

### R2設定
```

interface Loopback0
 ip address 2.2.2.2 255.255.255.255
!
interface Ethernet0/0
 ip address 192.168.2.2 255.255.255.252
!
interface Ethernet0/1
 ip address 192.168.5.1 255.255.255.252
!
interface Ethernet0/2
 no ip address
 shutdown
!
interface Ethernet0/3
 no ip address
 shutdown
!
router ospf 1
 router-id 2.2.2.2
 network 192.168.2.0 0.0.0.3 area 0
 network 192.168.5.0 0.0.0.3 area 0
```

### R3設定
```

interface Loopback0
 ip address 3.3.3.3 255.255.255.255
!
interface Ethernet0/0
 ip address 192.168.3.2 255.255.255.252
!
interface Ethernet0/1
 ip address 192.168.4.1 255.255.255.252
!
interface Ethernet0/2
 no ip address
 shutdown
!
interface Ethernet0/3
 no ip address
 shutdown
!
router ospf 1
 router-id 3.3.3.3
 network 192.168.3.0 0.0.0.3 area 0
 network 192.168.4.0 0.0.0.3 area 0
```

### R4設定
```

interface Loopback0
 ip address 4.4.4.4 255.255.255.255
!
interface Ethernet0/0
 ip address 192.168.4.2 255.255.255.252
!
interface Ethernet0/1
 ip address 192.168.6.1 255.255.255.252
!
interface Ethernet0/2
 ip address 192.168.8.1 255.255.255.248
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 Password
 ip ospf 1 area 0
!
interface Ethernet0/3
 no ip address
 shutdown
!
router ospf 1
 router-id 4.4.4.4
 redistribute rip metric 5 subnets
 network 192.168.4.0 0.0.0.3 area 0
 network 192.168.6.0 0.0.0.3 area 0
!
router rip
 version 2
 redistribute ospf 1 metric 1
 network 192.168.8.0
 no auto-summary
```

### R5設定
```

interface Loopback0
 ip address 5.5.5.5 255.255.255.255
!
interface Ethernet0/0
 ip address 192.168.5.2 255.255.255.252
!
interface Ethernet0/1
 ip address 192.168.6.2 255.255.255.252
!
interface Ethernet0/2
 ip address 192.168.7.253 255.255.255.0
!
interface Ethernet0/3
 no ip address
 shutdown
!
router ospf 1
 router-id 5.5.5.5
 passive-interface Ethernet0/2
 network 192.168.5.0 0.0.0.3 area 0
 network 192.168.6.0 0.0.0.3 area 0
 network 192.168.7.0 0.0.0.255 area 0
```

### R6設定
```
interface Ethernet0/0
 ip address 192.168.8.2 255.255.255.248
!
interface Ethernet0/1
 ip address 172.16.10.1 255.255.255.0
!
interface Ethernet0/2
 ip address 172.16.9.1 255.255.255.0
 shutdown
!
interface Ethernet0/3
 no ip address

interface Loopback0
 ip address 7.7.7.7 255.255.255.255
!
interface Ethernet0/0
 ip address 192.168.8.3 255.255.255.248
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 Password
!
interface Ethernet0/1
 ip address 192.168.8.129 255.255.255.252
!
interface Ethernet0/2
 ip address 172.16.11.1 255.255.255.0
!
interface Ethernet0/3
 no ip address
 shutdown
!
router ospf 1
 router-id 7.7.7.7
 redistribute static subnets
 passive-interface Ethernet0/1
 network 172.16.11.0 0.0.0.255 area 0
 network 192.168.8.0 0.0.0.7 area 0
!
ip forward-protocol nd
!
!
no ip http server
no ip http secure-server
ip route 172.16.12.2 255.255.255.255 192.168.8.130

 shutdown
!
router rip
 version 2
 network 172.16.0.0
 network 192.168.8.0
 no auto-summary
```

### R7設定
```

interface Loopback0
 ip address 7.7.7.7 255.255.255.255
!
interface Ethernet0/0
 ip address 192.168.8.3 255.255.255.248
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 Password
!
interface Ethernet0/1
 ip address 192.168.8.129 255.255.255.252
!
interface Ethernet0/2
 ip address 172.16.11.1 255.255.255.0
!
interface Ethernet0/3
 no ip address
 shutdown
!
router ospf 1
 router-id 7.7.7.7
 redistribute static subnets
 passive-interface Ethernet0/1
 network 172.16.11.0 0.0.0.255 area 0
 network 192.168.8.0 0.0.0.7 area 0
!
ip forward-protocol nd
!
!
no ip http server
no ip http secure-server
ip route 172.16.12.2 255.255.255.255 192.168.8.130
```

### R8設定
```

interface Ethernet0/0
 ip address 192.168.8.130 255.255.255.252
!
interface Ethernet0/1
 ip address 172.16.12.1 255.255.255.0
!
interface Ethernet0/2
 no ip address
 shutdown
!
interface Ethernet0/3
 no ip address
 shutdown
!
ip forward-protocol nd
!
!
no ip http server
no ip http secure-server
ip route 0.0.0.0 0.0.0.0 192.168.8.129
```
