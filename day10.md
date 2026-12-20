PS D:\git-studying> cd git-day10
PS D:\git-studying\git-day10> git init
Initialized empty Git repository in D:/git-studying/git-day10/.git/
PS D:\git-studying\git-day10> git add app.txt
PS D:\git-studying\git-day10> git commit -m "Commit A"
[master (root-commit) b85bcf6] Commit A
 1 file changed, 1 insertion(+)
 create mode 100644 app.txt
PS D:\git-studying\git-day10> git add app.txt
PS D:\git-studying\git-day10> git commit -m "Commit B"
[master 9a52abd] Commit B
 1 file changed, 1 insertion(+), 1 deletion(-)
PS D:\git-studying\git-day10> git add app.txt
PS D:\git-studying\git-day10> git commit -m "Commit C"
[master 35c9f54] Commit C
 1 file changed, 1 insertion(+), 1 deletion(-)
PS D:\git-studying\git-day10> git log --oneline --decorate --all --graph
* 35c9f54 (HEAD -> master) Commit C
* 9a52abd Commit B
* b85bcf6 Commit A
PS D:\git-studying\git-day10> git switch -c feature HEAD~1
Switched to a new branch 'feature'
PS D:\git-studying\git-day10> git log --oneline --decorate --all --graph
* 35c9f54 (master) Commit C
* 9a52abd (HEAD -> feature) Commit B
* b85bcf6 Commit A
PS D:\git-studying\git-day10> git status
On branch feature
nothing to commit, working tree clean
PS D:\git-studying\git-day10> git branch
* feature
  master
PS D:\git-studying\git-day10> git symbolic-ref HEAD
refs/heads/feature
PS D:\git-studying\git-day10> git rev-parse HEAD
9a52abde7fd66277d0c965d72f9c2e6f60086e52
PS D:\git-studying\git-day10> git rev-parse master
35c9f549177e2d7a032aacbaddd722bfdbf44ec7
PS D:\git-studying\git-day10> git rev-parse feature
9a52abde7fd66277d0c965d72f9c2e6f60086e52
PS D:\git-studying\git-day10> git switch --detach master
HEAD is now at 35c9f54 Commit C
PS D:\git-studying\git-day10> git status
HEAD detached at refs/heads/master
nothing to commit, working tree clean
PS D:\git-studying\git-day10> git symbolic-ref HEAD
fatal: ref HEAD is not a symbolic ref
PS D:\git-studying\git-day10> git rev-parse HEAD
35c9f549177e2d7a032aacbaddd722bfdbf44ec7
PS D:\git-studying\git-day10> git switch master
Switched to branch 'master'
PS D:\git-studying\git-day10> git status
On branch master
nothing to commit, working tree clean
PS D:\git-studying\git-day10> git log --oneline --decorate --all --graph
* 35c9f54 (HEAD -> master) Commit C
* 9a52abd (feature) Commit B
* b85bcf6 Commit A

Проверка понимания
Попробуй ответить без терминала. Это не экзамен, а проверка того, насколько хорошо уложилась модель.

1 В чём разница между HEAD и master? - первое - указатель ветки, второе - ветка

2 Если HEAD → master → C, а ты выполняешь git switch feature, что изменится: коммиты, ветки или HEAD? - ветка и HEAD

3 Что означает HEAD~2, если история линейная и текущий коммит — D? - Шаг на два радителя назад (к B)

4 В чём опасность создания коммита в Detached HEAD, если после этого переключиться на другую ветку? - изменения не сохранятся автоматом, надо создавать новую ветку и сохранят вручную

5 Если два коммита содержат одинаковые файлы и одинаковое сообщение, обязательно ли у них будут одинаковые хеши? Почему? - не знаю

6 Что хранит объект Tree, а что — Blob? - первый это структура (каталоги), второй - содержимое файлов

7 Почему Git может повторно использовать содержимое неизменившегося файла в нескольких коммитах? - не знаю