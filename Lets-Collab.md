# 🤝 Let’s Collab: 

> **จุดประสงค์:** ทดลองให้สมาชิกในกลุ่มแต่ละคนมีบัญชีผู้ใช้ของตัวเองบนเครื่อง Linux เครื่องเดียวกัน แล้วล็อกอินผ่าน SSH เข้ามาพร้อมกันจากคนละเครื่อง เพื่อดูว่าระบบแยกผู้ใช้และแยกเซสชันกันอย่างไร

---

## 🖥️ ข้อมูลของ Server

| หัวข้อ | รายละเอียด |
| ------ | ---------- |
| **ซอฟต์แวร์จำลองเครื่อง** | VirtualBox |
| **ระบบปฏิบัติการ** | CentOS |
| **โหมดเครือข่าย** | Bridged Adapter |
| **IP ของ Server** | `192.168.1.107` |
| **พอร์ต SSH** | `22` |

---

## 👥 ผู้ใช้ที่เชื่อมต่อเข้ามา

| ผู้ใช้ | เชื่อมต่อด้วย | Terminal | IP ต้นทางที่เห็นใน `who` |
| ------ | ------------- | -------- | ------------------------ |
| `banthita` | Putty | `pts/0` | `192.168.1.106` |
| `punnawat1` | Windows PowerShell | `pts/1` | `192.168.1.100` |

---

## 🛠️ วิธีทำทีละขั้น

### ขั้นที่ 1: ดู IP ของ Server

พิมพ์บน Server

```
ip a
```

ได้ IP `192.168.1.107` 

![ผล ip a](ssh-collab-ip.png)

### ขั้นที่ 2: สร้างผู้ใช้ให้สมาชิก

พิมพ์บน Server ด้วยสิทธิ์ `root`

```
useradd punnawat1
passwd punnawat1

useradd banthita
passwd banthita
```

![สร้าง user](adduser.png)


### ขั้นที่ 3: ตรวจสอบว่าใครออนไลน์

```
whoami
who
```

---

## 📸 ภาพผลลัพธ์ของแต่ละคน

**punnawat (Windows PowerShell)**

![punnawat1](punnawat1.png)

**banthita (Putty)**

![banthita](banthita.jpg)

---

## 📝 สรุป

ทุกคนล็อกอินเข้า Server เครื่องเดียวกันได้พร้อมกัน โดยระบบให้ terminal แยกกัน (`pts/0`, `pts/1`, ...) และคำสั่ง `who` แสดงทั้งชื่อผู้ใช้ เวลาที่เข้า และ IP ต้นทางของแต่ละเครื่อง

---

## 👨‍👩‍👦 สมาชิกในกลุ่ม

| ลำดับ | ชื่อ-นามสกุล | รหัสนักศึกษา | หน้า Let’s Collab |
| ----- | ------------ | ------------ | ----------------- |
| 1 | Punnawat Leelahapun | 6730200235 | [Let’s Collab](https://punnawat235.github.io/Lets-Collab) |
| 2 | Banthita Chalerm | 6730200201 | [Let’s Collab](https://banthitachal-dev.github.io/Lets-Collab) |
