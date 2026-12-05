# システム手帳 データ契約書 v3（スマホ版 ⇄ PC版 共有）

最終更新: 2026-12-06 ／ 対象: スマホ版(GitHub Pages) と PC版(Muse Space) が共有する一切のデータ・業務ルール・権限・手順。
**この文書は Claude と Muse と利用者が従う「唯一の取り決め」。正本はコードだが、[共有]を変えたら必ずこの契約書も同時に更新し版を上げる。**

v3での変更（通信量削減）:
- **§5 読み取り規約**：`changeHistory` は通常読み取り（ポーリング含む）から除外し、変更履歴/復元画面を開いたときだけ取得する。
- **§5/§8 changeHistory の上限**：保持は直近30件。記録時にそれより古いものを削除。
（v2での追加: 権限・オーナーシップ／編集フロー／目印の固定化／museの拒否ルールのスコープ明確化／Supabaseの「作成=Claude・実行=Muse」統一。）

---

## 0. 変更の分類タグ（すべての変更に必須）
- **[共有]** … データ構造・enum・業務ルール・RPCに関わる変更。**両アプリ＋必要ならSupabaseを“対で”対応**。
- **[PC専用]** … Muse版だけのUI/画面/機能。
- **[スマホ専用]** … スマホ版だけのUI/レイアウト/操作性。
- UI/レイアウトは各アプリ独立。ただし「**見た目は違うが同じデータを触る業務ルール**」は必ず[共有]（←事故多発ゾーン）。

---

## 1. 権限・オーナーシップ（利用者の制約を反映）
**原則：コード（ソース/構造）を書き換える権利は Claude のみが保有する。**

| 対象 | 著者（書き換える） | 反映（デプロイ/実行） |
|---|---|---|
| **スマホ版**（単一HTML＋Supabase／GitHub Pages） | **Claude のみ** | **Claude のみ**（直接反映）。**Muse には閲覧も変更も一切の権限を与えない** |
| **PC版**（Muse Space） | **Claude のみ**（指示書として提示） | **Muse のみ**（Claudeは反映不可）。ただし**Claude発行の“目印付き指示書”に限り**適用可 |
| **Supabase**（スキーマ/RPC/RLS＝DDL） | **Claude のみ**（SQLを作成） | **Muse のみ**（SQLを実行。Claudeは実行不可） |

補足：
- **Muse は「著者」にはならない。** Muse ができるのは「Claude が作ったものを**適用/実行**する」ことだけ（PC版の反映、SupabaseのSQL実行）。
- スマホ版は **Muse がリポジトリに元々アクセスできない**ため、ポリシー＋技術の二重で保護。PC版Spaceは Muse が触れるので、**歯止めは“目印＋利用者による中継”のみ**（§4）。
- 「コード変更」＝ソース/構造/SQL(DDL)の書き換え。**データの読み書き・RPC呼び出しは“コード変更”ではなくランタイム**（§5-末尾）。

---

## 2. 編集フロー（Claude の手順）
利用者がアプリ編集を指示したとき、Claude は必ず次を行う。

1. **事前分類・検証**：その変更が **[共有]／[スマホ専用]／[PC専用]** のどれかを判定し、対象・影響範囲を提示して **本番反映前に承認を求める**。
2. **承認がトリガー**：利用者の承認を受けて初めて反映に移る。
3. **反映（対象別）**：
   - **スマホ版**：Claude が**直接反映**し、ビルド/デプロイ成功＋検証を確認して**完了**。
   - **PC版**：Claude は **“目印付き確定指示書”を出力して（Claude側の）完了**。実際の本番反映は、利用者がその指示書を Muse に渡し、**Muse が適用した時点**（2段階）。
   - **Supabase（DDL）**：Claude が **SQLを作成して出力**（Claude側完了）。**Muse が実行**して反映（2段階）。
4. **[共有]の場合は“対で”実行**：1つの変更につき「スマホ版=Claude反映」＋「PC版=指示書→Muse」＋（必要なら）「Supabase=SQL→Muse」を**セットで**進め、両アプリで結果一致を確認するまで完了としない。

> 「Claudeの完了」＝自分の担当分（スマホ反映／指示書・SQL出力）まで。「本番反映の完了」＝Muse適用/実行を含む全体。両者を区別する。

---

## 3. 目印（マーカー）と信頼の担保
- これらは**技術的強制ではなく運用ルール**。Muse は「本当に Claude が書いたか」を検証できないため、**実際の担保は“利用者が中継すること”**。
- **目印の固定フォーマット（必須）**：Claude が出す PC版/Supabase 指示書は、冒頭に次の1行を必ず入れる。
  ```
  【Claude発行／対象: PC版|Supabase ／ 分類: 共有|PC専用 ／ 契約書: v3 ／ 承認済み】
  ```
