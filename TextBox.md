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

* 參數說明
```
VerticalAlignment 和 HorizontalAlignment：設置為 Stretch 以使 TextBox 填滿父容器 Grid 的可用空間。
Margin：設置為 10，在 TextBox 的四周添加外邊距。
AcceptsReturn：設置為 True，允許多行顯示。這對於顯示多行 JSON 字串很重要。
TextWrapping：設置為 Wrap，使文本自動換行，以便在顯示長 JSON 字串時不會水平滾動。
IsReadOnly：設置為 True，以防止用戶編輯 TextBox 內容。
```

```
TextAlignment: 控制文本在 TextBox 中的水平對齊方式。當設為 Center 時，文本會在水平方向上居中。
VerticalContentAlignment: 控制文本在 TextBox 中的垂直對齊方式。當設為 Center 時，文本會在垂直方向上居中。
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

***
* json 的語法

```
 @"{ 中間json字串, key,value要用雙引號包起 }

字串和數字   ""id"": 1,
```

```
string jsonString = @"{
  ""company"": {
    ""name"": ""Tech Innovations Inc."",
    ""employees"": [
      { ""id"": 1, ""name"": ""Alice Johnson"" },
      { ""id"": 2, ""name"": ""Bob Smith"" }
    ]
  },
  ""clients"": [
    { ""id"": ""c1"", ""name"": ""Global Tech Solutions"" }
  ],
  ""meta"": { ""created"": ""2024-08-01T12:00:00Z"" }
}";
```

