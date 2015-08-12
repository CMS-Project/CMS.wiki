功能：此脚本就是多个命令的集合，能够一次性编译，为懒人服务。

内容：
1.cd CMS                                        #进入目录
2.qmake -r "CONFIG+=debug"                  
3.mingw32-make
4.start explorer http://localhost:8800/CMS      #打开网址http://localhost:8800/CMS
5.treefrogd.exe -e dev
6.文件名:xx.bat

使用方法：将脚本直接拉入Treefrog命令框中，如果直接双击则是在cmd下运行，不可取。