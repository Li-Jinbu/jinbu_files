# Git笔记
**Written by** 刘可可  **Create Date** 2024/10 **Last Modify** 2025/11/6

## 目录
1. [Git简介](#一-git简介)
2. [Git安装](#二-git安装)
3. [Git基础](#三-git基础)
4. [Git仓库](#四-git远程仓库)
5. [Git分支](#五-分支)

## 一 Git简介
  Git是目前世界上最先进的 **分布式** **版本控制** 系统

### 什么是分布式
集中式与分布式:
- 集中式版本控制系统: 版本库集中存放在中央服务器
  - 必须联网才能工作
  - 不安全
![alt text](img/git-1.png)
- 分布式版本控制系统: 没有“中央服务器”，每个人的电脑上都是一个完整的版本库
  - 优点: 安全 无需联网
  - 利于多人合作
![alt text](img/git-2.png)

集中式都有一个主版本号,所有的版本迭代都以这个版本号为主

git没有固定的版本号,有由哈希算法算出的id用来回滚,同时也有一个master主仓库,客户端上的git版本号无论迭代多少次,都跟master无关,只有合并时master才会迭代一次。

### 什么是版本控制
对软件开发过程中各种程序代码、配置文件及说明文档等文件变更的管理

实例:IntelliJ的多个版本 VS的多个版本

### 为什么要使用版本控制
修改代码后发现程序运行情况不符合预期

大项目多文件 回档

## 二 Git安装
以Windows为例

在官网下载好(可能速度会偏慢),安装默认选项就行

鼠标右键有`Git Bash Here`选项说明安装成功(或者开始菜单能够找到`Git Bash`)

### 配置git环境
初次使用git需要设置好用户名和邮箱

```bash
git config --global user.name "your username"
git config --global user.email "yourEmail@email.com"
```

`global`:全局配置 整机在使用git时都生效

## 三 git基础
### 3.1 创建仓库
在要创建仓库的文件处`Git Bash Here`,输入

```bash
git init
```

相应文件夹中出现".git"文件夹(该文件夹为隐藏文件夹),则仓库创建成功
### 3.2 查看本地状态
查看未提交的变更文件状态

```bash
git status
```

![alt text](img/git-3.png)
### 3.3 记录更新到git仓库
**Git的三个区域:**
- 工作区:处理工作的区域
- 暂存区:临时存放的区域
- 本地git仓库(版本库):最终存放的区域

**步骤**:工作区开发 -> 修改后的文件提交到暂存区 -> 暂存区的文件记录到版本库
![alt text](img/git-4.png)
#### 修改后的文件提交到暂存区
通过`git add`实现

```bash
git add <file>  #提交文件
git add . #提交所有修改的文件
```

#### 将暂存区的文件记录到版本库
通过`git commit`实现

```bash
git commit -m "message" #此处""可以不加
```

以上命令相当于存档了一次，在版本库中产生一次提交记录并生成版本号

本次存档，不耽误我们在工作区 (项目文件夹) 下继续编写项目

`Practice3.1`
**进行以下实操**:
1. 初始化仓库,创建并编辑.txt文件
2. `git status`查看状态
2. `git add`一次
3. `git status`查看状态
4. `git commit`一次
5. `git status`查看状态

### 3.4 查看历史记录及版本号
Git作为版本控制系统,如何查看版本?

```bash
git log #查看历史记录及版本号
```

![alt text](img/git-5.png)

如图所示,`git log`指令可以帮助我们获得版本信息

图中的`76f7ca90ea168834fc0fbe8d1b30c63daf2b8f0d`就是版本的id号
### 3.5版本回退
版本回退的原理: Git内部有一个指向当前版本的HEAD指针 版本回退即改变指针的指向

```bash
git reset --hard <commit_id>  #回退到特定版本
```

![alt text](img/git-6.png)
### 3.6管理修改
Git管理的是修改内容而非文件


`Practice3.2`
**进行以下实操**:
1. 初始化仓库,创建并编辑.txt文件
2. `git add`一次
3. 修改.txt文件
4. `git commit`一次
5. 回溯版本


回溯到的是哪个版本?

**过程追踪**:第一次修改 -> `git add` -> 第二次修改 -> `git commit`

commit只负责将暂存区内的文件提交到库中
### 3.7恢复内容
在`git add`之前突然发现修改的内容不想要了,如何撤销修改呢?

![alt text](img/git-7.png)

```bash
git restore <file> #撤销工作区的修改
```

**撤销原理**:回退到最近一次`git add`或者`git commit`的状态

已经进行了`git add`又该怎么办呢

```bash
git restore --stage <file>  #将暂存区的内容退回到工作区
```

### 3.8删除文件
```bash
rm <file> #删除指定的文件
```
## 四 git远程仓库
git连接远程仓库是git的特点功能之一

- 本地仓库：是在开发人员自己电脑上的Git仓库
- 远程仓库：是在远程服务器上的Git仓库

![alt text](img/25git-2.png)

- Clone：克隆，就是将远程仓库复制到本地
- Push：推送，就是将本地仓库代码上传到远程仓库
- Pull：拉取，就是将远程仓库代码下载到本地仓库

![alt text](img/25git-1.png)

同一个Git仓库可以分布到不同的机器上:克隆仓库

提供Git仓库托管服务:GitHub

**步骤**:
1. 注册/登录账号
2. 获得仓库链接

![alt text](img/git-8.png)

3. 拉取/克隆文件
4. 本地修改开发
5. 提交文件
### 4.1拉取文件
*首先确保文件夹目录下已经完成了git仓库的初始化*

添加远程仓库

```sh
git remote add origin <远程仓库地址>    #添加远程仓库
```

拉取数据

```sh
git pull origin master  #从origin仓库master分支上拉取数据
```

### 4.2克隆文件
`fork`作用:在自己的github账号下克隆了一个一模一样的项目,包括文件、提交历史、issues等。

```sh
git clone <远程仓库地址>
```

`clone`和`remote+pull`的区别:
- **范围**:`git clone`获取整个仓库的数据，而`git pull`可以更灵活地选择拉取特定的分支或提交。
- **本地仓库状态**: 使用`git clone`后，你会得到一个全新的本地仓库，通常包含远程仓库的所有分支。使用`git remote add`和`git pull`则是在现有仓库的基础上更新数据。

### 4.3提交文件
提交本地库里的文件

```sh
git push origin master  #从origin仓库master分支提交数据
```

## 五 分支
(简单介绍)

平行宇宙 互不干扰

![alt text](img/git-9.png)

初始状态:

![alt text](img/git-10.jpg)

### 5.1创建分支
![alt text](img/git-11.jpg)
 
```sh
git branch dev  #创建名为dev的分支
```
            
![alt text](img/git-12.jpg)

(图为在dev分支上进行修改)
### 5.2切换分支

```sh
git checkout dev
```  

### 5.3查看当前分支

```sh
git branch
```

### 5.4合并分支
![alt text](img/git-13.jpg)

```sh
git checkout master #切换到主分支
git merge dev   #dev合并到master
```

### 5.5删除分支
![alt text](img/git-14.jpg)

```sh
git branch -d dev
```

### 5.6发生冲突
解决冲突后merge

冲突直接在文件中提示:

```java
    <<<<<<< HEAD
    System.out.println("Hello Cpp");
    =======
    System.out.println("Hello Java");
    >>>>>>> DEV
```

`Practice5.1`
**进行以下实操**:
1. 初始化仓库,创建.txt文件
2. .txt文件输入如下内容:
```
  1 + 1 = ?
```
3. add并commit
4. 新建分支`dev`(别的名字也行看你喜欢)并切换到`dev`
5. 编辑.txt文件为
```
  1 + 1 = ?
  2
```
6. add并commit
7. 切换分支到`master`,这时.txt文件应该如下,如果不是说明你前面操作有误
```
  1 + 1 = ?
```
8. 编辑.txt文件为
```
  1 + 1 = ?
  TWO
```
9. add并commit
10. 将`dev`分支merge到`master`,此时应该出现冲突
11. 打开.txt文件解决冲突
12. 解决完成后add并commit