# 影院订票系统 · JSP 版

[99源码网 · 项目介绍](https://ym.maptoface.com/archives/50119) · [GitHub](https://github.com/ouyangxiaobai/film-tickets-ssm) · [Gitee](https://gitee.com/asdfasdasdfe/film-tickets-ssm)

这是使用 JSP 渲染的影院订票网站，前台提供影片详情和订票清单，后台维护影院及分类。CinemaAction、CateAction 和 CartAction 分别处理影院、分类和购物车请求。

## 原项目运行截图

以下界面来自项目的运行记录，初始化空库后需另行准备本地测试数据。

### 影院首页

![影院首页](docs/1.png)

### 影片详情

![影片详情](docs/2.png)

### 订票清单

![订票清单](docs/3.png)

### 后台登录

![后台登录](docs/4.png)

## 初始化数据库

[SQL 脚本](schema.sql) 包含 11 张表的结构。请从仓库根目录启动 MySQL 客户端，使用独立的空库。

~~~sql
CREATE DATABASE film CHARACTER SET utf8mb4;
USE film;
SOURCE schema.sql;
~~~

## 部署应用

使用 JDK 8，将 src 设为源码及资源目录，WebContent 设为 Web 根目录。按依赖清单补齐类库后部署到 Tomcat 8.5。 在 [Spring MVC 配置](src/springmvc-servlet.xml) 修改数据源的 url、username 和 password。选择 WebContent 作为站点目录，从 index.jsp 进入，用户中心和后台位于 users、admin 子目录。

建议使用隔离的 JDK 8、Tomcat 8.5 和 MySQL 5.7 环境。按文末清单补齐有权使用的依赖，将业务依赖放入 WEB-INF/lib。Servlet 和 JSP API 由容器提供。

若 Tomcat 使用 8080 端口，部署上下文设为 `/film`，访问 `http://localhost:8080/film/`。
请勿将本机数据库口令提交到仓库。

## 功能检查

录入测试影院及影片后，在前台打开影片详情，将影片加入清单。修改数量并检查价格，退出后再用另一测试账号核对清单归属。

## 原工程依赖清单

下列文件名从原工程提取，仅用于定位依赖，不包含二进制文件。旧工程可能同时保留同一组件的多个版本，部署前请核对兼容性。

~~~text
classes12.jar
com.springsource.org.aopalliance-1.0.0.jar
com.springsource.org.aspectj.weaver-1.6.8.RELEASE.jar
commons-collections-3.1.jar
commons-dbcp-1.4.jar
commons-fileupload-1.2.2.jar
commons-io-1.3.2.jar
commons-lang3-3.1.jar
commons-logging-1.1.1.jar
commons-pool-1.6.jar
commons-uti-1.0.0.jar
commons-util-1.0.0.jar
fastjson-1.2.35.jar
jackson-annotations-2.8.0.jar
jackson-core-2.8.5.jar
jackson-core-asl-1.9.13.jar
jackson-databind-2.8.5.jar
jackson-mapper-asl-1.9.13.jar
jcommon-1.0.12.jar
jfreechart-1.0.9.jar
jstl.jar
jtds1.2.jar
jxl.jar
log4j-1.2.16.jar
mybatis-3.1.1.jar
mybatis-spring-1.1.1.jar
mysql-connector-java-8.0.15.jar
org.json.jar
servlet-api.jar
spring-aop-4.3.0.RELEASE.jar
spring-aspects-4.3.0.RELEASE.jar
spring-beans-4.3.0.RELEASE.jar
spring-context-4.3.0.RELEASE.jar
spring-context-support-4.3.0.RELEASE.jar
spring-core-4.3.0.RELEASE.jar
spring-expression-4.3.0.RELEASE.jar
spring-instrument-4.3.0.RELEASE.jar
spring-instrument-tomcat-4.3.0.RELEASE.jar
spring-jdbc-4.3.0.RELEASE.jar
spring-jms-4.3.0.RELEASE.jar
spring-messaging-4.3.0.RELEASE.jar
spring-orm-4.3.0.RELEASE.jar
spring-oxm-4.3.0.RELEASE.jar
spring-test-4.3.0.RELEASE.jar
spring-tx-4.3.0.RELEASE.jar
spring-web-4.3.0.RELEASE.jar
spring-webmvc-4.3.0.RELEASE.jar
spring-webmvc-portlet-4.3.0.RELEASE.jar
spring-websocket-4.3.0.RELEASE.jar
standard.jar
~~~

## 许可与验证范围

自有代码采用 [MIT](LICENSE) 许可，第三方声明与许可保留。安装步骤根据源码和原目录整理，未完成部署测试。旧版框架仅建议在隔离的本地环境中使用。
