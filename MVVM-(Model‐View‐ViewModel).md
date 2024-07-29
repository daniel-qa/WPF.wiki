# MVVM (Model-View-ViewModel)

* [MVVM Demo](https://github.com/daniel-qa/WPF/wiki/MVVM-Demo)

[#](https://learn.microsoft.com/zh-tw/dotnet/architecture/maui/mvvm)

https://hackmd.io/@leoho0722/rJtBdJFJc/https%3A%2F%2Fhackmd.io%2F%40leoho0722%2Frkaj8tXH9

https://ithelp.ithome.com.tw/articles/10192829


## MVVM 模式

![](https://learn.microsoft.com/zh-tw/dotnet/architecture/maui/media/mvvm-pattern.png)

* 具有隔離功能，元件彼此獨立


* MVVM 的優點
```
用 Data Binding 的方式與 View/ViewController 溝通，使 ViewModel 可以不用知道是哪個 View/ViewController
商業邏輯不用與 UI 綁在一起，讓 ViewController 可以瘦身
ViewModel 相對容易執行單元測試 (Unit Test)
```

* MVVM 的缺點
```
大型的應用程式中，Data Binding 會導致相當大的記憶體消耗
無法簡單重用 View/ViewController，因為與 ViewModel 綁定的關係
並無強硬規定 View/ViewController 跟 ViewModel 的關係
(Ex：單向 or 雙向溝通)
不易除錯，不容易找出 bug 是在 Model 還是 View
```


* 在 XAML 中使用数据绑定：

```
public class MainViewModel : INotifyPropertyChanged
{
    private string _userName;
    public string UserName
    {
        get { return _userName; }
        set
        {
            _userName = value;
            OnPropertyChanged(nameof(UserName));
        }
    }

    // Other properties and methods
}
```

```
<TextBlock Text="{Binding UserName}" />
```