# Jvm-sandbox 介绍大纲

## 1. 现实业务背景需求

## 2. 基础技术简介
   ### 2.1. java agent技术
   ### 2.2. Instrumentation、ClassFileTransformer与类加载
   ### 2.3. 字节码指令简介
   ### 2.4. Jvm字节码执行模型
   ### 2.5. Asm框架

## 3.Jvm-sandbox的原理
  ### 3.1. 体系结构
  ### 3.2. 类加载体系
  ### 3.3. Module详解

      #### 3.3.1. 生命周期
      #### 3.3.2. 公共资源依赖注入
      #### 3.3.3. 类方法监听事件简介
      #### 3.3.4. Module触发类增强原理
      #### 3.3.5. 字节码增强细节

  ### 3.4. Sandbox的事件处理与分发原理
  ### 3.5 @Commond 命令处理原理
  
## 4. Jvm-sandbox Module开发实战
  ### 4.1 官方例子介绍
  ### 4.2 Module工程简介
  ### 4.3 Module工程打包与部署-
  ### 4.4 启动Jvm-sandbox并挂载Module
  ### 4.5 常见Module开发问题

     #### 4.5.1 触发Module业务逻辑代码的两种常见方式
           - 随生命周期启动的业务逻辑
           - @Commond，需要通过二次触发的业务逻辑
     #### 4.5.2 可以在Module工程中使用宿主类吗？再谈类隔离加载体系
     #### 4.5.3 如何调试Jvm-Sandbox与Module工程代码

