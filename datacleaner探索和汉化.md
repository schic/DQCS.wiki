## 初步了解datacleaner介绍和功能。
 DataCleaner 是一个数据质量分析,比较,验证和监督的软件.DataCleaner包括一个独立的图形用户界面分析,比较和验证,并进行监测web应用。
### 其主要模块：
  #### api：DataCleaner的公共API。 主要是为了构建自己的扩展而提供的接口和注解。
  #### resources：DataCleaner的静态资源
  #### oss-branding：图标和颜色
  ####  test-ware：用于DataCleaner的单元测试的类和扩展代码
### engine
  #### core：核心引擎部分，它允许根据API执行作业和组件。
  #### xml-config：包含读写任务文件和配置文件清理工具。
  #### env：DataCleaner可以运行的不同/替代环境，例如Apache Spark或webapp-cluster
### components
#### 许多子模块包含内置以及与DataCleaner一起使用的其他组件/扩展。
#### 标准组件：一个容器项目，它依赖于通常捆绑在DataCleaner社区版中的所有组件。
### desktop
#### api：DataCleaner桌面应用程序的公共API。
#### ui：适用于桌面用户的基于Swing的用户界面。

***


## 汉化
### 版本确定
  #### 采用最新的版本5.7.1进行汉化，最新版本组件相对较多，最重要的是包含了机器学习的组件，这也符合趋势。
### 编译
#### 编译过程遇到一些小问题，通过搜索和咨询以解决
## 正式汉化过程
### 确定思路
#### 第一需要支持国际化，不能因为汉化后不能切换到英文了。
#### 第二确定国际化过程中命令规范
#### 第三由表及里、由简到难的方式，这样可以逐步熟悉整个代码和其设计思想。
