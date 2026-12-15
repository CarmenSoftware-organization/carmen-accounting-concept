---
title: "เลข 2.16 ของ AP Payment คือเลขของ mockup ส่วน FRD นับเวอร์ชันเป็น v1.x"
author: Thammanoon
date: 2026-12-15
branch: docs/frd-reviews-2026-12-15
cost: { minutes: 13, tokens: 160668 }
id: l-6b6cdf5c
scope: repo
status: active
src: agent
touches:
  - docs/reviews/2026-12-15-ap-payment-frd-v1.1-delta.md
  - docs/reviews/2026-12-15-bank-reconciliation-frd-v1.5-review.md
  - docs/reviews/2026-12-15-fixed-asset-frds-review.md
  - docs/reviews/2026-12-15-gl-jv-fast-entry-frd-v1.2-review.md
  - docs/reviews/2026-09-30-ap-payment-frd-v2.16-gap.md
---

## Decided
ให้อ้างอิง FRD ของ BA ด้วยเลขเวอร์ชันของ FRD (v1.0, v1.1, ...) ไม่ใช้เลขของ mockup เพราะ FRD AP Payment ที่รอบก่อนเรียกว่า "v2.16" ที่จริงคือ FRD v1.0 ซึ่งเขียนจากหน้าจอ mockup v2.16 ฉบับ v1.1 (15 พ.ย. 2026) เป็นฉบับต่อจากฉบับเดิม ไม่ได้เขียนใหม่ทั้งฉบับ

## Watch out
- BA ย้ายฉบับเก่าไปไว้ใน subfolder "Version Revision" แล้ววางฉบับใหม่ไว้ที่ folder หลัก ให้ดู Revision History ในเอกสารก่อนสรุปว่าเป็นเอกสารใหม่
- เลขเวอร์ชันในหัวเอกสารกับในเนื้อหาอาจไม่ตรงกัน (เช่น GL JV Fast Entry หัวเป็น V1.2 แต่ §1.1 ยังเขียน 1.1)
- `modifiedTime` บน Drive ขยับได้โดยเนื้อหาไม่เปลี่ยน (AP Invoice FRD มี revision เดียวตั้งแต่ 21 ก.ย.) ให้เช็ก list_file_revisions ก่อน

In the code:
- docs/reviews/2026-09-30-ap-payment-frd-v2.16-gap.md (ชื่อไฟล์เดิมยังใช้ v2.16)
- docs/reviews/2026-12-15-ap-payment-frd-v1.1-delta.md
