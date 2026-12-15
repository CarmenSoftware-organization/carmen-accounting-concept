# Review: AP Payment FRD v1.1 — delta จาก gap review v2.16

**เอกสารที่ review:** [Drive › AP › Payment](https://drive.google.com/drive/folders/1no7S8t7idX_melQ8ZPDdHcUdKO3-nRx5) — `Carmen Cloud ERP - AP Payment FRD v1.1.md` (15 พ.ย. 2026, Chatchai Teeropas) เทียบกับ v1.0 ใน subfolder "Version Revision" และ AP Invoice FRD (v4.5.06)
**วันที่ review:** 2026-12-15
**Backend commit:** `carmen-turborepo-backend` main @ `c399873e4`
**เทียบกับ:** [AP Payment gap review v2.16](2026-09-30-ap-payment-frd-v2.16-gap.md) (gap A1–A10, B1–B12, C1–C10)

**กรอบการอ่าน:** FRD เป็น concept ของ BA ไม่ใช่ spec ของเรา และเราไม่แก้ไฟล์บน Drive ไฟล์นี้บันทึกเฉพาะสิ่งที่เปลี่ยนจากรอบก่อน

---

## 1. สรุป

**v1.1 เป็นฉบับต่อจากที่เรา review ไม่ได้เขียนใหม่** Revision History ระบุ "v1.0 21/09/2026: baseline based on AP Payment Screen v2.16" และ "v1.1 15/11/2026: Updated from Base v2.16" ดังนั้น "2.16" ที่เราใช้เรียกคือเลข mockup ไม่ใช่เลข FRD ต่อไปให้อ้าง FRD v1.x

1. **ขัดกับโค้ดตรง ๆ — PV ยอดรวม 0** BA ยืนยันว่า Total Payment = 0 ต้อง Save และ Submit/Post ได้ (§4.2 #3, TC-09) และไม่สร้างบรรทัด Bank เมื่อยอด 0 (§6.3 #2) แต่ backend ปฏิเสธด้วย `AP_PAYMENT_EMPTY` (`apps/micro-business/src/ap/ap-payment/ap-payment.validation.ts:213, 299`) ต้องตัดสินว่าจะแก้โค้ดหรือ push back (ดู Q2)
2. **ตอบแล้ว 3 ข้อ:** C2, C4, C7
3. **Approval (CA-285..288) ยังไม่มีนิยามใน Payment FRD** ไม่มีผลของ Send Back/Reject และไม่มี creator rule ใน FRD ใดเลย สิ่งที่เราทำมาจากการตีความ AP Invoice FRD §3.2/§7
4. **Requirement ใหม่หลายข้อ** ที่ต้องมี master data ใหม่ (`master_payment_type`, `wht_form_master`, default WHT บน vendor)

## 2. สถานะ gap เดิม

| Gap | สถานะใน v1.1 | รายละเอียด |
|-----|-------------|-----------|
| C2 | **Resolved** | §4.2 #6 / ERR_BAL_001: `Invoice = Payment + WHT − OtherExp` ≡ Payment = Invoice − WHT + OtherExp ตรงกับ Cr Bank ในโค้ด |
| C4 | **Resolved** | Currency default จาก Vendor Profile หรือ THB (§3.1) |
| C7 | **Resolved** | เลิก hard-code service 01/02/03/05/06 ดึงจาก `wht_service_type_master` / `wht_form_master` (§6.1) และเพิ่ม PND.54 |
| B4 / C3 | **ยืนยันและชัดขึ้น** | อนุญาตยอด 0 ทั้ง Save และ Post, ไม่มีบรรทัด Bank เมื่อยอด 0, เพิ่ม guardrail Total Invoice ≥ 0 (ERR_NEG_INV_001) และห้ามค่าติดลบใน input — **ขัดกับ `AP_PAYMENT_EMPTY`** |
| B10 | **เปลี่ยน** | ตรวจความสมดุลตั้งแต่ **Save** (§4.1) เดิมยอมให้ draft ไม่สมดุล |
| A4 | **เปลี่ยน** | Dimension เพิ่มเป็น D01–D20 (§3.5, §2) ขณะที่ AP Invoice FRD ใช้ 6 มิติ |
| A2 | **เปลี่ยนบางส่วน** | ยังมี `wht_no` และจำกัด 3 service ต่อ PV; §6.4 ย้ายการพิมพ์ 50 ทวิ / ใบแนบ ภ.ง.ด. / RDPrep ไปโมดูล "Withholding Tax Reconciliation" — ข้อเสนอแยกการจำกัด 3 แถวไปที่ใบรับรองยังไม่ได้ตอบ |
| C1 | ไม่เปลี่ยน | ยังใช้ Input Date กับ Paid Date ปนกัน, Submit ยัง "แสตมป์ Paid Date", Void ตรวจ `paid_date` (§4.1, §7.2) |
| B5 | ไม่เปลี่ยน | ยังมี "User Custom Acc" สำหรับ FX แต่ TC-08 ถูกตัดจาก test matrix |
| B6 | ไม่เปลี่ยน | ยัง "ยกเลิก JV ปกติ" และมี `void_log` |
| B8 | ไม่เปลี่ยน | Tab 2 ยังแก้ไขได้ |
| A8 / C8 | ไม่เปลี่ยน | ยังผูก Input Tax trigger กับ "PV Posted" |
| ที่เหลือ | ไม่เปลี่ยน | C5, C6, C9, C10, A1, A3, A5, A6, A7, A9, A10, B1, B2, B3, B7, B9, B11, B12 — ข้อความเดิมแทบทั้งหมด |

หมายเหตุลำดับหัวข้อ: §6.1 ใหม่คือ Master Data Lookups, aging → §6.2, JV → §6.3, Input Tax → §6.4

## 3. Requirement ใหม่ใน v1.1

| # | FRD | Verdict | เหตุผล / สิ่งที่ปรับ |
|---|-----|---------|---------------------|
| N1 | WHT สร้างอัตโนมัติจาก `default_wht_form`, `default_wht_condition`, `default_wht_service_code` บน vendor (§3.4, §6.1); WHT Form/Condition required, ต้องมี service ≥ 1 แถว, ปุ่ม "Remove WHT Section" (ERR_WHT_REQ_001, ERR_WHT_SVC_MIN) | **Adapt** | ใช้เป็น default ตอนสร้าง PV ไม่ใช่บังคับ; ต้องถามว่าเก็บใน vendor master ส่วนไหน (Q7) |
| N2 | Other Expense แบบ signed (`dr_cr_flag` +Dr/−Cr) ผลรวมติดลบได้ (§3.5, §4.2 #5) | **Adapt** | โค้ดมีแต่ Dr; ต้องรู้บัญชีฝั่ง Cr และผลต่อ Bank ก่อน (Q8) |
| N3 | `master_payment_type` ให้ `gl_account_code`, cost center, dimension อัตโนมัติ; ไม่มีบัญชี = block (ERR_PMT_ACC_MISSING) (§3.3, §6.1) | **Adopt** | ตรงกับงาน Payment Type ที่มีอยู่แล้ว (CA-234/236) |
| N4 | `wht_form_master` กำหนดบัญชี WHT ต่อ form เช่น `2191-053` | **Adapt** | ตอนนี้ใช้ `chart_of_accounts_id` จาก tax profile; ย้ายไป form master ได้แต่ห้าม hard-code เลขบัญชี — สอดคล้องกับงาน WHT Form Master (CA-223) |
| N5 | ห้ามกรอกค่าติดลบ (ERR_NEG_INPUT_002), master-data fetch < 300 ms, TH/EN | **Adopt** | validation ปกติ |
| N6 | CHECK constraint `net_payment_amount >= 0` (§5) | **Adapt** | ทำเป็น validation ใน service ไม่ใช่ DB constraint (pattern เดียวกับ AR Receipt review A7) |

## 4. Approval workflow (เกี่ยวกับ CA-285..288)

- LOA ยัง 3 ขั้น Preparer → Supervisor → FC (§1.2 #2); Submit เมื่อมี LOA → `In Progress` (§4.1)
- **ไม่ได้นิยาม** Send Back และ Reject ใน Payment FRD; สถานะ `Returned` อยู่ใน §3.1 แต่ไม่อยู่ใน badge list §2
- **ไม่มี creator rule** (ผู้สร้างอนุมัติเองไม่ได้) ใน FRD ใดเลย มีเพียง RBAC แยกบทบาท (§9.1) และ Void actor = FC (§7.2)
- แหล่งเดียวที่รองรับ reject = void คือ **AP Invoice FRD** §3.2 (Send Back "ส่งกลับผู้สร้างแก้ไข", Reject "สถานะ Void/Rejected") และ §7 flowchart (Reject → "ยกเลิกเอกสาร คืนยอดงบประมาณ")

**ความเสี่ยง:** งาน approval ที่กำลังทำเป็นการตีความ ควรได้คำตอบ Q3–Q5 ก่อน merge

## 5. AP Invoice FRD (v4.5.06)

Drive `modifiedTime` เป็น 2026-11-15 แต่ revision มีรายการเดียว (2026-09-21) จึง diff ไม่ได้ อาจเปลี่ยนแค่ metadata ข้อสังเกตเมื่อเทียบกับ Payment FRD:

- status enum ต่างกัน: Invoice = Draft/Submitted/Approved/Posted/Void; Payment = Draft/In Progress/Posted/Voided/Returned
- Invoice ใช้ 6 มิติ, Payment ใช้ D01–D20
- Invoice `source` ไม่มี `Auto` แต่ Payment มี
- Invoice Void ถูก block ถ้ามี payment (§8.6)
- Tax Invoice สร้างตอน Submit (§3.5) ไม่ใช่ตอน PV post

## 6. คำถามถึง BA (12 ข้อ)

1. §3.1, §4.1, §7.2: วันที่ที่ขับ GL และตรวจ period คือ Input Date หรือ Paid Date? (C1 ยังไม่ได้คำตอบ)
2. §4.2 #3, TC-09: PV ยอด 0 ต้อง post ได้จริงหรือ ทั้งที่ AP Invoice มี Doc Reference หักกลบ CN/DP อยู่แล้ว (§3.6)? ถ้าใช่ JV ของ PV ยอด 0 มีแค่ Dr AP / Cr AP ใช่ไหม?
3. §4.1, §2: Send Back กลับไปสถานะอะไร (`Draft` หรือ `Returned`)? Reject = Void หรือ Rejected และต่างกันอย่างไร? ขอให้นิยามใน Payment FRD เอง
4. ผู้สร้างเอกสารอนุมัติเองได้ไหม? Preparer คนเดียวกับ Supervisor/FC ได้ไหม?
5. §4.1 Void "Document is Active": `In Progress` void ได้ไหม? Void ต้องเป็น FC เท่านั้นหรือ (§7.2)?
6. §3.4, §8 ERR_WHT_LIMIT_MAX: ขอให้จำกัด 3 แถวที่ระดับใบรับรอง 50 ทวิ ไม่ใช่ที่ PV
7. §6.1: `default_wht_*` อยู่ใน vendor master ส่วนไหน? Vendor มีหลาย service จะ auto-create กี่แถว?
8. §3.5: Other Expense ฝั่ง Credit (ส่วนลด/หักคืน) ใช้บัญชีอะไร และกระทบ Bank อย่างไร?
9. §3.2 / §6.3 #5 vs TC-08 ที่หายไป: บัญชี FX เลือกต่อใบหรือใช้ GL setting?
10. §6.3 #4: Tab 2 ยังแก้ไขได้หรือไม่ (ขัดกับ subledger = GL, B8)?
11. §3.1: `Source` ค่า `Auto` / `Posting` หมายถึงอะไร?
12. §6.4: Input Tax ปลดล็อกเมื่อ PV posted (C8) ยังถูกต้องไหม เมื่อใบกำกับ VAT อยู่ที่ Invoice แล้ว?

## 7. ขั้นตอนถัดไปที่แนะนำ

1. ถาม BA ข้อ Q2 ก่อนตัดสินใจแก้ `AP_PAYMENT_EMPTY` — ถ้า BA ยืนยัน แก้ validation ให้ยอม net = 0 และ JV builder ไม่สร้างบรรทัด Bank
2. ได้คำตอบ Q3–Q5 ก่อน merge งาน approval CA-285..288
3. N3/N4 ผูกกับงาน Payment Type (CA-234/236) และ WHT Form Master (CA-223) ที่กำลังทำ
