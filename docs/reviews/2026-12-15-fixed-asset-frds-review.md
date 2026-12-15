# Review: Fixed Asset FRDs — Pre-Register v1.5, Asset Register v1.5, Asset Group v1.2, Asset Disposal v1.2 (New Concept)

**เอกสารที่ review:** [Drive › Asset](https://drive.google.com/drive/folders/1__ux4JgeYZ-SZ6JTn_OLBFAZLA9bFLLU) (3–6 ธ.ค. 2026, Chatchai Teeropas)
- `Functional Requirement Document — Pre-Register Asset (FRD v1.5).md`
- `Functional Requirement Document — Asset Register (FRD v1.5).md`
- `Functional Requirement Document — Asset Group (FRD v1.2).md`
- `Functional Requirement Document — Asset Disposal (FRD v1.2).md`
- mockup HTML ของแต่ละฉบับ (ไม่ได้ไล่ละเอียด)

**วันที่ review:** 2026-12-15
**เทียบกับ:** [PRD-module-fa.md](../PRD-module-fa.md) (v1.0, 2026-09-22) · `prisma/schema.prisma` FA draft (`tb_asset_category`, `tb_fixed_asset`, `tb_asset_depreciation_run`, `tb_asset_depreciation_entry`, `tb_asset_transfer`, `tb_asset_disposal`)

**กรอบการอ่าน:** FRD เป็น concept ของ BA ไม่ใช่ spec ของเรา จัดเป็น **Adopt** / **Adapt** / **Reject** FRD เขียน DDL แบบ `bu_code` + FK ตรง ต้องแปลงเป็น tenant schema ของเรา

---

## 1. สรุป

**Verdict: Adapt — รับ workflow ใหม่หลายส่วน แต่ยังไม่พร้อมออกแบบ schema**

1. **ของใหม่ที่ควร adopt:** Pre-Register staging, แตก 1 รายการซื้อเป็นหลาย asset code + running no., `calc_depre` flag, Asset Group, Batch Disposal, GL ตัดจำหน่าย 5 บรรทัด
2. **ช่องโหว่ใหญ่ของ FRD:** ไม่มี depreciation run รายเดือนและการ post ค่าเสื่อมเป็น JV เลย (Register out-of-scope ชี้ไป "Procedure" แต่ไม่มีเอกสาร)
3. **คงของเรา:** depreciation run + JV, Declining Balance, Tax vs Book dual schedule, Revaluation, Component, IC transfer
4. **Reject:** ใช้เลข Disposal เป็นเลข JV ตรง ๆ, Re-Post เอกสารที่ post แล้ว
5. **4 ฉบับขัดกันเองหลายจุด** (ดู §4) — ต้องได้คำตอบ Q1, Q2, Q8, Q11, Q13 ก่อนออกแบบ schema

## 2. สิ่งที่แต่ละ FRD กำหนด (ย่อ)

**Pre-Register Asset v1.5**
- Staging ระหว่าง AP/Receiving กับ Register ดึงรายการซื้อที่ลงบัญชีหมวดสินทรัพย์ แล้วแตกเป็น 1 หรือ K asset code (§0–1)
- `carmen_asset_preregister` (unique `bu_code+source_module+source_doc_id+source_line_id`), `carmen_asset_running_seq`, `carmen_asset_setting` (`prereg_source_module` AP|RECEIVING, `asset_code_format` CAT_DEPT|CAT_ONLY, `mapped_account_codes`) (§6)
- Status DRAFT → POSTED, DRAFT ↔ VOID (reason ≥ 3 ตัวอักษร, มี Un-Void, ห้าม hard delete) (§5)
- ไม่ลง GL; ตอน Confirm "คำนวณตารางค่าเสื่อมล่วงหน้า" (§5)
- unit cost = net excl. VAT ÷ qty (4 ทศนิยม) แถวสุดท้ายรับเศษ (§3.2); กระจาย qty แบบ floor + remainder (§3.3); Asset Code `[Cat][Dept]-[Running4]` (§4.2); lock running ด้วย `SELECT FOR UPDATE` (§8)

**Asset Register v1.5**
- ทะเบียน + ค่าเสื่อม + Transfer + Copy + Disposal modal + Void + QR, detail 6 tab (§1)
- `asset_register` (unique `bu_code+asset_code+running_no`), `asset_transfer_history`, `asset_disposal` (§6)
- Field สำคัญ: holder, `calc_depre`, `init_accum_depre`, `initial_qty` / `remain_qty`, `price_per_unit` (4 ทศนิยม), `exchange_rate`, `asset_group_code`, is_expired, บัญชี 3 ขา (cost / accum / depre) แต่ละขามี acc + cost center + dimension
- Status ACTIVE / DISPOSED / VOID; "Active (Expired)" เป็น flag (§6.1)
- ค่าเสื่อมเส้นตรงรายวันเท่านั้น `(cost − init_accum − salvage) ÷ (life × 365)` × จำนวนวันในเดือน (§3.2); `calc_depre=false` → life = 0, salvage = 0, NBV = cost; Expired = NBV ≤ total salvage; salvage default 1 บาท/หน่วย

**Asset Group v1.2**
- กลุ่มแบบ flat ไม่มีลำดับชั้น รวม Cost / Accum / NBV เพื่อแสดงผลเท่านั้น (§0–1)
- `asset_group_header` (code `{CAT}-GRP-{4}`), `asset_register.asset_group_code` nullable (§6)
- 1 asset ต่อ 1 group, ลบ group ไม่ได้ถ้ามี member, ACTIVE / INACTIVE; ไม่ลง GL

**Asset Disposal v1.2**
- 1 เอกสาร = 1 asset, Sale หรือ Write-Off, ตัดบางส่วนตาม qty, Batch Disposal ของที่ expired; เลขที่ `DSP{YY}{MM}-{Running}` ใช้เป็นเลข JV (§0–1)
- `asset_disposal_header`, `asset_disposal_gl_detail`; DRAFT / POSTED / VOID (§6)
- GL 5 บรรทัด (§3.4, §4.2): Dr Cash/Bank (incl. tax), Dr Accum Depre, Gain (Cr) / Loss (Dr) จาก sale excl. VAT − disposed NBV, Cr Asset Cost, Cr Output VAT
- Write-Off บังคับ sale = 0, tax = 0, tax profile Exempt; ติ๊ก Tax Invoice สร้างรายการใน `ar_output_tax_recon`; Edit/Re-Post ได้เมื่อ period OPEN; Void = Reverse JV + คืน remain_qty; Save & Post ใน transaction เดียว (§10)

## 3. Adopt / Adapt / Reject

| # | หัวข้อ | Verdict | เหตุผล / สิ่งที่ปรับ |
|---|--------|---------|---------------------|
| F1 | Asset Register + status | **Adapt** | BA: ACTIVE/DISPOSED/VOID; เรา: ACTIVE/FULLY_DEPRECIATED/DISPOSED/WRITTEN_OFF/TRANSFERRED — ตัดสินว่า fully depreciated เป็น status จริงหรือ derived flag |
| F2 | Straight-line | **Adapt** | BA รายวัน × 365, เรารายเดือน (cost − salvage) / months — ต้องเลือกสูตรเดียว (Q1) |
| F3 | Declining Balance | **คงของเรา** | BA ไม่มี; เก็บเป็น option ใน category (ยานพาหนะ) |
| F4 | Tax vs Book dual schedule (PRD §4.2) | **คงของเรา** | BA ไม่พูดถึง — ถามว่าตัดหรือเลื่อนเฟส |
| F5 | Depreciation run + auto JV | **คงของเรา** | BA ไม่มี; เรามี `tb_asset_depreciation_run` |
| F6 | Pre-Register staging | **Adopt** | ตรง pattern document → ผ่าน AP แล้วเข้า register; ต้องเพิ่ม model |
| F7 | Multi-code split / Copy / Running no. | **Adopt** | ใช้ sequence ต่อ tenant ใน transaction |
| F8 | `calc_depre` flag | **Adopt** | เทียบเท่า category LAND = none; เก็บ flag ที่ asset |
| F9 | `remain_qty` + partial disposal | **Adapt** | ต้องมี qty และ cost ต่อหน่วย; ซับซ้อนกับ NBV รายตัว (Q11) |
| F10 | Disposal GL 5 บรรทัด | **Adopt** | ตรง PRD §3.3 + เพิ่ม Output VAT |
| F11 | Disposal types Sale / Write-Off | **Adapt** | ของเรามี Scrapped/Trade-in/Donation/Lost — ใช้เป็นชนิดย่อยของ Write-Off |
| F12 | เลข Disposal = เลข JV | **Reject** | เอกสารกับ JV แยกกันผ่าน subledger facade, เก็บ `journal_voucher_id` |
| F13 | Tax invoice → `ar_output_tax_recon` | **Adapt** | ผ่าน facade ไม่ insert ตรง; ต้องเช็กว่ามี output tax model |
| F14 | Batch Disposal ของ expired | **Adopt** | ลดงานปลายปี |
| F15 | Re-Post เอกสารที่ post แล้ว | **Reject** | JV ที่ post แล้วห้ามแก้ — ใช้ Void + สร้างใหม่ |
| F16 | Asset Group | **Adopt (ลดขนาด)** | ตารางเดียว + nullable FK, soft delete |
| F17 | Holder, QR, TH/EN, Attachment | **Adapt** | holder + attachment ควรมี; QR/UI เป็นงาน FE |
| F18 | บัญชี 3 ขา + cost center + dimension ต่อขา | **Adopt** | ใกล้ `gl_cost / acc_dep / dep_exp_account_id`; เพิ่ม cost center / dimension ต่อขา |
| F19 | Asset Transfer (ประวัติ + holder, ไม่มี GL) | **Adapt** | ของเรามี GL ตอนย้ายแผนก (PRD §3.4) |
| F20 | Revaluation, Component, IC transfer | **คงของเรา** | BA ไม่มี |
| F21 | Precision unit cost 4 / value 2 ทศนิยม | **Adapt** | ให้ตรง Decimal ของเรา |

## 4. ความไม่สอดคล้องระหว่าง 4 ฉบับ

- **Asset Code:** Pre-Register `[Cat][Dept]-[Running4]` (CO503-0002) vs Register `{Cat}{5-digit}` + running แยก (ME60001-0001) vs Group `{CAT}-GRP-{4}`; Disposal ใช้ตัวอย่าง `GRP-HVAC-A`
- **Group:** Group §0.1 ห้ามลำดับชั้น แต่ Register §1.2 (tab 5), Pre-Register out-of-scope และ Disposal §0.5 / FE-DP-004 พูดถึง Parent-Child
- **Salvage:** Pre-Register §3.4 = 1 บาท/หน่วย vs Register §4.3 = `salvage_per_unit` จาก category
- **ตาราง disposal:** Register §6.2 `asset_disposal` vs Disposal §6.1 `asset_disposal_header` (field ต่างกัน)
- **Disposal จาก Register:** Register §5 บันทึก Disposal History ทันที (ไม่มี draft) vs Disposal DRAFT / POSTED / VOID
- **Void vs Re-Post:** Disposal §0.1 Reverse JV vs §0.4 Re-Post ทับรายการเดิม
- **Hard delete:** Group ลบจริง ส่วนฉบับอื่นห้าม hard delete

## 5. คำถามถึง BA (20 ข้อ)

1. **สูตรค่าเสื่อม:** รายวัน (× 365, ปีอธิกสุรทินไม่ตรง) หรือรายเดือน? เดือนแรก/เดือนสุดท้ายนับอย่างไร?
2. **Depreciation run และ JV:** ทั้ง 4 ฉบับไม่ระบุ run รายเดือนและการ post ค่าเสื่อมเข้า GL — จะมี FRD แยกไหม?
3. **Pre-Register §5 vs Register §3.2:** Confirm "คำนวณตารางค่าเสื่อมล่วงหน้า" — ถ้า acquire date อยู่ใน period ที่ปิดแล้วทำอย่างไร?
4. **Salvage:** 1 บาท/หน่วย (Pre-Register §3.4) หรือ `salvage_per_unit` จาก category (Register §4.3)? ถ้า `calc_depre=false` แล้วสลับกลับ salvage เป็นเท่าไร?
5. **Asset Code:** รูปแบบไหนถูก และ varchar(15) พอไหม?
6. **Status:** ต้องการ status แยกสำหรับ fully depreciated ไหม หรือใช้ flag "Active (Expired)"?
7. **Category:** ตาราง category มีบัญชี 3 ขาครบไหม และมี FRD ของ Asset Category / Setting ไหม?
8. **Group:** มี parent หรือไม่?
9. **Group code ใน Disposal:** `GRP-HVAC-A` ไม่ตรง `ME-GRP-0001`
10. **Group เมื่อ member ถูก dispose หมด:** Disposal แค่ warning ไม่ถอด member — group จะเป็นอย่างไร?
11. **Partial disposal:** Register §3.4 ใช้ `r = disposal_qty / remain_qty` — ถ้าเคยตัดบางส่วนแล้ว cost / accum ย้อนหลังคิดอย่างไร? ตาราง disposal ตัวไหนเป็นตัวจริง?
12. **Disposal จาก Register:** สร้างได้โดยไม่ผ่าน Disposal module หรือไม่?
13. **Void vs Re-Post:** ขอใช้ Void + สร้างใหม่แทน Re-Post ได้ไหม?
14. **Output VAT ตอน Write-Off:** Exempt ต่างจาก VAT 0% — ตรวจกับ tax recon แล้วหรือยัง? `ar_output_tax_recon` มีจริงไหม?
15. **บัญชีใน GL 5 บรรทัด:** Cash/Bank, Gain/Loss, Output VAT ผู้ใช้เลือกเองหรือมาจาก setting? cost center / dimension ของแต่ละบรรทัดมาจากไหน?
16. **Gain/Loss:** ยืนยันว่าไม่รวม VAT ทุกที่ (Disposal §3.3 vs Register §3.4)
17. **Expired:** `is_expired` คำนวณเมื่อไร และ "Expired Date" คือวันที่ NBV ถึง salvage หรือวันครบอายุ?
18. **สิทธิ์:** ขอรายการ permission ทั้งชุด (`AS_PREREG_*`, Void, Transfer, Delete) ให้ตรง RBAC
19. **Hard delete ของ Group:** ใช้ soft delete ได้ไหม?
20. **ชื่อระบบ:** เอกสารยังเรียก "Carmen Cloud ERP" — ใช้ Carmen Blue

## 6. ขั้นตอนถัดไปที่แนะนำ

1. ส่ง Q1, Q2, Q8, Q11, Q13 ให้ BA ก่อน — เป็นตัวกำหนด schema
2. เมื่อได้คำตอบ อัปเดต `PRD-module-fa.md` และ FA draft ใน `schema.prisma` (เพิ่ม pre-register, running seq, group, disposal GL detail)
