3c7e4b79c63df63ab48a85ff1813a854ccb7cd97

PS D:\git-studying> cd git-day13
PS D:\git-studying\git-day13> git init
Initialized empty Git repository in D:/git-studying/git-day13/.git/
PS D:\git-studying\git-day13> "Version A" | Out-File app.txt -Encoding utf8
>> 
PS D:\git-studying\git-day13> git add app.txt
>> 
PS D:\git-studying\git-day13> git commit -m "Initial commit"
[master (root-commit) 86c238a] Initial commit
 1 file changed, 1 insertion(+)
 create mode 100644 app.txt
PS D:\git-studying\git-day13> git switch -c feature
Switched to a new branch 'feature'
PS D:\git-studying\git-day13> "Feature 1" | Out-File feature1.txt -Encoding utf8
>> 
PS D:\git-studying\git-day13> git add feature1.txt
>> 
PS D:\git-studying\git-day13> git commit -m "Add feature 1"
[feature 7d62426] Add feature 1
 1 file changed, 1 insertion(+)
 create mode 100644 feature1.txt
PS D:\git-studying\git-day13> "Bug fixed" | Out-File bugfix.txt -Encoding utf8
>> 
PS D:\git-studying\git-day13> git add bugfix.txt
>> 
PS D:\git-studying\git-day13> git commit -m "Fix critical bug"
[feature 3c7e4b7] Fix critical bug
 1 file changed, 1 insertion(+)
 create mode 100644 bugfix.txt
PS D:\git-studying\git-day13> "Feature 2" | Out-File feature2.txt -Encoding utf8
>> 
PS D:\git-studying\git-day13> git add feature2.txt
>> 
PS D:\git-studying\git-day13> git commit -m "Add feature 2"
[feature c55a174] Add feature 2
 1 file changed, 1 insertion(+)
 create mode 100644 feature2.txt
PS D:\git-studying\git-day13> git log --oneline --decorate --all --graph
* c55a174 (HEAD -> feature) Add feature 2
* 3c7e4b7 Fix critical bug
* 7d62426 Add feature 1
* 86c238a (master) Initial commit
PS D:\git-studying\git-day13> git rev-parse HEAD~1
3c7e4b79c63df63ab48a85ff1813a854ccb7cd97
PS D:\git-studying\git-day13> git switch master
Switched to branch 'master'
PS D:\git-studying\git-day13> git log --oneline --decorate --all --graph
* c55a174 (feature) Add feature 2
* 3c7e4b7 Fix critical bug
* 7d62426 Add feature 1
* 86c238a (HEAD -> master) Initial commit
PS D:\git-studying\git-day13> git cherry-pick 3c7e4b79c63df63ab48a85ff1813a854ccb7cd97
[master df95135] Fix critical bug
 Date: Sat Dec 26 03:15:38 2026 +0300
 1 file changed, 1 insertion(+)
 create mode 100644 bugfix.txt
PS D:\git-studying\git-day13> git log --oneline --decorate --all --graph
* df95135 (HEAD -> master) Fix critical bug
| * c55a174 (feature) Add feature 2
| * 3c7e4b7 Fix critical bug
| * 7d62426 Add feature 1
|/  
* 86c238a Initial commit
PS D:\git-studying\git-day13> Get-ChildItem
>> 


    Каталог: D:\git-studying\git-day13


Mode                 LastWriteTime         Length Name                
----                 -------------         ------ ----                
-a----        26.12.2026      3:14             14 app.txt             
-a----        26.12.2026      3:18             14 bugfix.txt          


PS D:\git-studying\git-day13> Get-Content bugfix.txt
Bug fixed
PS D:\git-studying\git-day13> git cherry-pick 7d62426 c55a174
[master 8ac0f14] Add feature 1
 Date: Sat Dec 26 03:15:18 2026 +0300
 1 file changed, 1 insertion(+)
 create mode 100644 feature1.txt
[master 02057eb] Add feature 2
 Date: Sat Dec 26 03:15:56 2026 +0300
 1 file changed, 1 insertion(+)
 create mode 100644 feature2.txt
PS D:\git-studying\git-day13> git log --oneline --decorate --all --graph
* 02057eb (HEAD -> master) Add feature 2
* 8ac0f14 Add feature 1
* df95135 Fix critical bug
| * c55a174 (feature) Add feature 2
| * 3c7e4b7 Fix critical bug
| * 7d62426 Add feature 1

Проверка понимания
Ответь своими словами:
1 Что делает git cherry-pick? - переносит один конкретный коммит в текущую ветку
2 Почему после cherry-pick появляется новый хеш? - потому-что хеш зависит от нескольких факторов, например здесь меняется родитель
3 Перемещается ли исходный коммит из feature в master? - создаётся новый
4 Чем cherry-pick отличается от merge? - он переносит лишь один коммит
5 Если ты находишься на master и выполняешь git cherry-pick abc1234, в какой ветке появится новый коммит? - master
6 Что делает git cherry-pick --continue? - продолжает процесс после устранения конфликта
7 Что делает git cherry-pick --abort? - отменяет изменения
8 В чём разница между git cherry-pick --no-commit и обычным cherry-pick? - он не создаёт новый коммит