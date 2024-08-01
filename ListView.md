# ListView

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


```
* 手動建立一個 MainViewModel 類別

**MainViewModel.cs**

```
using Newtonsoft.Json;
using System.Collections.ObjectModel;
using System.IO;
using System.Windows;

public class MainViewModel : ViewModelBase
{
    private ObservableCollection<School> _schools;
    public ObservableCollection<School> Schools
    {
        get { return _schools; }
        set
        {
            _schools = value;
            OnPropertyChanged(nameof(Schools));
        }
    }

    public MainViewModel()
    {
       // 解析 json
       SchoolsData data = JsonConvert.DeserializeObject<SchoolsData>(jsonData);
       Schools = new ObservableCollection<School>(data.schools);
       
    }
}
```


***
* **ObservableCollection** 是WPF和其他XAML技術中常用的一種集合類型，它具有自動通知機制，可以在集合發生變更時自動通知繫結到該集合的控件，從而更新使用者界面。