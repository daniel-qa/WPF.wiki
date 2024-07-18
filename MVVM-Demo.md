# MVVM Demo

MVVM（Model-View-ViewModel）是一种软件架构模式，常用于构建用户界面（UI）层的应用程序。

它将应用程序分为三个主要部分：**模型（Model）、视图（View）和视图模型（ViewModel）**。下面是一个简单的MVVM示例说明：


* 首先，我們需要**定義一個 ViewModel**，這個 ViewModel將包含我們的**業務邏輯和數據**：


```
// ViewModel.cs
using System.ComponentModel;

public class ViewModel : INotifyPropertyChanged
{
    private string _displayText;

    public string DisplayText
    {
        get { return _displayText; }
        set
        {
            if (_displayText != value)
            {
                _displayText = value;
                OnPropertyChanged("DisplayText");
            }
        }
    }

    public event PropertyChangedEventHandler PropertyChanged;

    protected void OnPropertyChanged(string propertyName)
    {
        PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(propertyName));
    }

    public ViewModel()
    {
        // 初始值
        DisplayText = "Hello, MVVM!";
    }
}

```
* **在 XAML文件中定義 View，將ViewModel與View進行綁定**：

```
<!-- MainWindow.xaml -->
<Window x:Class="WpfApp.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        Title="MVVM Example" Height="250" Width="350"
        DataContext="{Binding RelativeSource={RelativeSource Self}}">

    <Grid>
        <StackPanel>
            <TextBlock Text="{Binding DisplayText}" FontSize="20" HorizontalAlignment="Center"/>
            <Button Content="Change Text" Command="{Binding ChangeTextCommand}" Width="100" HorizontalAlignment="Center"/>
        </StackPanel>
    </Grid>
</Window>
```

**在這個XAML文件中，我們將 TextBlock的Text屬性綁定到 ViewModel中的 DisplayText屬性，並且將Button的Command屬性綁定到ViewModel中的ChangeTextCommand命令**。

* 最後，**在 Code-behind 中將 View 和 ViewModel 聯繫起來**：

```
// MainWindow.xaml.cs
using System.Windows;

public partial class MainWindow : Window
{
    public ViewModel ViewModel { get; set; }

    public MainWindow()
    {
        InitializeComponent();
        ViewModel = new ViewModel();
        DataContext = ViewModel;
    }
}
```

這樣就完成了一個簡單的WPF MVVM應用程序。
在這個例子中，當用戶點擊 Button時，會觸發 ViewModel中的ChangeTextCommand，修改 DisplayText的值，這樣就實現了View和ViewModel的解耦和。

***

* [MVVM 示例说明1](https://github.com/daniel-qa/WPF/wiki/MVVM-%E7%A4%BA%E4%BE%8B%E8%AF%B4%E6%98%8E1)

* [MVVM 示例说明2](https://github.com/daniel-qa/WPF/wiki/MVVM-%E7%A4%BA%E4%BE%8B%E8%AF%B4%E6%98%8E2)