- **Muse は、この目印付き指示書を“利用者が渡したとき”のみ適用/実行する。** それ以外の経路・目印なしのコード/SQL変更は適用しない（§4-muse）。
- **Muse は指示書の内容（コード/差分/SQL）を“そのまま忠実に”適用し、独自に改変・“改善”・追記しない**（コーディング不安定による乖離防止）。

---

## 4. 各者のルール
### Claude
- 事前に[共有]/[スマホ専用]/[PC専用]を分類し、**本番反映前に承認を求める**（§2-1）。
- 承認をトリガーに、スマホ版は直接反映＋検証で完了。PC版/Supabaseは**目印付き指示書/SQLを出力**して完了（反映はMuse）。
- **両アプリのコードの唯一の著者**。PC版・Supabaseも「書く」のはClaude、「反映/実行」はMuse。

### Muse
- **コード（ソース/構造/SQL(DDL)）を自分で書き換えない（著者にならない）。**
- アプリ編集で、**Claude発行の“目印付き指示書（PC版）”に基づかないコード変更**を指示された場合は、**承認されたものではなく誤送信として例外なく扱い**、「このチャットではアプリ本体のコードは変更できません（Claude発行の指示書が必要）」と回答し、**一切コードに干渉しない**。
- **許可されるのは次の2つだけ**：
  1) **Claude発行の目印付きPC版指示書**を、利用者が渡したときに**忠実に適用**（＝PC版の反映）。
  2) **Claude発行の目印付きSQL**を Supabase で**実行**（＝DDLの反映）。
- **ランタイム（データ操作）は通常業務として継続**：予定/ToDo/買い物/家計の追加・編集・削除、`adjust_cash_balance` などRPC呼び出し、荷物の自動登録、依頼回答、定期報告、changeHistory の記録。これらは「コード変更」ではないので拒否対象ではない。

---

## 5. 共有ストア（Supabase）
- プロジェクト: `system-techo` / `https://zxcrkxlytattrioidojt.supabase.co`
- アクセス: PostgREST + **anon public キーのみ**（service_roleをクライアントに置かない）。
- 本体データ: `public.shared_data`（key-value）＋ 専用テーブル `bookshelf` / `bookshelf_details` / `wishlist`。

### 5-1. `public.shared_data(key text PK, value jsonb)`
読み取り=変わったキーだけ upsert で書き、読みは全行を1オブジェクトへ組み立て。**トップレベルキーは勝手に増減・改名しない。**

**【v3・通信量削減の読み取り規約】** `changeHistory` はサイズが大きいため、**通常の全件読み取り（スマホ版の15秒ポーリングを含む）からは除外**する。`changeHistory` を取得するのは **変更履歴/復元画面を開いたときだけ**（オンデマンド）。
- スマホ版：`changeHistory` を参照しないので通常読み取りから常に除外（`.neq('key','changeHistory')`）。
- PC版：通常/ポーリング読み取りからは除外し、履歴/復元画面を開いたときのみ `changeHistory` を取得する。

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
| `loans` | 配列 `{id,lender,color,updated,done,total,monthly,memo,remaining}` | ローン残債 |
| `dailyBalance` | オブジェクト | 日次残高メモ |
| `balanceHistory` | 配列 `{account,delta,before,after,reason,at}`（上限200件） | 残高変更履歴（RPCのみ追記） |
| `changeHistory` | 配列 `{id,at,area,action,label,restore?,restoredAt?}`（**上限30件**／**通常読み取りから除外・オンデマンド取得**） | 変更履歴/復元（PC版が記録） |
| `lastEditedDate` | `YYYY/MM/DD` | 最終更新表示 |
| `garbageRules` | 配列 | ゴミ出し（アプリ編集無効・コード定義が正） |
| `baseballs`/`animes` | 配列 | 野球/アニメ（スマホ版は現在非表示） |
| `paidDates` | PC許可リストに残存・スマホ未使用 | 予約/未使用（将来[共有]整理で削除候補） |

**`todos` の item 形（両アプリ厳守）**
```
{ id:number, kind:'plan'|'todo'|'shopping', text:string,
  date:'YYYY-MM-DD'|'', start:'HH:MM'|'', end:'HH:MM'|'', place:string,
  priority:'A'|'B'|'C'|'W', done:boolean,
  checklist:[{ text:string, checked:boolean }] }
```

### 5-2. 専用テーブル（画像は base64 文字列を text で保持）
- `bookshelf(id text PK, cover text, completed bool, read bool, created_at int8, updated_at int8)`
- `bookshelf_details(id text PK, book_id text→bookshelf(id) on delete cascade, img text, created_at int8)`
- `wishlist(id text PK, img text, url text, category text, created_at int8)`
- 一覧は `created_at` 降順。画像は遅延取得＋キャッシュ。新規IDは `crypto.randomUUID()`。

