# 設置 WPF 應用程式處理命令列參數

## 1 設置 WPF 應用程式處理命令列參數：

在 WPF 應用程式的 **App.xaml.cs 中，重寫 OnStartup 方法來處理命令列參數**。

> 如果在檔案中找不到這個方法，可以手動添加它

```
public partial class App : Application
{
    protected override void OnStartup(StartupEventArgs e)
    {
        base.OnStartup(e);

        string[] args = e.Args; // 這裡獲取命令列參數

        // 根據 args 來做相應的處理，例如設定應用程式初始狀態等
        // 你可以在這裡加入自己的邏輯來處理傳入的參數
    }
}
```