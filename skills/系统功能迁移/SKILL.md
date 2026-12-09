---
name: 系统功能迁移
description: 在用户需要做系统功能迁移时调用
---

# 系统功能迁移流程
如果旧系统是web项目，需要将旧系统的功能，从入口页面开始，迁移至新系统，包含controller、service、repository等。
如果缺少应该有的jar包或者编译器环境不匹配，请测试并且兼容新环境的语法和库。
请保证迁移的结果符合新系统的设计规范，比如目录层级，一个请求的标准处理流程，请参考新系统的技术方案或者rules文档。

# 新系统的目录层级
com.mandao.unity.crm.endpoint.api
├── com
│   └── mandao
│       └── unity
│           └── crm
│               └── endpoint
│               |    └── api
│               |        └── controller      # 接口层（对外部暴露的API接口）
│               |            └── ...
│               └── req             
│               │    └── api                 # req层（api接口接收请求后，需要转换为req对象）
│               └── res             
│                    └── api                 # res层（api接口返回响应后，需要转换为res对象）
