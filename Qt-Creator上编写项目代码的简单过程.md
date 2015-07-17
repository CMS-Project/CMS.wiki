   根据Treegrog Framework网站的描述，我们主要进行代码编写的地方在于项目里面的controllers和models以及views下面的相关的.erb文件。
   controllers是整个web application的最重要部分，连接models以及views。URL上的action请求需要定义在controllers之中。在controllers进行了相关action的定义，我们才能完成URL请求。相关action的方法定义我们放在里面的.h的代码之中，之后在里面的.cpp中实现该相关的方法定义（不然该action就没有实际的用处）。
    models将请求的处理结果返回给browser。里面也有相关的.h和.cpp文件，我们需要在里面进行相关的代码编写，包括与数据库的交互。
    viewsl里面的内容在Qt Creator打开之后形成的.cpp文件，目前我们可以不用去管它（它是根据我们的.erb文件自动生成的）。涉及到对页面的相关操作（比如页面显示的内容等），我们需要的是修改整个项目文件中的.erb文件（在我们的项目文件夹中找到views,里面的某个目录下就包含着.erb文件），对于里面的内容我们也可以修改，我们也可以自己写相关的页面，然后以.erb的格式进行保存（要使页面不是一个纯静态的页面，就需要嵌入相关的C++代码或者是其他的，HTML中form里面的action也同样需要定义在controllers之中）。
    对于页面的请求与显示，这些方法都需要定义在controllers当中，我自己是利用redirct()以及render()实现对页面的跳转。
