# RelayCommand

RelayCommand 并不是一个标准的.NET Framework或者.NET Core的内置类或套件。它实际上是一种常见的模式或者说是一种实现方式，在使用MVVM（Model-View-ViewModel）模式时经常被开发人员所采用。

**RelayCommand** 的实现通常起源于对 WPF（Windows Presentation Foundation）和其他XAML基础框架（如UWP、Xamarin等）中**命令绑定机制的需求**。这些框架提供了 **ICommand 接口，用于在视图中绑定命令到控件（如按钮、菜单项等），以处理用户的交互操作**。


* 常见实现：

许多开发人员或框架（如MVVM Light、Prism等）提供了自己的实现或者建议使用的实现方式，例如 RelayCommand 或者类似的 DelegateCommand。这些实现允许开发人员将视图模型中的方法绑定到视图中的命令控件，并**通过 CanExecute 方法控制命令的可执行状态**。


* Ex
```
  public class RelayCommand : ICommand
  {
      private readonly Action<object> _execute;
      private readonly Predicate<object> _canExecute;

      public RelayCommand(Action<object> execute, Predicate<object> canExecute = null)
      {
          _execute = execute ?? throw new ArgumentNullException(nameof(execute));
          _canExecute = canExecute;
      }

      public bool CanExecute(object parameter)
      {
          return _canExecute == null || _canExecute(parameter);
      }

      public void Execute(object parameter)
      {
          _execute(parameter);
      }

      public event EventHandler CanExecuteChanged
      {
          add { CommandManager.RequerySuggested += value; }
          remove { CommandManager.RequerySuggested -= value; }
      }
  }
```


* 以下是对这段代码的解释：

```
RelayCommand 类：

public class RelayCommand : ICommand：这是一个实现了 ICommand 接口的自定义类，用于处理命令的执行和可执行状态。
字段和构造函数：

private readonly Action<object> _execute;：存储命令要执行的操作。
private readonly Predicate<object> _canExecute;：存储用于确定命令是否可以执行的条件。
public RelayCommand(Action<object> execute, Predicate<object> canExecute = null)：构造函数，用于初始化 RelayCommand 的实例。它接受两个参数：
execute：表示命令执行时要调用的方法或操作。
canExecute：一个可选参数，表示用于确定命令是否可以执行的方法或条件。
CanExecute 方法：

public bool CanExecute(object parameter)：实现 ICommand 接口中的方法，用于确定命令是否可以执行。
如果 _canExecute 为 null，或者调用 _canExecute(parameter) 返回 true，则命令可以执行。
Execute 方法：

public void Execute(object parameter)：实现 ICommand 接口中的方法，用于执行命令。
它调用存储在 _execute 字段中的操作，并将 parameter 作为参数传递给该操作。
CanExecuteChanged 事件：

public event EventHandler CanExecuteChanged：实现 ICommand 接口中的事件，用于在命令的可执行状态发生变化时通知外部。
这里使用 CommandManager.RequerySuggested 来触发事件的通知，以便重新查询命令的可执行状态。
```

* 为什么使用 RelayCommand？

**分离关注点：RelayCommand 将命令逻辑与视图模型分离，使代码更具可维护性和可测试性。**

**重用性：可以在不同的视图模型中重用相同的命令逻辑，避免代码重复。**

支持命令绑定：通过实现 ICommand 接口，支持WPF等框架中的命令绑定机制，使得视图与视图模型的交互更加灵活和直观。

总之，RelayCommand 是一种强大的工具，可以帮助开发人员有效地实现MVVM模式中的命令处理逻辑。