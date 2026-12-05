# システム手帳 データ契約書 v4（スマホ版 ⇄ PC版 共有）

最終更新: 2026-12-11 ／ 対象: スマホ版(GitHub Pages) と PC版(Muse Space) が共有する一切のデータ・業務ルール・権限・手順。
**この文書は Claude と Muse と利用者が従う「唯一の取り決め」。正本はコードだが、[共有]を変えたら必ずこの契約書も同時に更新し版を上げる。**

v4での変更（操作の統一）:
- **チェック（○ RoundCheck）＝その項目を削除**（消し線/完了表示ではなく削除。ゴミ箱と同じ）。対象：予定・買い物（親）・荷物・ToDo。
- **荷物（配達）の「ゴミ箱アイコン」を廃止**（削除は ○ チェックに一本化）。
- これによりスマホ版・PC版で削除操作が一致。
- 買い物の**サブのチェックリスト（四角 □）は従来どおり「完了トグル」**（削除ではない）。
（v3まで：通信量削減＝changeHistoryの読み取り除外・30件上限／v2：権限・編集フロー・目印／v1：初版）

---

## 0. 変更の分類タグ（すべての変更に必須）
- **[共有]** … データ構造・enum・業務ルール・RPC・共通の操作ルールに関わる変更。**両アプリ＋必要ならSupabaseを“対で”対応**。
- **[PC専用]** … Muse版だけのUI/画面/機能。
- **[スマホ専用]** … スマホ版だけのUI/レイアウト/操作性。
- UI/レイアウトは各アプリ独立。ただし「**見た目は違うが同じデータを触る業務ルール/操作**」は必ず[共有]（←事故多発ゾーン）。

---

## 1. 権限・オーナーシップ（利用者の制約を反映）
**原則：コード（ソース/構造）を書き換える権利は Claude のみが保有する。**

| 対象 | 著者（書き換える） | 反映（デプロイ/実行） |
|---|---|---|
| **スマホ版**（単一HTML＋Supabase／GitHub Pages） | **Claude のみ** | **Claude のみ**（直接反映）。**Muse には閲覧も変更も一切の権限を与えない** |
| **PC版**（Muse Space） | **Claude のみ**（指示書として提示） | **Muse のみ**（Claudeは反映不可）。ただし**Claude発行の“目印付き指示書”に限り**適用可 |
| **Supabase**（スキーマ/RPC/RLS＝DDL） | **Claude のみ**（SQLを作成） | **Muse のみ**（SQLを実行。Claudeは実行不可） |

補足：
- **Muse は「著者」にはならない。** Muse ができるのは「Claude が作ったものを**適用/実行**する」ことだけ。
- スマホ版は Muse がリポジトリにアクセスできないため二重保護。PC版Spaceは Muse が触れるので歯止めは**目印＋利用者の中継**（§3）。
- 「コード変更」＝ソース/構造/SQL(DDL)の書き換え。**データの読み書き・RPC呼び出しはランタイム**（コード変更ではない）。

---

## 2. 編集フロー（Claude の手順）
1. **事前分類・検証**：[共有]／[スマホ専用]／[PC専用] を判定し、対象・影響を提示して **本番反映前に承認を求める**。
2. **承認がトリガー**で反映に移る。
3. **反映（対象別）**：
   - スマホ版：Claude が**直接反映**＋検証で完了。
   - PC版：Claude が**目印付き指示書を出力**（Claude側完了）→ 利用者が Muse に渡し **Muse が適用**（本番完了・2段階）。
   - Supabase(DDL)：Claude が **SQL を出力** → **Muse が実行**（2段階）。
4. **[共有]は“対で”実行**：スマホ版=Claude反映／PC版=指示書→Muse／（必要なら）Supabase=SQL→Muse をセットで進め、両アプリで結果一致を確認するまで完了にしない。

---

## 3. 目印（マーカー）と信頼の担保
- 技術的強制ではなく運用ルール。**実際の担保は“利用者が中継すること”**。
- **目印の固定フォーマット（必須）**。PC版/Supabase 指示書の冒頭に必ず：
  ```
  【Claude発行／対象: PC版|Supabase ／ 分類: 共有|PC専用 ／ 契約書: v4 ／ 承認済み】
  ```
- Muse は目印付き指示書を**利用者が渡したときのみ**適用/実行。目印なし・Claude発行でないコード/DDL変更は適用しない。
- Muse は内容を**そのまま忠実に適用**し、改変・追記しない。

---

