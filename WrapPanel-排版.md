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

在這個例子中，WrapPanel 的 Orientation 屬性設為 Horizontal，所以按鈕會在水平方向上排列，當達到容器的邊界時會換行。


* **垂直排列的 WrapPanel**

```
<Window x:Class="YourNamespace.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        Title="MainWindow" Height="350" Width="525">
    <Grid>
        <WrapPanel Orientation="Vertical" HorizontalAlignment="Center" VerticalAlignment="Center">
            <Button Content="Button 1" Width="100" Height="50" Margin="5"/>
            <Button Content="Button 2" Width="100" Height="50" Margin="5"/>
            <Button Content="Button 3" Width="100" Height="50" Margin="5"/>
            <Button Content="Button 4" Width="100" Height="50" Margin="5"/>
            <Button Content="Button 5" Width="100" Height="50" Margin="5"/>
        </WrapPanel>
    </Grid>
</Window>
```
在這個例子中，WrapPanel 的 Orientation 屬性設為 Vertical，所以按鈕會在垂直方向上排列，當達到容器的邊界時會換行。


* **使用 ItemWidth 和 ItemHeight**

你可以**指定 WrapPanel 的 ItemWidth 和 ItemHeight 來設置每個子元素的寬度和高度。這有助於確保元素具有一致的尺寸**，並且換行行為更可預測。

```
<Window x:Class="YourNamespace.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        Title="MainWindow" Height="350" Width="525">
    <Grid>
        <WrapPanel ItemWidth="100" ItemHeight="50" HorizontalAlignment="Center" VerticalAlignment="Center">
            <Button Content="Button 1" Margin="5"/>
            <Button Content="Button 2" Margin="5"/>
            <Button Content="Button 3" Margin="5"/>
            <Button Content="Button 4" Margin="5"/>
            <Button Content="Button 5" Margin="5"/>
        </WrapPanel>
    </Grid>
</Window>
```
在這個例子中，每個按鈕的寬度和高度都會被設置為 100 和 50 像素，並且 WrapPanel 會自動處理換行。

## 當使用 WrapPanel 的注意事項

性能考量：如果你的 WrapPanel 包含大量子元素，考慮性能影響。WrapPanel 會在換行時重新計算子元素的位置。

靈活布局：WrapPanel 適用於需要靈活布局的情境，如動態生成的內容，或顯示不固定數量的元素。


## 綜合範例

以下是一個綜合示例，展示了如何**使用 WrapPanel 來創建一個可自動換行的按鈕集合，並設置 ItemWidth 和 ItemHeight 來保持一致的元素大小**：

```
<Window x:Class="YourNamespace.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        Title="MainWindow" Height="450" Width="800">
    <Grid>
        <WrapPanel Orientation="Horizontal" ItemWidth="120" ItemHeight="60" HorizontalAlignment="Center" VerticalAlignment="Center">
            <Button Content="Button 1" Margin="5"/>
            <Button Content="Button 2" Margin="5"/>
            <Button Content="Button 3" Margin="5"/>
            <Button Content="Button 4" Margin="5"/>
            <Button Content="Button 5" Margin="5"/>
            <Button Content="Button 6" Margin="5"/>
            <Button Content="Button 7" Margin="5"/>
            <Button Content="Button 8" Margin="5"/>
            <Button Content="Button 9" Margin="5"/>
        </WrapPanel>
    </Grid>
</Window>
```
在這個例子中，WrapPanel 按水平方向排列按鈕，當按鈕超過容器邊界時會自動換行，每個按鈕的尺寸都是統一的。