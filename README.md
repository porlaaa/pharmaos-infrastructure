# PharmaOS Infrastructure

เก็บการตั้งค่าที่ใช้ร่วมกัน ดู [สถาปัตยกรรมและข้อจำกัด AWS](https://github.com/porlaaa/pharmaos/blob/main/docs/aws-deployment.md) และ [ชุดพัฒนาครบระบบ](https://github.com/porlaaa/pharmaos)

| ไฟล์ | ใช้ทำอะไร |
| --- | --- |
| [compose.yaml](compose.yaml) | สร้าง PostgreSQL และ API สำหรับทดลองในเครื่อง โดยอ้างอิง ../backend และ ../database |
| [nginx.conf](nginx.conf) | ตัวอย่าง location สำหรับ API ที่ต้องรวมใน TLS server หลังตรวจค่า proxy |

## ทดสอบ Compose เฉพาะเครื่อง

ใช้โครงสร้างโฟลเดอร์ตาม repo หลัก เก็บไฟล์ .env ใน infrastructure ตาม [คู่มือ](https://github.com/porlaaa/pharmaos/blob/main/docs/aws-deployment.md) รันจากโฟลเดอร์นี้

```powershell
docker compose config --quiet
docker compose up --build
docker compose stop
```

ขั้น init ต้องใช้ฐานเดโมว่าง หากพบฐานเดิมให้หยุดและตรวจสอบ ห้ามลบ volume ที่เก็บข้อมูลเพื่อแก้ปัญหา ใช้ start-local.ps1 จาก repo หลักสำหรับเดโม Windows แบบสร้างฐานใหม่

## ขอบเขต Production

เก็บ Dockerfile คู่กับ source ของ backend เพื่อ build แยกได้ ไฟล์ Compose ใช้สำหรับพัฒนาเท่านั้น ยังไม่มีการสร้างทรัพยากร AWS หรือกำหนด Terraform สำหรับระบบจริง ต้องตรวจทรัพยากรเดิมและอนุมัติแผนก่อนเปลี่ยนแปลง เก็บ secret, key, state และค่าระบุปลายทางจริงนอก Git
