q（query）：参数的主查询，默认为所有“*:*”   
fl（Field List）：指定返回那些字段内容，用逗号或空格分隔多个。例如：“fl=id，name”意味着只列出id，name字段  
start：返回记录的起始条数，默认是从0开始。此参数一般用于分页显示  
rows：指定返回结果有多少记录， 一般作为每页的最大条数  
sort：排序，具体的格式为sort=<fieldname>+<desc|asc>[,<field name>+<desc|asc>]… 。示例：（inStock desc, price asc）表示先“inStock” 降序, 再 “price” 升序，默认是相关性降序  
wt：(writer type)指定输出格式，可以有xml, json, php, phps,默认没有打开  
fq：（filter query）过虑查询。起作用是在q查询结果中，应用fq限制，匹配到满意的结果。例如：q=xx&fq=price:[10.00 TO 20.00]，找关键字xx，并且price是10.00到20.00间  
