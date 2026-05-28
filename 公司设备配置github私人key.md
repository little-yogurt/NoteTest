# 1.前言

有时候会存在公司设备需要拉取github上私人仓库，或者提交文件的情况（提交文件不涉及公司任何内容，注意保密合规性）

此时本机主要使用的是公司的git信息，该账号不能用于提交github内容，需要额外配置一个私人账号用以提交

以windows为例，进行如下操作



# 2.创建私人账号密钥

```shell
ssh-keygen -t rsa -b 4096 -C "your_github_account_email" -f C:\Users\unkown\.ssh\github_personal
```

需要注意填入的邮箱需要是自己私人github账号的邮箱

github_personal表示本次创建的密钥命名为 github_personal，可以指定目录进行存放，这里使用了windows里最常见的ssh key存储目录



# 3.配置host过滤

由于此时我们存在多个ssh key，为了防止每次提交时都进行询问，我们做一个主动过滤

在windows的用户目录的 .ssh 目录下创建一个 config 文件（无后缀），内容如下

```txt
# C:\Users\unkown\.ssh\config
Host my-github
    HostName github.com
    User HotPot
    IdentityFile C:/Users/unkown/.ssh/github_personal
    IdentitiesOnly yes
```

这里注意以下几点

- Host：表示这个配置的自定义名称
- HostName：实际的域名
- User：SSH 连接HostName时，固定就是这个用户
- IdentityFile：连接这个HostName时，使用的私钥（注意这里的路径分割使用 / ，这样可以避免windows下的一些路径问题）
- IdentitiesOnly：yes时表示使用指定的私钥，不再尝试其他私钥



配置完该文件后，将公钥添加到github的个人账号里，随后测试连接

```shell
ssh -T git@my-github

测试对 my-github 这个自定义Host的连通性，如果连接成功，将是以下输出
Hi little-yogurt! You've successfully authenticated, but GitHub does not provide shell access.

其中little-yogurt是你的github账号的account
```



# 4.克隆以及推送

配置完成后，就可以进行项目的克隆以及推送了

- 克隆项目时，原有的克隆语句为：git clone git@github.com:RandomName/NoteTest.git，此时直接克隆，会出现访问被拒绝的错误，此时需要将 github.com 给修改为自己配置的 github.com 域名的Host名字，如上方配置的 my-github，此时拉取的方式就变成了

  - ```shell
    git clone git@my-github:RandomName/NoteTest.git
    ```

- 克隆之后，切换到项目里，配置该项目的提交用户，这样以后就不用重复询问了

  - ```shell
    git config user.name "你的个人昵称"
    git config user.email "你的个人GitHub邮箱"
    ```

  - ```shell
    git config --global -l  可以查看全局配置
    git config --local -l  可以查看具体仓库的配置（需要在仓库目录下执行）
    ```

- 确认配置无误后，即可正常进行拉取、提交了



![image-20260528191833496](assets/image-20260528191833496.png)

