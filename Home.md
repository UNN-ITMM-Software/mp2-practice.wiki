```
git clone https://github.com/valentina-kustikova/mp2-practice
cd mp2-practice/
git remote add upstream https://github.com/UNN-VMK-Software/mp2-practice
git remote -v
git checkout -b readme-fix 
git branch
git status
git diff
git config --local user.name valentina-kustikova
git config --local user.email valentina.kustikova@gmail.com
git add README.md
git commit -m "Readme update"
git push origin readme-fix
git checkout master
git remote -v
git remote update
git merge upstream/master
git checkout -b lab-sample
mkdir KustikovaVD
cd KustikovaVD
mkdir lab1
cd lab1
mkdir src
mkdir include
mkdir sample
mkdir build
```

```
 .sln
 .vcxproj
 .filters
 .h
 .cpp
```