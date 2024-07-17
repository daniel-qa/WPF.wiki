# RelayCommand

RelayCommand 并不是一个标准的.NET Framework或者.NET Core的内置类或套件。它实际上是一种常见的模式或者说是一种实现方式，在使用MVVM（Model-View-ViewModel）模式时经常被开发人员所采用。

RelayCommand 的实现通常起源于对 WPF（Windows Presentation Foundation）和其他XAML基础框架（如UWP、Xamarin等）中**命令绑定机制的需求**。这些框架提供了 **ICommand 接口，用于在视图中绑定命令到控件（如按钮、菜单项等），以处理用户的交互操作**。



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