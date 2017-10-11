# Github Repository Wiki使用

一直在找一个记录平时学习笔记与资料的方式，最开始使用了OneNote，但是不能同步，也不能通过浏览器查看；后面转战博客，也自己搭过博客系统，自己断断续续写过一些文章，发现写博客排版太麻烦了。最近在知乎上看到有人提问[学习编程用什么做笔记比较好？](http://www.zhihu.com/question/21438053)，仔细翻看了下答案，发现了我想要的记录方式：github --
  在github上开一个Repository，Repository用于存放资料，Repository Wiki用于记录笔记。这种方式的优点在于：

1. 可以使用Markdown语法来写笔记，排版方便多了，Markdown文件直接阅读也没有什么问题
2. Repository和Wiki都只是git操作，可以随时回滚，不用担心资料、笔记误删和丢失；另外本地也可以Clone Repository，这样即使github不能访问了，资料和笔记也还有本地备份
3. 不用操心环境搭建的问题

下面介绍具体使用方法：

1. 在github上面创建一个新的Repository；这个Repository可以用于放与笔记相关的资料以及代码
2. 进入创建的Repository，点击右边的Wiki，点击create the first page，创建第一个Wiki页面，每一个Wiki页面就是我们用于记录笔记的MD文件；在后续需要添加新笔记时，只需要在Wiki页面右上方点击添加page
3. 使用git clone指令，克隆Repository和Wiki到本地，这样以后可以先本地修改，然后在Push到github上面去

# 可能遇到的问题：

1. 使用git bash时，中文字符不能正常显示。这个是由于Windows系统与github字符编码不一致造成的。Windows使用的字符编码是GB2312，是github上面是使用的是utf-8。解决方法如下：

> 1、C:\Program Files\Git\etc\git-completion.bash：  
alias ls='ls --show-control-chars --color=auto'  
说明：使得在 Git Bash 中输入 ls 命令，可以正常显示中文文件名。  
2、C:\Program Files\Git\etc\inputrc：  
set output-meta on  
set convert-meta off  
说明：使得在 Git Bash 中可以正常输入中文，比如中文的 commit log。  
3、C:\Program Files\Git\etc\profile：  
export LESSCHARSET=utf-8  
说明：$ git log 命令不像其它 vcs 一样，n 条 log 从头滚到底，它会恰当地停在第一页，按 space 键再往后翻页。这是通过将 log 送给 less 处理实现的。以上即是设置 less 的字符编码，使得 $ git log 可以正常显示中文。其实，它的值不一定要设置为 utf-8，比如 latin1 也可以……。还有个办法是 $ git –no-pager log，在选项里禁止分页，则无需设置上面的选项。  
4、C:\Program Files\Git\etc\gitconfig：  
[gui]  
encoding = utf-8  
说明：我们的代码库是统一用的 utf-8，这样设置可以在 git gui 中正常显示代码中的中文。  
[i18n]  
commitencoding = GB2312  
说明：如果没有这一条，虽然我们在本地用 $ git log 看自己的中文修订没问题，但，一、我们的 log 推到服务器后会变成乱码；二、别人在 Linux 下推的中文 log 我们 pull 过来之后看起来也是乱码。这是因为，我们的 commit log 会被先存放在项目的 .git/COMMIT_EDITMSG 文件中；在中文 Windows 里，新建文件用的是 GB2312 的编码；但是 Git 不知道，当成默认的 utf-8 的送出去了，所以就乱码了。有了这条之后，Git 会先将其转换成 utf-8，再发出去，于是就没问题了。  
可以设置git默认为其它编辑器：  
$ git config --global core.editor "notepad"  
其中 notepad 可以替换为更好用的 wordpad、notepad++ 等（不过它们在命令行里无法直接访问，得先设置 PATH 变量）。

# 参考资料
顶顶顶顶
1. [Markdown Basics](https://help.github.com/articles/markdown-basics/)
2. [Github Wikis help](https://help.github.com/articles/about-github-wikis/)
