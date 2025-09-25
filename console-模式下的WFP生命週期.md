
* **步驟一**：在 App.xaml.cs 中控制應用程式生命週期 (必須)

在 App.xaml.cs 的 OnStartup 方法中，檢查參數並設定 ShutdownMode。這會確保 WPF 在啟動時就知道必須手動關閉。


***

**ShutdownMode.OnExplicitShutdown** 是您在 WPF 應用程式中執行長時間、非 UI 相關或無視窗任務時，**強制應用程式保持開啟直到任務完成的正確方法。**

### ShutdownMode:

**ShutdownMode** 是一個定義在 **System.Windows.Application** 類別中的屬性，它**決定了 WPF 應用程式何時會自動終止執行**。它有三種可能的值，而 OnExplicitShutdown 是其中之一。


* **WPF 應用程式 `ShutdownMode` 屬性說明**

| 屬性值 | 中文名稱 | 作用機制 (WPF 應用程式終止的條件) |
| :--- | :--- | :--- |
| **`OnExplicitShutdown`** | 明確關閉 | 應用程式**永遠不會**自動終止。它會保持執行，直到您在程式碼中**手動**呼叫 `Application.Current.Shutdown()` 方法為止。 |
| `OnLastWindowClose` | 最後一個視窗關閉時 | 這是**預設值**。當應用程式中所有已開啟的 `Window` 物件都被關閉時，應用程式會自動終止。 |
| `OnMainWindowClose` | 主視窗關閉時 | 當由 `Application.MainWindow` 屬性指定的主視窗被關閉時，應用程式會自動終止。 |