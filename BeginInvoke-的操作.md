# BeginInvoke 的操作

* 格式

```
 Dispatcher.BeginInvoke(new Action(() =>
 {
       // 在此处更新你的 TextBlock 的内容
       textBlock.Text = newText;
 }));
```


* EX

```
using System;
using System.Windows;
using System.Windows.Controls;

public partial class MainWindow : Window
{
    public MainWindow()
    {
        InitializeComponent();
    }

    private void UpdateTextBlock(string newText)
    {
        // 使用 Dispatcher.BeginInvoke 来更新 UI 元素
        Dispatcher.BeginInvoke(new Action(() =>
        {
            // 在此处更新你的 TextBlock 的内容
            textBlock.Text = newText;
        }));
    }
}
```

* Dispatcher.Invoke

同步

```
using System.Windows.Threading;

// 假设你有一个 Label 控件叫做 myLabel
myLabel.Dispatcher.Invoke(() =>
{
    myLabel.Content = "更新后的内容";
});
```
