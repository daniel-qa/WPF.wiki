# Grid 設定範例

```
<Window x:Class="WpColumnDefinition.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
        xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
        xmlns:local="clr-namespace:WpColumnDefinition"
        mc:Ignorable="d"
        Title="HiTeach 檢測工具" Height="670" Width="1164">
    <Grid>
        <Grid.ColumnDefinitions>
            <ColumnDefinition Width="13"/>
            <!-- 邊寬 -->
            <ColumnDefinition Width="1.5*" MinWidth="150"/>
            <!-- Button -->
            <ColumnDefinition Width="13"/>
            <!-- 邊寬 -->
            <ColumnDefinition Width="3*" MinWidth="150"/>
            <!-- ListBox -->
            <ColumnDefinition Width="26"/>
            <!-- 邊寬 -->
            <ColumnDefinition Width="5*" MinWidth="150"/>
            <!-- TextBox -->
            <ColumnDefinition Width="26"/>
            <!-- 邊寬 -->
        </Grid.ColumnDefinitions>

        <Grid.RowDefinitions>
            <RowDefinition Height="Auto"/>
            <!-- 第一行，放置 Label -->
            <RowDefinition Height="15"/>
            <!-- 間距行，高度為 15 像素 -->
            <RowDefinition Height="Auto"/>
            <!-- 第二行，放置第一個 Button -->
            <RowDefinition Height="15"/>
            <!-- 間距行，高度為 15 像素 -->
            <RowDefinition Height="Auto"/>
            <!-- 第三行，放置第二個 Button -->
            <RowDefinition Height="15"/>
            <!-- 間距行，高度為 15 像素 -->
            <RowDefinition Height="Auto"/>
            <!-- 第四行，放置第三個 Button -->
            <RowDefinition Height="15"/>
            <!-- 間距行，高度為 15 像素 -->
            <RowDefinition Height="Auto"/>
            <!-- 第五行，放置第四個 Button -->
            <RowDefinition Height="15"/>
            <!-- 間距行，高度為 15 像素 -->
            <RowDefinition Height="Auto"/>
            <!-- 第六行，放置第五個 Button -->
            <RowDefinition Height="15"/>
            <!-- 間距行，高度為 15 像素 -->
            <RowDefinition Height="Auto"/>
            <!-- 第七行，放置第六個 Button -->
            <RowDefinition Height="15"/>
            <!-- 間距行，高度為 15 像素 -->
            <RowDefinition Height="Auto"/>
            <!-- 第八行，放置第七個 Button -->
            <RowDefinition Height="15"/>
            <!-- 間距行，高度為 15 像素 -->
            <RowDefinition Height="Auto"/>
            <!-- 第九行，放置倒數第二個 Button -->
            <RowDefinition Height="15"/>
            <!-- 間距行，高度為 15 像素 -->
            <RowDefinition Height="Auto"/>
            <!-- 第十行，放置最後一個 Button -->
        </Grid.RowDefinitions>

        <!-- Label 在第一行，水平居中對齊 -->
        <Label x:Name="StationInfoLabel" Grid.Row="0" Grid.Column="1" Content="國際站" HorizontalAlignment="Left" VerticalAlignment="Center"/>

        <!-- Buttons -->
        <Button x:Name="chk_url_btn" Grid.Row="2" Grid.Column="1" Content="檢查服務網址" HorizontalAlignment="Center" Height="52" Width="150" Click="chk_url_btn_Click"/>
        <Button x:Name="tmidLoginBtn" Grid.Row="4" Grid.Column="1" Content="TMID 帳密登入" HorizontalAlignment="Center" Height="52" Width="150" Click="tmidLoginBtn_Click"/>
        <Button x:Name="getTeachInfoBtn" Grid.Row="6" Grid.Column="1" Content="取得教師資訊" HorizontalAlignment="Center" Height="52" Width="150" Click="getTeachInfoBtn_Click"/>
        <Button x:Name="getSchoolInfoBtn" Grid.Row="8" Grid.Column="1" Content="取得學校資訊" HorizontalAlignment="Center" Height="52" Width="150" Click="getSchoolInfoBtn_Click"/>
        <Button x:Name="getProfileBtn" Grid.Row="10" Grid.Column="1" Content="取得個人資訊" HorizontalAlignment="Center" Height="52" Width="150" Click="getProfileBtn_Click"/>
        <Button x:Name="getQRCode" Grid.Row="12" Grid.Column="1" Content="取得QRCode" HorizontalAlignment="Center" Height="52" Width="150" Click="getQRCode_Click"/>
        <Button x:Name="getBBAuth" Grid.Row="14" Grid.Column="1" Content="取得BB授權" HorizontalAlignment="Center" Height="52" Width="150" Click="getBBAuth_Click"/>
        <Button x:Name="changStationBtn" Grid.Row="18" Grid.Column="1" Content="國際站" HorizontalAlignment="Center" Height="48" Width="83" Click="changStationBtn_Click" Margin="15"/>
        <Button x:Name="oneClickCheckBtn" Grid.Row="18" Grid.Column="3" Content="一鍵檢測" HorizontalAlignment="Left" Height="52" VerticalAlignment="Top" Width="150" Click="oneClickCheckBtn_Click"/>
        <Image x:Name="profileImg" Grid.Row="18" Grid.Column="3" HorizontalAlignment="Right" Height="100"  VerticalAlignment="Top" Width="100" Source="/蘋果.jpg" />

        <ListBox x:Name="msg_lstbox" Grid.Row="2" Grid.Column="3" Grid.RowSpan="13" d:ItemsSource="{d:SampleData ItemCount=5}"/>

        <!-- TextBox 填滿 Column -->
        <TextBox x:Name="msg_textbox" Grid.Row="1" Grid.Column="5" Grid.RowSpan="18" Margin="0,13,0,0" TextWrapping="Wrap" VerticalAlignment="Top" Grid.ColumnSpan="1" Height="494"/>
    </Grid>
</Window>

```