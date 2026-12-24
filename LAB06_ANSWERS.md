# LAB06_ANSWERS — Team 9

## 1. ข้อมูลทีมและ Repository
- **Repository:** `https://github.com/kamint-jpg/devops-lab06-team9`
- **สมาชิก:**
  - สมาชิก 1 (Maintainer): `kamint-jpg` — ฟีเจอร์ `factorial`
  - สมาชิก 2 (Scribe / Breaker): `chalremponkao999-pixel` — ฟีเจอร์ `average`
  - สมาชิก 3 (CI Keeper): `suphasink-creator` — ฟีเจอร์ `percent` และตั้งค่า CI (`ci.yml`)
  - สมาชิก 4: `jaturaporn48` — ฟีเจอร์ `maximum`

## 2. สรุป Pull Requests ที่ Merged แล้ว
- **CI Workflow:**
  - PR #4: `ci: เพิ่ม workflow รัน pytest อัตโนมัติ`
  - PR #8: `fix(ci): move ci.yml out of nested directory`
- **Features:**
  - PR #3: `feat: เพิ่มฟังก์ชัน average` (โดย `chalremponkao999-pixel`)
  - PR #7: `feat: เพิ่มฟังก์ชัน maximum พร้อมเทสต์` (โดย `jaturaporn48`)
  - PR #11: `feat: add percent function and unit tests` (โดย `suphasink-creator`)
  - PR #12: `feat: เพิ่มฟังก์ชัน factorial` (โดย `kamint-jpg`)

## 3. หลักฐานส่วนที่ 4.1 (สถานการณ์ Breaker)
- **Branch:** `docs/add-docstring`
- **PR:** `docs: เพิ่ม docstring ให้ฟังก์ชัน add`
- **ขั้นตอนที่ทดสอบ:**
  1. เพิ่ม docstring ให้ฟังก์ชัน `add(a, b)` และจงใจแก้โค้ดให้เทสต์พัง (`return a - b`)
  2. **ผลลัพธ์ก่อนแก้ (CI Fail):** ระบบขึ้น `All checks have failed` (`Python CI / test (pull_request) Failing after 8s`) พร้อมป้าย `Required` และขึ้น `Merging is blocked` ไม่สามารถกด Merge ได้
     ![CI Fail](images/ci-fail.png)
  3. **การแก้ไข:** แก้โค้ดกลับเป็น `return a + b` แล้ว commit และ push ขึ้น branch เดิม
  4. **ผลลัพธ์หลังแก้ (CI Pass):** ระบบขึ้น `All checks have passed` (`Python CI / test (pull_request) Successful in 7s`) และผ่านการ Approve จาก `kamint-jpg` ก่อน Merge
    ![CI Pass](images/ci-pass.png)

## 4. สรุปสิ่งที่ได้เรียนรู้
- การใช้ GitHub Actions (`ci.yml`) ช่วยรัน `pytest` อัตโนมัติทุกครั้งที่มีการเปิดหรืออัปเดต Pull Request
- การตั้งค่า Ruleset แบบ **Required status checks** และ **Require approving review** ช่วยป้องกันไม่ให้โค้ดที่เทสต์ไม่ผ่านหรือยังไม่ผ่านการรีวิวถูก merge เข้า `main` ได้