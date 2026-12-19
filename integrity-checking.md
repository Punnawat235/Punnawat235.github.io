# Integrity Checking in Linux

> **ผู้จัดทำ:** Punnawat Leelahapun
> **Student ID:** 6730200235

## ขั้นตอนการทดลอง

1. **สร้างไฟล์**

   ```
   echo "Hello" > Punnawat235.txt
   ```

2. **แสดง content ของไฟล์**

   ```
   cat Punnawat235.txt
   # Output: Hello
   ```

3. **ตรวจสอบค่า Hash (ก่อนแก้ไข)**

   ```
   sha256sum Punnawat235.txt
   # Output: 66a045b452102c59d840ec097d59d9467e13a3f34f6494e539ffd32c1bb35f18  Punnawat235.txt
   ```

4. **แก้ไขไฟล์**

   ```
   echo "Hello World" >> Punnawat235.txt
   ```

5. **แสดง content หลังแก้ไข**

   ```
   cat Punnawat235.txt
   # Output:
   # Hello
   # Hello World
   ```

6. **ตรวจสอบค่า Hash ของไฟล์หลังแก้ไข**

   ```
   sha256sum Punnawat235.txt
   # Output: 3ecc88fc8fb9106bdb9ab1921d613fee85b156fb7216031ea1f09c4d995f527a  Punnawat235.txt
   ```


| สถานะ | ค่า SHA-256 |
|---|---|
| ก่อนแก้ไข | `66a045b452102c59d840ec097d59d9467e13a3f34f6494e539ffd32c1bb35f18` |
| หลังแก้ไข | `3ecc88fc8fb9106bdb9ab1921d613fee85b156fb7216031ea1f09c4d995f527a` |

## ภาพหลักฐานการทดลอง (Screenshot)

![Integrity Checking in Linux](integrity-checking-linux.png)
