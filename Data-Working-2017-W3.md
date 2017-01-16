##2071-01-16:
1、现对formal_checker.py出现的一些小问题进行了修改；  
2、solr中完成了对未知field的添加，主要是使用以下命令：  
  
        curl -X POST -H 'Content-type:application/json' --data-binary '{"add-field":{"name":"hello","type":"text_general","stored":true ,"indexed":true }}' http://localhost:8983/solr/voice/schema  
