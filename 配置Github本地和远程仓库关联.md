# SSH配置
## 本地生成
先检查是否有本地配置：
```
vi ~/.ssh
```
如果有可以直接用里面的id_rsa.pub，或者重新生成覆盖原有的文件也可以。
再检查一下用户信息配置：
```
git config user.name
git config user.email
```
如果没有或者想要更新执行：
```
git config –global user.name ${your.name}
git config –global user.email ${your.email}
```
生成密钥：
```
ssh-keygen -t rsa -C ${your.email}
```
生成过程中可以都按回车不输入任何信息。
查看密钥：
```
cd ~/.ssh
```
应该有id_rsa和id_rsa.pub文件
打开id_rsa.pub文件，复制内容
```
cat ~/.ssh/id_rsa.pub
```
## Github配置
去github登录你的账号，点击右上角头像，进入Settings -> SSH and GPG keys -> New SSH key
![image](https://github.com/ShellyDeng08/My_Website/assets/149735476/264a6e14-a8bb-4155-9850-6a32edd87964)

将拷贝的内容粘贴到Key下方，随便取个名字保存。
# 创建项目
## 创建远程仓库
右上角点击+号 ->  New repository
![image](https://github.com/ShellyDeng08/My_Website/assets/149735476/65a84a2f-50c3-4993-848b-3f8043849d69)
创建完成后Github会跳转到新的项目，并给你提供三种方式关联本地项目。
![image](https://github.com/ShellyDeng08/My_Website/assets/149735476/6a208579-5550-4b62-8122-02b2c2bd5a21)
## 关联本地仓库并提交本地代码
将上面截图中切换到SSH选项，拷贝命令git remote add origin git@github.com:xxx 在你的本地项目路径下执行。
如果本地项目还未初始化git，先执行：
```
git init
```
然后执行
```
git remote add origin git@github.com:xxx
```
最后再把本地仓库的修改提交到远程：
```
git commit -a
git push --set-upstream origin master
```

如果该文对你有帮助，请点个star再走吧～ https://github.com/ShellyDeng08/My_Website