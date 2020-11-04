----------------------------------------------svnGit------------------------------------------------
-------------------------------------------------------------------------------------------------
$git svn rebase 重整
$

----------------------------------------------svn------------------------------------------------
-------------------------------------------------------------------------------------------------
$svn diff 看出差異
$svn log -l 10 看前10筆

----------------------------------------------Linux----------------------------------------------
-------------------------------------------------------------------------------------------------
-----------------------連到鄰網
$ ssh -p 2200 albert@172.31.0.226

-----------------------尋找路徑
$ls
$ls -alh
$cd c:
$cd test/
$cd ..
$pdw 看路徑

-----------------------檔案內容
$grep -r 'isNBidAnswer' . 搜尋內容
$cat b.txt 檢視內容
$vim b.txt 修改
i/esc/:wq
$git restore b.txt 恢復
touch b.txt 新建

-----------------------資料夾
$mkdir 建立資料夾
$rm -f 只能移除檔案
$rm -r 刪除有檔案的資料夾
$rm -rf 強制刪除檔案
$chmod -R 777 log更改資料夾全縣

-----------------------測試跑api
curl -X POST --data "apikey=Web&Action=INVEXACT&DataID=TT68782825" http://albert.webapi.dev2.ruten.tw/api/index.php
 > a.txt (寫入資料夾)

----------------------------------------------git------------------------------------------------
-------------------------------------------------------------------------------------------------
-----------------------主要功能
1.merge ->merge後要push
2.reset ->commit後 退版本(reset HEAD^ reset HEAD^^ reset master^ reset 6393bef)
3.stash  ->commit之前操作 暫存(stash apply(較常用) pop)
4.diff
5.head

-----------------------git幫助 
$ git config --list(=$ git config -l)
$ git config --help

-----------------------git剛開始需設定
$ git config --global user.name "<自己的英文名.姓(全部小寫)>"  #範例:kelly.li, 全部小寫才方便使用git log --author=kelly.li
$ git config --global user.email <公司信箱>  #範例:so856005@staff.ruten.com.tw
EX:
$ git config --global user.name "albert.yen"
$ git config --global user.email albert@staff.ruten.com.tw


-----------------------新增常用快捷鍵
$ git config --global alias.co checkout
$ git config --global alias.br branch
$ git config --global alias.ci commit
$ git config --global alias.st status
$ git config --global alias.logns "log --name-status"
$ git config --global alias.lg "log --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset'"

在遠端新增快捷
$ sudo git config --global alias.br branch

-----------------------快捷鍵
$git br
$git br -a 檢查所有分支
$git br 新分支名稱
$git br -d 分支名稱
$git co 分支名稱
$git st =(status)
$git lg (=log) 可以看commit 幾次
$git longs (=log --name-status)
$git remote
$git remote -v
$git remote add <簡稱> <url>
$git remote remove url名稱
$(git commit)任何 -h(help)
$(git remode)任何打錯字 -v(告知最接近的字)
$history | grep 'alias'
$git lg -5看前10筆
-----------------------git push
git init
git add README.md
git commit -m "first commit"
git remote add origin http://172.30.0.142:10080/albert/hi.git
git push -u origin master

-----------------------git push後退版本
git push origin 分支 –f  --強制覆蓋

-----------------------git pull
git pull -u origin master
git pull --rebase

-----------------------合併分支
$git merge  分支                       --git flow的方式
$git rebase 要被合併的分支(之後會消失)

-----------------------合併某個commit(ex 82ecb31)
git cherry-pick 82ecb31

------------------------知道當下是什麼br-設定方式
https://gist.github.com/yisibl/8281454

-SVN也有 
1.cmd line 顯示svn分支
2.$ cd
3.$ vim .bashrc
4.將下面代碼+到檔案尾處(按a進入編輯模式)
PS1='\n\[\033[01;31m\]$(readlink -e ~/bid | sed '"'"'s:.*/::g'"'"')\[\033[00m\]\n\[\033[01;34m\]\u\[\033[00m\]\[\033[01;36m\]\w\[\033[00m\]\$ '
export GREP_OPTIONS='--exclude-dir=.svn'
5.保存退出(按Esc，在輸入:wq)
6.$ source .bashrc

------------------------知道php版本
php -v

------------------------看GIT版本在哪
git --version

------------------------更新遠端數據庫branch資料

git br -a --檢查所有分支

直接刪除所有過時的分支
1.git fetch --prune 

保留過時的分支
1. git fetch origin
2. git co <remote/branch> --切到該分支上
3. git br <branch>        --新增分支

刪除遠端分支
1.  git push origin :分支名稱

