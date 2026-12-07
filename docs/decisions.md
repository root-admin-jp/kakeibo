# 決定事項ログ - Kakeibo

最終更新: 2026-11-10（本人の回答を反映）

## 確定した決定

| ID | 項目 | 決定 | 備考 |
|---|---|---|---|
| A1 | GitHub | ユーザー名 `root-admin-jp`、リポジトリ名 `kakeibo` | 2026-11-07に本人が Private を選択（2026-11-08に Public 化方針へ変更、決定J） |
| A2 | アプリ名 | `Kakeibo` | |
| A3 | 利用範囲 | 将来一般公開の可能性あり | マルチユーザー前提、ユーザー間データ分離を最初から設計する |
| B1 | 金融機関連携対象 | イオン銀行、みずほ銀行、PayPay銀行、SBI証券、モバイルWAON、モバイルSuica、静岡銀行、浜松磐田信用金庫 | PayPay銀行は回答で重複記載があったため1件に統合 |
| B1 | Phase 1方式 | CSV取り込みでよい | 汎用CSV（MF形式）を第1対応とし、各機関CSVは Phase 2 で機関別マッピングを調査して追加 |
| B2 | 認証 | メール + パスワード | パスワードはハッシュのみ保存 |
| B3 | 共有・招待 | 不要 | 家族共有・招待機能は作らない。各ユーザーは自分のデータだけを持つ |
| B4 | 通貨・言語 | 日本円 (JPY)、日本語のみ | |
| C | 技術構成 | 提案どおり | API: Spring Boot 3 / Gradle / Flyway + jOOQ / REST + OpenAPI。UI: Nuxt 3 + TypeScript + SSR / Tailwind。当面ローカル開発 (docker-compose)。MVP: ログイン、口座、収支CRUD、カテゴリ、月次ダッシュボード、CSV入出力 ※DBアクセスは後の決定 D で MyBatis に変更 |
| D | DBアクセス | MyBatis（jOOQでもJdbcTemplateでもなく） | 2026-11-07に本人が「JOOQではなく、mybatisを使って」と指示。mybatis-spring-boot-starter 3.0.3、SQLはXML Mapper。詳細は ADR-0009（ADR-0008 は Superseded） |
| E | 設計書 | 専用リポジトリ `root-admin-jp/kakeibo-docs` へ自動生成・自動同期 | 2026-11-07に本人が希望。main更新のたびに Actions がソースから再生成して同期（Deploy Key方式）。詳細は ADR-0010 |
| F | Spring Boot バージョン | 3.5.16（3.5系最新）へアップグレード | 2026-11-07、Snyk 初回スキャンの API 68件（CRITICAL 16 / HIGH 52）を受けて本人が承認。Boot 4 は変更幅が大きいため見送り。詳細は ADR-0011 |
| G | Nuxt バージョン | 4.6.4 へ移行（app/ 構成へ移動） | 2026-11-07、Nuxt 3 が EOL（2026-07-31）でセキュリティ修正が来ないことと Snyk Web HIGH 3件を受けて本人が承認。ブランチで検証してからマージ。詳細は ADR-0012 |
| H | PR レビュー運用 | main は PR 経由必須とし、レビューは Muse が担当する | 2026-11-07、Copilot のコードレビューが無料プランでは使えないため代替として本人が決定。main への取り込みは PR 経由必須で、Public 化（決定J）後はルールセットでも機械的に強制している（決定K、kakeibo-docs は例外）。詳細は docs/development-workflow.md |
| I | Spring Boot バージョン | 4.1.2 へアップグレード | 2026-11-07、Snyk API 残り9件（Framework 6.2 / Security 6.5 由来で Boot 4 でのみ解消可）への対応として本人が指示。ADR-0011 の暫定パッチ上書きは撤去。詳細は ADR-0013 |
| J | リポジトリ公開範囲 | kakeibo / kakeibo-docs / kakeibo-local の3リポジトリは将来的に Public 化する。Private 前提の記載は置かない | 2026-11-08に本人が方針を提示し、同日3リポジトリを Public 化した。GHCR のイメージ（kakeibo-api / kakeibo-web）も同日 Public 化済み。過去の ADR 等の決定記録は履歴として残す |
| K | main のルールセット | kakeibo / kakeibo-local の main はルールセットで PR 必須とする（kakeibo は CI の api / web 成功も必須）。承認必須数1とコードオーナーレビュー必須（.github/CODEOWNERS で全ファイルを本人に割当）も設定し、本人以外のアカウントが作った PR は本人の承認なしにマージできない。リポジトリ管理者（本人アカウント）は PR マージ時のみバイパス可（本人が作者の PR は自己承認できないため、このバイパスでマージする）。kakeibo-docs は自動同期の直接 push を守るため PR 必須の対象外とし、削除・force push の禁止のみ設定 | 2026-11-08に本人が決定（kakeibo-docs の例外も本人が承認）。承認必須の追加も同日本人の要望による。同日、タグのルールセット（tag-protection）でタグの作成・更新・削除を管理者以外禁止とし、リリース作成も実質的に本人のみに制限した。詳細は docs/development-workflow.md |
| L | GitHub アカウント名 | アカウント名を `root-admin-jp` に変更し、旧アカウント名の痕跡を全リポジトリのファイルと git 履歴から削除した | 2026-11-08に本人が決定・実施。デプロイを前に本名由来のアカウント名を改めたもの。履歴は filter-repo で author/committer・メール形式・本文中の旧名を一括置換 |
| M | UI の CSS フレームワーク | Tailwind CSS から Bootstrap（5.3.8）へ移行する | 2026-11-09に本人が指示。デザインを Bootstrap のコンポーネント／ユーティリティで構成する。@nuxtjs/tailwindcss は除去し、Bootstrap の CSS を nuxt.config の css で読み込む（JS は現行 UI で不要なため読み込まない）。画面構成・文言・操作は変えず、クラス置換のみ。決定 C の「Tailwind」はこの決定で置き換える |
| N | 他アカウント作成 PR の承認 | 本人以外のアカウントが作成した PR は、Muse のレビューが OK なら Muse が approve してからマージする | 2026-11-09に本人が指示。決定 K の「本人の承認なしにマージできない」を、Muse がレビュー OK 時に承認を代行する形に運用変更するもの（Dependabot の PR を含む）。本人が作者の PR は自己承認できないため、従来どおりレビューコメント＋管理者バイパスでマージする |
| O | 認証方式 | パスワードレスに移行する: 登録・ログインはメール OTP（ワンタイムコード）に統一し、パスワード認証は撤去する。パスキー（WebAuthn）も設定できるようにする | 2026-11-09に本人が指示。現行方式は登録時にメールアドレスの本人確認がない問題への対応を兼ねる。メール送信は SMTP の共通口＋環境変数設定とし、開発時はログ出力モードで進める（送信サービスの選定はデプロイ時、第一候補は Oracle Cloud Email Delivery）。詳細は ADR-0014。決定 B2 の認証方式はこの決定で置き換える |
| P | 口座の残高設定 | 口座の作成・編集時に「現在の残高」を設定できるようにする。差額の扱いは保存時に選べる: 「残高調整」の取引として記録する（月次収支・カテゴリ別集計からは除外）か、取引に残さず口座の基準値として保持するか。新規作成時も設定でき、マイナス残高も許可する | 2026-11-09に本人が決定（記録方法は差額を取引化する方式を採用しつつ、記録するか否かは選べるようにする）。詳細は ADR-0015 |
| Q | Snyk braces 勧告の扱い | SNYK-JS-BRACES-19963945（braces 3.0.3、CVE-2026-93687）は、修正版が存在せず上流の修正 PR も未マージのため、`apps/web/.snyk` で期限付き（2027-02-08 まで）ignore して受容する | 2026-11-10に本人が決定。braces はビルド／開発時の glob 展開（nitropack > globby > micromatch）でのみ使われ、パターンは自前設定由来でユーザー入力が届かず、本番のリクエスト処理経路にもないため実害リスクは低いと判断。修正版が公開されたら ignore を外し、通常の依存更新で解消する |
| R | CORS 許可オリジン | API の CORS 許可オリジン（パターン）を環境変数 `CORS_ALLOWED_ORIGIN_PATTERNS`（カンマ区切り）で設定可能にする。既定値は従来どおり `http://localhost:*` と `http://127.0.0.1:*` のみ | 2026-11-18、自宅PC＋Tailscale 経由（方式A）でスマホから開くと、Web の API 宛先（NUXT_PUBLIC_API_BASE）に加えて API 側 CORS が localhost のみ許可のため接続できないことが実機で判明し、本人が修正を承認。許可先はデプロイ側で必要なオリジンだけを追加する（ワイルドカード全面許可にはしない） |
| S | Snyk commons-codec 勧告の扱い | SNYK-JAVA-COMMONSCODEC-22391319（commons-codec 1.22.1、HIGH）への対応として、`apps/api/build.gradle.kts` の dependencyManagement で commons-codec を修正版 1.23.0 に上書きする | 2026-11-30に本人が承認。経路はテスト専用の Testcontainers 2.0.5（Spring Boot 4.2.0 の BOM で更新）→ commons-compress 1.28.0 → commons-codec 1.22.1 で、本番ランタイムには含まれない。Boot / Testcontainers の管理版が 1.23.0 以上になったら上書きを外す |
| T | Snyk undici / tar 勧告の扱い | Web の Snyk 勧告（undici 8.14.0、tar 7.5.24）への対応として、`apps/web/package.json` の overrides で undici を修正版 `^8.14.1`、tar を修正版を含む `^8.0.0`（メジャー更新）に上書きする | 2026-12-07に本人が指示。undici は nuxt 経由、tar は nitropack > @vercel/nft > @mapbox/node-pre-gyp 経由（ビルド系）。上流（nuxt / nitropack 側）の依存が修正版以上になったら overrides を外す。API 側の jjwt-impl 0.13.0（HIGH、直接依存・本番）は修正版がないため当面受容し、Snyk（API）は赤のまま残る |

