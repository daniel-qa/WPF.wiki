# Dispatcher介绍

[#](https://www.cnblogs.com/chillsrc/p/4482691.html)

## 一、Dispatcher介绍

微软在WPF引入了Dispatcher，那么这个Dispatcher的主要作用是什么呢？

   **不管是WinForm应用程序还是WPF应用程序，实际上都是一个进程，一个进程可以包含多个线程，其中有一个是主线程，其余的是子线程**。在WPF或WinForm应用程序中，主线程负责接收输入、处理事件、绘制屏幕等工作，为了使主线程及时响应，防止假死，在开发过程中对一些耗时的操作、消耗资源比较多的操作，都会去创建一个或多个子线程去完成操作，比如大数据量的循环操作、后台下载。这样一来，由于UI界面是主线程创建的，所以子线程不能直接更新由主线程维护的UI界面。

   **Dispatcher的作用是用于管理线程工作项队列，类似于Win32中的消息队列**，Dispatcher的内部函数，仍然调用了传统的创建窗口类，创建窗口，建立消息泵等操作。Dispatcher本身是一个单例模式，构造函数私有，暴露了一个静态的CurrentDispatcher方法用于获得当前线程的Dispatcher。对于线程来说，它对Dispatcher是一无所知的，Dispatcher内部维护了一个静态的 List<Dispatcher> _dispatchers, 每当使用CurrentDispatcher方法时，它会在这个_dispatchers中遍历，如果没有找到，则创建一个新的Dispatcher对 象，加入到_dispatchers中去。Dispatcher内部维护了一个Thread的属性，创建Dispatcher时会把当前线程赋值给这个 Thread的属性，下次遍历查找的时候就使用这个字段来匹配是否在_dispatchers中已经保存了当前线程的Dispatcher。

 

 ...

在 WPF 中，DispatcherObject 只能通过与它关联的 Dispatcher 进行访问。 例如，后台线程不能更新由 UI 线程创建的 Label的内容。


* **那么如何更新UI线程创建的对象信息呢？Dispatcher提供了两个方法，Invoke和BeginInvoke**，这两个方法还有多个不同参数的重载。其中Invoke内部还是调用了BeginInvoke，一个典型的BeginInvoke参数如下：

```
　public DispatcherOperation BeginInvoke(Delegate method, DispatcherPriority priority, params object[] args); 
```

  **Invoke 是同步操作，而 BeginInvoke 是异步操作**。 该这两个操作**将按指定的 DispatcherPriority 添加到 Dispatcher 的队列中**。

DispatcherPriority定义了很多优先级，可以分为前台优先级和后台优先级，其中前台包括 Loaded~Send，后台包括Background~Input。剩下的几个优先级除了Invalid和Inactive都属于空闲优先级。这个前台优先级和后台优先级的分界线是以 Input来区分的，这里的 **Input 指的是键盘输入和鼠标移动、点击等等**。


***

# WPF Dispatcher.Invoke和Dispatcher.BeginInvoke的區別

[#](https://blog.csdn.net/Andrewniu/article/details/83578871)

[#](https://learn.microsoft.com/zh-tw/dotnet/api/system.windows.threading.dispatcher.invoke?view=windowsdesktop-8.0)

在此重新学习一下Dispatcher.Invoke的定义：

从主 UI 线程派生的后台线程不能更新的内容 

Button UI 线程上创建。 为了使后台线程访问的内容属性的 

Button, ，后台线程必须将工作委托给 

Dispatcher 与 UI 线程关联。 这通过使用实现 

Invoke 或 BeginInvoke。 Invoke 是同步

BeginInvoke 是异步的



主要原因是C#是主线程在运行，而[WPF](https://so.csdn.net/so/search?q=WPF&spm=1001.2101.3001.7020)是代码和界面分开的两个线程在运行。

第一种方法：

* WinForms 

```
privatedelegatevoidUpdateUiTextDelegate(Control control, stringtext);
privatevoidUpdateUiText(Control control, stringtext)
{
if(InvokeRequired)
{
Invoke(newUpdateUiTextDelegate(UpdateUiText), newobject[] {control, text});
return;
}
control.Text = text;
}

```
 

* WPF


```
privatevoidUpdateUiText(Control control, stringtext)
{
if(!Dispatcher.CheckAccess())
{
Dispatcher.Invoke(DispatcherPriority.Send, newUpdateUiTextDelegate(UpdateUiText), control, text);
return;
}
control.Text = text;
}

```
 

第二种方法：

C#：

```
        private delegate void SetRichTextBoxReceiveCallBack(string str);
        private SetRichTextBoxReceiveCallBack setRichTextBoxReceiveCallBack;


        richTextBoxRecv.Invoke(setRichTextBoxReceiveCallBack, Encoding.UTF8.GetString(dataRead.msg, 0, recv));

```
        使用委托进行的！

* WPF：

```
     private void showMessage(string msg)
        {
            Action action = () => richTextBoxRecv.AppendText(msg + "\r\n");
            if (System.Threading.Thread.CurrentThread !=
            richTextBoxRecv.Dispatcher.Thread)
            {
                richTextBoxRecv.Dispatcher.Invoke
                    (System.Windows.Threading.DispatcherPriority.Normal,
                    action);
            }
            else
            {
                action();
            }
        }


        showMessage(Encoding.UTF8.GetString(dataRead.msg, 0, recv).Trim());

```
      也是使用委托，只是进行改造。