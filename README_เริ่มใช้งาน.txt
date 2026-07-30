Lottery Insight V8 — GitHub Pages + iPhone

ชุดนี้เป็นเว็บแบบ Static ใช้กับ GitHub Pages ได้โดยตรง
ไม่มี server.js, ไม่มี Render และไม่ต้องเสียค่ารายเดือน

สิ่งสำคัญก่อนเปิด GitHub Pages
Repository ต้องเป็น Public สำหรับบัญชี GitHub ทั่วไป
ถ้า Repository เป็น Private จะไม่แสดงลิงก์ Pages เว้นแต่ใช้แผนที่รองรับ Private Pages

วิธีอัปโหลด
1. เข้า Repository ใหม่ เช่น lottery-insightNew
2. ลบไฟล์เดิมออก หรือใช้ Repository ว่าง
3. อัปโหลดไฟล์ทั้งหมดใน ZIP นี้
4. ต้องเห็น index.html อยู่หน้าแรกของ Repository
5. ไปที่ Settings > Pages
6. Source: Deploy from a branch
7. Branch: main
8. Folder: /(root)
9. กด Save
10. รอประมาณ 1–5 นาที แล้ว Refresh หน้า Pages

ลิงก์จะมีรูปแบบ:
https://ชื่อผู้ใช้.github.io/ชื่อ-repository/

ตัวอย่าง:
https://meg2542.github.io/lottery-insightNew/

วิธีนำข้อมูลหวยเดิมเข้า
1. ที่โปรแกรม V5/V6 เปิดโฟลเดอร์ data
2. หาไฟล์ results.json
3. เปิด Lottery Insight V8
4. ไปที่ ตั้งค่า
5. กด “กู้คืน / นำเข้าไฟล์”
6. เลือก results.json
7. ระบบจะนำประวัติเข้า IndexedDB ใน iPhone

การติดตั้งบน iPhone
1. เปิดลิงก์ GitHub Pages ด้วย Safari
2. กดปุ่มแชร์
3. เลือก “เพิ่มไปยังหน้าจอโฮม”

การป้องกันข้อมูลหาย
- ข้อมูลเก็บใน Safari/IndexedDB ของ iPhone
- อย่าล้างข้อมูลเว็บไซต์ของ Safari
- กด “สำรองข้อมูลทั้งหมด” เป็นระยะ
- บันทึกไฟล์ Backup ไว้ใน iCloud Drive หรือแอป Files
