- Intent คือวิธีเปิดหน้าactivityหน้าถัดไป เช่น จากหน้าhome --> หน้า edit
- ถ้าจากหน้า1ไป2 และจะกลับไป 1 ไม่ควรสร้างintentใหม่เพราะ จะเป็นการเปิดหน้า1ใหม่ ทำให้ทับซ้อนกัน อาจทำให้เกิด memory risk ดังนั้น ให้ใช้
  คำสั่ง finish()
- Serializable เป็นการส่งแบบ Obj แกโดย getIntent.getSerializableExtra("...") ** เป็นของJava เปลืองพื้นที่
- Parcelable คล้ายกัน แต่จะถูดจัดเป็นลำดับ จึงต้องกำหนดตอนใส่ค่าให้ดี ** สร้างมาให้Andoroid โดยเฉพาะ
ขั้นตอนการสร้าง
   - สร้าง class
   - code > Generate > Parcelable จบข่าว
 