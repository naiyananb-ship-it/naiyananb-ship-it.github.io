# Attribute-Based Access Control

**Attribute-Based Access Control (ABAC)** คือรูปแบบการควบคุมสิทธิ์การเข้าถึงข้อมูลหรือระบบสารสนเทศ โดยพิจารณาจาก "คุณสมบัติ (Attributes)" ของผู้ร้องขอ (Subjects) และทรัพยากรที่ต้องการเข้าถึง (Objects) ร่วมกันตามนโยบายที่กำหนด ก่อนตัดสินใจอนุญาตหรือปฏิเสธการเข้าถึง

---

## Definitions

- **ตาม [CISSP](https://www.isc2.org/certifications/cissp/cissp-student-glossary) :**
  > "This is an access control paradigm whereby access rights are granted to users with policies that combine attributes together."

- **ตาม [Glossary](https://csrc.nist.gov/glossary/term/attribute_based_access_control) :**
  > "An access control approach in which access is mediated based on attributes associated with subjects (requesters) and the objects to be accessed. Each object and subject has a set of associated attributes, such as location, time of creation, access rights, etc. Access to an object is authorized or denied depending upon whether the required (e.g., policy-defined) correlation can be made between the attributes of that object and of the requesting subject."

---

## คำแปลด้วย GenAI

- **Gemini:**
  **การควบคุมการเข้าถึงตามแอตทริบิวต์ (Attribute-Based Access Control - ABAC):** คือแนวทางการควบคุมสิทธิ์การเข้าถึงระบบที่ตัดสินใจอนุญาตหรือปฏิเสธโดยอิงจากคุณสมบัติ (Attributes) ที่ผูกอยู่กับผู้ร้องขอ (Subjects) และวัตถุหรือทรัพยากรที่ต้องการเข้าถึง (Objects) โดยทั้งผู้ร้องขอและทรัพยากรต่างก็มีชุดคุณสมบัติเฉพาะตัว เช่น ตำแหน่งที่ตั้ง เวลาที่สร้าง หรือสิทธิ์การเข้าถึง ซึ่งระบบจะตรวจสอบความสอดคล้องกันตามนโยบายที่กำหนดไว้ก่อนให้สิทธิ์

- **Claude:**
  **การควบคุมการเข้าถึงโดยอิงตามคุณลักษณะ (Attribute-Based Access Control: ABAC):** คือรูปแบบการให้สิทธิ์การเข้าถึงแก่ผู้ใช้งานผ่านนโยบายที่นำคุณลักษณะหลายอย่างมาพิจารณาร่วมกัน โดยตัวกลางควบคุมสิทธิ์จะตรวจสอบความเชื่อมโยงระหว่างคุณลักษณะของผู้ร้องขอเข้าใช้งาน (Subjects) กับคุณลักษณะของข้อมูลหรือทรัพยากรเป้าหมาย (Objects) เช่น สถานที่ เวลาที่สร้างไฟล์ หรือระดับสิทธิ์ หากตรงตามเงื่อนไขที่นโยบายระบุไว้จึงจะอนุมัติให้เข้าถึงได้

---

## ตัวอย่างในโลกความเป็นจริง

- **ในชีวิตประจำวัน:**
  การเข้าใช้งานแอปพลิเคชันธนาคารบนมือถือเพื่อโอนเงินวงเงินสูง ระบบไม่ได้ดูแค่ว่าเราเป็นเจ้าของบัญชี (Subject) เท่านั้น แต่ยังตรวจสอบคุณสมบัติอื่น ๆ ประกอบกัน เช่น **ตำแหน่งที่ตั้ง (Location)** ของผู้ใช้งาน, **อุปกรณ์ที่ใช้** และ **ประเภทธุรกรรม (Object)** หากคุณสมบัติของผู้ขอทำรายการสอดคล้องกับเงื่อนไขความปลอดภัยที่ธนาคารกำหนดไว้จึงจะอนุญาตให้โอนเงินได้

- **ในชีวิตการทำงาน:**
  ระบบจัดการเอกสารภายในองค์กรกำหนดนโยบายว่า *"อนุญาตให้เข้าถึงไฟล์งบประมาณประจำปี (Object) ได้ เฉพาะพนักงานที่อยู่แผนกการเงินและเชื่อมต่อจากสถานที่ทำงานที่กำหนด (Subject Attributes) ซึ่งต้องสอดคล้องกับคุณสมบัติของไฟล์ที่ระบุสิทธิ์การเข้าถึงและช่วงเวลาที่อนุญาตให้เปิดใช้งาน"* หากคุณสมบัติของผู้ขอและไฟล์ไม่ตรงตามเงื่อนไขที่นโยบายกำหนด ระบบจะปฏิเสธการเข้าถึงทันที
