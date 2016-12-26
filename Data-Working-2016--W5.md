##2016-12-26  
1、首先，熟悉curl指令，利用curl指令来形成一个HTTP POST请求，比如  
    
	    curl http://localhost:8983/solr/my_collection/update -H "Content-Type: text/xml" --data-binary '  
如果post一个.xml文件，可以  
    
	    curl http://localhost:8983/solr/my_collection/update -H "Content-Type: text/xml" --data-binary @myfile.xml。  
以下是一个导入txt文件，以tab(%09)为分隔符的指令。例：  
    
	    curl 'http://localhost:8983/solr/update/csv?commit=true&separator=%09&escape=%5c' --data-binary @*.txt