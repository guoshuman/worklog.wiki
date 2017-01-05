##2017-01-03：  
1、今天先修改了ht-data-transform中info_get.py里的一些小问题；  
2、之后完成了pySolr_desc.py和pySolr_txt.py，分别完成了将voice_data中的desc文件和txt文件在solr中建立索引；  
3、在ht-data-transform工程中git了run.sh，将更改txt的脚本和挪wav的脚本串了起来；  
4、开始看Oracle数据库。  
  
##2017-01-04：  
1、首先实现了对上传文档的分类，目前分info、txt、desc这三种；主要是在配置文件中对facete进行设置；  
2、之前的脚本在处理txt这类文档时太慢，所以准备使用curl语句。首先，在post info文件的语法是：  
  
	curl 'http://localhost:8983/solr/voice/update?rowid=id&literal.type=info&commit=true&separator=%09&escape=%5c' --data-binary @*.info -H 'Content-type:application/csv'  
rowid=id，表示把id值设置为行数，literal.<fieldname>用来设置type,用curl语句比一行一行标注明显快很多；  
####3、现在用curl语句只是单独使用，还没有串起来；  
4、创立了medical库，但是文本文件都还没上传。  

##2017-01-05：  
1、solr的完成进度：创建了medical和voice两个库，在每个库中实现了根据不同文本文档的不同类型进行分类，对每个库有一个自己的配置文件；  
2、目前总共有5个脚本API，分别实现了对medical中的desc、txt处理和voice中的info、desc、txt处理；  
3、必须有的id采取了uuid的形式，即随机生成，这样不会出现重复id；  
####4、接下来的目标：将脚本API串起来实现多线程处理，实现缺失主键自动添加功能，针对格式不是很好的文本；  
####5、当API弄好之后，最后改检索形式。  
