之前关注过Retrofit，但没有实际使用过。在今天的使用中：build.gradle中引用：
implementation 'com.squareup.okhttp3:okhttp:4.3.1'
implementation 'com.squareup.retrofit2:retrofit:2.7.1'

根据官方https://square.github.io/retrofit/写例子时提示Could not locate ResponseBody converter错误。百度查询后需要再引用一个converter：
implementation 'com.squareup.retrofit2:converter-gson:2.7.1'
并且在使用时添加.addConverterFactory(GsonConverterFactory.create()，否则数据类型只能使用ResponseBody

看完官方的文档，依然一头雾水，尤其是返回结果的处理上，
经过查看https://blog.csdn.net/qq_35229022/article/details/93849660的文章，帮助很大。目前已经可以跑通一个get请求。期间遇到的问题有：返回值结构体定义的不规范引起的解析错误，ResultBody的同步/异步获取方式