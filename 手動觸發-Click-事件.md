# 手動觸發 Click 事件

* 手動觸發 Click 事件

```
oneClickCheckBtn_Click(this, new RoutedEventArgs());
```

* Click function 範例

```
 // 一鍵檢測
 private void oneClickCheckBtn_Click(object sender, RoutedEventArgs e)
 {
     // 清除文字
     TextBlockManager.MainListBox.Items.Clear();

     chk_url_fun(false,true);
 }
```