* # การ Fork
ให้หัวหน้าทีมแต่ละทีม Fork Project เป็นของตัวเอง
![Screenshot 2567-08-21 at 10 18 44 PM](https://github.com/user-attachments/assets/d1b432a8-14c9-43cf-957f-a27cae113624)
![Screenshot 2567-08-21 at 10 20 40 PM](https://github.com/user-attachments/assets/9f784c4f-0bed-43a7-a2c6-2ff6a9ecabaa)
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
`<iframe width="560" height="315" src="https://www.youtube.com/embed/LtyOyTN7cLw?si=jwBYM67lxrAmWyAO" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>`
