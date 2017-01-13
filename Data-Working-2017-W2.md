##2017-1-11:  
1、查阅[python-pysolr](http://python-pysolr.sourcearchive.com/documentation/2.0.14-1/index.html)文档，查看pysolr源码，但是发现pysolr除了基本的添加文档、删除、查询功能外，其他功能很少，而且不是很灵活，使用起来不是很方便；  
2、但是solrJ中就有很好的各种函数，所以准备参考solrJ中的源码来写脚本实现功能。  
 
##2017-1-12：  
1、对于用python添加新的field没有大的进展，发现了一个非锁定id的弊端，虽然所有数据已经上传到solr，但是在检索的时候数据显示有很大的问题。显示出来很多一样的内容，无法实现覆盖或者消重。  
2、更改之前的数据检查工具formal_checker.py，按照要求对数据进行检查。  
  
##2017-1-13:  
1、昨天solr出现的问题在重新curl一次数据之后就好了，不明白昨天的bug是怎么出来的。  
2、查看solr文档，对常用参数做了一个简单总结，对request元素总结一下，fielde添加暂时搁置。  
3、solr文档69页，记录了常用的字段属性设置。   
4、solr文档从76页开始，77页介绍了一种添加field的方法，  
  
	    curl -X POST -H 'Content-type:application/json' --data-binary '{
	    "add-field":{
	    "name":"sell-by",
	    "type":"tdate",
	    "stored":true }
	    }' http://localhost:8983/solr/gettingstarted/schema  
  
  