---

## 6. enum（固定値・勝手に変えない）
- **現金口座ID↔ラベル**: `yo`=予, `matsu`=松, `shin`=新, `ka`=か, `three`=Ⅲ(みんなの銀行), `p`=P, `ic`=IC, `ac`=ac, `gen`=現
- **ポイント口座**: `t`,`p`,`nisa` ／ **借入口座**: `p_ku`,`ka`,`ac`,`three`
- **お気に入りカテゴリ**: `want`,`eat`,`go`,`app`
- **ToDo優先度**: `A`,`B`,`C`,`W`（表示順 A→B→C→W。色: A=赤 B=青 C=緑 W=黄）
- **支出カテゴリ**: `外食`,`自炊`,`交通`,`電気`,`ガス`,`固定`（食費=外食+自炊）

---

## 7. 共有RPC：`adjust_cash_balance`（現金残高の自動調整は必ずこれ経由）
- 署名: `adjust_cash_balance(adjustments jsonb, reason text) → jsonb`
- request: `{ adjustments:[{account(口座ID), delta(int: 負=引落/正=戻し)}](最大20), reason(1..60) }`
- response: `{ ok, blocked:'unset'|'insufficient'|null, account, cashAssets }`
- ルール: 対象口座だけ原子的に増減／未設定口座からの引落=`unset`で中止／マイナスになる引落=`insufficient`で中止／成功時 `balanceHistory` に1件追記／行ロックで取りこぼし防止。
- reason文言は両アプリ統一: `固定費: <名称>` / `光熱費: 電気|ガス` / `食費: 入力|修正|削除`、戻しは末尾に `（戻し）`。
- **cashAssets/balanceHistory を自動調整で書くのはこのRPCだけ**（手動残高編集・口座リセットは各アプリの手動保存経路＝対象外）。

---

## 8. 共有の業務ルール（[共有]・UI個別にしない）
1. **現金残高の自動調整**：固定費/光熱費の「支払い済み」ON/OFF、食費(外食・自炊)の入力/編集/削除で§7のRPCにより増減。光熱費=その月の予算額／固定費=確定額／食費=入力実額（引落先はその月の食費予算の口座）。交通・その他は対象外。
2. **買い物の繰り越し**：未完了（未チェックあり or チェックリスト無し）の買い物は当日表示時に翌日以降へ繰り越し。全チェック済みは繰り越さない。予定(plan)は繰り越さない。
3. **ToDo並び順**：A→B→C→W。
4. **食費=外食+自炊**。固定費合計は支払い済みでも減らさない（当月総額表示）。
5. **履歴**：残高自動調整=`balanceHistory`（上限200件）／その他=`changeHistory`（**上限30件・記録時に古いものを削除**）。キー名・形は固定。
6. **【v3】通信量削減**：`changeHistory` は通常読み取り（ポーリング含む）から除外し、履歴/復元画面を開いたときだけ取得する（§5-1）。保持は直近30件（§8-5）。復元に使えるのは直近30件分。

---

## 9. 禁止事項 ／ [共有]変更チェックリスト
**禁止**
- トップレベルキー名・item形・enum・テーブル列・RPC入出力を**片側だけ**で変更。
- `cashAssets`/`balanceHistory` を自動調整でRPC以外から書く。
- service_role キーをクライアントへ置く。
- Muse が**著者として**コード/SQLを書く、または**目印なし**の変更を適用する。
- Muse がスマホ版に干渉する。
- PC版 `app.db`（reports/requests）を共有データと混同する。
- `changeHistory` を通常読み取り（ポーリング）に含める／上限30件を超えて貯める。

**[共有]変更チェックリスト**
- [ ] 分類を提示し承認を得た
- [ ] この契約書を更新（版up）
- [ ] スマホ版を反映（Claude）＋検証
- [ ] PC版の目印付き指示書を出力（Claude）→ 利用者が Muse へ → Muse 反映
- [ ] 必要ならSupabase SQLを出力（Claude）→ Muse 実行
- [ ] 両アプリで同一操作の結果一致を確認
- [ ] バックアップ（ブランチ/タグ）取得済み

---

## 10. アプリ固有（共有しない）
- **PC専用**: Museの報告画面(`reports`)・依頼チャット(`requests`/添付)・ウィジェット・PCレイアウト・変更履歴/復元UI・残高履歴UI。
- **スマホ専用**: スマホのレイアウト・操作性・見た目・最下部バー等。

### 付記
- `paidDates`（PC許可リスト残存・スマホ未使用）は将来[共有]整理で削除候補。
- 正本はコード。[共有]を変えるたびに本書の版を上げ、両アプリへ反映する。
- 版履歴：v1（初版）→ v2（権限・編集フロー・目印）→ v3（通信量削減：changeHistory の読み取り除外・30件上限）。
