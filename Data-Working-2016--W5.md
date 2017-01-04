##2016-12-26：  
1、首先，熟悉curl指令，利用curl指令来形成一个HTTP POST请求，比如  
    
	curl http://localhost:8983/solr/my_collection/update -H "Content-Type: text/xml" --data-binary '  
如果post一个.xml文件，可以  
    
	curl http://localhost:8983/solr/my_collection/update -H "Content-Type: text/xml" --data-binary @myfile.xml。  
以下是一个导入txt文件，以tab(%09)为分隔符的指令。例：  
    
	curl 'http://localhost:8983/solr/update?commit=true&separator=%09&escape=%5c' --data-binary @*.txt -H 'Content-type:application/csv'    
如果文本文档第一行并没有定义每一列的field，可以用如下命令将field加入，这样就不需要将所有文档重新修改了，主要用的是fieldnames=value：  
  
	curl 'http://localhost:8983/solr/update?commit=true&separator=%09&escape=%5c&fieldnames=id,content' --data-binary @*.txt  'Content-type:application/csv'  
escape是指对读取数据中的一些特殊字符跳过，或者说忽视。  
2、在对txt等二进制文件运行curl指令是进行一个执行更新，但是其实这个时候并没有将文件post上去，类似于暂存到某一处，curl完所有我们想上传的文件之后，执行一个post指令，solr中存储的数据会全部更新。  
3、高亮颜色改变以及对没有指定id而出现的默认id的显示跟要求不一样。  
  
##2016-12-27:  
1、今天暂停了solr，对收录上来的儿童语音进行格式更改，改成我们需要的。对每个channel建立目录，完成每个目录下对应的annotation/*.txt，speech/*.wav，和*.info。  
2、得到info之后前两列是多余的，所以用以下脚本语句删除前两列： 
   
	awk -F "\t" '{$1=null;$2=null;print}'><输出文件>  <处理文件> 
####3、有一个问题：info文件的格式不太对。  
   
##2016-12-28:  
####1、首先说一下昨天存在的问题：还是info格式，已经把代码改到最极致的简单，只是读入写出，但还是ascall格式，为什么呀！！
2、继续今天的solr。[Transforming Result Documents](https://cwiki.apache.org/confluence/display/solr/Transforming+Result+Documents)，在这一模块中，主要是针对查询结果设置文档返回信息，其中，我们要先熟悉一些基本概念：  
fl: 是逗号分隔的列表，用来指定文档结果中应返回的 Field 集。默认为 “*”，指所有的字段  
defType: 指定query parser，常用defType=lucene, defType=dismax, defType=edismax  
q: query  
q.alt: 当q字段为空时，用于设置缺省的query，通常设置q.alt为*:*  
qf: query fields，指定solr从哪些field中搜索  
pf: 用于指定一组field，当query完全匹配pf指定的某一个field时，来进行boost  
fq: filter query，过虑查询  
3、[MoreLikeThis](https://cwiki.apache.org/confluence/display/solr/MoreLikeThis)模块中，主要是对相似document的整理，在检索的时候，可以得到与检索内容相似的其他内容。  
4、[RequestHandlers and SearchComponents in SolrConfig](https://cwiki.apache.org/confluence/display/solr/RequestHandlers+and+SearchComponents+in+SolrConfig)这个模块讲了设置请求处理程序，比如我们常用的/select、/browse、/update等。  
