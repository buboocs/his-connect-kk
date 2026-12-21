# HIS Connection API (ฉบับใช้งานชั่วคราว จังหวัดขอนแก่น)

คัดลอกจากต้นฉบับ [superpck/his-connect](https://github.com/superpck/his-connect) เพื่อใช้งานชั่วคราวในจังหวัดขอนแก่น โดย **ไม่ได้แก้ไขซอร์สโค้ดต้นฉบับ** (`src/` / `app/`) และยังคงใช้ Docker image ต้นฉบับ `superpck/his-connect:linux-latest`

## สิ่งที่ปรับแก้ในชุดติดตั้ง Docker (`his_connect_docker/`)
1. เพิ่ม `nginx.conf` และ service `proxy` (`nginx:alpine`) หน้า `his-connect-api` เพื่อรวม `//` ซ้อนเป็น `/` อัตโนมัติ (`merge_slashes on`) แก้ปัญหา `POST //pcc/check-requestkey` ได้ `404` (`RequestKey: false`) บนหน้า MOPH Refer โดยไม่หลุดเมื่อ Watchtower อัปเดต image
2. เพิ่ม auto-patch ตอน start container เพื่อแก้ปัญหา `ER_WRONG_VALUE: Incorrect DATE value: ''` บน **MySQL 8 / 9** (`his_hosxpv4.js` และ `his_hosxpv3.js`) โดยไม่ต้อง mount ไฟล์เพิ่มและไม่กระทบเมื่อ Watchtower อัปเดตเวอร์ชันใหม่
3. ปรับ `healthcheck` ใน `docker-compose.yml` จาก `curl` เป็น `node` built-in `fetch` เพื่อแก้ปัญหา container แสดงสถานะ `(unhealthy)`

## เอกสารการติดตั้ง
- [MOPH HIS Connect ขอนแก่น (GitHub Pages)](https://buboocs.github.io/his-connect-kk/)
- ไฟล์สำหรับติดตั้งด้วย Docker: [`his_connect_docker/`](https://github.com/buboocs/his-connect-kk/tree/main/his_connect_docker) (`docker-compose.yml`, `nginx.conf`, `config`, `sent_result.txt`)
- ต้นฉบับ: [MOPH HIS Connect Getting Start](https://superpck.github.io/his-connect/)

## ข้อควรระวัง
```text
3.1 user/password ที่เข้าถึงฐานข้อมูล ควรให้สิทธิ์ select อย่างเดียว
3.2 ควรติดตั้ง API บน IP ภายในเครือข่ายเท่านั้น (Private IP)
3.3 ไม่ควรติดตั้งระบบที่สามารถเข้าใช้งานจากนอกหน่วยงานได้ เช่น public ip หรือ reverse proxy จากภายนอก
3.4 ไม่ควรติดตั้ง API บนเครื่องที่มีผู้ใช้งานเข้าถึงได้ง่าย เพื่อป้องกันอ่าน file config
3.5 เพื่อความปลอดภัยในการเข้าถึงฐานข้อมูลส่วนกลาง ควรมีการเปลี่ยนรหัสสำหรับการส่งข้อมูลส่วนกลาง (API Secret Key) ทุก 3-6 เดือน
3.6 ควรยกเลิกการใช้งาน username ที่มีการย้ายหน่วยงาน หรือ ที่ไม่ใช้งานแล้ว
```

## Credit
- ต้นฉบับ: [superpck/his-connect](https://github.com/superpck/his-connect)
- อ.สถิตย์ เรียนพิศ https://github.com/siteslave
