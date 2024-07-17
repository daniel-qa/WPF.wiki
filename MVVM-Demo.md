# MVVM Demo

MVVM（Model-View-ViewModel）是一种软件架构模式，常用于构建用户界面（UI）层的应用程序。它将应用程序分为三个主要部分：**模型（Model）、视图（View）和视图模型（ViewModel）**。下面是一个简单的MVVM示例说明：

* 示例说明

**模型（Model）**

**模型代表应用程序的数据和业务逻辑**。在MVVM中，模型通常是一个纯粹的数据类，它们不包含任何与用户界面相关的逻辑。例如，一个简单的用户模型可以如下定义：

> csharp
```
public class User
{
    public string Username { get; set; }
    public string Email { get; set; }
}
```

* 视图（View）

视图负责展示应用程序的用户界面。在MVVM中，视图通常是XAML文件，它定义了UI元素的结构和外观。例如，一个简单的用户信息展示界面的视图可以如下定义：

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