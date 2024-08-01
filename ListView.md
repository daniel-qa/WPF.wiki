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
