# 將 Image 控件（profileImg）設為靜態物件


如果您希望將 Image 控件（profileImg）設為靜態物件，這意味著您希望這個控件**能夠在靜態上下文中被使用**。

要達到這個目標，您需要遵循以下步驟：

**定義靜態控件**：**由於 Image 控件本身不能被靜態地定義，您需要使用靜態成員來管理它**。**通常這意味著將控件的引用存儲在靜態變量中**。

**設置靜態控件**：您需要在應用啟動時或在某個合適的地方初始化靜態控件。

## 步驟 1: 在 XAML 中定義控件

在 XAML 文件中定義控件，但保持控件作為實例成員：

```
<!-- MainWindow.xaml -->
<Window x:Class="HiTeachDetect2.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        Title="MainWindow" Height="350" Width="525">
    <Grid>
        <Image x:Name="profileImg" Grid.Row="16" Grid.Column="1" Height="100" VerticalAlignment="Top" Width="100" />
    </Grid>
</Window>
```

## 步驟 2: 在代碼後置文件中設置靜態控件

**在 MainWindow.xaml.cs 中，您可以創建一個靜態字段來存儲 Image 控件的引用**：

```
using System.Windows;
using System.Windows.Media.Imaging;

namespace HiTeachDetect2
{
    public partial class MainWindow : Window
    {
        // 靜態控件
        public static Image StaticProfileImg { get; private set; }

        public MainWindow()
        {
            InitializeComponent();
            
            // 初始化靜態控件
            StaticProfileImg = profileImg;
        }

        public void UpdateImage()
        {
            // 設置圖像 URI
            Uri imageUri = new Uri("pack://application:,,,/Images/sample.png", UriKind.Absolute);

            // 創建 BitmapImage 並設置圖像 URI
            BitmapImage bitmap = new BitmapImage();
            bitmap.BeginInit();
            bitmap.UriSource = imageUri;
            bitmap.EndInit();

            // 更新 profileImg 的 Source 屬性
            StaticProfileImg.Source = bitmap;
        }
    }
}
```

* **說明**

**靜態字段**：StaticProfileImg 是一個靜態字段，**用來存儲 Image 控件的引用**。這樣您**可以在靜態上下文中使用這個控件**。

**初始化靜態控件**：在 MainWindow 的構造函數中，**將 profileImg 控件分配給靜態字段 StaticProfileImg**。**這樣 StaticProfileImg 就引用了 XAML 中定義的 Image 控件**。

**靜態控件的使用**：**在靜態方法或其他地方，您可以通過 MainWindow.StaticProfileImg 來訪問這個靜態控件**：

```
public static void UpdateImageStatic()
{
    if (StaticProfileImg != null)
    {
        Uri imageUri = new Uri("pack://application:,,,/Images/sample.png", UriKind.Absolute);
        BitmapImage bitmap = new BitmapImage();
        bitmap.BeginInit();
        bitmap.UriSource = imageUri;
        bitmap.EndInit();

        StaticProfileImg.Source = bitmap;
    }
}
```

* **注意事項**

**靜態成員的作用域**：**靜態成員在所有 MainWindow 的實例之間共享，因此在使用靜態控件時需要小心，以避免意外修改或數據競爭問題**。

**控件的生命週期**：**靜態控件可能會在應用程序的整個生命週期中存在**，請確保這種使用方式符合您的設計需求。