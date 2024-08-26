# 設定 UI 元件位置 Grid

* [Grid 設定範例](https://github.com/daniel-qa/WPF/wiki/Grid-%E8%A8%AD%E5%AE%9A%E7%AF%84%E4%BE%8B)

Grid 基本上就像是棋盤，設定 Column ,Row


![](https://github.com/daniel-qa/WPF/blob/main/PIC/GridDefineSample.png?raw=true)

**Auto** 代表會自動適應其內容的寬度，或高度直到足夠容納內容的大小。

**\*** 代表填滿剩餘空間，通常應用在彈性佈局中

```
第一列的寬度是第二列的寬度的二倍（Width="2*"）。
第二列的寬度是第三列的寬度的三倍（Width="3*"）。
第三列的寬度是一個星號（*），代表它會填充剩餘的空間。
這樣的設置允許你在 Grid 中使用彈性佈局，根據需要調整列的寬度比例，以便更好地適應不同的 UI 設計需求。
```

* 放置元件
```
 <!-- 在第 1 列、第 1 行放置一個按鈕 -->
    <Button Grid.Column="0" Grid.Row="0" Content="Button 1" Width="100" Height="30"/>
```


* 範例

```
<Grid>
    <Grid.RowDefinitions>
        <RowDefinition Height="Auto"/>
        <RowDefinition Height="*"/>
    </Grid.RowDefinitions>

    <Grid.ColumnDefinitions>
        <ColumnDefinition Width="2*"/>
        <ColumnDefinition Width="3*"/>
        <ColumnDefinition Width="*"/>
    </Grid.ColumnDefinitions>

    <!-- 在第一行第一列放置一個按鈕 -->
    <Button Grid.Row="0" Grid.Column="0" Content="Button 1"/>

    <!-- 在第二行第二列放置一個按鈕 -->
    <Button Grid.Row="1" Grid.Column="1" Content="Button 2"/>

    <!-- 在第二行第三列放置一個按鈕 -->
    <Button Grid.Row="1" Grid.Column="2" Content="Button 3"/>
</Grid>
```

![](https://github.com/daniel-qa/WPF/blob/main/PIC/GridDefine.png?raw=true)


* **Grid.ColumnSpan**

Grid.ColumnSpan="11" ，代表是橫跨幾個 Columum

沒有直接指定 Grid.Column 屬性。根據 WPF 的行為，如果未指定 Grid.Column 屬性，則控件將放置在 Grid 中的第一個列 (Column 0)。

因此，即使 Grid.ColumnSpan="11" 將此按鈕橫跨 11 個列，它仍然是位於第一個列 (Column 0)。


* **Margin**

如果你只設定了一個值給 Margin 屬性，比如 Margin="5"，這個值將應用於控件的所有四個邊界，即左、上、右、下的邊界間距均為 5 像素。

例如，假設你有一個 Button 控件：

```
<Button Content="Button" Margin="5"/>
```

四邊都設定 Margin

```
<Button Content="Button" Margin="10,20,10,5"/>
```
第一個值 10 表示左邊距為 10 像素。

第二個值 20 表示上邊距為 20 像素。

第三個值 10 表示右邊距為 10 像素。

第四個值 5 表示下邊距為 5 像素。

這樣的設置將使 Button 控件與其周圍的容器邊界保持指定的間距。
