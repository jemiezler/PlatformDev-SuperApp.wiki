* # การ Fork Branch
***

* # Commit Messages
การ Commit งานทุกครั้ง ให้ตั้งชื่อตาม Pattern ดังต่อไปนี้
```bash
ชื่อระบบ - ชื่อโปรเจค: [สิ่งที่กระทำ] Function ที่ถูกกระทำ
```
****ตัวอย่างเช่น 
```bash
Backend - Gem Cars: [created] Tracking api
```
```bash
Backend - Auth: [modified] Register Api to handling user roles
```
ซี่งในบางครั้ง เราอาจจะมีการ Embeded Issues Ticket ลงไปด้วย 
****ตัวอย่างเช่น 
```bash
Backend - Auth: [modified] Resolve code scanning alert by sanitizing user input in database queries

Fixed a vulnerability where a database query was built from user-controlled sources without proper sanitization, leading to potential SQL injection risks. Implemented input sanitization to prevent malicious user inputs from affecting query execution.

Issue ID: 15 - https://github.com/jemiezler/PlatformDev-SuperApp/issues/15

```
***

* # การตั้งชื่อ ไฟล์ในงาน, Variables, Folder and ETC.
