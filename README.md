# profile-app-practice

## 概要
COACHTECH 教材 Tutorial 9-1「Laravel基礎ハンズオン」で作成した成果物です。
コントローラーで用意した固定データ（名前・年齢・趣味）をBladeビューへ渡し、"/profile"に自己紹介ページを表示するアプリを作りました。

## 使用技術
- PHP 8.x
- Laravel 10.x
- Blade テンプレート
- Docker

## 学んだこと
- Laravel の「ルーティング → コントローラー → ビュー」の基本フロー
- 9-1-8_hands-onディレクトリ上で sail artisanを実行し、vendor/bin/sail: No such file or directoryが発生した。プロジェクトルート（vendor/がある階層）へ移動してから実行する必要性

## 動作確認
1. プロジェクトディレクトリ（~/laravel-practice/9-1-8_hands-on/profile-app-practice）に移動
2. ./vendor/bin/sail up -dで Sail を起動
3. ブラウザで http://localhost/profileにアクセスし、プロフィールが表示されることを確認
4. 確認後、./vendor/bin/sail downで停止