# ListView

* 解析 Jason 的格式，(要使用 Data Schema 拆解)

 關鍵字  **JsonConvert.DeserializeObject**<SchoolsData>

```
       // 解析 JSON 資料
        SchoolsData data = JsonConvert.DeserializeObject<SchoolsData>(jsonData);
```



在WPF中使用 ListView 來顯示資料是非常常見的，這裡我們會提供一個簡單的範例，展示如何使用 ListView 來顯示學校清單的基本資訊。

假設我們有以下的資料結構：

## 解析 JSON 資料並設定給 Schools 屬性

假設你有以下的 JSON 字串：

```
string jsonData = @"
{
  ""schools"": [
    {
      ""schoolId"": ""hbgl"",
      ""name"": ""測試學校"",
      ""status"": ""join"",
      ""picture"": ""https://teammodel.blob.core.windows.net/0-public/school/05e66055-221d-454e-b172-7fd5be0ab346.png""
    },
    {
      ""schoolId"": ""habook"",
      ""name"": ""玉山學校"",
      ""status"": ""join"",
      ""picture"": ""https://teammodel.blob.core.windows.net/0-public/school/4af70a9a-89ce-4585-b186-af4f84abf6bb.png""
    },
    {
      ""schoolId"": ""habkrd"",
      ""name"": ""Habook RD 測試用學校"",
      ""status"": ""join"",
      ""picture"": """"
    }
  ]
}";
```

## ViewModel 修改

在你的 MainViewModel 中，修改初始化 Schools 的方式，改為從解析後的 JSON 資料設定：

**MainViewModel.cs**

```
using Newtonsoft.Json;
using System.Collections.ObjectModel;

public class MainViewModel
{
    public ObservableCollection<School> Schools { get; set; }

    public MainViewModel()
    {
        // 解析 JSON 資料
        SchoolsData data = JsonConvert.DeserializeObject<SchoolsData>(jsonData);

        // 設定 Schools 屬性
        Schools = new ObservableCollection<School>(data.schools);
    }
}
```

## 完整的 JSON 資料模型

**確保你有對應的資料模型類別 School 和 SchoolsData**，例如：

```
public class School
{
    public string SchoolId { get; set; }
    public string Name { get; set; }
    public string Status { get; set; }
    public string Picture { get; set; }
}

public class SchoolsData
{
    public List<School> schools { get; set; }
}
```
## xaml 要手動加入 ListView  的 data binding 

**ItemsSource,DisplayMemberBinding**

```
<Window x:Class="myListView.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        Title="MainWindow" Height="350" Width="525">
    <Grid>
        <ListView ItemsSource="{Binding Schools}">
            <ListView.View>
                <GridView>
                    <GridViewColumn Header="School ID" DisplayMemberBinding="{Binding SchoolId}" Width="120"/>
                    <GridViewColumn Header="Name" DisplayMemberBinding="{Binding Name}" Width="200"/>
                    <GridViewColumn Header="Status" DisplayMemberBinding="{Binding Status}" Width="100"/>
                    <GridViewColumn Header="Picture" Width="200">
                        <GridViewColumn.CellTemplate>
                            <DataTemplate>
                                <Image Source="{Binding Picture}" Width="100" Height="100" Stretch="UniformToFill"/>
                            </DataTemplate>
                        </GridViewColumn.CellTemplate>
                    </GridViewColumn>
                </GridView>
            </ListView.View>
        </ListView>
    </Grid>
</Window>
```

## Main Windows 要加入 DataContext = new MainViewModel();

```
namespace myListView
{
    /// <summary>
    /// Interaction logic for MainWindow.xaml
    /// </summary>
    public partial class MainWindow : Window
    {
        public MainWindow()
        {
            InitializeComponent();
  
            // 創建 MainViewModel 類的實例
            var viewModel = new MainViewModel();

            DataContext = new MainViewModel();
        }
    }
}
```


***
* **ObservableCollection** 是WPF和其他XAML技術中常用的一種集合類型，它具有自動通知機制，可以在集合發生變更時自動通知繫結到該集合的控件，從而更新使用者界面。