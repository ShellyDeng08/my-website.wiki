非常简单，目测10分钟搞定。
# 项目准备
先在本地创建一个React项目，推荐使用[create-react-app](https://create-react-app.dev/docs/getting-started)快速创建，确保项目在本地能成功运行：
```
npm start
```
把该项目推送到github远程仓库，如果不知道怎么关联到远程，参考：[配置Github本地和远程仓库关联](https://github.com/ShellyDeng08/My_Website/wiki/%E9%85%8D%E7%BD%AEGithub%E6%9C%AC%E5%9C%B0%E5%92%8C%E8%BF%9C%E7%A8%8B%E4%BB%93%E5%BA%93%E5%85%B3%E8%81%94)
# Github Page部署
修改package.json文件
添加homepage配置，值为https://${你的github名称}.github.io/${你上面创建的仓库名称}
比如我这里，github名称是ShellyDeng08，仓库名称是My_Website
![image](https://github.com/ShellyDeng08/My_Website/assets/149735476/3a3e6f27-5aa0-4a9d-b536-3343b79336f4)
增加一条脚本命令，名称随意，值为"react-scripts build && gh-pages -d build"
```
{
  "name": "my-website",
  "version": "0.1.0",
  "private": true,
  "homepage": "https://ShellyDeng08.github.io/My_Website",
  "dependencies": {
    "@testing-library/jest-dom": "^5.17.0",
    
  },
   "scripts": {
    "start": "react-scripts start",
    "build": "react-scripts build",
    "test": "react-scripts test",
    "eject": "react-scripts eject",
    "deploy": "react-scripts build && gh-pages -d build"
  },
```
本地安装gh-pages
```
npm i gh-pages --save-dev
```
安装完成后执行上面增加的命令：
```
npm run deploy
```
等待部署完成：
![image](https://github.com/ShellyDeng08/My_Website/assets/149735476/279f26eb-7366-4e3b-b083-ab073a7de2bd)

现在去github上查看该仓库分支，多了一个gh-pages

![image](https://github.com/ShellyDeng08/My_Website/assets/149735476/c4455918-f14f-409f-b680-eb2d09016168)

切到项目Settings -> Pages, 就能找到你的网页地址了

![image](https://github.com/ShellyDeng08/My_Website/assets/149735476/064dcd8c-6bca-4ffb-a6bf-de62b7ecaa5b)

点进去就可以访问了：https://shellydeng08.github.io/My_Website/
后续代码有更新，重新在本地执行npm run deploy 即可部署新代码

如果该文对你有帮助，请点个star再走吧～ https://github.com/ShellyDeng08/My_Website