# TextBlock


想在 WPF 中顯示一個可以顯示較長文字資訊的視窗，可以使用自訂的 Window 來實現，並在其中添加合適的控件來顯示文字內容。

* **以下是一個簡單的示例，展示如何建立一個自訂的視窗來顯示較長的文字資訊：**

首先，建立一個新的 WPF 專案，並在專案中建立一個新的視窗（例如命名為 InfoWindow.xaml）。在這個視窗中，可以放置一個 TextBlock 控制項，用來顯示長文本資訊。

InfoWindow.xaml

```
<Window x:Class="YourNamespace.InfoWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        Title="Information Window" Height="300" Width="400">
    <Grid>
        <ScrollViewer VerticalScrollBarVisibility="Auto">
            <TextBlock TextWrapping="Wrap" Margin="10" FontSize="14">
                <!-- 長文字內容 -->
                Lorem ipsum dolor sit amet, consectetur adipiscing elit. 
                Curabitur eget risus non tellus cursus vestibulum vel sit amet ipsum. 
                Sed euismod odio at magna condimentum, et accumsan odio elementum. 
                Nulla venenatis magna in libero rutrum ultricies.
                
                Integer id felis id elit efficitur tincidunt. 
                Phasellus consectetur, dui vel tristique hendrerit, ex nunc dictum eros, 
                vitae vehicula purus ante sit amet eros. Nulla auctor dui id mauris efficitur, 
                ac maximus libero vehicula.
                
                <!-- 可以插入更多文本 -->
            </TextBlock>
        </ScrollViewer>
    </Grid>
</Window>
```

* **在這個範例中，InfoWindow.xaml 中的 TextBlock 被包裹在一個 ScrollViewer 中，這樣即使文字很長，用戶仍然可以滾動查看所有內容**。

* **TextWrapping="Wrap" 屬性設置文字換行，使得文字內容能夠適應視窗大小並自動換行顯示**。


## 在主視窗中打開 InfoWindow

在你的主視窗程式碼中，可以添加一個按鈕或者在合適的事件處理方法中來打開這個 InfoWindow：



```
private void OpenInfoWindowButton_Click(object sender, RoutedEventArgs e)
{
    InfoWindow infoWindow = new InfoWindow();
    infoWindow.Owner = this; // 設置主視窗為 InfoWindow 的擁有者，可選
    infoWindow.ShowDialog();
}
```
在這個例子中，假設有一個按鈕 OpenInfoWindowButton，當按下該按鈕時，會打開 InfoWindow 視窗並顯示其中的長文本資訊。使用 ShowDialog() 方法來顯示視窗，這樣會阻塞用戶對主視窗的操作，直到 InfoWindow 被關閉為止。

這樣就可以實現在 WPF 中顯示一個可以顯示較長文字資訊的自訂視窗了。

## 設定文字內容

```
textBlock.Text = "Dynamic text content";
```