## 4. 各者のルール
### Claude
- 事前に分類し、**本番反映前に承認を求める**。承認後、スマホ版は直接反映＋検証、PC版/Supabaseは**目印付き指示書/SQLを出力**。
### Muse
- **コード（ソース/構造/DDL）を自分で書き換えない。** Claude発行の目印付き指示書に基づかないコード変更は**誤送信として扱い**、変更できない旨を回答して一切干渉しない。
- 許可：①目印付きPC版指示書を忠実に適用 ②目印付きSQLを実行。
- **ランタイム（データ操作）は通常業務として継続**：予定/ToDo/買い物/荷物/家計の追加・編集・削除、`adjust_cash_balance` 等のRPC、changeHistory記録、定期処理・報告。
### 利用者
- 承認の主体。PC版/Supabaseの反映は、Claude発行の目印付き指示書/SQLを Muse に渡して行う。

---

## 5. 共有ストア（Supabase）
- プロジェクト: `system-techo` / `https://zxcrkxlytattrioidojt.supabase.co`
- アクセス: PostgREST + **anon public キーのみ**。
- 本体データ: `public.shared_data`（key-value）＋ 専用テーブル `bookshelf` / `bookshelf_details` / `wishlist`。

### 5-1. `public.shared_data(key text PK, value jsonb)`
書き込み＝変わったキーだけ upsert／読み＝全行を1オブジェクトへ組み立て。**トップレベルキーは勝手に増減・改名しない。**

**【読み取り規約（v3〜）】** `changeHistory` は通常読み取り（ポーリング含む）から除外し、履歴/復元画面を開いたときだけ取得（オンデマンド）。スマホ版は常に除外（`.neq('key','changeHistory')`）。

| キー | 形 | 用途 |
|---|---|---|
| `todos` | 配列（下記item形） | 予定/ToDo/買い物 |
| `deliveries` | 配列 | 荷物（配送） |
| `expenses` | 配列 `{id,amount,category,day,yearMonth,accountLabel}` | 支出明細 |
| `fixedCosts` | 配列 `{id,accountLabel,color,name,date,amount,isPaid,paidMonths[],timing,yearMonth,annualMonth?}` | 固定費 |
| `budgets` | `{food,electric,gas,transport}` 各 `{amount,account,date}` | 既定予算 |
| `utilityBudgets` | `{[yearMonth]:{food,electric,gas,transport}}` | 月別予算の上書き |
| `utilityPaid` | `{electric:[ym...],gas:[ym...]}` | 光熱費の支払い済み月 |
| `cashAssets` | `{口座ID:数値}`（未設定は数値でない） | 現金残高（自動調整はRPCのみ・§7） |
| `pointAssets` | `{t,p,nisa:数値}` | ポイント・金融資産 |
| `borrowingAssets` | `{p_ku,ka,ac,three:数値}` | 借入可能額 |
| `physicalAssets` | 配列 `{id,name,value}` | 物理資産 |
| `loans` | 配列 | ローン残債 |
| `dailyBalance` | オブジェクト | 日次残高メモ |
| `balanceHistory` | 配列（上限200件） | 残高変更履歴（RPCのみ追記） |
| `changeHistory` | 配列（**上限30件**／通常読み取り除外・オンデマンド） | 変更履歴/復元（PC版が記録） |
| `lastEditedDate` | `YYYY/MM/DD` | 最終更新表示 |
| `garbageRules` | 配列 | ゴミ出し（コード定義が正） |
| `baseballs`/`animes` | 配列 | 野球/アニメ（スマホ版は非表示） |

**`todos` の item 形（両アプリ厳守）**
```
{ id:number, kind:'plan'|'todo'|'shopping', text:string,
  date:'YYYY-MM-DD'|'', start:'HH:MM'|'', end:'HH:MM'|'', place:string,
  priority:'A'|'B'|'C'|'W', done:boolean,
  checklist:[{ text:string, checked:boolean }] }
```

### 5-2. 専用テーブル
- `bookshelf` / `bookshelf_details` / `wishlist`（画像は base64 を text 保持。一覧は created_at 降順・遅延取得。新規IDは crypto.randomUUID()）。

---

## 6. enum（固定値・勝手に変えない）
- **現金口座ID↔ラベル**: yo=予, matsu=松, shin=新, ka=か, three=Ⅲ, p=P, ic=IC, ac=ac, gen=現
- **口座色(ACCOUNT_HEX)**: 予#000000 / 松#4285f4 / 新#fbbc04 / か#ff6d01 / Ⅲ#f3f3f3(白地+枠) / P#ea4335 / IC#34a853 / ac#c62828 / 現#999999
- **ポイント口座**: t,p,nisa ／ **借入口座**: p_ku,ka,ac,three
- **お気に入りカテゴリ**: want,eat,go,app
- **ToDo優先度**: A,B,C,W（表示順 A→B→C→W。色 A=#ea4335 / B=#4285f4 / C=#7cb342 / W=#eab308。淡色bg A=#fdecea / B=#e8f0fe / C=#eef7e6 / W=#fef9c3）
- **支出カテゴリ**: 外食,自炊,交通,電気,ガス,固定（食費=外食+自炊）

