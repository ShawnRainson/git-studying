PS D:\git-studying> cd git-day12
PS D:\git-studying\git-day12> git init
Initialized empty Git repository in D:/git-studying/git-day12/.git/
PS D:\git-studying\git-day12> "Version A" | Out-File app.txt -Encoding utf8
>> 
PS D:\git-studying\git-day12> git add app.txt
>> 
PS D:\git-studying\git-day12> git commit -m "Initial commit"
[master (root-commit) 02185ad] Initial commit
 1 file changed, 1 insertion(+)
 create mode 100644 app.txt
PS D:\git-studying\git-day12> "Feature started" | Out-File feature.txt -Encoding utf8
>> 
PS D:\git-studying\git-day12> git add feature.txt
>> 
PS D:\git-studying\git-day12> git commit -m "Add feature"
[master 29ccfa7] Add feature
 1 file changed, 1 insertion(+)
 create mode 100644 feature.txt
PS D:\git-studying\git-day12> "Tests added" | Out-File tests.txt -Encoding utf8
>> 
PS D:\git-studying\git-day12> ^C
PS D:\git-studying\git-day12> git add tests.txt
>> 
PS D:\git-studying\git-day12> git commit -m "Add tests"
[master 901c4fc] Add tests
 1 file changed, 1 insertion(+)
 create mode 100644 tests.txt
PS D:\git-studying\git-day12> "Typo fixed" | Out-File feature.txt -Append -Encoding utf8
>> 
PS D:\git-studying\git-day12> git add feature.txt
>> 
PS D:\git-studying\git-day12> git commit -m "Fix typo"
[master 81e7538] Fix typo
 1 file changed, 1 insertion(+)
PS D:\git-studying\git-day12> git log --oneline --decorate
81e7538 (HEAD -> master) Fix typo
901c4fc Add tests
29ccfa7 Add feature
02185ad Initial commit
PS D:\git-studying\git-day12> git rebase -i HEAD~3
[detached HEAD 506b2e6] Add featurewith tests and typo fix
 Date: Thu Dec 24 04:19:09 2026 +0300
 2 files changed, 3 insertions(+)
 create mode 100644 feature.txt
 create mode 100644 tests.txt
Successfully rebased and updated refs/heads/master.
PS D:\git-studying\git-day12> git log --oneline --decorate
506b2e6 (HEAD -> master) Add featurewith tests and typo fix
02185ad Initial commit
PS D:\git-studying\git-day12> Get-Content app.txt
>> 
Version A
PS D:\git-studying\git-day12> Get-Content feature.txt
>> 
Feature started
Typo fixed
PS D:\git-studying\git-day12> Get-Content tests.txt
Tests added
PS D:\git-studying\git-day12> "Documentation" | Out-File docs.txt -Encoding utf8
>> 
PS D:\git-studying\git-day12> git add docs.txt
>> 
PS D:\git-studying\git-day12> git commit -m "Add docs"
>> 
[master c06a863] Add docs
 1 file changed, 1 insertion(+)
 create mode 100644 docs.txt
PS D:\git-studying\git-day12> "More documentation" | Out-File docs.txt -Append -Encoding utf8
>> 
PS D:\git-studying\git-day12> git add docs.txt
>> 
PS D:\git-studying\git-day12> git commit -m "Update docs"
[master 7aea469] Update docs
 1 file changed, 1 insertion(+)
PS D:\git-studying\git-day12> git log --oneline
7aea469 (HEAD -> master) Update docs
c06a863 Add docs
506b2e6 Add featurewith tests and typo fix
02185ad Initial commit
PS D:\git-studying\git-day12> git rebase -i HEAD~2
[detached HEAD 28996d4] improve documentation
 Date: Thu Dec 24 04:29:38 2026 +0300
 1 file changed, 1 insertion(+)
Successfully rebased and updated refs/heads/master.
PS D:\git-studying\git-day12> git log --oneline
28996d4 (HEAD -> master) improve documentation
c06a863 Add docs
506b2e6 Add featurewith tests and typo fix
02185ad Initial commit

Проверка понимания
Ответь своими словами:
1 Что делает git rebase -i? - запускает интерактивное редактирование истории
2 Чем squash отличается от fixup? - первый объединяет два коммита, второй позволяет пофиксить один
3 Что делает reword? - позволяет переписать коммит
4 Чем edit отличается от reword? - первый позволяет отредактировать коммит (добавить или изменить файлы), а второй позволяет лишь изменить сообщение коммита
5 Что делает drop? - удаляет коммит из истории
6 Почему после объединения коммитов меняются хеши? - потому-что по факту создаётся новый коммит, а хеш зависит не только от содержимого, но и ряда других факторов, поэтому он меняется
7 Почему опасно использовать Interactive Rebase в общей ветке? - потому-что можно потерять изменения
8 Как отменить незавершённый Interactive Rebase? - :q
