# Site-to-Site IPsec VPN Lab (Cisco Packet Tracer)

แล็บสร้างอุโมงค์ **Site-to-Site IPsec VPN** ระหว่างสำนักงานใหญ่ (`R-HQ`) และสาขา (`R-Branch`) ผ่านเราเตอร์ผู้ให้บริการ (`R-ISP`) พร้อม **DHCP** ที่แต่ละไซต์ และ **NAT Exemption** เพื่อไม่ให้ทราฟฟิกที่ต้องเข้ารหัสถูกแปลงที่อยู่ด้วย NAT

> แล็บนี้ต่อยอดจากข้อเสนอแนะของ [CCNA Enterprise VLAN, DHCP, NAT & ACL Lab](https://github.com/dunyanancho-design/ccna-enterprise-vlan-dhcp-nat-acl-lab) ที่ระบุว่า ในระบบงานจริงไม่ควรเปิดพอร์ตภายในสู่อินเทอร์เน็ตโดยตรง แต่ควรเชื่อมต่อผ่าน VPN

---

## 1. ผังเครือข่ายและตารางที่อยู่ IP

```mermaid
flowchart LR
    PC0["PC0<br/>DHCP"] --- SW0["Switch0"] --- HQ["R-HQ<br/>Gi0/1: 192.168.10.1/24<br/>Gi0/0: 203.0.113.2/30"]
    HQ ---|"203.0.113.0/30"| ISP["R-ISP<br/>203.0.113.1<br/>198.51.100.1"]
    ISP ---|"198.51.100.0/30"| BR["R-Branch<br/>Gi0/0: 198.51.100.2/30<br/>Gi0/1: 192.168.20.1/24"]
    BR --- SW1["Switch1"] --- PC1["PC1<br/>DHCP"]
    HQ -. "IPsec Tunnel (ESP)" .- BR
```

| อุปกรณ์ | อินเทอร์เฟซ | IP / Prefix | บทบาท |
|---|---|---|---|
| R-HQ | `Gi0/0` | `203.0.113.2/30` | WAN ไป R-ISP, `ip nat outside`, ผูก `crypto map VPN-MAP` |
| R-HQ | `Gi0/1` | `192.168.10.1/24` | Gateway LAN-HQ, `ip nat inside` |
| R-ISP | `Gi0/0` | `203.0.113.1/30` | ลิงก์ไป R-HQ |
| R-ISP | `Gi0/1` | `198.51.100.1/30` | ลิงก์ไป R-Branch |
| R-Branch | `Gi0/0` | `198.51.100.2/30` | WAN ไป R-ISP, `ip nat outside`, ผูก `crypto map VPN-MAP` |
| R-Branch | `Gi0/1` | `192.168.20.1/24` | Gateway LAN-Branch, `ip nat inside` |
| PC0 / PC1 | `Fa0` | DHCP (`192.168.10.x` / `192.168.20.x`) | เครื่องลูกข่าย (DHCP ไม่แจก `.1–.9`) |

**หมายเหตุ:** R-ISP **ไม่มี** เส้นทางไปยังเครือข่ายภายใน `192.168.x.x` เลย (รู้เฉพาะ WAN สองวง) ดังนั้นถ้า PC0 ping ถึง PC1 ได้ แปลว่าทราฟฟิกวิ่งผ่านอุโมงค์จริง

---

## 2. พารามิเตอร์ VPN

| รายการ | ค่า |
|---|---|
| IKE Phase 1 | `crypto isakmp policy 10`: AES, Pre-Shared Key, DH Group 2 |
| Pre-Shared Key | กำหนดในไฟล์คอนฟิก (ค่าสำหรับแล็บเท่านั้น ห้ามนำไปใช้จริง) |
| IPsec Phase 2 | Transform Set `TS-AES` = `esp-aes esp-sha-hmac` |
| Crypto Map | `VPN-MAP 10 ipsec-isakmp` ผูกที่ `Gi0/0` ของ R-HQ และ R-Branch |
| Interesting Traffic | ACL `VPN-TRAFFIC` (`192.168.10.0/24` ⇄ `192.168.20.0/24`) ต้องเป็นกระจกกันทั้งสองฝั่ง |
| NAT Exemption | ACL `NAT-EXEMPT`: `deny` ทราฟฟิกข้ามไซต์ก่อน แล้ว `permit` ที่เหลือ ใช้กับ `ip nat inside source list NAT-EXEMPT interface Gi0/0 overload` |

**ทำไมต้อง NAT Exemption:** ถ้าไม่ยกเว้น ทราฟฟิกจาก `192.168.10.x` ไป `192.168.20.x` จะถูกแปลงเป็น `203.0.113.2` ก่อนถึงขั้นตอนเข้ารหัส ทำให้ไม่ตรงกับ `VPN-TRAFFIC` และไม่เข้าอุโมงค์

---

## 3. วิธีทำแล็บ

1. เปิดไฟล์ `packet tracer/Site-to-Site IPsec VPN.pkt` หรือสร้างผังตามหัวข้อ 1
2. วางคำสั่งจากโฟลเดอร์ `configs/` ในโหมด privileged ตามลำดับ `R-ISP` → `R-HQ` → `R-Branch`
3. ตั้ง PC0 และ PC1 เป็น DHCP
4. ทดสอบตามหัวข้อ 4

---

## 4. การทดสอบและผลที่ควรเห็น

| ขั้นตอน | คำสั่ง / การกระทำ | ผลที่ควรเห็น |
|---|---|---|
| 1. DHCP | `ipconfig` บน PC0 / PC1 | PC0 ได้ `192.168.10.10` และ PC1 ได้ `192.168.20.10` (gateway `.1`) |
| 2. เส้นทาง | `show ip route` บน R-HQ / R-Branch | มี default route `0.0.0.0/0` ชี้ไป R-ISP |
| 3. สร้างอุโมงค์ | `ping` PC0 → PC1 | แพ็กเก็ตแรก ๆ อาจ timed out ระหว่างเจรจา IKE หลังจากนั้นตอบกลับ TTL ประมาณ 126 |
| 4. Phase 1 | `show crypto isakmp sa` | สถานะ `QM_IDLE` / `ACTIVE` |
| 5. Phase 2 | `show crypto ipsec sa` | ตัวนับ `pkts encaps` และ `pkts decaps` มากกว่า 0 และเพิ่มขึ้นตามการ ping |
| 6. NAT Exemption | `show ip nat translations` | ไม่มีรายการแปลงของทราฟฟิกข้ามไซต์ |
| 7. ทดสอบเชิงลบ | ถอดคำสั่ง `crypto map VPN-MAP` ออกจาก `Gi0/0` ชั่วคราว แล้ว ping อีกครั้ง | ping ไม่ผ่าน เพราะ R-ISP ไม่มีเส้นทางไป `192.168.x.x` แล้วใส่คำสั่งกลับ |

**TTL = 126 มาจากไหน:** ค่าเริ่มต้นของ PC คือ 128 ลดลง 1 ที่ R-HQ และอีก 1 ที่ R-Branch เท่านั้น เพราะแพ็กเก็ตถูกห่อด้วย ESP ในอุโมงค์ จึงไม่ถูกลด TTL ที่ฮอปของ R-ISP

> **ภาพหลักฐาน:** ควรถ่ายภาพหน้าจอผลคำสั่งข้างต้น (อย่างน้อยข้อ 1, 3, 4, 5) เก็บไว้ในโฟลเดอร์ `docs/images/` และอ้างอิงในเอกสารนี้

---

## 5. การแก้ปัญหา (ตรวจตามลำดับนี้)

| อาการ | ตรวจอะไร | คำสั่ง |
|---|---|---|
| `MM_NO_STATE` หรือไม่มี SA | Peer ติดต่อกันได้ไหม | `ping 198.51.100.2` จาก R-HQ (และกลับกัน) |
| | Policy และ Key ตรงกันทั้งสองฝั่งไหม | `show crypto isakmp policy`, `show running-config \| include crypto isakmp key` |
| | ผูก Crypto Map ที่ `Gi0/0` แล้วหรือยัง | `show crypto map` |
| Phase 1 ขึ้น แต่ Phase 2 ไม่ขึ้น | Transform Set ตรงกันไหม | `show crypto ipsec transform-set` |
| | ACL `VPN-TRAFFIC` เป็นกระจกกันไหม | `show access-lists VPN-TRAFFIC` |
| SA ขึ้น แต่ ping ไม่ผ่าน | NAT Exemption ถูกลำดับไหม (`deny` ต้องมาก่อน `permit`) | `show access-lists NAT-EXEMPT` |
| | มี default route ชี้ไป R-ISP ไหม | `show ip route` |
| SA ค้างหลังแก้คอนฟิก | ในตัวจำลองอาจต้องล้าง SA | `clear crypto sa` หรือ `write memory` แล้ว `reload` |

บนอุปกรณ์จริง ใช้ `debug crypto isakmp` และ `debug crypto ipsec` ดูขั้นตอนการเจรจา (ใช้ด้วยความระมัดระวังบนเราเตอร์ที่ใช้งานจริง)

---

## 6. ข้อควรระวังด้านความปลอดภัย

- **Pre-Shared Key** ในไฟล์คอนฟิกเป็นค่าสำหรับแล็บ ในงานจริงต้องตั้งให้ยาวและสุ่ม เก็บแบบเข้ารหัส และไม่เผยแพร่ใน Repository
- **พารามิเตอร์ที่ใช้ (AES, SHA-1, DH Group 2)** เป็นระดับที่ Packet Tracer รองรับและพบในข้อสอบ CCNA แต่ในปัจจุบันถือว่าอ่อน งานจริงควรใช้ AES-256, SHA-256 ขึ้นไป, DH Group 14 ขึ้นไป หรือ IKEv2
- ยังไม่ได้ตั้ง `enable secret`, รหัสผ่าน VTY และ SSH บนเราเตอร์ในแล็บ ควรเพิ่มในระบบจริง

---

## 7. โครงสร้างไฟล์

```text
site_to_site_ipsec_vpn_lab/
├── README.md
├── packet tracer/
│   └── Site-to-Site IPsec VPN.pkt
├── configs/
│   ├── r_hq_configuration_commands.txt
│   ├── r_branch_configuration_commands.txt
│   └── r_isp_configuration_commands.txt
└── docs/
    └── Site-to-Site IPsec VPN Lab Guide.pdf
```

เอกสารฉบับเต็ม (ภาษาไทย): [`docs/Site-to-Site IPsec VPN Lab Guide.pdf`](docs/Site-to-Site%20IPsec%20VPN%20Lab%20Guide.pdf)
