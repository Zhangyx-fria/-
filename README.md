# -
从安装linus开始
打开终端以管理员身份运行
wsl--status
显示未安装
wsl --install
安装完成设置用户名和密码
设置完成，因为我先没用大数据模型所以我选的n
pwd 显示所属文件
cd ~ 这个就是带你回主目录
pwd 这个是显示在哪个文件夹
ls 就是把文件夹东西列出来
你可能看见这个Desktop
Documents
Downloads
也可能什么都没有，没有说明文件夹是空的
mkdir bioinformatics 创建文件夹，名字都可我用的是bioinformatics
ls 就能显示名字
然后继续创建文件夹，主要创建路线是以下这样的
bioinformatics/
│
├── learning/          ← 平时练习
│
├── projects/          ← 正式项目
│
├── data/              ← 原始数据
│
├── results/           ← 分析结果
│
├── scripts/           ← 自己写的程序
│
└── references/        ← 参考资料
cd bioinformatics
mkdir projects
ls
cd projects
pwd
mkdir first_project
ls
cd first_project
pwd
概念就是 pwd → 我在哪里    ls → 这里有什么   cd → 我要去哪里？
然后下一个概念就是 ~  = 我的家  .  = 我现在所在的地方   .. =上一级，可以通过cd +~/./..达到
可以尝试然后要回到first_project这里
mkdir data
mkdir results
mkdir scripts
ls
然后你成功建立一个项目如下
first_project/
├── data/
├── results/
└── scripts/
