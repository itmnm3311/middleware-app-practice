# middleware-app-practice

## 概要
COACHTECH 教材 Tutorial 10-2「ミドルウェア ハンズオン演習」で作成した成果物です。
ミドルウェアを使って閲覧権限を追加した。

## 使用技術
- PHP 8.x
- Laravel 10.x
- カスタムミドルウェア
- Laravel Fortify（認証）

## 学んだこと
- ミドルウェアを作成し、管理者チェックロジックを実装する
- Kernel.phpにミドルウェアを使えるように登録する
- /adminルートに middleware('admin') の追加で適用できる

## 動作確認
http://localhost にアクセスし

管理者: admin@example.com / password
→閲覧可能
一般: user@example.com / password
→403のエラーが表示される