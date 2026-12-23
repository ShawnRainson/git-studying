3e2a373d10168de6822cfccaf6eae25dfc22f18a
2f3b6303631978e47cc9a4f5885c0bbe6b1920b5

PS D:\git-studying> cd git-day11
PS D:\git-studying\git-day11> git init
Initialized empty Git repository in D:/git-studying/git-day11/.git/
PS D:\git-studying\git-day11> git add app.txt
PS D:\git-studying\git-day11> git commit -m "Commit A"
[master (root-commit) 7a259aa] Commit A
 1 file changed, 1 insertion(+)
 create mode 100644 app.txt
PS D:\git-studying\git-day11> git switch -c feature
Switched to a new branch 'feature'
PS D:\git-studying\git-day11> "Feature change 1" | Out-File feature.txt -Encoding utf8
>> 
PS D:\git-studying\git-day11> git add feature.txt
PS D:\git-studying\git-day11> git commit -m "Feature commit 1"
[feature 2f3b630] Feature commit 1
 1 file changed, 1 insertion(+)
 create mode 100644 feature.txt
PS D:\git-studying\git-day11> "Feature change 2" | Out-File feature.txt -Append -Encoding utf8
>> 
PS D:\git-studying\git-day11> git add feature.txt
PS D:\git-studying\git-day11> git commit -m "Feature commit 2"
[feature 3e2a373] Feature commit 2
 1 file changed, 1 insertion(+)
PS D:\git-studying\git-day11> git log --oneline --decorate --all --graph
* 3e2a373 (HEAD -> feature) Feature commit 2
* 2f3b630 Feature commit 1
* 7a259aa (master) Commit A
PS D:\git-studying\git-day11> git switch master
Switched to branch 'master'
PS D:\git-studying\git-day11> "Master change" | Out-File master.txt -Encoding utf8
>> 
PS D:\git-studying\git-day11> git add master.txt
PS D:\git-studying\git-day11> git commit -m "Master commit B"
[master b0bda96] Master commit B
 1 file changed, 1 insertion(+)
 create mode 100644 master.txt
PS D:\git-studying\git-day11> git rev-parse feature
3e2a373d10168de6822cfccaf6eae25dfc22f18a
PS D:\git-studying\git-day11> git rev-parse feature~1
2f3b6303631978e47cc9a4f5885c0bbe6b1920b5
PS D:\git-studying\git-day11> 




                              git switch feature
Switched to branch 'feature'
PS D:\git-studying\git-day11> git rebase master
Successfully rebased and updated refs/heads/feature.
PS D:\git-studying\git-day11> git log --oneline --decorate --all --graph
* ce1ad1b (HEAD -> feature) Feature commit 2
* 48e34af Feature commit 1
* b0bda96 (master) Master commit B
* 7a259aa Commit A
PS D:\git-studying\git-day11> git rev-parse feature
ce1ad1bcb65e105db50b49cc7bd55a9ef4ae0f9b
PS D:\git-studying\git-day11> git rev-parse feature~1
48e34af57938c7457a86786bded736ecbaadcce3
PS D:\git-studying\git-day11> Get-Content app.txt
Version A
PS D:\git-studying\git-day11> Get-Content feature.txt
Feature change 1
Feature change 2
PS D:\git-studying\git-day11> Get-Content master.txt
Master change

Проверка понимания
Ответь своими словами:
1 В чём основное отличие merge от rebase? - первый сохраняет обе линии, второй пересобирает две в одну
2 Почему после rebase меняются хеши коммитов? - потому-что это новые объекты 
3 Если коммит после rebase содержит те же изменения файлов, является ли он тем же самым коммитом? - нет, так как хеш меняется
4 Почему опасно делать rebase ветки, которую уже скачали и используют коллеги? - потому-что надо согласовать с коллегами, чтобы избежать конфликтов
5 Какая команда отменяет незавершённый rebase? - git rebase --abort
6 Какая команда продолжает rebase после разрешения конфликта? - git rebase --skip
7 Если ты находишься на feature и выполняешь git rebase master, какая ветка будет перестроена? - feature будет перестроена в master