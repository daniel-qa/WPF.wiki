# Dispachter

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