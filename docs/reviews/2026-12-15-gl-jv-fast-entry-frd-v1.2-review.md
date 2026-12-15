# Review: GL Journal Voucher Fast Entry FRD V1.2 (New Concept)

**เอกสารที่ review:** [Drive › GL › Journal Voucher](https://drive.google.com/drive/folders/1chka5jKpy4CjOjShw6jT-gEbrhjXzRrh) — `FRD - GL Journal Voucher Fast Entry (V1.2).md` (15 พ.ย. 2026, Chatchai Teeropas) อ้าง mockup V2.14; อ่านประกอบ [GL - Function](https://drive.google.com/drive/folders/1T-H3Y1vFfz7GHTLl7v2e4NiAhK8SWDkR) และ FRD V1.1 ใน "Version Revision" เพื่อหาส่วนที่เปลี่ยน
**วันที่ review:** 2026-12-15
**Backend commit:** `carmen-turborepo-backend` main @ `c399873e4`
**เทียบกับ:** [PRD-accounting-system-overview.md](../PRD-accounting-system-overview.md) §3.2–3.4 · `prisma/schema.prisma` (JV, template, dimension)

**กรอบการอ่าน:** FRD เป็น concept ของ BA ไม่ใช่ spec ของเรา จัดเป็น **Adopt** / **Adapt** / **Reject** โดย JV มีใน backend แล้ว

---

## 1. สรุป

**Verdict: คงของเราเป็นหลัก รับเพิ่ม 1 เรื่อง (Statistic Code)**

- **V1.1 → V1.2 เปลี่ยนเรื่องเดียวเป็นหลัก คือกฎ Statistic Code (USALI)** + source `Xls` + out-of-scope เรื่องนำเข้า statistic จาก PMS
- หัวเอกสารเป็น V1.2 แต่ §1.1 และท้ายเอกสารยังเขียน "เวอร์ชัน 1.1"
- **"GL - Function"** เป็นรายการเมนู 6 บรรทัด: Journal Voucher, Template, Allocation, Amortization, Statistics, Budgets — ไม่มีรายละเอียด

## 2. สิ่งที่ FRD กำหนด (ย่อ)

- **Scope (§1.2):** คีย์ JV ตรงแบบ single viewport — Header, Grid, LOA stepper, summary bar, Attachments, Activity Log
- **Toolbar (§2):** New, Copy 4 แบบ (to new / Reverse / Zero / to Template), Template, Void, AI Upload (PDF/PNG/JPG ≤ 25MB), Save Draft, Submit, Add row
- **Header (§3.1):** prefix (JV/AD/TX/CL), jv_no, jv_date, description (บังคับ), is_auto_reverse + reverse_date, source (Manual/Copy/Reverse/Interface Posting/AI/Template/Xls), ref_doc_no, status
- **Grid (§3.3):** account_code เป็น anchor กรอง cost center/dimension; currency, rate, debit/credit (กรอกฝั่งหนึ่งล้างอีกฝั่ง), 7 dimensions, base = ROUND(amt × rate, 2) half-up
- **Validation:** jv_date ใน period OPEN; reverse_date > jv_date และไม่อยู่ใน closed period; Submit ต้อง Variance = 0.00 (Save Draft ยอม unbalanced); mandatory dimension ครบ; Void reason ≥ 5 ตัวอักษร
- **Numbering:** `{Prefix}{YY}{MM}-{9999}` reset รายเดือน, unique per BU (TC-GL-001)
- **Status (§3.2, §4):** ไม่มี workflow DRAFT → POSTED → VOIDED; มี workflow DRAFT → IN_PROGRESS → POSTED / REJECTED
- **Auto-Reverse (§9.2, §7):** สร้าง reverse JV ใน transaction เดียวกับ Submit สถานะ DRAFT

## 3. Adopt / Adapt / Reject

| # | FRD | ของเรา | Verdict | เหตุผล / สิ่งที่ปรับ |
|---|-----|--------|---------|---------------------|
| G1 | Prefix, jv_no, period OPEN, auto-reverse, ref/void, source, LOA, template, budget | `tb_gl_jv_*`, `tb_gl_jv_template*`, `tb_gl_budget*` | **Adopt** | ตรงกับที่มี |
| G2 | Base conversion, debit XOR credit | มีแล้ว | **Adopt** | ตรงกัน |
| G3 | **Statistic Code:** ซ่อนบัญชี `account_type='Statistic'` ใน dropdown, backend ปฏิเสธ (ERR_GL_008, HTTP 400), bypass ด้วย permission `GL_JV_ALLOW_STAT_CODE` + audit; AI parser ห้าม map; Copy to Template ห้ามมี Statistic (TC-GL-011..014) | enum มีค่า `statistic` แต่ JV ยังไม่ validate | **Adopt** | เพิ่ม hard validation ใน JV service + permission ใหม่ — งาน BE ขนาดเล็ก |
| G4 | Copy 4 แบบ + modal เมื่อ Copy/Template มี Statistic ติดมา (ERR_GL_009) | — | **Adapt** | ทำ copy ที่ API, modal เป็นงาน FE |
| G5 | Source `Xls` | `enum_gl_jv_source` ไม่มี | **Adapt** | เพิ่มค่าใน enum ฝั่ง backend; ต้องรู้รูปแบบไฟล์ก่อน (Q3) |
| G6 | AI Upload (OCR → JV) | — | **Reject (defer)** | งานแยก ไม่ใช่ foundation |
| G7 | Status `DRAFT / IN_PROGRESS / POSTED / VOIDED / REJECTED` | `draft / in_review / scheduled / posted / void`, reject คืน draft | **Adapt** | ใช้ของเรา map ชื่อที่ UI; `scheduled` (post_at) ไม่มีใน FRD |
| G8 | jv_no 4 หลัก reset รายเดือน | `prefix_code + jv_no` unique | **Adapt** | ตรวจ numbering ใน `src/gl` ว่ารองรับ format นี้ได้ |
| G9 | Dimension เป็น 7 คอลัมน์ใน `gl_jv_dimension` | `tb_gl_jv_detail_dimension` (normalized) + `tb_gl_account_dimension_rule` | **Reject** | คงแบบ normalize; จำนวนมิติเป็น config |
| G10 | ชื่อตาราง/field (`gl_jv_header`, `base_debit` …) | `tb_gl_jv_*` | **Reject** | ใช้ชื่อของเรา |
| G11 | Amount DECIMAL(15,2) | Decimal(20,5) | **Reject** | คงความละเอียดของเรา |
| G12 | Reverse JV สร้างตอน Submit เป็น DRAFT | `reverse_at` + cronjob `run-due` | **Adapt** | ต้องถาม BA (Q4) |
| G13 | Void ได้เฉพาะ draft / ไม่มี workflow | ห้าม void JV ที่มาจาก subledger ด้วย (overview §3 posting contract) | **Adapt** | เพิ่มกฎ subledger ที่ FRD ไม่มี |
| G14 | `gl_jv_activity_log` เก็บ IP + before/after | Prisma audit extension + activity-registry | **Adapt** | ใช้ระบบกลาง |
| G15 | Cost center บังคับ GEN/100 สำหรับบัญชี BS | — | **Adapt** | ถ้าต้องการให้เป็น config |

## 4. ความไม่สอดคล้องภายใน FRD

- เลขเวอร์ชัน V1.2 vs "1.1" ใน §1.1 และท้ายเอกสาร
- rate ทศนิยม 4 ตำแหน่ง (§5.1) vs 5 ตำแหน่ง (§3.3)
- JV ที่ POSTED แบบไม่มี workflow ต้อง Void ได้ แต่ ERR_GL_006 ห้าม Void ตอน POSTED

## 5. คำถามถึง BA (10 ข้อ)

1. §1.1 และท้ายเอกสารยังเขียน "V1.1": ฉบับไหนใช้จริง และ changelog ของ V1.2 มีอะไรนอกจาก Statistic กับ Xls?
2. §3.1/§3.2: ยืนยัน IN_PROGRESS = in_review, REJECTED/VOIDED = void และ reject แล้วคืน draft ได้ไหม? `scheduled` (Post At) อยู่ตรงไหนในหน้าจอ?
3. §3.1 Source `Xls`: รูปแบบไฟล์ Excel คืออะไร มี Import screen ใน FRD ไหน (ไม่อยู่ใน toolbar §2)?
4. §4 Submit + Auto-Reverse: reverse JV เป็น DRAFT แล้วใคร post? หรือ post เองตอนถึง reverse_date (ตรงกับ `run-due`)? ถ้า JV หลักยัง IN_PROGRESS ควรสร้าง reverse ทันทีหรือรอ POSTED?
5. §3.3 / §6: จำนวนคอลัมน์ dimension เป็น config ตาม `tb_gl_dimension` ใช่ไหม?
6. §4 Statistic: การบันทึก Statistics จริงอยู่ที่เมนู "Statistics" ใน GL - Function ใช่ไหม? FRD ของ Statistics, Allocation, Amortization, Budgets จะมาเมื่อไร (เรามี template type recurring/allocation/amortize แล้ว)?
7. §3.1: prefix JV/AD/TX/CL เป็นค่าคงที่หรือ master (`tb_gl_jv_prefix`)? prefix ไหนใช้กับ Statistic permission?
8. §4 Void: JV POSTED ไม่มี workflow ต้อง Void ได้ แต่ ERR_GL_006 ห้าม — ต้องการแบบไหน?
9. rate ใช้กี่ตำแหน่ง (§5.1 = 4, §3.3 = 5; backend = Decimal(15,5))?
10. §9.2 Audit: ต้องมีตาราง `gl_jv_activity_log` แยก หรือใช้ระบบ audit กลางได้?

## 6. ขั้นตอนถัดไปที่แนะนำ

1. G3 (Statistic Code validation + permission) ทำได้เลยโดยไม่ต้องรอ BA
2. G12 auto-reverse รอคำตอบ Q4 ก่อนแก้อะไร
