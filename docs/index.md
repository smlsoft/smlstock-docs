---
hide:
  - navigation
  - toc
---

<div class="hero" markdown>
<div markdown>
<span class="eyebrow">คู่มือแอปเวอร์ชัน 2.9.1</span>

# คู่มือ SML Mobile Stock

<p class="lead">ตรวจนับสต็อก ตรวจทานยอดทีละตัว และรับสินค้าตาม PO หรือไม่มี PO ส่งเข้า <strong>SML ERP</strong> จากมือถือหรือเครื่องสแกน PDA ไม่มีอินเทอร์เน็ตก็ยังสแกนต่อได้</p>

[เริ่มใช้งาน :lucide-arrow-right:](user/getting-started.md){ .md-button .md-button--primary }
[:lucide-clipboard-check: ตรวจนับสต็อก](user/cart.md){ .md-button }
[:lucide-download: ดาวน์โหลดแอป](admin/install.md#download){ .md-button }
[ติดตั้งและตั้งค่า](admin/install.md){ .md-button }
</div>
<figure class="hero-shot"><img src="images/home.png" alt="หน้าหลักของแอป SML Mobile Stock"></figure>
</div>

## แอปทำอะไรได้

<div class="grid cards" markdown>

-   :lucide-clipboard-check:{ .card-icon }

    <span class="card-title">[ตรวจนับสต็อก](user/cart.md)</span>

    นับทั้งที่เก็บ แล้วเลือกตอนส่งว่าจะเป็น นับสต็อก หรือ นับสต็อก + ปรับยอดทันที

-   :lucide-wrench:{ .card-icon .amber }

    <span class="card-title">[นับสต็อก + ปรับยอดทันที](user/stock-adjust.md)</span>

    นับแล้วให้ยอดคงเหลือใน SML ตรงกับที่นับได้ทันที ไม่ต้องเข้า SML

-   :lucide-scan-search:{ .card-icon .info }

    <span class="card-title">[ตรวจทานสต็อก](user/stock-lookup.md)</span>

    สแกนดูยอดคงเหลือแต่ละคลัง ยอดไม่ตรงแก้ทีละตัวแล้วส่งได้เลย

-   :lucide-truck:{ .card-icon .teal }

    <span class="card-title">[รับสินค้าตาม PO](user/receive-po.md)</span>

    สแกนเทียบยอดค้างรับ ส่งเป็นรับสินค้า หรือซื้อ/ตั้งหนี้ตามราคาใน PO

-   :lucide-shopping-cart:{ .card-icon .purple }

    <span class="card-title">[รับสินค้าไม่มี PO](user/receive-no-po.md)</span>

    รับของเข้าโดยไม่มีใบสั่งซื้อ เลือกผู้ขายและเงินเชื่อ/เงินสด

-   :lucide-history:{ .card-icon .green }

    <span class="card-title">[ประวัติ](user/history.md)</span>

    ดูใบที่ส่งเข้า SML แล้ว และพิมพ์สลิปซ้ำ

-   :lucide-printer:{ .card-icon .amber }

    <span class="card-title">[พิมพ์สลิป](user/printing.md)</span>

    พิมพ์ใบนับ/ใบรับสินค้าออกเครื่องพิมพ์ความร้อน Bluetooth

</div>

!!! tip "ไม่มีอินเทอร์เน็ตก็สแกนต่อได้"
    แอปเก็บข้อมูลสินค้าไว้ในเครื่อง สแกนได้แม้ออฟไลน์ ใบที่ทำไว้จะถูกส่งเข้า SML ให้เองเมื่อกลับมาออนไลน์ ดู [ทำงานแบบออฟไลน์](user/offline.md)

## เริ่มจากตรงไหน

<p class="section-lead">ครั้งแรกเริ่มจากติดตั้งและตั้งค่า (ทำเองได้ในไม่กี่นาที) จากนั้นอ่านการใช้งานประจำวัน</p>

<div class="grid cards" markdown>

-   :lucide-settings:{ .card-icon .purple }

    <span class="card-title">ติดตั้งและตั้งค่า (ครั้งแรก)</span>

    1. [ติดตั้งแอป](admin/install.md)
    2. [ตั้งค่าเชื่อมต่อ SML ครั้งแรก](admin/first-setup.md)
    3. [เลขที่เอกสาร](admin/doc-format.md)
    4. [ตั้งค่าเครื่องพิมพ์](admin/printer.md)
    5. [เอกสารเข้า SML ที่ไหน](admin/sml-target.md)
    6. [ข้อมูลสินค้าในเครื่อง](admin/master-data.md)
    7. [หน้าตั้งค่า (ทุกส่วน)](admin/settings.md)
    8. [เช็คลิสต์ติดตั้งหลายเครื่อง](admin/deploy-checklist.md)

-   :lucide-scan-barcode:{ .card-icon }

    <span class="card-title">ใช้งานประจำวัน</span>

    1. [เริ่มต้นใช้งาน](user/getting-started.md) · [เข้าสู่ระบบ](user/login.md)
    2. [การสแกน](user/scanning.md) · [ตรวจนับสต็อก](user/cart.md)
    3. [ส่งเป็นนับสต็อก](user/count.md) หรือ [นับสต็อก + ปรับยอดทันที](user/stock-adjust.md)
    4. [ตรวจทานสต็อก](user/stock-lookup.md)
    5. [รับสินค้าตาม PO](user/receive-po.md) หรือ [รับสินค้าไม่มี PO](user/receive-no-po.md)
    6. [ตรวจก่อนส่ง / ส่งเข้า SML](user/review-send.md)

</div>

:lucide-book-open: ไม่เข้าใจคำไหน ดู [คำศัพท์ในแอป](glossary.md) · :lucide-printer: อยากได้แบบย่อ ใช้ [สรุป 1 หน้า (พิมพ์แจก)](cheatsheet.md)

!!! question "มีปัญหา?"
    ดู [คำถามที่พบบ่อย / แก้ปัญหา](faq.md) ชื่อเมนูใน SML อาจต่างกันเล็กน้อยตามรุ่นของ SML ERP ที่ใช้
