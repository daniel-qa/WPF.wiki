# Dispachter

[#](https://www.cnblogs.com/chillsrc/p/4482691.html)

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