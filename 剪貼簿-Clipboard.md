# 剪貼簿 Clipboard

* 主要操作:

把文字丟入 **Clipboard.SetText** 中

```
Clipboard.SetText(selectedText);
```


如果你希望在 ListBox 中針對選取的項目進行複製操作，可以透過 ListBox 的選取事件和命令來實現。以下是一個示例，展示如何在 WPF 中實現當用戶選取 ListBox 中的項目時，將該項目的內容複製到剪貼板：

```
<ListBox Name="myListBox" SelectionChanged="myListBox_SelectionChanged">
    <ListBoxItem>Item 1</ListBoxItem>
    <ListBoxItem>Item 2</ListBoxItem>
    <ListBoxItem>Item 3</ListBoxItem>
</ListBox>
```

在這個示例中，ListBox 包含了三個 ListBoxItem，每個 ListBoxItem 都有自己的文本內容。

接下來，在程式碼後台中處理 ListBox 的 SelectionChanged 事件：

```
private void myListBox_SelectionChanged(object sender, SelectionChangedEventArgs e)
{
    if (myListBox.SelectedItem != null)
    {
        string selectedText = ((ListBoxItem)myListBox.SelectedItem).Content.ToString();
        Clipboard.SetText(selectedText);
    }
}
```
這段程式碼中，當 ListBox 的選取狀態改變時（即用戶選擇不同的項目），會觸發 SelectionChanged 事件。在事件處理方法中，我們首先檢查 ListBox 的 SelectedItem 是否為空，然後獲取選取項目的內容，並將其設置到剪貼板中。

這樣，當用戶在 ListBox 中選取任何項目時，該項目的文本內容就會被複製到剪貼板，以便進行粘貼操作。