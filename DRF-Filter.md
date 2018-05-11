大致扫了下`RDF`文档[Filtering](http://www.django-rest-framework.org/api-guide/filtering/)一节，
了解到关于查询集`queryset`的过滤，目前有两种方式：
1. 通过覆写自定义`get_queryset()`方法过滤查询集；
2. 通过设置过滤器后端`filter_backend`方式过滤查询集；

第一种方式

http://www.django-rest-framework.org/api-guide/filtering/

https://chown-jane-y.github.io/2017/09/13/Django-REST-framework%E9%81%87%E5%88%B0%E7%9A%84%E9%97%AE%E9%A2%98-%E4%BA%8C/