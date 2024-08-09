# Image 

* 主要設定

```
// 图片路径
string imagePath = "https://via.placeholder.com/300"; // 你的图片URL

// 创建一个 BitmapImage 对象
BitmapImage bitmap = new BitmapImage();
bitmap.BeginInit();
bitmap.UriSource = new Uri(imagePath);
bitmap.EndInit();

// 设置 Image 控件的 Source 属性
imgDisplay.Source = bitmap;
```


***

* xaml

```
<Window x:Class="SimpleImageDisplay.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        Title="Simple Image Display" Height="350" Width="525">
    <Grid>
        <Image x:Name="imgDisplay" Stretch="Uniform"/>
    </Grid>
</Window>
```

* c#

```
using System;
using System.Windows;
using System.Windows.Media.Imaging;

namespace SimpleImageDisplay
{
    public partial class MainWindow : Window
    {
        public MainWindow()
        {
            InitializeComponent();

            // 图片路径
            string imagePath = "https://via.placeholder.com/300"; // 你的图片URL

            // 创建一个 BitmapImage 对象
            BitmapImage bitmap = new BitmapImage();
            bitmap.BeginInit();
            bitmap.UriSource = new Uri(imagePath);
            bitmap.EndInit();

            // 设置 Image 控件的 Source 属性
            imgDisplay.Source = bitmap;
        }
    }
}
```
