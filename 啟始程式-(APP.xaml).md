# 啟始程式 (APP.xaml)

**App.xaml 文件是 WPF 应用程序的一个重要部分**，它允许你**定义应用程序的全局设置、资源以及启动行为**。


* App.xaml 
```
<Application x:Class="demo.App"
             xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:local="clr-namespace:demo"
             StartupUri="demo_link0.xaml">
    <Application.Resources>
         
    </Application.Resources>
</Application>
```

**x:Class="demo.App"：指定了这个应用程序类的名称为 App**，它的**完整名称空间是 demo**。

xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation" 和 xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"：定义了默认的命名空间 http://schemas.microsoft.com/winfx/2006/xaml/presentation 和 xaml 命名空间。这些命名空间是 WPF XAML 的标准命名空间，用于引用 WPF 中的各种元素和属性。

xmlns:local="clr-namespace:demo"：定义了一个名为 local 的本地命名空间，它指向了命名空间 demo。这使得在 XAML 中可以**使用 local: 前缀来引用 demo 命名空间下的类型和资源**。

**StartupUri="demo_link0.xaml"**：**指定了应用程序启动时要显示的主窗口或起始页面的 URI**。在这里，它指向 demo_link0.xaml，**这表示应用程序启动时将会显示 demo_link0.xaml 页面或窗口**。

<Application.Resources>：这里定义了应用程序级别的资源。在当前的示例中，资源部分是空的，但通常可以在这里定义各种全局性的资源，如样式、模板、数据等。这些资源可以在整个应用程序中共享和重用。