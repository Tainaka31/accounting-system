# データベース設計

## ■ transactions（取引テーブル）

| カラム名      | 型        | 説明 |
|--------------|----------|------|
| id           | int      | 主キー |
| date         | date     | 取引日 |
| purpose      | string   | 目的 |
| amount       | numeric  | 金額 |
| description  | string   | 備考 |
| created_at   | datetime | 作成日時 |
| updated_at   | datetime | 更新日時 |
| deleted_flag | boolean  | 論理削除 |

---

## ■ users（ユーザー）

| カラム名 | 型 | 説明 |
|----------|----|------|
| id | int | 主キー |
| username | string | ユーザー名 |
| password_hash | string | パスワード |
| role | string | 権限 |
