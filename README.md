# sw-testing-lab

repo ตัวอย่างสำหรับ Workshop ในรายวิชา Software Testing ให้นักศึกษาแต่ละคนสร้าง repo ชื่อเดียวกันนี้ของตัวเอง 
## Workshop บท Introduction และ Test Process

- `docs/requirements.md` Requirement 5 ข้อของร้านค้าออนไลน์
- `docs/testcases.md` ชื่อ Test Case 6 ข้อ
- `docs/rtm.csv` Requirement Traceability Matrix เปิดบน GitHub จะเห็นเป็นตาราง

## คำถามชวนคิด

ใน `docs/rtm.csv` มี 2 จุดที่ตั้งใจเว้นไว้ให้คุยกันในห้อง

- แถว REQ-05 ยังว่าง ควรมี Test Case อะไรบ้าง
    - TC-07 คำนวณยอดรวมพร้อมภาษีของสินค้าหลายชิ้น
    - TC-08 คำนวณยอดใหม่หลังลบสินค้าออกจากตะกร้า
    - TC-09 ปัดเศษภาษีเป็นทศนิยม 2 ตำแหน่ง
    - TC-10 แสดงยอดรวมพร้อมภาษีก่อนกดยืนยัน

- TC-06 ไม่ผูกกับ Requirement ข้อใด ควรลบทิ้ง หรือกลับไปถามหา Requirement ที่ตกหล่น
ไม่ต้องลบทิ้ง Requirement ตกหล่น ให้เพิ่ม REQ-06 เช่น "ผู้ใช้เรียงลำดับสินค้าตามราคาจากน้อยไปมากและมากไปน้อยได้" แล้วผูกกับ TC-06