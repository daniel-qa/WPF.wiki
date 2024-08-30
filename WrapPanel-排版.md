# WrapPanel 排版

## WrapPanel 的基本特性

* **方向**：WrapPanel 可以按水平方向或垂直方向來排列子元素。當元素超過容器邊界時，它會自動換行。
排列方式：子元素可以按照指定的方向排列，並且可以在換行時保持相同的方向排列。

## **屬性**

**Orientation**：設定子元素排列的方向。可以是 **Horizontal 或 Vertical**。

**ItemWidth 和 ItemHeight**：設置子元素的寬度和高度（如果**設定了，子元素會根據這些尺寸自動換行**）。

**HorizontalAlignment 和 VerticalAlignment**：控制 WrapPanel 在其父容器中的對齊方式。

## 基本範例

* **水平排列的 WrapPanel**

```
<Window x:Class="YourNamespace.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        Title="MainWindow" Height="350" Width="525">
    <Grid>
        <WrapPanel Orientation="Horizontal" HorizontalAlignment="Center" VerticalAlignment="Center">
            <Button Content="Button 1" Width="100" Height="50" Margin="5"/>
            <Button Content="Button 2" Width="100" Height="50" Margin="5"/>
            <Button Content="Button 3" Width="100" Height="50" Margin="5"/>
            <Button Content="Button 4" Width="100" Height="50" Margin="5"/>
            <Button Content="Button 5" Width="100" Height="50" Margin="5"/>
        </WrapPanel>
    </Grid>
</Window>
```