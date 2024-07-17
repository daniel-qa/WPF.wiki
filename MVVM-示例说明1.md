# MVVM 示例说明1


**模型（Model）**

**模型代表应用程序的数据和业务逻辑**。在MVVM中，模型通常是一个**纯粹的数据类**，它们不包含任何与用户界面相关的逻辑。例如，一个简单的用户模型可以如下定义：

> csharp
```
public class User
{
    public string Username { get; set; }
    public string Email { get; set; }
}
```

* 视图（View）

**视图负责展示应用程序的用户界面。在MVVM中，视图通常是XAML文件**，它定**义了UI元素的结构和外观**。例如，一个简单的用户信息展示界面的视图可以如下定义：

> xaml
```
<!-- UserView.xaml -->
<Window x:Class="MVVMExample.UserView"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        Title="User Information" Height="200" Width="300">
    <Grid>
        <StackPanel Margin="10">
            <TextBlock Text="Username:" />
            <TextBox Text="{Binding Username}" />
            <TextBlock Text="Email:" />
            <TextBox Text="{Binding Email}" />
        </StackPanel>
    </Grid>
</Window>
```

* 视图模型（ViewModel）

**视图模型是视图的抽象。它包含与视图相关的业务逻辑和数据操作，以及将模型数据映射到视图上的逻辑**。视图模型通常实现了 **INotifyPropertyChanged 接口**，**用于通知视图数据的变化**。例如，用户信息界面的视图模型可以如下定义：

> csharp
```
public class UserViewModel : INotifyPropertyChanged
{
    private User _user;

    public UserViewModel(User user)
    {
        _user = user;
    }

    public string Username
    {
        get { return _user.Username; }
        set
        {
            if (_user.Username != value)
            {
                _user.Username = value;
                OnPropertyChanged(nameof(Username));
            }
        }
    }

    public string Email
    {
        get { return _user.Email; }
        set
        {
            if (_user.Email != value)
            {
                _user.Email = value;
                OnPropertyChanged(nameof(Email));
            }
        }
    }

    public event PropertyChangedEventHandler PropertyChanged;

    protected virtual void OnPropertyChanged(string propertyName)
    {
        PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(propertyName));
    }
}
```


* 连接视图与视图模型

**在MVVM中，视图通过数据绑定（Data Binding）与视图模型进行连接**。**视图模型通过实例化并设置为视图的 DataContext来与视图关联**。例如，在用户信息界面的代码中：

> csharp

```
public partial class UserView : Window
{
    public UserView()
    {
        InitializeComponent();
        User user = new User { Username = "JohnDoe", Email = "johndoe@example.com" };
        UserViewModel viewModel = new UserViewModel(user);
        DataContext = viewModel;
    }
}
```

在这个例子中，视图UserView通过DataContext属性将其视图模型UserViewModel与视图关联起来。这样，视图中的数据绑定可以直接绑定到视图模型中的属性，实现视图和数据的分离，提高了代码的可维护性和可测试性。

这就是一个简单的MVVM示例说明，展示了如何使用模型、视图和视图模型来构建一个基本的用户界面应用程序。
