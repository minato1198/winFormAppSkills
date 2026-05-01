---
name: winformlog
description: WindowsFomrAppにログ生成機能を設定するスキルです。ビルドエラー以外の起動時のエラーや機能のバグを修正するための情報をログから取得することを目的としています。
---

# Step 1: ログ生成クラス作成する

ログ生成クラスをServicesディレクトリに作成する

名前空間は{現在のプロジェクト名}.Servicesとすること

ディレクトリ構成
```
├── App
│   ├── Services
│   │   └── LogService.cs
```

ソースコード例
```
namespace App.Services;

/// <summary>
/// アプリケーションのログ出力サービス
/// </summary>
public class LogService
{
    private readonly string _logFilePath;
    private static LogService? _instance;

    public static LogService Instance => _instance ??= new LogService();

    private LogService()
    {
        // 1. 実行ファイル直下の「logs」ディレクトリのパスを作成
        var logDirectory = Path.Combine(AppDomain.CurrentDomain.BaseDirectory, "logs");
        
        // 2. ディレクトリが存在しない場合は作成
        if (!Directory.Exists(logDirectory))
        {
            Directory.CreateDirectory(logDirectory);
        }

        // 3. 現在時刻からファイル名を生成 (例: 202605011018.log)
        var fileName = DateTime.Now.ToString("yyyyMMddHHmmss") + ".log";
        
        // 4. フルパスを保持
        _logFilePath = Path.Combine(logDirectory, fileName);
    }

    /// <summary>
    /// 例外情報をログに出力する
    /// </summary>
    public void LogException(Exception ex, string? context = null)
    {
        var timestamp = DateTime.Now.ToString("yyyy-MM-dd HH:mm:ss.fff");
        var message = $"[{timestamp}] ERROR: {context ?? "なし"}\n{ex}\n";
        WriteToFile(message);
    }

    /// <summary>
    /// 情報ログを出力する
    /// </summary>
    public void LogInfo(string message)
    {
        var timestamp = DateTime.Now.ToString("yyyy-MM-dd HH:mm:ss.fff");
        var logMessage = $"[{timestamp}] INFO: {message}\n";
        WriteToFile(logMessage);
    }

    /// <summary>
    /// ファイルへの書き込み共通処理
    /// </summary>
    private void WriteToFile(string text)
    {
        try
        {
            File.AppendAllText(_logFilePath, text);
        }
        catch
        {
            // ログ出力に失敗してもアプリケーションを停止しない
        }
    }
}
```

# Step 2: Program.csにハンドラ設定する
FormにLogServiceへの参照(using YourProjectName.Services;)を行うのを忘れないで

ソースコード例
```
static class Program
{
    /// <summary>
    ///  アプリケーションのメイン エントリ ポイントです。
    /// </summary>
    [STAThread]
    static void Main()
    {
        // To customize application configuration such as set high DPI settings or default font,
        // see https://aka.ms/applicationconfiguration.
        ApplicationConfiguration.Initialize();

        // グローバル例外ハンドラ（スレッド例外と UI 例外の両方）
        Application.ThreadException += (sender, e) =>
        {
            var logService = Services.LogService.Instance;
            logService.LogException(e.Exception, "UI スレッド例外");
            MessageBox.Show(
                $"エラーが発生しました:\n{e.Exception.ToString()}",
                "予期しないエラー",
                MessageBoxButtons.OK,
                MessageBoxIcon.Error
            );
        };

        AppDomain.CurrentDomain.UnhandledException += (sender, e) =>
        {
            var exception = e.ExceptionObject as Exception;
            if (exception != null)
            {
                var logService = Services.LogService.Instance;
                logService.LogException(exception, "ドメイン例外");
                MessageBox.Show(
                    $"重大なエラーが発生しました:\n{exception.ToString()}",
                    "予期しないエラー",
                    MessageBoxButtons.OK,
                    MessageBoxIcon.Error
                );
            }
        };

        Application.Run(new MainForm());
    }
}
```