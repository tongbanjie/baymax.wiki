
# 快速启动第一章

一个插入时（insert）分表的例子 


order_00, order_02 在 数据源 ds_0 中
order_01, order_03 在 数据源 ds_1 中

举例根据 ID 取余来分表，order_{xx} , xx = id % 4
根据 ID 按 4 取余，分别到 4 个表中。

baymax的配置文件
```xml
    <!-- order 是个逻辑表明 -->
    <baymax:table tableName="order" namePatten="order_{00}">
        <baymax:columns>
            <!-- 根据 id 分表 -->
            <baymax:column name="id"/>
        </baymax:columns>
        <baymax:function class="com.tongbanjie.baymax.quickstart.c1.VirtualModFunction4_4"/>
        <baymax:nodeMapping class="com.tongbanjie.baymax.router.strategy.SimpleTableNodeMapping">
            <!-- p0 代表是一个数据源，与 multipleDataSource 定义的 identity 对应 -->

            <!-- 这个配置代表的是 p0 这个数据源里有 order_00 与 order_02 两个表 -->
            <baymax:node>p0:00,02</baymax:node>
            <!-- 这个配置代表的是 p1 这个数据源里有 order_01 与 order_03 两个表 -->
            <baymax:node>p1:01,03</baymax:node>
        </baymax:nodeMapping>
    </baymax:table>
```

对应的Java代码在：
[QuickStartC1](https://github.com/tongbanjie/baymax/blob/master/baymax-quickstart/src/main/java/com/tongbanjie/baymax/quickstart/c1/QuickStartC1.java)

