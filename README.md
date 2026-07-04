# 简单通讯录

一个用于学习 Java Web 开发的入门项目。项目使用 Spring Boot 提供后端服务，通过 Thymeleaf 渲染页面，并使用 Spring Data JPA 将联系人保存到 MySQL。

## 功能

- 新增联系人的姓名、电话和地址
- 查看已保存的联系人列表
- 使用 JPA 自动创建和更新数据表
- 提供适配电脑与手机的简单页面

## 技术栈

- Java 17
- Spring Boot 3.5
- Spring MVC / Spring Data JPA
- Thymeleaf
- MySQL
- Maven Wrapper

## 本地运行

1. 安装 JDK 17 和 MySQL 8。
2. 在 MySQL 中创建数据库：

   ```sql
   CREATE DATABASE address_book CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
   ```

3. 在 PowerShell 中设置数据库密码并启动项目：

   ```powershell
   $env:DB_PASSWORD="你的 MySQL 密码"
   .\mvnw.cmd spring-boot:run
   ```

   如需修改默认连接，也可以设置 `DB_URL` 和 `DB_USERNAME`。

4. 浏览器访问 <http://localhost:8080>。

## 项目结构

```text
src/main/java/com/example/addressbook/
├── AddressbookApplication.java  # 应用入口
├── Contact.java                 # 联系人实体
├── ContactRepository.java       # 数据访问层
└── ContactController.java       # 页面与表单控制器

src/main/resources/
├── application.properties       # 应用与数据库配置
└── templates/index.html         # 通讯录页面
```

## 说明

这是一个学习阶段的小型项目，目前专注于最基础的新增和查询流程。后续可以继续加入编辑、删除、搜索、数据校验和登录功能。
