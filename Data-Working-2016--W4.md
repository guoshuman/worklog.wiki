##2016-12-19：  
今天一直在学习熟悉solr，详情看[solr 3.6.0运行步骤 2016.12.19](https://github.com/guoshuman/worklog/wiki/solr-3.6.0%E8%BF%90%E8%A1%8C%E6%AD%A5%E9%AA%A4-2016.12.19)  
  
##2016-12-21：  
继续学习熟悉solr，对solr的两个主要配置文件solrconfig.xml、managed-schema（或者schema.xml）了解学习，明白每个配置文件的功能，尝试对配置文件进行修改，来更改solr属性，得到我们想要的结果。  
  
##2016-12-22：  
尝试在不改变文本文档格式的前提下，对solr的配置文件进行更改，借助solr的搜索引擎得到我们想要的结果。没有成功。现在的想法是通过API来处理数据建立索引。  


##2016-12-23：  
1、发现了昨天的问题，solr的默认设置是在manage-schema中的，是不能修改的，所以我们导入数据的时候就按照solr的默认索引了，但是只要将manage-schema改名为solrschema.xml，在solrconfig.xml中添加<schemaFactory class="ClassicIndexSchemaFactory"/>就可以对配置进行修改了。但是在加入<schemaFactory class="ClassicIndexSchemaFactory"/>之前，一定要确定ManagedIndexSchemaFactory已经被移除，虽然默认是不存在的。  
2、在配置可以按照需求的前提下，实现了对solr/browse的搜索关键词检索、高亮的功能。是读入的文本文件可以保存在content的索引下。  
3、现在的问题：高亮的颜色没有变成功，文件ID命名不是很完善。  
