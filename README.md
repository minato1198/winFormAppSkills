# WinForms AI Skills

Copilot CLI 用の Windows Forms アプリケーション開発スキル集です。

## スキル一覧

| スキル | 概要 |
|--------|------|
| [winform-screenshot](winform-screenshot/) | UI/UX の自動解析と改善案の生成 |
| [winformdesigner](winformdesigner/) | `.Designer.cs` コードの生成・編集 |
| [winformlog](winformlog/) | ログ機能の実装・設定 |

## 使い方

### スキルのインストール

このディレクトリ全体を Copilot CLI のスキルディレクトリに配置するだけで使用可能です。

```
%USERPROFILE%\.copilot\skills\
└── ./
    ├── README.md              ← このファイル
    ├── winform-screenshot/    ← UI解析スキル
    ├── winformdesigner/       ← デザイナコード生成スキル
    └── winformlog/            ← ログ機能設定スキル
```

### 1. UI の自動解析（winform-screenshot）

開発中のアプリ画面をキャプチャし、AI が視覚的レイアウトと `.Designer.cs` を照合して改善案を出力します。

```
> SKILL.md を適用して。ui_snapshot.png と MainForm.Designer.cs を読み込んで、UI を改善して。
```

### 2. デザイナコードの生成（winformdesigner）

UI の要件を伝えるだけで、Visual Studio フォームデザイナと互換性のある `.Designer.cs` コードを生成します。

```
> SKILL.md を適用して。名前: "ユーザー入力フォーム"、項目: 氏名, メールアドレス, 送信ボタン を持つ .Designer.cs を生成して。
```

### 3. ログ機能の設定（winformlog）

アプリケーションにファイルベースのログ出力機能を自動で設定します。

```
> SKILL.md を適用して。このプロジェクトにログ機能を設定して。
```

## プロジェクト構成例

```
MyApp/
├── MainForm.cs
├── MainForm.Designer.cs
├── Program.cs
└── Services/
    └── LogService.cs   ← winformlog で生成
```

## 要件

- Windows OS
- .NET Framework または .NET 6+
- Visual Studio または dotnet CLI でビルド可能な WinForms プロジェクト
