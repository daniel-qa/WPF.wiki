# 使用 Loaded 事件進行延遲和關閉

在Windows 剛開始載入時， 註冊 Loaded 事件，並在event proc 中調用異步方法

```
public MainWindow()
{
	InitializeComponent();

	// 註冊 Loaded 事件，並在事件處理程序中調用異步方法
	this.Loaded += async (sender, e) => await OnLoadedAsync();
}

private async Task OnLoadedAsync()
{
	// 記錄操作到文件
	MyLib.ConsolLogToFile("窗口加載完成，準備關閉 WPF 程序");

	// 延遲 5 秒鐘
	await Task.Delay(5000);

	// 關閉 WPF 應用程序
	Application.Current.Shutdown();
}
```


***

在 WPF 中，你可以**在窗口的 Loaded 事件處理程序中註冊一個異步方法來執行延遲和關閉應用程序的操作**。

**這樣可以在窗口完全加載後開始執行異步操作，而不會阻塞 UI 線程**。

以下是一個詳細的範例，展示了如何在 Loaded 事件中使用異步方法來完成這一操作。

## 1. 使用 Loaded 事件進行延遲和關閉

### a. 在 MainWindow.xaml.cs 中實現 Loaded 事件處理程序

```
using System;
using System.Threading.Tasks;
using System.Windows;

namespace YourNamespace
{
    public partial class MainWindow : Window
    {
        public MainWindow()
        {
            InitializeComponent();

            // 註冊 Loaded 事件，並在事件處理程序中調用異步方法
            this.Loaded += async (sender, e) => await OnLoadedAsync();
        }

        private async Task OnLoadedAsync()
        {
            // 記錄操作到文件
            MyLib.ConsolLogToFile("窗口加載完成，準備關閉 WPF 程序");

            // 延遲 5 秒鐘
            await Task.Delay(5000);

            // 關閉 WPF 應用程序
            Application.Current.Shutdown();
        }
    }

    public static class MyLib
    {
        public static void ConsolLogToFile(string message)
        {
            // 實作記錄日志的代碼
            Console.WriteLine(message);
        }
    }
}
```

* 說明

**this.Loaded 事件**：

this.Loaded 是 Window 的一個事件，**當窗口完全加載並準備顯示時會觸發**。

在事件處理程序中，使用 async Lambda 表達式來調用異步方法 OnLoadedAsync。

**異步方法 OnLoadedAsync**：

OnLoadedAsync 是一個標記為 async 的方法，這樣你可以在其中使用 await 來進行異步操作。
await Task.Delay(5000) 會非阻塞地等待 5 秒鐘。這意味著 UI 仍然會響應用戶操作。

**Application.Current.Shutdown()**：

在延遲完成後，調用 Application.Current.Shutdown() 來關閉應用程序。


* **注意事項**

確保異步操作的上下文：在 OnLoadedAsync 方法中使用 await 進行異步延遲時，應用程序的 UI 會保持響應，不會因為等待而凍結。
事件處理程序的正確性：註冊 Loaded 事件時，需要確保事件處理程序是異步的，這樣 await 操作才能正常工作。
這種方法可以在窗口加載後進行延遲操作，而不會影響窗口的顯示或響應，適合用於需要在窗口完全加載後進行操作的情境。

