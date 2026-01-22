# xedit.py

XML形式の設定ファイル（phpMyAdmin export 形式）を  
**コンソールから安全に編集・確認できるCLIツール**です。

主に自動売買システムや常駐サービスの  
設定値を手早く変更・反映する用途を想定しています。

---

## 特徴

- XMLを直接編集せず、安全に更新
- `key / value / description` を整列表示
- 変更後に **サービス再起動の確認** を表示
- Python標準ライブラリのみ（追加依存なし）
- SSH・サーバ運用向け

---

## 対象ファイル形式

phpMyAdmin の XML エクスポート形式：

```xml
<table name="bot_config">
    <column name="key">LOT_SIZE</column>
    <column name="value">1000</column>
    <column name="ettc">ロットサイズ</column>
</table>
```

---

## 使い方

### 設定一覧を表示

```bash
python xedit.py view
```

### 設定を変更

```bash
python xedit.py LOT_SIZE 2000
```

変更後、サービス再起動の確認が表示されます。

---

## 実行される再起動スクリプト

```bash
/opt/tools/Restart.sh
```

---

## ファイル構成

```
.
├── xedit.py
├── bot_config.xml
└── README.md
```

---

## 注意事項

- key 名は完全一致
- value は文字列として保存
- 再起動スクリプトの権限に注意
- 設定反映にはsudoが必要です(設定は即時反映されるため、誤編集に注意)

---

## ライセンス

MIT License
