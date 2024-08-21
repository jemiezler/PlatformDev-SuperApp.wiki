* # การ Fork Branch
***
* # การ ตั้งชื่อ Branch
`สำหรับแต่ละทีม ให้ตกลงกันในทีมเองว่าจะตั้งชื่อแบบไหน`
****แต่ควรจะเป็น****
```bash
- feature/: For new features or enhancements.
- bugfix/ or fix/: For bug fixes.
- hotfix/: For urgent fixes that need to be deployed immediately.
- refactor/: For code refactoring.
- chore/: For maintenance tasks (e.g., updating dependencies).
- test/: For adding or modifying tests.
- release/: For preparing a release.
```
ตัวอย่าง
```bash
- feature/auth
```
`ปล. ใน ณ เวลาหนึ่ง ควรมีคนที่จัดการกับ feature นั้นๆแค่คนเดียว เพ่ือป้องกัน Merge Conflicted`
***
* # Commit Messages
การ Commit งานทุกครั้ง ให้ตั้งชื่อตาม Pattern ดังต่อไปนี้
```bash
ชื่อระบบ - ชื่อโปรเจค: [สิ่งที่กระทำ] Function ที่ถูกกระทำ
```
****ตัวอย่างเช่น****
```bash
Backend - Gem Cars: [created] Tracking api
```
```bash
Backend - Auth: [modified] Register Api to handling user roles
```
ซี่งในบางครั้ง เราอาจจะมีการ Embeded Issues Ticket ลงไปด้วย 
****ตัวอย่างเช่น****
```bash
Backend - Auth: [modified] Resolve code scanning alert by sanitizing user input in database queries

Fixed a vulnerability where a database query was built from user-controlled sources without proper sanitization, leading to potential SQL injection risks. Implemented input sanitization to prevent malicious user inputs from affecting query execution.

IssueID: 15 - https://github.com/jemiezler/PlatformDev-SuperApp/issues/15

```
***

* # การตั้งชื่อ ไฟล์ในงาน, Variables, Folder and ETC.
