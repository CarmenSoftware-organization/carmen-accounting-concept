# Review: Bank Reconciliation Module FRD v1.5 (New Concept)

**เอกสารที่ review:** [Drive › Bank Reconciliation](https://drive.google.com/drive/folders/1cttQ0iP-16tIvVQs5yHXsbbhgWBHZFH8) — `FRD - Bank Reconciliation Module (v1.5).md` (29 พ.ย. 2026, Chatchai Teeropas) + mockup `carmen_cloud_erp_bank_reconciliation_v1_5.html` (ไม่ได้ไล่ละเอียด)
**วันที่ review:** 2026-12-15
**Backend commit:** `carmen-turborepo-backend` main @ `c399873e4` (AP Payment, AR Receipt มีแล้ว)
**เทียบกับ:** [PRD-module-cash-bank.md](../PRD-module-cash-bank.md) · `prisma/schema.prisma` (`tb_bank_reconciliation*`, `enum_reconciliation_status`)

**กรอบการอ่าน:** FRD เป็น concept ของ BA ไม่ใช่ spec ของเรา จัดเป็น **Adopt** / **Adapt** / **Reject**

---

## 1. สรุป

**Verdict: Adapt — ใช้ UX และกฎการ match ได้ แต่ต้องเปลี่ยนแกนการ match**

1. **ขัดกับ design หลัก:** FRD จับคู่ statement กับ `gl_jv_detail` (GL-led) แต่ `tb_bank_reconciliation_item` ของเราจับคู่กับ `ap_payment_id` / `ar_receipt_id` (subledger-led) ถ้าใช้ทั้งสองทางโดยไม่มีกฎกัน รายการเดียวจะถูกนับสองครั้ง เพราะ payment/receipt สร้าง JV ของตัวเองด้วย
2. **ควร adopt:** N:M + split, Draft/Commit, hard block การ import ซ้ำ, เครื่องหมายตาม nature ของบัญชี
3. **FRD ขาด:** Dr/Cr ของ "+JV", FX, reopen งวดที่ Commit แล้ว; ชื่อตารางเป็น placeholder ไม่ตรง `tb_bank_*`

## 2. สิ่งที่ FRD กำหนด (ย่อ)

- **Scope (§1.2):** อยู่ใต้ GL > Procedures, Statement-Led, จอ split 70:30 (ซ้าย statement line + JV ที่ match แล้ว, ขวา GL JV detail ที่ค้าง); "+JV" สร้างรายการที่ตกหล่น (ค่าธรรมเนียม ดอกเบี้ย) ในหน้าเดียวกัน; Print Report (BR-10); out of scope: Host-to-Host API, Close Period GL
- **Entities (§3.3):** `mst_bank_account`, `gl_chart_of_accounts` (nature DEBIT/CREDIT), `gl_bank_stmt_line`, `gl_bank_recon_header`, `gl_bank_recon_match_link`, `gl_jv_detail` (`pending_amount`, `matched_amt`, `original_amt`), `stmt_ending_balance`, `has_recon_jv`, `savedDraftSnapshot` — ไม่มี data dictionary ครบ
- **Import (§1.2, BR-02):** .csv / .xlsx / .pdf (AI Table Parser) ≤ 1,000 บรรทัด/เดือน/บัญชี, ไม่มี MT940/OFX; ตรวจ duplicate hash และ period overlap; ยังไม่สร้าง +JV = Overwrite Warning, สร้างแล้ว (`has_recon_jv=true`) = Hard Block
- **Matching:** Auto-Match 3 pass (exact amount/date, date ±2 วัน, same-date batch sum) (BR-06); AI Suggest + Confidence Score + subset-sum ข้ามวัน (BR-07); Manual; N:M ทั้งสองฝั่ง, split JV ได้ โดย Σ|Matched| ≤ |Original|; |ΣJV| > |ΣStmt| เปิด Split Prompt
- **Status:** line = Match / Partial / Pending; งวด = IN PROGRESS / COMMITTED (read-only ยกเว้น Print); Save Draft, Cancel = rollback ไป snapshot
- **Sign (§3.2):** ฝั่ง GL = Debit − Credit ถ้า nature DEBIT (กลับกันถ้า CREDIT); deposit บน statement = +
- **Proof (§4.2):** Variance = EB_stmt − (EB_jv_rec + Δopen) ต้องเป็น 0; OB_stmt จาก `stmt_ending_balance` งวดก่อน, OB_gl จากยอดสะสม

## 3. Adopt / Adapt / Reject

| # | FRD | ของเรา | Verdict | เหตุผล / สิ่งที่ปรับ |
|---|-----|--------|---------|---------------------|
| B1 | Match กับ `gl_jv_detail` | match กับ AP Payment / AR Receipt | **Adapt** | 2 ทาง: match payment/receipt ก่อน, match JV ตรงเฉพาะรายการไม่มีเอกสารต้นทาง; ห้าม match JV ที่ payment/receipt สร้าง |
| B2 | Import CSV/xlsx | PRD: CSV/MT940/OFX/Manual | **Adapt** | เริ่ม CSV/xlsx, เก็บ MT940/OFX ไว้ (ธนาคารไทยใช้น้อย) |
| B3 | Import PDF ด้วย AI | — | **Reject (defer)** | เสี่ยงอ่านผิดในเฟสแรก |
| B4 | Auto-match 3 pass | PRD: amount + date + reference | **Adapt** | ใช้ 3 pass แต่ต้องรวม reference / เลขเช็ค ที่ FRD ไม่มี |
| B5 | Status line Match/Partial/Pending | PRD 4 ค่า; `enum_reconciliation_status` 5 ค่า | **Adapt** | เพิ่ม Partial (derive จาก matched vs amount), เก็บ auto/manual ไว้เพื่อ audit |
| B6 | N:M + split, Σ matched ≤ original | 1 item ต่อ line+doc + `matched_amount` | **Adopt** | เพิ่ม constraint ไม่เกิน original |
| B7 | Draft / Commit (lock) | `is_balanced` เท่านั้น | **Adopt** | เพิ่ม status ที่ `tb_bank_reconciliation` |
| B8 | Hard block import ซ้ำเมื่อมี +JV แล้ว | — | **Adopt** | ป้องกันข้อมูลซ้ำ |
| B9 | "+JV" ในหน้า recon | PRD: Adjustment ต้อง review ก่อน post | **Adapt** | สร้างเป็น draft JV รอ accountant review |
| B10 | Sign ตาม account nature | — | **Adopt** | |
| B11 | Print report + proof | PRD: Bank ± Outstanding = Book | **Adapt** | ใช้ proof ของ FRD แต่ต้องแสดง outstanding cheques / deposits in transit ด้วย (FRD เรียก "Unreconciled/Timing Items") |
| B12 | ชื่อตาราง `gl_bank_*`, `mst_bank_account` | `tb_bank_*` | **Reject** | ใช้ชื่อของเรา |

## 4. สิ่งที่ AP Payment / AR Receipt ต้องมีเพื่อให้ recon ได้

`bank_account_id`, ยอด base + currency/rate, วันที่ cleared (`paid_date` / `cleared_date`), `payment_method`, `cheque_no` / transfer ref (ใช้ match reference), `bank_charge_amount` / `wht_amount` (ยอดที่ธนาคารตัดจริง), สถานะ posted + เลข JV ที่สร้าง (กันนับซ้ำ), `reconciled_status` / `matched_amount` (derive Partial), และเช็คต้องมีสถานะ outstanding จนกว่าจะ clear

## 5. คำถามถึง BA (12 ข้อ)

1. §1.2, §3.3: match กับ `gl_jv_detail` อย่างเดียว หรือ match กับ AP Payment / AR Receipt ด้วย? ถ้า payment สร้าง JV แล้วจะกันนับซ้ำอย่างไร?
2. §1.2 / BR-02: ทำไมไม่รองรับ MT940/OFX? PDF ผ่าน AI ใช้กับธนาคารไหน และ column mapping ของแต่ละธนาคารกำหนดที่ไหน?
3. BR-06: Pass 1–3 ใช้ reference / เลขเช็คด้วยไหม? "Same-Date Batch Sum" จำกัดกี่รายการ?
4. BR-07: น้ำหนัก Confidence Score และ threshold ที่ยอมให้ Apply All AI Matches คืออะไร?
5. BR-08: +JV ลง Dr/Cr อะไร (bank charge, interest, WHT บนดอกเบี้ย)? post ทันทีหรือรอ review? ใช้ prefix เดียวกับ JV ปกติไหม?
6. §4.1 Commit: ต้องให้ GL period ยังเปิดอยู่ไหม? งวดที่ Commit แล้ว reopen ได้ไหม (ไม่มีปุ่ม)?
7. §4.2: OB_gl ของงวดแรกที่เริ่มใช้ระบบ และกรณีงวดก่อนยังไม่ Commit จัดการอย่างไร?
8. §1.2: เช็คค้างจ่าย และ deposit in transit ที่ข้ามงวด มี lifecycle อย่างไร นอกจากแสดงในรายงาน?
9. Multi-currency: FX gain/loss ตอน match บัญชีสกุลเงินอื่น?
10. §3.1, §3.3: ชื่อตาราง `gl_bank_*`, `mst_bank_account` เป็นชื่อจริงหรือ placeholder?
11. §1.2: "1,000 บรรทัด/เดือน" มาจากไหน (โรงแรมใหญ่เกินได้) และ Department filter ผูกกับ JV อย่างไร?
12. §3.3 Approval Sign-off: LOA ใช้ engine เดียวกับ AP/AR approval ไหม?

## 6. ขั้นตอนถัดไปที่แนะนำ

1. ได้คำตอบ Q1 ก่อนออกแบบ — กำหนดแกนการ match
2. ตรวจว่า AP Payment / AR Receipt มี field ตาม §4 ครบ (เลขเช็ค, cleared date) ก่อนเริ่ม Cash & Bank