## 設計への反映（A3 + B3 の組み合わせ）

- 将来公開に備え、全データをユーザー単位で分離する（他ユーザーのデータはAPIでも一切見えない）。
- 共有は不要なので招待・メンバー管理UIは作らない。
- 内部的にはデータの所有単位として `households` を「テナント」として残すが、1テナント = 1オーナーユーザー専用とする（サインアップ時に自動作成）。これにより将来共有が必要になっても、公開時に作り直しにならない。詳細は ADR-0007。

## 未確定（残り）

| 項目 | 状態 | 決めるタイミング |
|---|---|---|
| GitHubリポジトリの公開範囲 | Public 化済み（2026-11-08、決定J） | 完了 |
| 本番デプロイ先 | 未定（当面ローカル開発のみで合意済み） | MVP動作後 |
| 各金融機関CSVの正確なフォーマット | 未調査 | Phase 2 着手時、機関ごとに実ファイルで確認 |
| SBI証券の扱い（投資資産として別管理か、口座の一種か） | 未確定 | 要件 v0.2 で口座種別 `securities` を追加済み。保有銘柄管理はMVP外 |
| モバイルSuica / モバイルWAON のデータ取得方法 | 未確定（公式CSVダウンロードが限定的な可能性あり） | Phase 2 で調査。取得できない場合は手入力 / 汎用CSV対象とする |
