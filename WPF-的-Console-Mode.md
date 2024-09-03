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

* **Main 方法**：在 WPF 啟動前，可以決定啟動 UI 還是執行控制台模式

* **OnStartup** ，是**在 WPF 應用啟動後**，進行初始化工作或根據參數配置應用程序的初始狀態

* **[STAThread]** 是 C# 中的一個屬性，用來**指定一個方法運行在單一線程公用單元（Single Threaded Apartment，簡稱 STA）中**。

* **線程模型**：

**COM 技術分為兩種線程模型：STA 和 MTA（Multi-Threaded Apartment）**。

**STA 模型適用於那些需要在單一線程中處理的 COM 元件**，而 **MTA 模型適用於可以在多線程中處理的元件**。

**WPF 使用 STA 模型是因為它需要確保 UI 操作在單一線程（即 UI 線程）上進行，以避免多線程引起的競爭條件和其他問題**。

**使用 [STAThread]**

在 WPF 應用程序中，會在 Main 方法上使用 **[STAThread]** 屬性。**這告訴 CLR（Common Language Runtime，公共語言執行庫）在啟動應用程序時創建一個 STA 線程來運行該方法**。