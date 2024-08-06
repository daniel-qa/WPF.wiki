# TextBox

在 WPF (Windows Presentation Foundation) 中產生一個 TextBox 並顯示 JSON 字串，可以按照以下步驟進行。

這裡是一個簡單的範例：


* MainWindow.xaml

```
<Window x:Class="WpfApp.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        Title="MainWindow" Height="350" Width="525">
    <Grid>
        <TextBox x:Name="jsonTextBox" 
                 VerticalAlignment="Stretch" 
                 HorizontalAlignment="Stretch" 
                 Margin="10"
                 AcceptsReturn="True" 
                 TextWrapping="Wrap"
                 IsReadOnly="True" />
    </Grid>
</Window>
```

* MainWindow.xaml.cs

```
using System.Windows;

namespace WpfApp
{
    public partial class MainWindow : Window
    {
        public MainWindow()
        {
            InitializeComponent();

            // 定義一個 JSON 字串
            string jsonString = "{ \"name\": \"John Doe\", \"age\": 30, \"city\": \"New York\" }";

            // 將 JSON 字串顯示在 TextBox 中
            jsonTextBox.Text = jsonString;
        }
    }
}
```