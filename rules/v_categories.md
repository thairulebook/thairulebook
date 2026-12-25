# The official e-Visa portal sorts every application into ten categories — Diplomatic, Official, Tourist, Transit, Non-Immigrant, Courtesy, SMART, LTR, DTV and Thailand Privilege Card — and each purpose of visit carries a fixed code: TR tourist, MT medical, TS transit, B business or employment, ED study, O family or retirement, R religion, RS research, M media, F official, SE and PE privilege.

*ระบบวีซ่าอิเล็กทรอนิกส์จัดคำร้องทุกคำร้องเข้าสิบประเภท ได้แก่ ทูต ราชการ ท่องเที่ยว ผ่าน ด่านชั่วคราว เฉพาะกิจ สมาร์ท ผู้พำนักระยะยาว ดีทีวี และบัตรไทยพริวิเลจ และแต่ละจุดประสงค์การเดินทางมีรหัสกำกับประจำ เช่น ท่องเที่ยว การแพทย์ ผ่านราชอาณาจักร ทำงานหรือธุรกิจ ศึกษา ครอบครัวและวัยเกษียณ ศาสนา วิจัย สื่อสารมวลชน ราชการ และพริวิเลจ*

`v_categories` · status **published** · confidence **high** · read **2026-12-25**

**Source.** Thai e-Visa portal master data: visa categories and sub-type codes — Ministry of Foreign Affairs, Thai e-Visa (thaievisa.go.th) (primary). <https://www.thaievisa.go.th/ApiGateway/masterdata/visa>

Bytes retained by the project (digest: `1c2656cbc701c8efeabdf11dbbdd3a920895ab23353835705845178d52c8c8cd`); the official document is at <https://www.thaievisa.go.th/ApiGateway/masterdata/visa>.
Retrieved 2026-12-25.

```
"5":"Tourist Visa" … "88":{"category":"SE","name":"Special Entry Visa (SE) (Member of the Thailand Privilege Program)"} … "89":{"category":"PE","name":"Privilege Entry Visa (PE) (Member of the Thailand Privilege Program)"}
```

> Read from the retained portal payload on 2026-12-25: ten categories and sixty sub-type codes, with the purposes-of-visit roster retained beside it as s_evisa_purpose. The payload carries no length of stay per code; stay facts live with their own rules (x_fin_marriage, pr_visa_class, dtv_params, ltr_criteria, smart_thresholds). Portal pages are the most volatile class in the corpus: re-pull and diff every six months.

Cited in: [Thailand Tourist Visa (TR): What You Need and What It Costs](/guides/thai-tourist-visa/) · [Thailand Retirement Visa: O-A and O-X Requirements Compared](/guides/thai-retirement-visa/) · [Thailand Education (ED) Visa: Which Code, Which Documents](/guides/thai-education-visa/) · [Thailand Non-B Visa: Meetings, Business, and Taking a Job](/guides/thai-business-visa/) · [Thailand DTV: What the 5-Year Visa Requires](/guides/thai-dtv-visa/) · [Thailand Privilege Visa: Membership Tiers and the Entry Paper](/guides/thailand-privilege-visa/)

Part of the rule corpus 0.19.0, researched 2026-12-23.

Not legal advice. thairulebook is an independent reference; it is not affiliated with any Thai government agency and does not guarantee currency. Every rule states what a named, dated source says — flagged, cited, and last verified on the shown date. Official practice may differ from the text, vary by office, or involve discretion. Research results are computed readings of those sources for the answers given, not determinations about anyone’s status. Rules change: verify against the cited instrument before relying on anything here, and take decisions about your stay, work or taxes to a qualified Thai lawyer. The project accepts no liability for actions taken on this material.

Licensed CC BY 4.0 — attribution: "thairulebook rule corpus", https://thairulebook.com/dataset/rules.json.
