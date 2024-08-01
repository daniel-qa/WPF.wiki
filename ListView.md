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
        // 讀取 JSON 檔案
        string jsonFilePath = "schools.json";
        if (File.Exists(jsonFilePath))
        {
            string jsonData = File.ReadAllText(jsonFilePath);
            SchoolsData data = JsonConvert.DeserializeObject<SchoolsData>(jsonData);
            Schools = new ObservableCollection<School>(data.schools);
        }
        else
        {
            MessageBox.Show("JSON 檔案不存在。");
            Schools = new ObservableCollection<School>(); // 空的集合
        }
    }
}
```