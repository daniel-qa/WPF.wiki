# WPF 的 Console Mode

**修改 App.xaml.cs**： 在 App.xaml.cs 中，**根據命令行參數來決定是啟動 UI 還是執行控制台模式**。

您可以在 Main 方法中解析參數並啟動相應的模式。

```
public partial class App : Application
{
    [STAThread]
    public static void Main(string[] args)
    {
        if (args.Length > 0 && args[0] == "console")
        {
            RunConsoleMode();
        }
        else
        {
            Application app = new Application();
            app.Run(new MainWindow());
        }
    }

    private static void RunConsoleMode()
    {
        // 在這裡寫入控制台模式的邏輯
        Console.WriteLine("This is the console mode.");
        // 等待用戶輸入來結束控制台應用
        Console.ReadLine();
    }
}
```
修改專案設置： 在專案設置中，將啟動對象設置為 App 類的 Main 方法。這樣可以確保應用程序會使用您在 Main 方法中定義的啟動邏輯。


***

**Main 方法**：在 WPF 啟動前，可以決定啟動 UI 還是執行控制台模式

**OnStartup** ，是**在 WPF 應用啟動後**，進行初始化工作或根據參數配置應用程序的初始狀態