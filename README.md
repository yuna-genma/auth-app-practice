# auth-app-practice

## 概要

COACHTECH 教材 Tutorial 10-1「認証機能 ハンズオン演習」で作成した成果物です。
Laravel Fortifyを使ったログイン・ログアウト・ユーザー登録機能と、認証が必要なダッシュボードを作成した

## 使用技術

- PHP 8.x
- Laravel 10.x
- Laravel Fortify（認証）
- MySQL
- phpmyadmin

## 学んだこと

- Laravel Fortifyを使用してユーザー登録・ログイン・ログアウト機能を設定する流れ
- `FortifyServiceProvider`の`boot`メソッドでユーザー登録・ログインのビューを指定する。
    ```php
    // ログインフォームのビューを指定
    Fortify::loginView(function () {
    return view('auth.login');
    });
    // ユーザー登録のビューを指定
    Fortify::registerView(function () {
    return view('auth.register');
    });
    ```
- ルートに認証ミドルウェアを適用する方法
    ```php
    Route::middleware('auth')->group(function () {
    Route::get('/dashboard', [DashboardController::class, 'index']);
    });
    ```

## 動作確認

`http://localhost/register`にアクセス

- `/register`でユーザー登録ができる
- `/login`でログインができる
- ユーザー登録後、ダッシュボードにリダイレクトされる
- 未ログインで/dashboardにアクセスするとログインページにリダイレクトされる
- ダッシュボードにユーザー名が表示される
- ログアウト後、ウェルカムページにリダイレクトされる
