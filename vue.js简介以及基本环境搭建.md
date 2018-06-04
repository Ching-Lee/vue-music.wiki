## 1.vue.js介绍
#### 1）近年来前端开发趋势
- 旧浏览器逐渐淘汰，移动端需求增加
- 前端交互越来越多，功能越来越复杂
![](http://upload-images.jianshu.io/upload_images/8521343-824df2832d9e0758.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
- 架构从传统的后台MVC向REST API+前端MV*迁移
![](http://upload-images.jianshu.io/upload_images/8521343-00a6558a59808365.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
#### 2）MVVM框架
![](http://upload-images.jianshu.io/upload_images/8521343-169d3cfc3f241dea.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
![](http://upload-images.jianshu.io/upload_images/8521343-6b009c08b3e5048b.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
#### 3）vue.js
- 什么是vue.js
它是一个轻量级MVVM框架
数据驱动+组件化的前端开发
- 如何做技术选型（对比Angular React）
  - vue.js更轻量，gzip20K+
    Angular，56K
    React，44K
  - vue.js更易上手，学习曲线平稳
  - 借鉴了两家的优点，借鉴了angular的指令和react的组件化。

- vue.js核心思想

【1】数据驱动：DOM是数据的一种自然映射
![](http://upload-images.jianshu.io/upload_images/8521343-1af710cd565b2f08.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

数据响应原理：

数据（model）改变驱动视图（view）自动更新
![数据响应原理](http://upload-images.jianshu.io/upload_images/8521343-2309d8057c3dc259.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

【2】组件化
扩展HTML元素，封装可重用的代码。
组件设计原则
页面上每个独立的可视/可交互区域视为一个组件。
每个组件对应一个工程目录，组件所需要的各种资源在这个目录下就近维护。
页面不过是组件的容器，组件可以嵌套自由组合形成完成页面。

## 2.Vue-cli开启Vue.js项目
#### 1)Vue-cli介绍
vue-cli是帮助我们写好Vue.js基础代码的工具。
![](http://upload-images.jianshu.io/upload_images/8521343-c8f083aec59694c7.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
#### 2）vue开发环境搭建
###### 2.1）node.js及npm的安装
- 进入nodejs官网下载node https://nodejs.org/en/
下载对应版本
![](http://upload-images.jianshu.io/upload_images/8521343-e809b0d773947133.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

我下载了node8.9.3版本，包括npm 5.5.1版本
![](http://upload-images.jianshu.io/upload_images/8521343-d3fa98a003909f9a.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

下载完成后安装该文件
![](http://upload-images.jianshu.io/upload_images/8521343-095f6009fba91893.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
![](http://upload-images.jianshu.io/upload_images/8521343-87009c5211976eb7.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
![安装完成](http://upload-images.jianshu.io/upload_images/8521343-6f85585ee8e14e95.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

【1】打开命令行，cmd或者Windows PowerShell

【2】查看node版本
```
node -v
```
![](http://upload-images.jianshu.io/upload_images/8521343-f4afca334883e73d.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

【3】更改npm默认安装路径

默认是在c:\Users\Administrator\AppData里面安装，装在c盘很乱不舒服。先修改位置。

在nodejs里面创建了两个文件夹，node_globe,node_cache作为npm默认路径。

![](http://upload-images.jianshu.io/upload_images/8521343-9249749986c08c96.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

![](http://upload-images.jianshu.io/upload_images/8521343-59b43eada67b8d7d.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

【4】更改npm安装默认的源
```
npm config set registry https://registry.npm.taobao.org 
npm info underscore （如果上面配置正确这个命令会有字符串response）
```
【5】配置系统环境变量(如果不配置，vue-cli安装好后，也不能识别vue命令)

![系统变量里面找到Path](http://upload-images.jianshu.io/upload_images/8521343-5542c69dc8b7eb63.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

![点击编辑，添加默认安装路径，我的是F:\nodejs\node_global](http://upload-images.jianshu.io/upload_images/8521343-c1328edaeddd38bc.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

##### 2.2） 安装vue开发环境
【1】安装vue-cli脚本架
```
//-g表示安装到默认路径，就是我们上面配置的node_global中
npm install -g vue-cli
```
![安装成功](http://upload-images.jianshu.io/upload_images/8521343-cd736dd60faf3145.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

【2】安装成功后使用vue命令，可以看到如下图所示：
![](http://upload-images.jianshu.io/upload_images/8521343-e6477b88d07f32d1.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
![](http://upload-images.jianshu.io/upload_images/8521343-4d81f0f73fac0a5f.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

【3】使用vue list命令查看可以使用的模板
![](http://upload-images.jianshu.io/upload_images/8521343-d3a962e67eae27a3.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

【4】使用vue init命令初始化一个vue工程

我的工程目录为图中所示vue目录中：

![](http://upload-images.jianshu.io/upload_images/8521343-61b8c9e703a76a9d.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

首先进入到要创建的工程所在的目录
```
vue init [选择的模板] [项目的名称]
```
![](http://upload-images.jianshu.io/upload_images/8521343-da8c7d916ac59da1.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

【5】get start

然后执行如下命令：
```
cd hungry
//安装项目所需要的所有依赖包
npm install
npm run dev
```
![](http://upload-images.jianshu.io/upload_images/8521343-249bbf957214ac84.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
![安装完成](http://upload-images.jianshu.io/upload_images/8521343-661794af9c151b90.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
![run](http://upload-images.jianshu.io/upload_images/8521343-4bc6ec2b1fb30922.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
![成功之后输入网址即可看到vue.js的主页](http://upload-images.jianshu.io/upload_images/8521343-f225f6749d593436.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

## 3.项目文件介绍
- 用intelij IDEA打开项目（直接open）
![图片.png](http://upload-images.jianshu.io/upload_images/8521343-3527b89bd150daeb.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
- 目录介绍:
build和config：webpack配置相关
node_modules:通过npm install安装的依赖库
src：存放项目源码
.baberlrc文件：大多数浏览器不支持ES6，通过.baberlrc将ES6编译成ES5
.editconfig文件：编译器的配置
.eslintignore:忽略语法检查的目录文件
.eslintrc.js:eslint的配置文件
package.json:项目配置

## 4.intellij（webstorm）搭建vue开发环境
- 配置idea中iavascript为ES6
File-》settings
![](http://upload-images.jianshu.io/upload_images/8521343-07effb9a153d4dea.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
- 在plugins添加vue.js插件
![](http://upload-images.jianshu.io/upload_images/8521343-481ef22609ed69b0.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
- 如果一些方法下面有黄色的波浪线，错误提醒是unresolved function or method
File--》Setting--》搜索node--》点击enable--》之后如图所示
注意：如果点击enable没反应，升级idea版本（大坑）
![](http://upload-images.jianshu.io/upload_images/8521343-bbd98e39d1e0daa0.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

- 配置run

![这是创建好的](http://upload-images.jianshu.io/upload_images/8521343-691bb097320de9fe.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

点击旁边的小三角，点击Edit Configration

![](http://upload-images.jianshu.io/upload_images/8521343-317049d9c1885450.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

点左边的+，选中npm，然后按下图所示配置：

![](http://upload-images.jianshu.io/upload_images/8521343-24cb699c1777c41e.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

点击run按钮

![](http://upload-images.jianshu.io/upload_images/8521343-f3f4ec77b7fdbb2d.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
