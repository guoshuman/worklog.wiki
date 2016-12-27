##2016-12-12：  
1、针对jenkins_dinobot-preprocess这个项目，优化之前的python代码，实现多线程处理文件；  
参考链接： http://www.cnblogs.com/kaituorensheng/p/4445418.html；http://www.liaoxuefeng.com/wiki/001374738125095c955c1e6d8bb493182103fac9270762a000/0013868323401155ceb3db1e2044f80b974b469eb06cb43000  
2、参考dataTable框架，对数据输出的html尝试修改。（未成功）  
  
##2016-12-13：  
1、查看了家盟哥修改的jenkins_preprocess.py；   
2、实现针对desc文件的处理，输出相对应的数组；  
3、优化jenkins_preprocess.py，实现排序。  
参考连接：http://www.cnblogs.com/linyawen/archive/2012/03/15/2398292.html；http://stackoverflow.com/questions/613183/sort-a-python-dictionary-by-value
  
##2016-12-15:  
1、阅读了一篇家盟哥推荐的关于git的文章；  
文章链接：http://nvie.com/posts/a-successful-git-branching-model/  
2、优化formal_checker.py，使用set.difference替换了以前的shell的grep，运行速度更快。对voice_data中的数据进行入库前的校验。  

##2016-12-16:  
1、对data-voice和medical中的desc文件了实现了迁移；  
2、对迁移脚本desc_trace.py进行了优化。