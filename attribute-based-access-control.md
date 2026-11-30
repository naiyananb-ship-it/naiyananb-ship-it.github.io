# Attribute-Based Access Control

**Attribute-Based Access Control (ABAC)** คือรูปแบบการควบคุมสิทธิ์การเข้าถึงข้อมูลหรือระบบสารสนเทศ โดยพิจารณาจาก "คุณสมบัติ (Attributes)" ของผู้ใช้งาน ทรัพยากร และบริบทสภาพแวดล้อมในขณะนั้นประกอบกัน ก่อนตัดสินใจอนุญาตหรือปฏิเสธการเข้าถึง

---

## Definitions

- **ตาม [CISSP](https://www.isc2.org/certifications/cissp/cissp-student-glossary) :**
  > "An access control paradigm whereby access rights are granted to users through the use of policies which combine attributes together. The policies can use any type of attributes (user attributes, resource attributes, object, environment attributes, etc.)."

- **ตาม [Glossary](https://csrc.nist.gov/glossary/term/attribute_based_access_control) :**
  > "An access control method where subject requests to perform operations on objects are granted or denied based on assigned attributes of the subject, assigned attributes of the object, environment conditions, and a set of policies that are specified in terms of those attributes and conditions."

---

## คำแปลด้วย GenAI 2 ค่าย

- **Gemini:**
  **การควบคุมการเข้าถึงตามแอตทริบิวต์ (Attribute-Based Access Control - ABAC):** คือวิธีการควบคุมสิทธิ์การเข้าถึงระบบ โดยการอนุญาตหรือปฏิเสธคำขอเข้าใช้งานของบุคคลจะถูกตัดสินใจจาก "คุณสมบัติ (Attributes)" ที่กำหนดไว้ ทั้งคุณสมบัติของผู้ขอใช้งาน คุณสมบัติของข้อมูลหรือทรัพยากรที่ต้องการเข้าถึง รวมถึงเงื่อนไขสภาพแวดล้อมในขณะนั้น (เช่น เวลา สถานที่ อุปกรณ์) ภายใต้กติกาหรือนโยบายที่ระบบตั้งไว้

- **Claude:**
  **การควบคุมการเข้าถึงโดยอิงตามคุณลักษณะ (Attribute-Based Access Control: ABAC):** คือรูปแบบการจัดการสิทธิ์ที่ให้สิทธิ์ผู้ใช้งานผ่านนโยบายซึ่งนำคุณลักษณะหลายด้านมาพิจารณาร่วมกัน ไม่ว่าจะเป็นคุณลักษณะของผู้ใช้ (เช่น แผนก ตำแหน่ง) คุณลักษณะของทรัพยากร (เช่น ระดับชั้นความลับของไฟล์) และคุณลักษณะด้านสภาพแวดล้อม (เช่น ช่วงเวลาหรือเครือข่ายที่เชื่อมต่อ) ทำให้สามารถควบคุมสิทธิ์ได้อย่างละเอียดและยืดหยุ่นสูง

---

## ตัวอย่างในโลกความเป็นจริง

- **ในชีวิตประจำวัน:**
  การเข้าใช้งานแอปพลิเคชันธนาคารบนมือถือเพื่อโอนเงินวงเงินสูง ระบบไม่ได้ดูแค่ว่าเราเป็นเจ้าของบัญชี (User) เท่านั้น แต่ยังตรวจสอบคุณสมบัติอื่น ๆ ประกอบกัน เช่น **อุปกรณ์ที่ใช้งาน** (ต้องเป็นเครื่องที่ลงทะเบียนไว้), **ตำแหน่งที่ตั้ง/เครือข่าย** (ไม่ได้เชื่อมต่อจากต่างประเทศที่ผิดปกติ) และ **ขั้นตอนการยืนยันตัวตน** (ต้องผ่านการสแกนใบหน้าก่อน) หากคุณสมบัติครบตามเงื่อนไขจึงจะอนุญาตให้ทำรายการได้

- **ในชีวิตการทำงาน:**
  ระบบจัดการเอกสารภายในองค์กรกำหนดนโยบายว่า *"อนุญาตให้เปิดดูและแก้ไขไฟล์งบประมาณประจำปีได้ เฉพาะพนักงานที่อยู่แผนกการเงิน (User Attribute) และไฟล์นั้นมีสถานะเป็นร่างเอกสาร (Resource Attribute) โดยต้องเข้าใช้งานผ่านเครือข่าย VPN ของบริษัทในวันและเวลาทำการ 08:30–17:30 น. เท่านั้น (Environment Attribute)"* หากพนักงานคนเดิมพยายามเปิดไฟล์นี้จากร้านกาแฟตอนเที่ยงคืน ระบบจะปฏิเสธการเข้าถึงทันที
