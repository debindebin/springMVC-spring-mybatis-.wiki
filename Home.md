搭建一下企业级多模块项目。
具体如下：
首先新建一个maven项目，不用任何项目模式：
搭建多模块项目，必须要有一个packaging为pom的根目录。
创建好这个maven项目后，我们对着项目右键-->new moduels

输入你的模块名称

说明一下这些项目具体都是干嘛的：
model：数据模型，与数据库表字段对应的实体类
core：核心业务项目。主要是Service处理业务逻辑
persist：数据持久层，操作低层数据库。
utils：工具类，所有工具类都提取出来写在这个项目中。
web :这个就是整个项目的web层了，页面的显示以及控制层
备注：创建这些项目的时候，只有easyframework-web是web项目即maven的：maven-archetype-webapp，其他的都是java项目：maven-archetype-quicktart

接下来是配置各个模块的依赖关系
