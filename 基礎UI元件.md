# 基礎UI元件


## [TextBlock](https://github.com/daniel-qa/WPF/wiki/%E5%9F%BA%E7%A4%8EUI%E5%85%83%E4%BB%B6#textblock)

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