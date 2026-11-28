# Hash function (ฟังก์ชันแฮช)

ผู้จัดทำ: Pannawat Ningcharoen

## นิยามจาก CISSP Glossary

> Accepts an input message of any length and generates, through a one-way operation, a fixed-length output called a message digest or hash.

ที่มา: [ISC2 — CISSP Glossary](https://www.isc2.org/Certifications/CISSP/CISSP-Student-Glossary)

## นิยามจาก NIST

> A function that maps a bit string of arbitrary length to a fixed-length bit string.

ที่มา: [NIST CSRC Glossary](https://csrc.nist.gov/glossary/term/hash_function) โดยคัดเฉพาะประโยคแรกของนิยามที่อ้าง NIST SP 800-107 Rev. 1

## คำแปลจาก GenAI

แปลนิยามจาก CISSP Glossary ด้วยสองเครื่องมือ

### Codex (OpenAI)

รับข้อความนำเข้าที่มีความยาวเท่าใดก็ได้ แล้วสร้างผลลัพธ์ที่มีความยาวคงที่ผ่านการดำเนินการแบบทางเดียว โดยผลลัพธ์นี้เรียกว่าเมสเซจไดเจสต์หรือค่าแฮช

### Gemini (Google)

รับข้อความนำเข้าที่มีความยาวเท่าใดก็ได้ และสร้างผลลัพธ์ที่มีความยาวคงที่ซึ่งเรียกว่า เมสเซจไดเจสต์ (message digest) หรือแฮช (hash) ผ่านกระบวนการทำงานแบบทางเดียว

## ตัวอย่างในชีวิตจริง

เช่น การดาวน์โหลดไฟล์ติดตั้ง Ubuntu เราสามารถหาค่า SHA-256 ของไฟล์ แล้วนำไปเทียบกับค่าที่ผู้เผยแพร่ให้ไว้

- ถ้าค่าไม่ตรงกัน แสดงว่าไฟล์ต่างจากไฟล์อ้างอิง อาจดาวน์โหลดไม่ครบหรือถูกแก้ไข
- ค่าอ้างอิงต้องมาจากแหล่งที่เชื่อถือได้ด้วย จึงจะใช้ตรวจสอบไฟล์ได้อย่างมีประโยชน์

ที่มา: [Ubuntu — How to verify your Ubuntu download](https://ubuntu.com/tutorials/how-to-verify-ubuntu)
