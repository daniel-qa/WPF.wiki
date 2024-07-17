# MVVM Demo

MVVM（Model-View-ViewModel）是一种软件架构模式，常用于构建用户界面（UI）层的应用程序。它将应用程序分为三个主要部分：**模型（Model）、视图（View）和视图模型（ViewModel）**。下面是一个简单的MVVM示例说明：

* 示例说明

**模型（Model）**

**模型代表应用程序的数据和业务逻辑**。在MVVM中，模型通常是一个纯粹的数据类，它们不包含任何与用户界面相关的逻辑。例如，一个简单的用户模型可以如下定义：

```
public class User
{
    public string Username { get; set; }
    public string Email { get; set; }
}
```