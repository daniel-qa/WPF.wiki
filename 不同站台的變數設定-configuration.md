# 不同站台的變數設定 configuration

* 依 Key 取值方法
```
string setting1 = ConfigurationManager.AppSettings["Setting1"];
```

## 1. 新增 appSettings 到 app.config 

首先，打開你的專案中的 app.config 或 web.config 檔案，並確保有以下的 appSettings 節點。

```
<configuration>
  <appSettings>
    <!-- 簡單的鍵值對設定 -->
    <add key="Setting1" value="Value1"/>
    <add key="Setting2" value="Value2"/>
  </appSettings>
</configuration>
```

在這個範例中，**我們定義了兩個設定：Setting1 和 Setting2，並給它們分別設置了值 Value1 和 Value2。**

## 2. 讀取 appSettings 的值

**可以使用 ConfigurationManager.AppSettings 來從程式碼中讀取這些設定的值**。

```
using System;
using System.Configuration;

public class ConfigurationManagerExample
{
    public void ReadConfigurationSettings()
    {
        // 讀取設定1
        string setting1 = ConfigurationManager.AppSettings["Setting1"];
        Console.WriteLine($"Setting1 的值為: {setting1}");

        // 讀取設定2
        string setting2 = ConfigurationManager.AppSettings["Setting2"];
        Console.WriteLine($"Setting2 的值為: {setting2}");
    }
}
```

