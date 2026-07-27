# Financial Institution Enterprise Network

Mô phỏng thiết kế và triển khai hệ thống mạng doanh nghiệp cho **Jubilee Financial Services Ltd (JFSL)** bằng Cisco Packet Tracer.

Dự án được xây dựng dựa trên mô hình mạng doanh nghiệp thực tế với các yêu cầu về phân tầng mạng, dự phòng, bảo mật và kết nối WAN giữa Trụ sở chính (HQ) và Trung tâm dữ liệu (Server Site).

---

## Network Topology

![Topology](images/topology.png)

---

## Project Overview

JFSL là công ty cung cấp dịch vụ tài chính tại Nairobi (Kenya). Trụ sở chính gồm 5 phòng ban:

- Human Resource
- Customer Service
- Marketing
- Legal Management
- Information Technology

Toàn bộ hệ thống được chia thành các VLAN riêng biệt, kết nối đến Server Site thông qua WAN và được bảo vệ bằng IPsec VPN.

---

## Network Architecture

```
Internet
        |
   Dual ISP
        |
   Edge Router
        |
 Core Layer (L3 Switch)
      /       \
Distribution Distribution
      |         |
 Access Switches
      |
 End Devices
```

---

## Features

- Hierarchical Network Design
- Dual ISP Connectivity
- OSPF Dynamic Routing
- Inter-VLAN Routing
- VLAN & Voice VLAN
- DHCP Server
- DNS Server
- Web Server
- Email Server
- NAT Overload (PAT)
- Site-to-Site IPsec VPN
- SSH Management
- ACL Security
- Port Security
- VoIP
- Wireless Access

---

## VLAN Plan

| VLAN | Department |
|------|------------|
|10|HR|
|20|Customer Service|
|30|Marketing|
|40|Legal|
|50|IT|
|120|Voice|

---

## IP Addressing

| Network | Address |
|---------|---------|
|Data|192.168.20.0/24|
|Voice|10.10.10.0/24|
|Public|190.200.100.0/24|

---

## Routing

- OSPF Area 0
- Inter-VLAN Routing
- Static Default Route
- Route Advertisement

---

## Security

- SSH
- Standard ACL
- Extended ACL
- PAT
- Site-to-Site IPsec VPN
- Port Security

---

## Services

- DHCP
- DNS
- HTTP
- Email
- VoIP
- Wireless

---

## Testing & Verification

### 1. DHCP

Máy tính nhận địa chỉ IP động từ DHCP Server.

**Kết quả**

![DHCP](images/dhcp.png)

---

### 2. Inter-VLAN Routing

Kiểm tra khả năng giao tiếp giữa các VLAN bằng lệnh `ping`.

**Kết quả**

![Inter-VLAN](images/inter-vlan.png)

---

### 3. OSPF Neighbor

Kiểm tra trạng thái láng giềng OSPF.

```bash
show ip ospf neighbor
```

**Kết quả**

![OSPF](images/ospf-neighbor.png)

---

### 4. Routing Table

Kiểm tra bảng định tuyến.

```bash
show ip route
```

**Kết quả**

![Routing](images/routing-table.png)

---


### 5. Access Control List (ACL)

Kiểm tra VLAN không được phép truy cập SSH.

**Kết quả**

![ACL](images/acl.png)

---

### 6. NAT / PAT

Kiểm tra bảng NAT.

```bash
show ip nat translations
```

**Kết quả**

![NAT](images/nat.png)

---

### 7. Site-to-Site IPsec VPN

Kiểm tra trạng thái VPN.

```bash
show crypto isakmp sa
show crypto ipsec sa
```

**Kết quả**

![VPN](images/vpn.png)

---

### 8. VoIP

Thực hiện cuộc gọi giữa hai IP Phone.

**Kết quả**

![VoIP](images/voip.png)

---

### 9. Wireless

Laptop kết nối Access Point và nhận IP.

**Kết quả**

![Wireless](images/wifi.png)

---

### 10. Port Security

Kết nối thiết bị không hợp lệ vào cổng đã cấu hình Port Security.

**Kết quả**

![Port Security](images/port-security.png)
---

## Verification Commands

Các lệnh được sử dụng để xác minh cấu hình.

### OSPF

```bash
show ip ospf neighbor
show ip route
```

### NAT

```bash
show ip nat translations
show ip nat statistics
```

### VPN

```bash
show crypto isakmp sa
show crypto ipsec sa
```

### ACL

```bash
show access-lists
```

### SSH

```bash
show ip ssh
show users
```

### VLAN

```bash
show vlan brief
show interfaces trunk
```

### DHCP

```bash
show ip dhcp binding
show ip dhcp pool
```

### Port Security

```bash
show port-security
show port-security interface fa0/1
```

### VoIP

```bash
show ephone registered
show telephony-service
```

---

## Software

- Cisco Packet Tracer

---

## Author

Nguyễn Anh Quân