---
name: winform-screenshot
description: このスキルは、開発中の Windows Forms アプリケーションの実行画面をキャプチャし、その視覚的レイアウトとソースコード（.Designer.cs）を比較して、UI/UX の改善案を自動生成するためのガイドラインです。
---

# Skill: WinForms UI Analyzer & Improver

このスキルは、開発中の Windows Forms アプリケーションの実行画面をキャプチャし、その視覚的レイアウトとソースコード（.Designer.cs）を比較して、UI/UX の改善案を自動生成するためのガイドラインです。

---

## 1. 実行コンテキストの取得 (Context Acquisition)

AI が正確な解析を行うために、以下の 2 つの情報を準備します。

### ステップ 1: スクリーンショットの撮影
以下の PowerShell コマンドをターミナルで実行してください。現在表示されているメインスクリーンの状態を `ui_snapshot.png` として保存します。
※解析したいアプリを最前面に表示した状態で実行してください。
```powershell
# Windows APIの定義（二重定義エラーを避ける判定付き）
if (-not ("Win32.Win32Utils" -as [type])) {
    $code = @"
    using System;
    using System.Runtime.InteropServices;
    namespace Win32 {
        public class Win32Utils {
            [DllImport("user32.dll")] public static extern bool SetProcessDPIAware();
            [DllImport("user32.dll")] public static extern bool SetForegroundWindow(IntPtr hWnd);
            [DllImport("user32.dll")] public static extern bool GetWindowRect(IntPtr hWnd, out RECT lpRect);
            public struct RECT { public int Left; public int Top; public int Right; public int Bottom; }
        }
    }
"@
    Add-Type -TypeDefinition $code
}

# 1. DPI認識を有効化
[Win32.Win32Utils]::SetProcessDPIAware()

# 2. プロセス名（dotnet runで起動したもの）を指定
$processName = "AppProcessName" 
$proc = Get-Process $processName -ErrorAction SilentlyContinue

if ($proc) {
    $hwnd = $proc.MainWindowHandle
    [Win32.Win32Utils]::SetForegroundWindow($hwnd)
    Start-Sleep -Milliseconds 500

    # 3. 座標取得
    $rect = New-Object Win32.Win32Utils+RECT
    [Win32.Win32Utils]::GetWindowRect($hwnd, [ref]$rect)
    $width = $rect.Right - $rect.Left
    $height = $rect.Bottom - $rect.Top
    
    # 4. キャプチャ実行
    Add-Type -AssemblyName System.Windows.Forms, System.Drawing
    $bmp = New-Object System.Drawing.Bitmap($width, $height)
    $g = [System.Drawing.Graphics]::FromImage($bmp)
    $origin = New-Object System.Drawing.Point($rect.Left, $rect.Top)
    $g.CopyFromScreen($origin, [System.Drawing.Point]::Empty, $bmp.Size)

    $bmp.Save("ui_snapshot.png", [System.Drawing.Imaging.ImageFormat]::Png)
    
    # リソース解放（これ大事）
    $g.Dispose(); $bmp.Dispose()
    Write-Host "Success: Corrected snapshot saved to ui_snapshot.png"
} else {
    Write-Error "Process [$processName] not found."
}
```

### ステップ 2: ソースコードの読み込み
解析対象となるフォームの `*.Designer.cs` ファイル、および必要に応じて `*.cs` (ロジック側) をコンテキストに追加してください。

---

## 2. 解析ガイドライン (Analysis Guidelines)

AI は提供された画像とコードを以下の基準で照合します。

*   **配置の整合性**: コントロールの整列（Alignment）やマージンが、Windows デザインガイドラインに準拠しているか。
*   **レスポンシブ性**: `Anchor` や `Dock` プロパティの設定に基づき、ウィンドウサイズ変更時にレイアウトが崩れるリスクはないか。
*   **視認性とアクセシビリティ**: フォントサイズ、コントラスト、およびコントロールの重なりがないか。
*   **一貫性**: 他の標準的な Windows アプリと比較して、ボタンの配置（例：右下に「OK/キャンセル」）が直感的か。

---

## 3. 出力形式 (Output Format)

改善案は以下のセクションに分けて提示します。

1.  **UI 診断結果**: 画像から読み取れる現状の問題点のリスト。
2.  **推奨されるコード修正**: `.Designer.cs` 内で書き換えるべき具体的なプロパティ値。
    *   `Location`, `Size`, `Padding`, `Margin`, `Anchor` 等。
3.  **モダン化アドバイス**: より現代的な UI に見せるためのフォント設定（例：Segoe UI への変更）やカラーパレットの提案。

---

## 4. プロンプト実行例

> 「SKILL.md を適用して。`ui_snapshot.png` と `MainForm.Designer.cs` を読み込んで、ボタンの配置をプロパティレベルで修正して。」