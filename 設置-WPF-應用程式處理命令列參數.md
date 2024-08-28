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

***

* 關閉目前 WPF 程序
```
Application.Current.Shutdown();
```


***

* 命令列參數模擬

在 Visual Studio 中，你可以模擬命令列參數的方式如下：

```
專案屬性設定：
右鍵點擊你的專案，選擇 Properties。
在左側的面板中，選擇 Debug。
在 Command line arguments 文本框中輸入你希望模擬的命令列參數。
這樣設定後，在 debug 模式下啟動你的應用程式時，它將使用你設定的命令列參數來執行。
```