# SPEC-001 ตรวจค่าสมาชิกรายเดือนจากอีเมล

เกณฑ์รับงานของสิ่งที่ใช้อยู่จริง เขียนย้อนหลัง 2026-12-31 จาก `PRODUCT.md` และการทดสอบที่มี ไม่ได้เพิ่มความต้องการใหม่

ผู้ใช้คนเดียว รันในเครื่อง อ่านอย่างเดียว

## เกณฑ์รับงาน (acceptance criteria)

| ข้อ | ต้องเป็นจริง | พิสูจน์ด้วย |
|---|---|---|
| AC-01 | อ่านใบแจ้งหนี้จากอีเมลได้ | `tests/test_extractors.py`: "test_extract_invoice_notion" |
| AC-02 | หลักฐานซ้ำรวมเป็นชิ้นเดียว และใช้การจ่ายล่าสุด | `tests/test_registry_store.py`: "test_merge_dedups_evidence_and_keeps_latest_payment" |
| AC-03 | วันต่ออายุข้ามปีถูกต้อง | `tests/test_registry_store.py`: "test_monthly_renewal_rolls_into_next_year" |
| AC-04 | ของที่เจ้าของบอกว่าสำคัญไม่ถูกแนะนำให้เลิก | `tests/test_scoring_recommendations.py`: "test_high_user_value_is_kept_even_without_usage" |
| AC-05 | คำตัดสินของคนไม่ถูกเขียนทับ | `tests/test_scoring_recommendations.py`: "test_human_decisions_on_draft_actions_are_kept" |
| AC-06 | บริการขัดข้องชั่วคราวลองใหม่เอง | `tests/test_http_util.py`: "test_retries_transient_status_then_succeeds" |

## นอกขอบเขต

การยกเลิกหรือจ่ายค่าสมาชิกแทนเจ้าของ
