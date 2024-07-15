# ListBox

* 按下按鈕後直接新增一筆文字到 ListBox 中

```
using System.Windows;
using System.Windows.Controls;

public partial class MainWindow : Window
{
    public MainWindow()
    {
        InitializeComponent();
    }

    private void AddItem_Click(object sender, RoutedEventArgs e)
    {
        string newText = "這是新的文字"; // 新增的文字內容

        // 建立新的 ListBoxItem 並設定文字內容
        ListBoxItem newItem = new ListBoxItem();
        newItem.Content = newText;

        // 將新的 ListBoxItem 加入到 ListBox 中
        myListBox.Items.Add(newItem);
    }
}
```