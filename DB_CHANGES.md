# 手動DB変更メモ

マイグレーションファイルは作らず、DBスキーマは手動で適用する運用。
ここに必要なスキーマ変更を記録する。

---

## 2026-12-01 キャラの「準備中」状態を追加（is_ready 追加）

### 目的
管理画面のキャラ一覧で、アクティブ / 非アクティブ に加えて「準備中」を区別できるようにする（PCMAX / ハッピーメール / Jmail / Ikukuru）。

### コード変更
- [app/models.py](app/models.py) 4モデルに `is_ready = models.BooleanField(default=False, verbose_name="準備中")` を追加。
  保存時に `is_active=True` なら `is_ready` を自動で False にする。
- [app/admin.py](app/admin.py) 一覧の「アクティブ」列を `chara_status`（✓ / 準備中 / ✗）に変更、編集画面に `is_ready` を追加。
- `is_active` の意味は変えていない（デスクトップ側の取得条件・アクティブ上限はそのまま）。準備中のキャラは非アクティブ扱いでデスクトップ側には渡らない。

### 必要なDBスキーマ変更（SQL）
```sql
ALTER TABLE "pcmax" ADD COLUMN "is_ready" boolean DEFAULT false NOT NULL;
ALTER TABLE "happymail" ADD COLUMN "is_ready" boolean DEFAULT false NOT NULL;
ALTER TABLE "jmail" ADD COLUMN "is_ready" boolean DEFAULT false NOT NULL;
ALTER TABLE "Ikukuru" ADD COLUMN "is_ready" boolean DEFAULT false NOT NULL;
```

### 適用状況
- 本番DBに適用済み（既存キャラはすべて `False`）。

### 管理画面でやること
準備中のキャラは編集画面で「アクティブ」を外して「準備中」にチェック。アクティブにしたら準備中は自動で外れる。

---

## 2026-11-16 キャラ一覧をよみがな順に並べる（name_kana 追加）

### 目的
管理画面のキャラ一覧（PCMAX / ハッピーメール / Jmail / Ikukuru）を、カタカナ・漢字・ローマ字の名前も含めてあいうえお順に並べる。

### コード変更
- [app/models.py](app/models.py) 4モデルに `name_kana`（よみがな）を追加。
  保存時によみがなが空で名前がかなだけなら自動入力（カタカナはひらがなに変換）する `fill_name_kana()` を `save()` で呼ぶ。
- [app/admin.py](app/admin.py) 4つの Admin を `ordering = ('name_kana', 'name')` にし、編集画面に `name_kana` を追加。

### 必要なDBスキーマ変更（SQL）
```sql
ALTER TABLE "pcmax" ADD COLUMN "name_kana" varchar(30) NULL;
ALTER TABLE "happymail" ADD COLUMN "name_kana" varchar(30) NULL;
ALTER TABLE "jmail" ADD COLUMN "name_kana" varchar(30) NULL;
ALTER TABLE "Ikukuru" ADD COLUMN "name_kana" varchar(30) NULL;
```

### 適用状況
- 本番DBに適用済み。既存キャラの name_kana も埋め戻し済み（漢字・ローマ字は手動で読みを設定）。

### 管理画面でやること
漢字やローマ字の名前のキャラを新しく作ったときは「よみがな」を手入力する（未入力だとリストの最後に並ぶ）。

---

## 2026-06-26 PCMAX 足跡返しAI挨拶フラグ追加

### 目的
足跡返しで、キャラごとに「AI生成の1通目挨拶あり/なし」を切り替えられるようにする。
- ひより: `False`（AI挨拶スキップ、`return_foot_message` 1通だけ送信）
- その他全員: `True`（従来通り 1通目AI挨拶 + 2通目 return_foot_message）

### コード変更
- [app/models.py](app/models.py) `Pcmax` モデルに追加:
  ```python
  rf_ai_intro_flug = models.BooleanField(default=True, verbose_name="足跡返しAI挨拶フラグ(True=AI挨拶あり/False=なし)")
  ```
- [app/admin.py](app/admin.py) `PcmaxAdmin.fields` に `'rf_ai_intro_flug'` を追加（管理画面で編集可）。

### 必要なDBスキーマ変更（SQL）
```sql
ALTER TABLE "pcmax" ADD COLUMN "rf_ai_intro_flug" boolean DEFAULT true NOT NULL;
ALTER TABLE "pcmax" ALTER COLUMN "rf_ai_intro_flug" DROP DEFAULT;
```
※ デフォルト True なので既存キャラは従来通りの動作。

### 適用状況
- 本環境のDBには適用済み（既存 pcmax 10件すべて `True`）。
- マイグレーションファイルは作成しない方針のため未作成。

### 管理画面でやること
PCMAX → ひより を開いて「足跡返しAI挨拶フラグ」のチェックを外す（False）だけ。
新キャラもここで切り替え可能。

### 対応するデスクトップ側（desktop_mail_operator）
- `widget/pcmax_2.py` `return_footmessage(..., use_ai_intro=True)` 引数追加、1通目AIブロックを `if use_ai_intro:` で分岐。
- `debug_drivers_p_ch_fm.py` / `gologin_p.py` で `i.get("rf_ai_intro_flug", True)` を渡す。
