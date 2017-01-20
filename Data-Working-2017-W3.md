##2017-01-16:
1、现对formal_checker.py出现的一些小问题进行了修改；  
2、solr中完成了对未知field的添加，主要是使用以下命令：  
  
        curl -X POST -H 'Content-type:application/json' --data-binary '{"add-field":{"name":"hello","type":"text_general","stored":true ,"indexed":true }}' http://localhost:8983/solr/voice/schema  
另外，今天阅读文档发现了一个很重要的问题，之前对配置文件更改是手动添加，而且经过一定改动将manage-schema更改为schema.xml之后，才可以手动更改配置文件。但是如果我们希望实现自动添加field，则是需要schema的配置文件为manage-schema的形式的，这里就涉及到了将schema.xml转换为manage-schema的方法。方法就是将solrcongfig.xml中的  
  
        <schemaFactory class="ClassicIndexSchemaFactory"/>  
注释掉，重新启动solr就可以了，此时在conf文件夹中除了有manage-schema之外，还会出现schema.xml.bak，将schema.xml.bak删除就可以了。  
  
添加完field之后还要添加对应的copyfield，否则就是无用的：  
  
        curl -X POST -H 'Content-type:application/json' --data-binary '{"add-copy-field":{"source":"shelf","dest":[ "location", "catchall" ]}}' http://localhost:8983/solr/voice/schema   
(这里一次性添加了两个copyfield)      
3、有添加就有删除，对应的删除field的命令：  
  
        curl -X POST -H 'Content-type:application/json' --data-binary '{"delete-field" : { "name":"sell-by" }}'http://localhost:8983/solr/voice/schema   
  
删除copyfield的命令：  
  
        curl -X POST -H 'Content-type:application/json' --data-binary '{"delete-copy-field":{ "source":"shelf", "dest":"location" }}' http://localhost:8983/solr/gettingstarted/schema  

4、我们在添加新的field之前肯定是要判断一下原来有没有这个field，所以要得到一个field列表，用如下命令：  
  
        curl http://localhost:8983/solr/voice/schema/fields?wt=json  
其中wt=json表示的是输出方式为json输出。  
   
##2017-01-17:  
1、完成一个change_field.py的脚本，里面实现了检查field,添加field、copyfield,删除field、copyfield的功能；  
2、封装类changeField，改进了pysolr_info.py脚本，对缺失的field实现了自动添加，info文件的field默认第一行；  
3、改进了pysolr_desc.py脚本，以第一列来识别field，来创建检索。这个脚本可以完成对voice和medical的desc文件建立索引，只要注意改一下路径就可以。目前路径不是活的。  
  
对medical的desc文件得到fields的list的时候，用curl http://localhost:8983/solr/medical/schema/fields?wt=csv得不到所有的fields，还没找到原因，这样导致有些判断不准确。
  
##2017-01-18:  
1、昨天的问题已解决，在得到已有的fields列表时，不再用CSV格式的，读出json格式，是一个字典，从中筛选出我们想要的fields，这样能保证我们想要的fields的完整；  
2、在类changeField中添加了一个新函数：deleteIndex，用来删除同一类型下字段相同的document，添加之后改进了info、txt、desc文件的post脚本，使每次post新的document之前会先判断之前有没有document，有的话先删除，再post；  
3、将已完成的txt、info、desc脚本封装到solrAdd类中，使用的时候调用函数，完成了一个run.py的调用脚本，可以一次实现对一个库的添加。  
4、新创建一个txt库来测试脚本，在调用solrAdd类中的函数前，要先调用changeField类中的添加field函数，完成一些基本的field添加，然后修改solrconfig.xml中的分类模块，然后调用post函数完成索引的建立。  
  
##2017-01-19:  
1、将类中的函数写好注释，在changeField类中添加了一个初始化函数initialization()， 用来对新建的库进行初始化；  
2、完成类API，其中函数getPort()用来根据主子段q和匹配字段fq来得到匹配数据的json格式；  
2、完成文档README.md。  
  
##2017-01-20:  
1、修改类API中的getPort()函数，在得到url之前先转码，针对查询字段为中文时，防止出现问题；  
2、修改README.md；  
3、写日志，对最近做的事儿做一个总结。  
