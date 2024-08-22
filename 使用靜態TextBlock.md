# 使用靜態TextBlock


## 1 .先定義 TextBlockManager 的 Class

```
 // 儲存 Text 元件變數
 public static class TextBlockManager
 {
     public static ListBox MainListBox { get; set; }
     public static TextBox MainTextBox { get; set; }
     public static Label StationName { get; set; }
 }
```
要什麼 UI 元件，就定義什麼( ex TextBox,Label )

## 2 . 在一開始時，將 TextBlockManager 與 UI 元件綁定

```
        TextBlockManager.MainListBox = msg_lstbox;

	TextBlockManager.MainTextBox = msg_textbox;

	TextBlockManager.StationName = StationInfoLabel;
```


## 3 . 透過 TextBlockManager 的變數，設定 UI 內容

```
 TextBlockManager.MainListBox.Items.Clear();

 TextBlockManager.MainTextBox.Text = "Hello";
```



***

* 在 MainWindow.xaml 中的 TextBlock 標籤中設置了 x:Name,

只要通過 TextBlockManager.MainTextBlock 屬性就可以訪問和修改 mTextBlock 的內容了。

```
<!-- MainWindow.xaml -->
<Window x:Class="HiTeachDetect2.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
        xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
        xmlns:local="clr-namespace:HiTeachDetect2"
        mc:Ignorable="d"
        Title="HiTeachDetect" Height="450" Width="800">
    <Grid>
        <Button Content="Button" HorizontalAlignment="Left" Margin="66,75,0,0" VerticalAlignment="Top" Height="33" Width="59" Click="Button_Click"/>
        <TextBlock x:Name="mTextBlock" HorizontalAlignment="Left" Margin="543,35,0,0" TextWrapping="Wrap" Text="TextBlock" VerticalAlignment="Top" Height="182" Width="143"/>
    </Grid>
</Window>
```


以下是如何在同一個檔案中**定義靜態類 TextBlockManager** 來保存 TextBlock 的引用：

```
using System.Windows.Controls;

namespace HiTeachDetect2
{
    public static class TextBlockManager
    {
        public static TextBlock MainTextBlock { get; set; }
    }
}
```

在這個例子中，我們直接在 HiTeachDetect2 命名空間中定義了一個靜態類 TextBlockManager。

這個類中**包含了一個靜態屬性 MainTextBlock，用來保存 TextBlock 的引用**。


然後，**在 MainWindow.xaml.cs 中的建構函式中**，可以直接**設置 TextBlockManager.MainTextBlock 的值，來存儲 mTextBlock 的引用**，如下所示：


> 資料綁定

```
using System.Windows;

namespace HiTeachDetect2
{
    public partial class MainWindow : Window
    {
        public MainWindow()
        {
            InitializeComponent();
            TextBlockManager.MainTextBlock = mTextBlock;
        }

        private void Button_Click(object sender, RoutedEventArgs e)
        {
            // 可以在這裡修改 TextBlock 的內容
            TextBlockManager.MainTextBlock.Text = "新的內容";
        }
    }
}
```
