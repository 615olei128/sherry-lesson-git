# README.md
following is the instruction of the project

git --version
git config --global user.name "Wen-Hsuan Yang"
git config --global user.email "615olei128@gmail.com"
git init
git add .
git commit -m 'initializing README.md'
git status
git log --oneline

這是第二次更新

git diff [version.num] --[filename]
# git diff d004cb3 -- .\README.md

git checkout [version.num] --[filename]
# git checkout d004cb3 -- .\README.md
git add .
git commit -m 'msg'