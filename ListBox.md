# ListBox

* 自動換行 

TextWrapping

```
TextBox 元件。設置 IsReadOnly="True" 屬性會使得 TextBox 只讀，TextWrapping="Wrap" 屬性會自動換行文本內容。
```

## [LixtBox 使用 KeyDown 事件實現拷貝功能](https://github.com/daniel-qa/WPF/wiki/LixtBox-%E4%BD%BF%E7%94%A8-KeyDown-%E4%BA%8B%E4%BB%B6%E5%AF%A6%E7%8F%BE%E6%8B%B7%E8%B2%9D%E5%8A%9F%E8%83%BD)


## 按下按鈕後直接新增一筆文字到 ListBox 中

```
using System.Windows;
using System.Windows.Controls;

public partial class MainWindow : Window
{
    public MainWindow()
    {
        InitializeComponent();
    }

    private void AddItem_Click(object sender, RoutedEventArgs e)
    {
        string newText = "這是新的文字"; // 新增的文字內容

        // 建立新的 ListBoxItem 並設定文字內容
        ListBoxItem newItem = new ListBoxItem();
        newItem.Content = newText;

        // 將新的 ListBoxItem 加入到 ListBox 中
        myListBox.Items.Add(newItem);
    }
}
```

## 新增時，設定文字顏色，清除內容

```
using System.Windows;
using System.Windows.Controls;
using System.Windows.Media;

namespace ListBoxExample
{
    public partial class MainWindow : Window
    {
        public MainWindow()
        {
            InitializeComponent();
        }

        private void Button_Click(object sender, RoutedEventArgs e)
        {
            string newText = "這是新的文字"; // 新增的文字內容
            Brush textColor = Brushes.Red; // 新增的文字顏色，這裡示範為紅色

            // 建立新的 ListBoxItem
            ListBoxItem newItem = new ListBoxItem();

            // 設定文字內容
            newItem.Content = newText;

            // 設定文字顏色
            newItem.Foreground = textColor;

            // 將新的 ListBoxItem 加入到 ListBox 中
            myListBox.Items.Add(newItem);
        }

        private void ClearButton_Click(object sender, RoutedEventArgs e)
        {
            // 清除 ListBox 中的所有項目
            myListBox.Items.Clear();
        }
    }
}
```


## 新增一筆資料，並改變文字顏色

```

       private void Button_Click_1(object sender, RoutedEventArgs e)
{
	string newText = "這是新的文字"; // 新增的文字內容
	Brush textColor = Brushes.Red; // 新增的文字顏色，這裡示範為紅色

	AddListData(newText);
}

void AddListData(string myData, Brush textColor = null)
{
	string newText = myData; // 使用傳入的參數作為文字內容

	// 建立新的 ListBoxItem
	ListBoxItem newItem = new ListBoxItem();

	// 設定文字內容
	newItem.Content = newText;

	// 設定文字顏色，如果未指定，則預設為黑色
	newItem.Foreground = textColor ?? Brushes.Blue;

	// 將新的 ListBoxItem 加入到 ListBox 中
	myListBox.Items.Add(newItem);
}

private void Button_Click_2(object sender, RoutedEventArgs e)
{
	// 清除文字
	myListBox.Items.Clear();
}
```


















*** 

* 參考備用

如果你**想要對已經存在於 ListBox 中的特定項目設定文字顏色**，你可以**使用 DataTemplate 的方式來實現這個需求**。這樣做可以**利用資料繫結**的方式，**更容易地管理和更新項目的屬性**。

* 首先，我們需要**定義一個資料模型來表示每個項目的資料**，並在其中**包含文字內容和文字顏色**。

```
using System.ComponentModel;
using System.Windows.Media;

public class MyDataItem : INotifyPropertyChanged
{
    private string text;
    public string Text
    {
        get { return text; }
        set
        {
            text = value;
            OnPropertyChanged("Text");
        }
    }

    private Brush textColor;
    public Brush TextColor
    {
        get { return textColor; }
        set
        {
            textColor = value;
            OnPropertyChanged("TextColor");
        }
    }

    public event PropertyChangedEventHandler PropertyChanged;

    protected virtual void OnPropertyChanged(string propertyName)
    {
        PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(propertyName));
    }
}

```
