# LixtBox 使用 KeyDown 事件實現拷貝功能

## 使用 KeyDown 事件實現拷貝功能：

1 設定 ListBox 的 KeyDown 事件：

 在 ListBox 上設定 KeyDown 事件，當用戶按下特定的按鍵時觸發。

2 在事件處理器中實現拷貝功能：

當按下指定的按鍵（例如 **Ctrl + C**）時，**獲取 ListBox 中選中項目的內容並複製到剪貼板**。

```
<ListBox x:Name="myListBox" Margin="10" KeyDown="MyListBox_KeyDown">
    <ListBox.ItemTemplate>
        <DataTemplate>
            <TextBlock Text="{Binding}" />
        </DataTemplate>
    </ListBox.ItemTemplate>
</ListBox>
```

* 說明 TextBlock Text="{Binding}"

``` 
<TextBlock Text="{Binding}" />：這是資料模板中的內容，它使用 {Binding} 
來將每個 ListBoxItem 的內容直接綁定到 TextBlock 的 Text 屬性。
這樣做會將 ListBoxItem 的內容顯示為其 ToString() 方法的結果。	  
```

在這個示例中，我們設置了 ListBox 的 KeyDown 事件為 MyListBox_KeyDown。

接下來是事件處理器的程式碼：

```
private void MyListBox_KeyDown(object sender, KeyEventArgs e)
{
    if (e.Key == Key.C && (Keyboard.Modifiers & ModifierKeys.Control) == ModifierKeys.Control)
    {
        // Ctrl + C 被按下，進行拷貝操作
        if (myListBox.SelectedItem != null)
        {
            string selectedItemText = myListBox.SelectedItem.ToString();

            Clipboard.SetText(selectedItemText);
        }

        // 將事件標記為已處理，以避免其他行為也處理這個按鍵
        e.Handled = true;
    }
}
```

在這個事件處理器中，我們檢查當按下的按鍵是 C 並且同時按下了 Ctrl 鍵時，執行拷貝操作。具體來說：

**我們檢查 e.Key == Key.C 確定按下的是 C 鍵。**

**我們使用 (Keyboard.Modifiers & ModifierKeys.Control) == ModifierKeys.Control 檢查是否同時按下了 Ctrl 鍵。**

**如果這兩個條件都符合，我們就執行拷貝操作，將選中項目的文字內容複製到剪貼板中。**

最後，我們**將 e.Handled 設置為 true，表示這個按鍵事件已經被完整處理，避免其他地方再處理這個按鍵**。

這樣就可以通過 KeyDown 事件來實現在 WPF 中讓 ListBox 的內容可以通過按下 Ctrl + C 進行拷貝的功能。