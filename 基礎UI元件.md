# 基礎UI元件


## [TextBlock]()

## 對話框

```
using System.Windows;

namespace HelloWorldMessageBox
{
    public partial class MainWindow : Window
    {
        public MainWindow()
        {
            InitializeComponent();
            
            // 在窗口初始化时弹出消息框
            MessageBox.Show("Hello, World!", "Hello World Message", MessageBoxButton.OK, MessageBoxImage.Information);
        }
    }
}
```