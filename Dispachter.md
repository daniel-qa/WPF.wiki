# Dispachter

[#](https://www.cnblogs.com/chillsrc/p/4482691.html)

* **Invoke 格式**

```
 // 使用 Dispatcher 同步更新 UI
    this.Dispatcher.Invoke(DispatcherPriority.Normal, (ThreadStart)delegate()
    {
        lblHello.Content = "欢迎你光临WPF的世界,Dispatche  同步方法 ！！";
    });
```

* **BeginInvoke 格式**
```
new Thread(()=>
{
    Application.Current.Dispatcher.BeginInvoke(DispatcherPriority.Normal, new Action(() =>
    {
        Thread.Sleep(TimeSpan.FromSeconds(2));
        this.lblHello.Content = "欢迎你光临WPF的世界,Dispatche 异步方法！！" + DateTime.Now.ToString();
    }));
}).Start();
```


***
## 一、Dispatcher介绍

微软在WPF引入了Dispatcher，那么这个Dispatcher的主要作用是什么呢？

**不管是 WinForm 应用程序还是 WPF 应用程序，实际上都是一个进程，一个进程可以包含多个线程，其中有一个是主线程，其余的是子线程**。

在WPF或WinForm应用程序中，主线程负责接收输入、处理事件、绘制屏幕等工作，为了使主线程及时响应，防止假死，
在开发过程中对一些耗时的操作、消耗资源比较多的操作，都会去创建一个或多个子线程去完成操作，比如大数据量的循环操作、后台下载。
这样一来，**由于UI界面是主线程创建的，所以子线程不能直接更新由主线程维护的UI界面**。

**Dispatcher 的作用是用于管理线程工作项队列，类似于Win32中的消息队列**，**Dispatcher的内部函数，
仍然调用了传统的创建窗口类，创建窗口，建立消息泵等操作**。Dispatcher本身是一个单例模式，构造函数私有，
暴露了一个静态的 CurrentDispatcher方法 用于获得当前线程的Dispatcher。

对于线程来说，它对Dispatcher是一无所知的，**Dispatcher内部维护了一个静态的 List<Dispatcher> _dispatchers**, 
每当使用 **CurrentDispatcher**方法时，**它会在这个_dispatchers中遍历**，
**如果没有找到，则创建一个新的Dispatcher对象**，加入到_dispatchers中去。

**Dispatcher 内部维护了一个 Thread的属性，创建 Dispatcher 时会把当前线程赋值给这个 Thread的属性**，
下次遍历查找的时候就使用这个字段来匹配是否在 _dispatchers 中已经保存了当前线程的 Dispatcher。

## 二、Dispatcher的继承关系

   **在 WPF 的类层次结构中，大部分都集中派生于 DispatcherObject 类**（通过其他类）。

如下图 所示，您可以看到 DispatcherObject 虚拟类正好位于 Object 下方和大多数 WPF 类的层次结构之间。 

要了解他们之间的关系可以参看下面这张**类继承关系图**： 

![](https://github.com/daniel-qa/WPF/blob/main/PIC/Dispatcher%E7%9A%84%E7%BB%A7%E6%89%BF%E5%85%B3%E7%B3%BB.png?raw=true)


## 三、走进Dispatcher

**所有 WPF 应用程序启动时都会加载两个重要的线程：一个用于呈现用户界面，另一个用于管理用户界面。呈现线程是一个在后台运行的隐藏线程**，因此**您通常面对的唯一线程 就是 UI 线程**。

**WPF 要求将其大多数对象与 UI 线程进行关联。这称之为线程关联，意味着要使用一个 WPF 对象，只能在创建它的线程上使用。在其他线程上使用它会导致引发运行时异常。UI 线程的作用是用于接收输入、处理事件、绘制屏幕以及运行应用程序代码。**

**在 WPF 中绝大部分控件都继承自 DispatcherObject，甚至包括 Application**。这些继承自 DispatcherObject 的对象**具有线程关联特征**，也就**意味着只有创建这些对象实例，且包含了 Dispatcher 的线程(通常指默认 UI 线程)才能直接对其进行更新操作**。

* *DispatcherObject 类有两个主要职责：提供对对象所关联的当前 Dispatcher 的访问权限，以及提供方法以检查 (CheckAccess) 和验证 (VerifyAccess) 某个线程是否有权访问对象（派生于 DispatcherObject）**。

* **CheckAccess 与 VerifyAccess 的区别**在于 **CheckAccess 返回一个布尔值，表示当前线程是否可以使用对象**，而 **VerifyAccess 则在线程无权访问对象的情况下引发异常**。通过提供这些基本的功能，所有 WPF 对象都支持对是否可在特定线程（特别是 UI 线程）上使用它们加以确定。如下图。

![](https://github.com/daniel-qa/WPF/blob/main/PIC/DispathcerObject.png?raw=true)

* **在 WPF 中，DispatcherObject 只能通过与它关联的 Dispatcher 进行访问。 例如，后台线程不能更新由 UI 线程创建的 Label的内容**。

**那么如何更新UI线程创建的对象信息呢？Dispatcher提供了两个方法，Invoke和BeginInvoke**，这两个方法还有多个不同参数的重载。**其中 Invoke内部还是调用了 BeginInvoke**，一个典型的BeginInvoke参数如下：

```
　public DispatcherOperation BeginInvoke(Delegate method, DispatcherPriority priority, params object[] args); 
```

**Invoke 是同步操作，而 BeginInvoke 是异步操作**。 该**这两个操作将按指定的 DispatcherPriority 添加到 Dispatcher 的队列中**。

**DispatcherPriority定义了很多优先级，可以分为前台优先级和后台优先级**，其中**前台包括 Loaded ~ Send**，**后台包括 Background ~ Input**。剩下的几个优先级除了**Invalid 和 Inactive都属于空闲优先级**。

**这个前台优先级和后台优先级的分界线是以Input来区分的**，这里的 **Input**指的是**键盘输入和鼠标移动、点击**等等。

* **DispatchPriority 优先级别**

优先级 | 说明
--- | ---
**Invalid** | 这是一个**无效的优先级**。
**Inactive** | 工作项目**已排队但未处理**。
SystemIdle | 仅当系统空闲时才将工作项目调度到 UI 线程。这是实际得到处理的项目的最低优先级。
ApplicationIdle | 仅当应用程序本身空闲时才将工作项目调度到 UI 线程。
ContextIdle | 仅在优先级更高的工作项目得到处理后才将工作项目调度到 UI 线程。
Background | 在所有布局、呈现和输入项目都得到处理后才将工作项目调度到 UI 线程。
**Input** | 以与用户输入相同的优先级将工作项目调度到 UI 线程。
Loaded | 在所有布局和呈现都完成后才将工作项目调度到 UI 线程。
Render | 以与呈现引擎相同的优先级将工作项目调度到 UI 线程。
DataBind | 以与数据绑定相同的优先级将工作项目调度到 UI 线程。
Normal | 以正常优先级将工作项目调度到 UI 线程。这是调度大多数应用程序工作项目时的优先级。
**Send** | **以最高优先级将工作项目调度到 UI 线程**。


## 四、使用Dispatcher

下面我们来用一个实例，来看看如何正确从一个非 UI 线程中更新一个由UI线程创建的对象。

## 1、错误的更新方式

> 透過新增 Thread 的方式，修改前台 UI 內容

```
private void ModifyUI()
{
    // 模拟一些工作正在进行
    Thread.Sleep(TimeSpan.FromSeconds(2));

    lblHello.Content = "欢迎你光临WPF的世界,Dispatcher";
}

private void btnThd_Click(object sender, RoutedEventArgs e)
{
    Thread thread = new Thread(ModifyUI);
    thread.Start();
}

```

错误截图：

![](https://github.com/daniel-qa/WPF/blob/main/PIC/%E8%AA%BF%E7%94%A8%E7%B7%9A%E7%A8%8B%E7%84%A1%E6%B3%95%E8%A8%AA%E5%95%8F%E6%AD%A4%E5%B0%8D%E8%B1%A1%EF%BC%8C%E5%9B%A0%E7%82%BA%E5%8F%A6%E4%B8%80%E5%80%8B%E7%B7%9A%E7%A8%8B%E6%93%81%E6%9C%89%E8%A9%B2%E5%B0%8D%E8%B1%A1.png?raw=true) 

## 2、正确的更新方式，

从上例中我们看到了**从子线程中直接更新UI线程创建的对象，会报错**。应该如何修改呢？**我们把上面的代码修改成如下，再来看看会是什么效果**。

```
private void ModifyUI()
{
    // 模拟一些工作正在进行
    Thread.Sleep(TimeSpan.FromSeconds(2));

    // 使用 Dispatcher 同步更新 UI
    this.Dispatcher.Invoke(DispatcherPriority.Normal, (ThreadStart)delegate()
    {
        lblHello.Content = "欢迎你光临WPF的世界,Dispatche  同步方法 ！！";
    });
}
```   


* **this.Dispatcher.Invoke 方法接受两个参数**：
```
this.Dispatcher.Invoke(DispatcherPriority priority, Delegate method, params object[] args);
```

1 **DispatcherPriority.Normal**：**指定了调度的优先级**，这里使用了正常优先级，**表示这个更新操作在其他正常的 UI 操作之后执行**。

2 **(ThreadStart)delegate()**：**这是一个委托，用于指定在 UI 线程上执行的代码块**。**在这个例子中，使用了匿名方法（anonymous method）作为委托，用来更新 lblHello 的 Content 属性**。

**匿名方法的主要优点是它允许我们在需要时内联定义简单的方法体，而不必为其定义命名和单独编写**。这种特性在需要传递短小代码块或者仅在一个地方使用的情况下特别方便，避免了定义额外的方法。


* **Dispatcher 类也提供了BeginInvoke方法，我们也可以使用如下代码，来完成对Lable的Content的更新**。

```
private void btnAppBeginInvoke_Click(object sender, RoutedEventArgs e)
{
    new Thread(() =>
    {
        Application.Current.Dispatcher.BeginInvoke(DispatcherPriority.Normal, new Action(() =>
        {
            Thread.Sleep(TimeSpan.FromSeconds(2));
            this.lblHello.Content = "欢迎你光临WPF的世界,Dispatche 异步方法！！" + DateTime.Now.ToString();
        }));
    }).Start();
}
```



***

* Ex

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Reflection.Emit;
using System.Text;
using System.Threading.Tasks;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Data;
using System.Windows.Documents;
using System.Windows.Input;
using System.Windows.Media;
using System.Windows.Media.Imaging;
using System.Windows.Navigation;
using System.Windows.Shapes;

namespace Dispatcher_demo
{
    /// <summary>
    /// Interaction logic for MainWindow.xaml
    /// </summary>
    public partial class MainWindow : Window
    {
        public MainWindow()
        {
            InitializeComponent();
        }

        //private void Button_Click(object sender, RoutedEventArgs e)
        private async void Button_Click(object sender, RoutedEventArgs e)
        {
            await Task.Run(async () =>
            {
                await Task.Delay(2000); // 模拟异步操作

                // 在操作完成后，在 UI 线程上执行一些操作
                await Dispatcher.InvokeAsync(async () =>
                {
                    // 在 UI 线程上执行的异步操作
                    await SomeAsyncOperation();

                    // 更新 UI 元素
                    myLabel.Content = "Operation completed!";
                });


            });
        }

        private async Task SomeAsyncOperation()
        {
            // 这里是一些异步操作
            await Task.Delay(1000); // 模拟异步操作
        }
    }
}

```