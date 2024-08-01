# ListView

在WPF中使用 ListView 來顯示資料是非常常見的，這裡我們會提供一個簡單的範例，展示如何使用 ListView 來顯示學校清單的基本資訊。

假設我們有以下的資料結構：

```
public class School
{
    public string SchoolId { get; set; }
    public string Name { get; set; }
    public string Status { get; set; }
    public string Picture { get; set; }
}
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