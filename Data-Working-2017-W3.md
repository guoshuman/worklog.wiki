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
3、
