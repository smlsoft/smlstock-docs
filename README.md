# คู่มือ SML Mobile Stock (เว็บ + ไฟล์ติดตั้ง)

คู่มือภาษาไทยของแอป **SML Mobile Stock** (Android) เผยแพร่ที่ https://smlsoft.github.io/smlstock-docs/ และเป็นที่เก็บไฟล์ APK (หน้า Releases) ที่ปุ่มดาวน์โหลดในคู่มือชี้มา

โค้ดแอปอยู่ที่ https://github.com/smlsoft/smlstock (private) ขั้นตอน build และออกเวอร์ชันดูที่ README ของ repo นั้น

## ดูตัวอย่างในเครื่อง

```bash
pip install -r requirements.txt
mkdocs serve            # http://127.0.0.1:8000/
mkdocs build --strict   # ต้องผ่านก่อน push
```

## เผยแพร่

push เข้า `main` แล้ว `.github/workflows/deploy.yml` จะ build และ deploy ขึ้น GitHub Pages ให้เอง ใช้เวลาประมาณ 1 นาที ถ้าเบราว์เซอร์ยังแสดงหน้าเก่า กด Ctrl+Shift+R เพราะ GitHub Pages แคชได้ 10 นาที

## ไฟล์ติดตั้ง (Releases)

ปุ่มดาวน์โหลดในคู่มือ (`docs/admin/install.md`, `docs/index.md`) ใช้ลิงก์ `releases/latest/download/<ชื่อไฟล์>` ทุก Release ใหม่ต้องแนบไฟล์ชื่อเดิม:

- `smlstock-arm64-v8a.apk` (แนะนำ)
- `smlstock-universal.apk`
- `smlstock-armeabi-v7a.apk`

ออก Release ใหม่แล้ว ให้แก้เลขเวอร์ชันใน `docs/index.md` และ `docs/admin/install.md` และเพิ่มรายการใน `docs/changelog.md`

## โครงสร้าง

- `docs/user/` การใช้งาน, `docs/admin/` ติดตั้งและตั้งค่า, `glossary.md`, `cheatsheet.md`, `faq.md`
- `docs/images/` ภาพหน้าจอจากเครื่องจริง กว้าง 540 px **เบลอที่อยู่เซิร์ฟเวอร์ รายชื่อฐานข้อมูล และชื่อผู้ขายก่อนใส่ทุกครั้ง**
- `docs/stylesheets/extra.css` ธีม (สีแบรนด์ ภาพกรอบมือถือ มือถือ/พิมพ์)
- `overrides/.icons/lucide/` ไอคอน lucide (ISC license) ใช้ในหน้าแบบ `:lucide-<ชื่อ>:`

## ค้างอยู่

- ภาพหน้าเข้าสู่ระบบและหน้าเลือกฐานข้อมูลยังไม่ได้ถ่ายใหม่หลังเปลี่ยนลำดับขั้นใน 2.6.1 (เอาภาพเก่าออกแล้ว)
