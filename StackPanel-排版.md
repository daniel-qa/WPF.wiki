# StackPanel 排版

使用 StackPanel 的基本步驟

## 1. 定義 StackPanel 的佈局方向

* 垂直排列（預設值）：**Orientation="Vertical"**

* 水平排列：**Orientation="Horizontal"**

## 2. 在 StackPanel 中添加子元素

**子元素會根據 StackPanel 的方向一個接一個地排列。**


## 例子

* **垂直排列的 StackPanel**

這是一個包含垂直排列的 StackPanel 的簡單示例：

```
<Window x:Class="YourNamespace.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        Title="MainWindow" Height="350" Width="525">
    <Grid>
        <StackPanel Orientation="Vertical" HorizontalAlignment="Center" VerticalAlignment="Center">
            <TextBox Width="200" Margin="10" PlaceholderText="Username"/>
            <PasswordBox Width="200" Margin="10" PlaceholderText="Password"/>
            <Button Content="Save" Width="100" Margin="10"/>
        </StackPanel>
    </Grid>
</Window>
```

在這個例子中，StackPanel 的 Orientation 屬性設為 Vertical，所以 **TextBox、PasswordBox 和 Button 會在垂直方向上排列**。


* **水平排列的 StackPanel**

這是一個包含水平排列的 StackPanel 的簡單示例：

```
<Window x:Class="YourNamespace.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        Title="MainWindow" Height="350" Width="525">
    <Grid>
        <StackPanel Orientation="Horizontal" HorizontalAlignment="Center" VerticalAlignment="Center">
            <TextBox Width="100" Margin="10" PlaceholderText="First Name"/>
            <TextBox Width="100" Margin="10" PlaceholderText="Last Name"/>
            <Button Content="Submit" Width="100" Margin="10"/>
        </StackPanel>
    </Grid>
</Window>
```

在這個例子中，StackPanel 的 Orientation 屬性設為 Horizontal，所以 **TextBox 和 Button 會在水平方向上排列**。

* **配置 StackPanel**

Orientation：設定子元素的排列方向（Vertical 或 Horizontal）。

HorizontalAlignment 和 VerticalAlignment：控制 StackPanel 本身在其父容器中的對齊方式。

Margin 和 Padding：控制子元素與 StackPanel 邊緣之間的距離。

