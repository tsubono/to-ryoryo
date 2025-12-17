## 📙 Laravelで(個人的に)よく使うコマンドメモ

### 📦 DB関連
#### ✅ マイグレーションを実行 (既に実行済みのものは対象外)
```bash
php artisan migrate
```

#### ✅ 直近のマイグレーションをロールバックする
```bash
php artisan migrate:rollback
```

#### ✅ マイグレーションを最初から実行 (ロールバック → 実行)
```bash
php artisan migrate:fresh
```
※ テーブルを1から作り直すので既存のデータはリセットされる

#### ✅ シーダーを実行
```angular2html
php artisan db:seed
```
→ seeders/DatabaseSeeder.phpが実行される

#### ✅ クラス名を指定してシーダーを実行
```angular2html
php artisan db:seed --class=UserSeeder
```

#### ✅ マイグレーションとシーダーを同時に実行
```angular2html
php artisan migrate --seed
```

#### ✅ 【合わせ技】
```angular2html
php artisan migrate:fresh --seed
```
→ DB構造もシーダーも色々変更した場合は上記コマンドで1発再構築できる<br>
**※ 稼働中の本番サイトでは絶対やっちゃダメ**


```angular2html
💡 メモ
マイグレーション実行時、システムは`migrations`テーブルをみにいって、
まだ実行されていないマイグレーションを判断して実行する。
実行済みレコードのbatchカラムでロットを判断し、ロールバック時はそのロットごとに行う。
freshオプションをつけた場合は全ロットをロールバックした上でマイグレーションが1から行われる仕組み
```

---
### 💿 キャッシュ関連
ファイルの変更が反映されない時は以下を実行すると大体うまくいく
#### ✅ 設定のキャッシュをリセット
```bash
php artisan config:clear
php artisan config:cache
```
→ `.env`や`config/*`を変更した際にキャッシュをリセットするためによく使用する

#### ✅ ルーティングのキャッシュをリセット
```bash
php artisan route:clear
php artisan route:cache
```
→ `routes/*`を変更した際にキャッシュをリセットするためによく使用する

#### ✅ viewのキャッシュをリセット
```bash
php artisan view:clear
```
→ `resouces/views/*`を変更した際にキャッシュをリセットするために使用する<br>
けど実際これはあんま使わない (大体リセットしなくても反映される)

#### ✅ キャッシュが頑固な場合
```angular2html
php artisan optimize:clear
```
→ config / route / view / cache / event を一括削除する

#### ✅ 上記をしてもダメな場合 (最終手段)
```angular2html
rm -rf bootstrap/cache/*
```
→ キャッシュファイルを直接消しちゃう

---
### 🦖 そのほか
#### ✅ キャッシュやログに書き込み権限がない系のエラーが出た場合
```angular2html
chmod -R 777 bootstrap/cache
chmod -R 777 storage
```

#### ✅ スケジューラーに登録されているタスクを実行する
```angular2html
php artisan schedule:run
```
→ 大体cronから呼び出されるので動作確認以外は使用しない