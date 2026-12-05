# Tekigō 全体像・今回の範囲・将来像 / Big Picture, Scope This Time, and Future Vision

2026-12-05

英語版は下にあります。(English version is below.) → [English version](#english-version)

Tekigō は、AI が作る自治体システムが国の仕様(機能ID)を満たすかを確認する、ソフトウェアファクトリーの1つの機能です。今回は画面からソースコード全体をインポートして実行し(開発中)、将来は CI に組み込みます。この文書は、チーム全員が同じ理解を持ち、動画を作るための土台です。

## 全体像

地方公共団体の基幹業務システムを、フェーズ1〜8のすべてで AI が作る。これが目指すソフトウェアファクトリーの姿(将来像)です。Tekigō はその中の1つの機能で、フェーズ5のコードレビューのうち、国の仕様に合っているかを見ます。

```mermaid
flowchart LR
    P1["1 仕様・要件"] --> P2["2 設計"] --> P3["3 コード生成"] --> P4["4 テスト・QA"]
    P4 --> P5["5 コードレビュー"] --> P6["6 デプロイ・基盤"] --> P7["7 運用・監視"] --> P8["8 保守・移行"]
    P5 -.- T["Tekigō = 仕様適合のレビュー<br/>(機能IDごとの証拠)"]
    style P5 fill:#e3eefc,stroke:#2a6fdb,stroke-width:2px
    style T fill:#ffffff,stroke:#2a6fdb
```

Security などのレビューは別の機能です。Tekigō は見ません。

## Tekigō の役割

Tekigō は、ソフトウェア開発の8フェーズのうち、フェーズ5「Code Review」の中の「仕様適合のレビュー」を担当します。

| 項目 | 内容 |
|---|---|
| やること | AI が作ったコードが、機能IDごとに国の仕様を満たすか確認する |
| 出すもの | 機能IDごとのステータス(実装済み、未実装、エラーなど)と、その証拠 |
| 見ないもの | Security(脆弱性、秘密情報など)。別のレビューの役割 |
| 言い方 | 「証拠を出す」。「保証」「認定」とは言わない |

## 今回開発するもの(児童手当)

対象は児童手当です。仕様書は [こども家庭庁の公開ページ](https://www.cfa.go.jp/jichitaijoho_system/jidouteate) にあり、版ごとにファイルがあります。業務フローの各項目には、機能IDが対応しています。

| 項目 | 内容 | 状況 |
|---|---|---|
| 仕様適合のチェック | 児童手当の機能IDごとに、実装を確認する | 今回作る |
| チェックされる側のシステム | Paperclip の AI エージェントが作った児童手当システム(jidou-kit) | 今回 |
| 結果の画面 | チェックが走ると、URL で業務フローの図が出る。状態ごとに色分けされる。項目をクリックすると、機能IDごとの詳細ステータスが分かる | 別のメンバーが開発中。今回見せる |
| 実行方法 | 画面からソースコード全体をインポートして実行 | 今回。開発中 |

## 将来像(設計思想)

次の5つは設計思想です。今回は作りません。

- **CI で実行する。** コードが変わるたびに、チェックが自動で走る。
- **仕様書を Git で版管理する。** 版ごとのファイルをダウンロードし、Git で管理する。
- **仕様書を自動で更新する。** ファイルが更新されたら、自動でダウンロードして、管理中のファイルを更新する。
- **ファクトリー全体を AI で作る。** フェーズ1〜8 を、すべて AI で作る。
- **対象を広げる。** [デジタル庁が示す標準化対象の20業務](https://www.digital.go.jp/policies/local_governments)すべてを対象にする。

標準化対象の20業務(政令で指定。[出典](https://www.digital.go.jp/policies/local_governments)): 児童手当、子ども・子育て支援、住民基本台帳、戸籍の附票、印鑑登録、選挙人名簿管理、固定資産税、個人住民税、法人住民税、軽自動車税、戸籍、就学、健康管理、児童扶養手当、生活保護、障害者福祉、介護保険、国民健康保険、後期高齢者医療、国民年金。今回の対象は、このうち児童手当。

## 今回と将来の違い

| 項目 | 今回 | 将来(設計思想) |
|---|---|---|
| 実行 | 画面からソースコード全体をインポートして実行(開発中) | CI で自動実行 |
| 仕様書の取得と版管理 | 公式の Excel を手でダウンロードし、Git に置いている。Excel から JSON に変換して使う。児童手当は v1.0、v1.1、v2.0(正誤表あり)がある | 版ごとのファイルを Git で管理する |
| 仕様書の更新 | 手作業。自動では更新していない | 更新を検知して、自動で取得し、管理中のファイルを更新する |
| 結果の見方 | URL で業務フローの図を開く。状態ごとの色分けと、機能IDごとの詳細 | 同じ |
| 対象 | 児童手当 | 標準化対象の20業務すべて |

## 動画を作るときの要点

**動画で必ず伝えること**

1. Tekigō は、全フェーズ AI で作るファクトリーの中の、1つの機能。担当は Code Review の「仕様適合のレビュー」。
2. 今回の対象は児童手当。
3. フェーズ2、6、7(設計、デプロイ、運用)は、図に出すだけにする。

**今回見せるもの**

- 画面からソースコード全体をインポートして、チェックを実行する(開発中)。
- URL で業務フローの図が開く。状態ごとに色分けされている。
- 項目をクリックすると、機能IDごとの詳細ステータスが分かる。

**将来像として語るもの(「設計です」と言う)**

- CI での自動実行、仕様書の版管理、自動更新、ファクトリー全体の AI 化。

---

# English version

Tekigō is one function of a software factory. It checks that a system built by AI meets the national spec (function IDs). This time, you import the whole source code on a screen and run the check (in development). In the future, it will run in CI. This page gives the team one shared view. It is also the base for the video.

## Big picture

The goal: AI builds a local government core system in all 8 phases of software development. This is the future vision of the software factory. Tekigō is one function in it. It does the "spec conformance review" part of phase 5, Code Review.

1. Specification & Requirements
2. Architecture & Design
3. Code Generation & AI Agents
4. Testing & QA
5. **Code Review: this is where Tekigō sits** (spec conformance review only; Security is a separate function)
6. Deployment & Infrastructure
7. Operations & Monitoring
8. Maintenance & Migration

## What Tekigō does

| Item | Detail |
|---|---|
| What it does | Checks, per function ID, that the code AI built meets the national spec |
| What it gives | A status per function ID (implemented, not implemented, error, and so on) with evidence |
| What it does not check | Security (vulnerabilities, secrets, and so on). That is a separate review |
| Wording | "We give evidence." We do not say "guarantee" or "certify" |

## What we build this time (児童手当, Child Allowance)

The target is 児童手当. The spec is on the [Children and Families Agency page](https://www.cfa.go.jp/jichitaijoho_system/jidouteate). There is one file for each version. Each item in the business flow maps to function IDs.

| Item | Detail | Status |
|---|---|---|
| Spec conformance check | Check the implementation per function ID of 児童手当 | Build this time |
| System being checked | The 児童手当 system built by Paperclip AI agents (jidou-kit) | This time |
| Result screen | When the check runs, a URL shows the business flow diagram. Colors show the status. Click an item to see the detail status per function ID | In development by another member. We will show it |
| How to run | Import the whole source code on a screen and run the check | This time. In development |

## Future vision (design ideas)

The next 5 items are design ideas. We do not build them this time.

- **Run in CI.** The check runs automatically every time the code changes.
- **Manage specs in Git by version.** Download the file for each version and keep it in Git.
- **Update specs automatically.** When a file is updated, download it automatically and update the managed file.
- **Build the whole factory with AI.** All of phases 1 to 8.
- **Widen the target.** All 20 standardized business areas shown by the [Digital Agency](https://www.digital.go.jp/policies/local_governments).

The 20 areas (set by government order; [source](https://www.digital.go.jp/policies/local_governments)): 児童手当 (Child Allowance), 子ども・子育て支援 (child and child-rearing support), 住民基本台帳 (resident register), 戸籍の附票 (family register supplement), 印鑑登録 (seal registration), 選挙人名簿管理 (voter roll management), 固定資産税 (fixed asset tax), 個人住民税 (individual resident tax), 法人住民税 (corporate resident tax), 軽自動車税 (light vehicle tax), 戸籍 (family register), 就学 (school enrollment), 健康管理 (health management), 児童扶養手当 (Child Rearing Allowance), 生活保護 (public assistance), 障害者福祉 (welfare for people with disabilities), 介護保険 (long-term care insurance), 国民健康保険 (national health insurance), 後期高齢者医療 (medical care for the late-stage elderly), 国民年金 (national pension). This time, the target is 児童手当.

## This time and the future

| Item | This time (current facts) | Future (design idea) |
|---|---|---|
| How to run | Import the whole source code on a screen and run (in development) | Run automatically in CI |
| Get and version specs | We download the official Excel files by hand and keep them in Git. We convert Excel to JSON. 児童手当 has v1.0, v1.1, and v2.0 (with errata) | Keep the file for each version in Git |
| Update specs | By hand. Not automatic | Detect updates, fetch them automatically, and update the managed file |
| How to see results | Open a URL. A business flow diagram with colors by status, and detail per function ID | Same |
| Target | 児童手当 | All 20 standardized business areas |

## Notes for making the video

**Always say**

1. Tekigō is one function in a factory where AI builds in all phases. It does the "spec conformance review" in Code Review.
2. The target this time is 児童手当.
3. Phases 2, 6, and 7 (design, deploy, operations): show them in the diagram only.

**Show this time**

- Import the whole source code on a screen and run the check (in development).
- A URL opens the business flow diagram, colored by status.
- Click an item to see the detail status per function ID.

**Talk about as the future (say "this is a design")**

- Automatic run in CI, spec version management, automatic update, and AI for the whole factory.
