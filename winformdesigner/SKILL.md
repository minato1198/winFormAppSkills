---
name: winformdesigner
description: WindowsFomrAppのデザイナーを制御するためのスキルです。
---

Windows Forms Application のデザイナーコード（.Designer.cs）を、Visual Studio のフォームデザイナと互換性を保ちつつ、正確に生成・編集するためのスキルです。

## 概要
このスキルは、開発者が手動でデザイン画面を操作する代わりに、コードベースで整合性の取れたUI定義を生成することを目的とします。

## 制限事項・基本原則

### 1. コードの分離と配置
- コントロールのインスタンス化およびプロパティ設定は、すべて `.Designer.cs` 内の `InitializeComponent()` メソッドに記述すること。
- 実行時の動的なコントロール配置（`Controls.Add`）は避け、静的なデザイナコードとしての出力を優先する。
- フォームのライフサイクルを遵守し、`SuspendLayout()` で開始し、`ResumeLayout(false)` で終了する構造を維持すること。

### 2. サイズ計算とレイアウト
- **自動サイズ調整:** フォームの `ClientSize` は、以下の計算式を満たすように設定すること。
  - `Width >= max(Control.Right) + Margin`
  - `Height >= max(Control.Bottom) + Margin`
- **余白の標準化:** コントロール間には 6px、フォーム端からは 12px 以上の適切なパディングを確保すること。

### 3. 命名規則とプロパティ
- **命名:** デフォルト名（button1など）を避け、役割を示すプレフィックス（`btn`, `lbl`, `txt`, `dgv`等）を用いたキャメルケースを使用すること。
- **TabIndex:** ユーザーの操作性を考慮し、左上から右下に向かって論理的な順序で `TabIndex` を割り振ること。
- **Font:** 特定の環境に依存しないよう、原則として `SystemFonts.DefaultFont` または標準的なフォントセットを使用すること。

### 4. イベントハンドリング
- `.Designer.cs` 内ではイベントのサブスクリプション（`this.button1.Click += new System.EventHandler(this.btn_Click);`）のみを行う。
- イベントハンドラの実体（メソッド）は `Form.cs` 側に生成する（または既存のメソッドに紐付ける）。

## 推奨される構成例
```csharp
// .Designer.cs の構造イメージ
private void InitializeComponent()
{
    this.btnSubmit = new System.Windows.Forms.Button();
    this.SuspendLayout();
    
    // btnSubmit
    this.btnSubmit.Location = new System.Drawing.Point(197, 226);
    this.btnSubmit.Name = "btnSubmit";
    this.btnSubmit.Size = new System.Drawing.Size(75, 23);
    this.btnSubmit.TabIndex = 0;
    this.btnSubmit.Text = "送信";
    this.btnSubmit.UseVisualStyleBackColor = true;
    
    // Form1
    this.ClientSize = new System.Drawing.Size(284, 261);
    this.Controls.Add(this.btnSubmit);
    this.Name = "Form1";
    this.Text = "入力フォーム";
    this.ResumeLayout(false);
}