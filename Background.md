## 1. What is the standardization of local government systems?

- Until now, each city hall built its own systems, so every city was different.
- The national government decided: **20 business areas** (児童手当, 住民基本台帳, and others) must follow one national specification.
- More exactly: cities must **move to systems that follow the standard specification**. The systems run on a national cloud (ガバメントクラウド).
- About 10,000 systems missed the deadline.

References:
- Standardization of core systems of local governments: https://www.digital.go.jp/policies/local_governments
- Standard specs for data and integration requirements: https://www.digital.go.jp/policies/local_governments/specification#common-features

### The 20 business areas (set by government ordinance)

児童手当 (child allowance) / 子ども・子育て支援 (child and child-rearing support) / 住民基本台帳 (resident register) / 戸籍の附票 (family register addendum) / 印鑑登録 (seal registration) / 選挙人名簿管理 (voter list) / 固定資産税 (property tax) / 個人住民税 (individual resident tax) / 法人住民税 (corporate resident tax) / 軽自動車税 (light vehicle tax) / 戸籍 (family register) / 就学 (school enrollment) / 健康管理 (health management) / 児童扶養手当 (child support allowance) / 生活保護 (public assistance) / 障害者福祉 (welfare for people with disabilities) / 介護保険 (long-term care insurance) / 国民健康保険 (national health insurance) / 後期高齢者医療 (medical care for the elderly) / 国民年金 (national pension)

Tekigō uses **児童手当** as its subject. (The rehearsal used 児童扶養手当.)

## 2. Kinds of standard specs

| Spec | What it says | Who writes it | Who checks conformance |
|---|---|---|---|
| **機能要件** (functional requirements) | **What the system must be able to do.** One row = one function, with a 7-digit 機能ID and ◎/○/× | **Each ministry** (for 児童手当: こども家庭庁) | **Nobody, at the national level** |
| **データ要件・連携要件** (data and integration requirements) | What **data** the system holds and how it **exchanges data** with other systems | デジタル庁 (with the ministry) | The national **conformance test** (checks data formats) |
| **共通機能** (common functions) | Functions shared by all areas (for example 申請管理, 宛名番号管理) | デジタル庁 | (Functional requirements: again, nobody checks) |

**Tekigō fills this gap: "nobody checks the functional requirements."**

## 3. What are functional requirements? (example: 児童手当)

- The national government wrote a **list** (Excel) that says: "A 児童手当 system must be able to do these things."
- 児童手当 alone has about 400 rows (v1.1: 383, v2.0: 406).
- Each row has a class: **◎ required / ○ optional / × must not be implemented** (set for each type of municipality).

Example rows:

| 機能ID | Meaning (short) | Class |
|---|---|---|
| `0270199` | Automatically decide if a child falls under the 15-day special rule, from the date of the event and the date the documents were submitted | ◎ |
| `0270201` | Automatically decide eligible children and the payment amount, from the child's age group and birth order | ◎ |
| `0270203` | If an application has missing documents, register and release a return or hold (also record the type of missing document) | ◎ |
| `0270217` | Check the review data for errors. If there is an error, show a message and do not approve | ◎ |
| `0270284` | Be able to end the right to the allowance for a person over the income limit | ○ (changed in v2.0; the income limit was removed from the law) |
| `0270410` | Register, edit, delete and look up the 確認書 (confirmation form) for the third child and later | ◎ (new in v2.0) |

## 4. What is a 児童手当 "system"?

- It is a **business system used by city staff** (not an app for citizens).
- What staff do with it:
  - Receive applications (認定請求)
  - Check documents (send back if something is missing)
  - Calculate the amount from the child's age and birth order
  - Check eligibility every year (現況届)

```
Citizen applies → Staff process it in the 児童手当 system → Approval → Payment
```

## 5. What is the problem?

1. A city must prove that the vendor's system meets **all** the ~400 rows.
2. The national tool **checks only data formats**. A person checks by hand whether the amount in `0270201` is correct.
3. **When the law changes, the spec changes too** (for example, the big 児童手当 reform of October 2024). Each time, everything is checked again.

## 6. What is Tekigō?

### Vision

Tekigō uses the national standard spec (機能IDs) to **build** a system, **prove** it, and **update** it when the spec changes.
It is a mechanism that **keeps a system in conformance with the spec, for any business area.**

- There are 20 business areas. The government publishes a spec for each, and the specs keep changing (115 revisions so far).
- Nobody at the national level checks whether each row (機能ID) is met.
- Vendors lack engineers, so they cannot keep up with spec changes.
- Tekigō builds along each ID and proves each ID. When the spec changes, it updates only what changed.

```
児童手当 (now) → other areas (児童扶養手当, etc.) → update every time the spec changes
```

### Scope for Dec 5

We use 児童手当 as the subject, and run the mechanism for real.

- We build a part of the 児童手当 system (intake and document check). We do not build a screen (UI).
- We prove whether each ID (機能ID) in the spec is met.
- We do not inspect existing systems made by other companies. Only what Tekigō builds is in scope.

### New build

- Input: the national spec (Excel) and law parameters (numbers written in the law, such as amounts and age limits)
- Output: a 児童手当 system and the proof result (a verdict for each ID)

### Update (spec revision)

- Input: the new spec, the **existing system** (built earlier), and the previous proof result
- Output: the updated system, the new proof result, and a change report (which IDs changed, and why)
- Only the **changed IDs** are rebuilt. For unchanged IDs, the earlier proof is carried forward.

### What we verify

- Each ID in the spec has an implementation and a test.
- Calculations that depend on the law (amounts, ages) match the law.
- The tests are strong enough (when we plant a bug on purpose, the tests catch it).
- No forbidden functions and no functions outside the spec are present.
- After a change in the spec or the law, an earlier proof is marked as out of date.

### What we do not verify

- Whether a "can do X" function works correctly inside (we only check that an entry point exists).
- Screens (UI).
- Integration with other systems.
- Data formats (this is the scope of the national conformance test).
- Existing systems made by other companies.
- Certification or a guarantee of conformance (we only give evidence to the people who certify).
