Welcome to the httpautomation wiki!
使用说明
一、运行方式，支持cmd,ant,web
1、run-ant build.bat批处理调用ant按照antxml\build-py.xml的进行部署并运行自动化测试,可以吧build-py集成到jenkins
2、RunSumTests.bat 中制定python runner.py 用例文件的路径，运行指定文件的测试用例
3、RunFilesTest.bat将运行指定目录下所有的测试用例文件

二、如何编写用例
可以在wiki,excel中编写用例。
在excel编写用例方式如sample.其中expectResult()列是默认需求，也可以自己的fixture定义方法，这一列一般写上期望的值，支持正则如'\"token\":\"*\w+\"，框架将会把实际返回的response中是否取此正则的值为最后的测试结果

三、测试输出
测试报告在reports目录下，分为summery.html汇总报告，fail目录下列出所有失败的测试用例
conf目录下，可以配置收件人
.....
有问题联系water.zhang  jun_1910310@163.com

