# The portal’s family lane ("to stay with Thai family residing in Thailand, more than 60 days", code O) asks for the applicant’s passport page and photo, a personal-details statement of the family in Thailand with that family’s ID, passport and stay-permit pages, proof of the relationship — marriage, birth or adoption certificate — and financial evidence of 40,000 baht a month or a 400,000-baht balance.

*ช่องทางครอบครัวของระบบวีซ่าอิเล็กทรอนิกส์ ซึ่งคือจุดประสงค์อยู่ร่วมกับครอบครัวชาวไทยที่พำนักในไทยเกินหกสิบวัน รหัสกลุ่มโอ ต้องใช้หน้าหนังสือเดินทางและรูปถ่ายของผู้ยื่น แบบบันทึกข้อมูลส่วนตัวของครอบครัวในไทยพร้อมสำเนาบัตรประชาชน หนังสือเดินทาง และตราอนุญาตให้อยู่ต่อของครอบครัวนั้น หลักฐานความสัมพันธ์ เช่น ทะเบียนสมรส สูติบัตร หรือใบรับบุตรบุญธรรม และหลักฐานการเงินรายได้เดือนละ ๔๐,๐๐๐ บาท หรือเงินคงเหลือ ๔๐๐,๐๐๐ บาท*

`v_docs_family` · status **published** · confidence **high** · read **2026-12-25**

**Source.** Thai e-Visa portal master data: per-visa document rosters, entries and consular mapping — Ministry of Foreign Affairs, Thai e-Visa (thaievisa.go.th) (primary). <https://www.thaievisa.go.th/ApiGateway/masterdata/all>

Bytes retained by the project (digest: `f100fc92b8a553a23663ff07661a74b3a83f0b492ed91397aff2217ac392f7ca`); the official document is at <https://www.thaievisa.go.th/ApiGateway/masterdata/all>.
Retrieved 2026-12-25.

```
"Personal details of a family in Thailand (e.g., ID card, passport and the visa page and stay permit in Thailand)" … "Proof of relationship to a family in Thailand (e.g., a copy of marriage certificate/birth certificate/certificate of adoption)" … "Financial evidence showing monthly income of no less than 40,000 THB or having the current balance of 400,000 THB"
```

> Read 2026-12-25 from purpose 142 → subtype O2 in the retained payloads. The consular entry visa and the in-country marriage extension are different instruments with matching money tests: x_fin_marriage owns the extension-side 40,000/400,000 arithmetic (its OR-joined third limb is absent from the portal text, which states income or balance only). The street-name map lives in v_categories. Re-pull with the portal on the six-month cadence.

Cited in: [Thailand Marriage Visa (Non-O): Entering on a Thai-Spouse File](/guides/thai-marriage-visa/)

Part of the rule corpus 0.19.0, researched 2026-12-23.

Not legal advice. thairulebook is an independent reference; it is not affiliated with any Thai government agency and does not guarantee currency. Every rule states what a named, dated source says — flagged, cited, and last verified on the shown date. Official practice may differ from the text, vary by office, or involve discretion. Research results are computed readings of those sources for the answers given, not determinations about anyone’s status. Rules change: verify against the cited instrument before relying on anything here, and take decisions about your stay, work or taxes to a qualified Thai lawyer. The project accepts no liability for actions taken on this material.

Licensed CC BY 4.0 — attribution: "thairulebook rule corpus", https://thairulebook.com/dataset/rules.json.
