# 使用靜態TextBlock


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
