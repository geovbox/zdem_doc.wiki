本Wiki仅供文档维护者参考。

# 编译文档

本项目使用sphinx 1.5制作而成。

sphinx是Python的一个第三方模块。对于初入门Python的用户，建议直接安装Anaconda科学发行版。

1. 下载 [Anaconda](https://www.continuum.io/downloads) 并安装
   ~~~
   # 安装 anaconda
   bash ./Anaconda3-4.3.1-Linux-x86_64.sh
   # 更新所有模块
   conda update conda
   conda update anaconda
   conda update --all
   ~~~

2. 安装第三方模块
   ~~~
   pip install -r requirements.txt
   ~~~
   
3. 编译生成网页版文档
   ~~~
   $ make html
   $ firefox build/html/index.html&
   ~~~

4. 安装TeXLive 2016（<http://blog.seisman.info/texlive-install>）

5. 编译生成PDF版文档
   ~~~
   $ make latexpdf
   $ evince build/latex/vbox_doc.pdf&
   ~~~

参考: [GMT_docs](https://github.com/gmt-china/GMT_docs/wiki)

# 提交更改

1. 下载网站源码

    ```
    git clone https://github.com/geovbox/vbox_doc.git
    cd vbox_doc/
    ```

2. 执行 `git pull` 获取网站源码的更新
3. 编译， 然后浏览器打开 ，在本地查看网页效果
    ```
    make html
    firefox build/html/index.html&
    ```
4. 查看修改，加入提交并评论
    ```
    git status
    git add .
    git commit -m "第一次提交"
    ```
    
5. 将修改后的手册源码推送到 GitHub。
    

    能够推送到 GitHub 的前提是有本repo的写权限。
    ```
    git push
    ```

    手册会自动更新。

**注意**：使用 `travis-ci` 需要设置好环境变量 `GH_TOKEN` ，`master` 存放网站源码， `ph-pages` 存放手册的 `html` 代码，由 `travis-ci` 自动构建提交到 `ph-pages` 分支。