---

## 7. 共有RPC：`adjust_cash_balance`（現金残高の自動調整は必ずこれ経由）
- 署名: `adjust_cash_balance(adjustments jsonb, reason text) → jsonb`
- request: `{ adjustments:[{account(口座ID), delta(int: 負=引落/正=戻し)}](最大20), reason(1..60) }`
- response: `{ ok, blocked:'unset'|'insufficient'|null, account, cashAssets }`
- ルール: 対象口座だけ原子的に増減／未設定口座の引落=unset中止／マイナス=insufficient中止／成功時 balanceHistory に1件追記／行ロック。
- reason統一: `固定費: <名称>` / `光熱費: 電気|ガス` / `食費: 入力|修正|削除`、戻しは末尾 `（戻し）`。
- **cashAssets/balanceHistory を自動調整で書くのはこのRPCだけ**。

---

## 8. 共有の業務ルール / 共通操作（[共有]・UI個別にしない）
1. **現金残高の自動調整**：固定費/光熱費の「支払い済み」ON/OFF、食費(外食・自炊)の入力/編集/削除で§7のRPCにより増減。光熱費=その月の予算額／固定費=確定額／食費=入力実額。交通・その他は対象外。
2. **買い物の繰り越し**：未完了（未チェックあり or チェックリスト無し）の買い物は当日表示時に翌日以降へ繰り越し。全チェック済みは繰り越さない。予定(plan)は繰り越さない。
3. **ToDo並び順**：A→B→C→W。
4. **食費=外食+自炊**。固定費合計は支払い済みでも減らさない（当月総額表示）。
5. **履歴**：残高自動調整=balanceHistory（上限200）／その他=changeHistory（上限30・読み取り除外）。
6. **【v4】チェック（○ RoundCheck）＝項目削除**：予定・買い物（親）・荷物・ToDo は、○（丸チェック）を押すとその項目を**削除**する（消し線/完了表示ではない）。スマホ版・PC版で一致。
7. **【v4】荷物のゴミ箱アイコンは廃止**：削除は ○ チェックに一本化（両アプリ）。
8. **買い物のサブのチェックリスト（四角 □）は「完了トグル」**（削除ではない）。チェック時は淡色表示。両アプリ共通。
9. **今日の固定支出の行**：行（項目）をタップ/クリックで「支払い済み」にトグル（§8-1 の自動調整が連動）。両アプリ共通の操作。

---

## 9. 禁止事項 ／ [共有]変更チェックリスト
**禁止**
- トップレベルキー名・item形・enum・テーブル列・RPC入出力を**片側だけ**で変更。
- `cashAssets`/`balanceHistory` を自動調整でRPC以外から書く。
- service_role キーをクライアントへ置く。
- Muse が著者としてコード/SQLを書く、または目印なしの変更を適用する／スマホ版に干渉する。
- `changeHistory` を通常読み取りに含める／上限30件を超えて貯める。
- 削除操作を片側だけ別UI（ゴミ箱 vs ○）にする（v4で○＝削除に統一）。

**[共有]変更チェックリスト**
- [ ] 分類提示・承認
- [ ] この契約書を更新（版up）
- [ ] スマホ版を反映（Claude）＋検証
- [ ] PC版の目印付き指示書を出力 → 利用者→Muse 反映
- [ ] 必要ならSupabase SQL → Muse 実行
- [ ] 両アプリで同一操作の結果一致を確認
- [ ] バックアップ取得

---

## 10. アプリ固有（共有しない）
- **PC専用**: Museの報告画面(reports)・依頼チャット(requests/添付)・ウィジェット・PCレイアウト・変更履歴/復元UI・残高履歴UI・固定支出行の見た目（アイコンサイズ等）。
- **スマホ専用**: スマホのホームレイアウト（バナー/2カラム/タイムライン/口座カード/食費ボタン＋ポップアップ/最下部ナビ）・天気表示・操作性・見た目。

### 付記
- 正本はコード。[共有]を変えるたびに本書の版を上げ、両アプリへ反映する。
- 版履歴：v1（初版）→ v2（権限・編集フロー・目印）→ v3（通信量削減）→ v4（○＝削除に統一・荷物ゴミ箱廃止・固定支出行タップで支払い済み）。
