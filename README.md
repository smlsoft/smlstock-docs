# คู่มือ SML Mobile Stock

เว็บไซต์คู่มือภาษาไทยของแอป **SML Mobile Stock** (Android) เวอร์ชัน 2.6.0
เผยแพร่ที่ https://smlsoft.github.io/smlstock-docs/ (GitHub Pages)

## ดูตัวอย่างในเครื่อง

```bash
pip install -r requirements.txt && mkdocs serve
```

เปิด http://127.0.0.1:8000/ — ตรวจก่อนส่งงานด้วย `mkdocs build --strict`

## โครงสร้าง

- `docs/` เนื้อหา (Markdown) — `user/` การใช้งาน, `admin/` ติดตั้งและตั้งค่า
- `docs/images/` ภาพหน้าจอ
- `.github/workflows/deploy.yml` สร้างและเผยแพร่อัตโนมัติเมื่อ push เข้า `main`
