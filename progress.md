🥋 День 1 — Фундамент Git

Сегодня мы заложим основу, на которой будет строиться весь остальной курс.

К концу занятия ты должен не просто знать git add и git commit, а понимать:

что такое Git;
что такое репозиторий;
где Git хранит историю;
чем отличаются Working Directory, Staging Area и Repository;
что такое commit;
что такое HEAD;
что такое branch;
как читать историю;
как смотреть изменения;
как Git понимает, что именно изменилось.
1. Что вообще такое Git?

Представь, что ты пишешь программу.

Сегодня:

app.py

Завтра ты что-то изменил.

Послезавтра ещё что-то.

Через неделю программа сломалась.

И возникает вопрос:

«А что я изменил три дня назад?»

Без системы контроля версий можно получить:

app.py
app_old.py
app_final.py
app_final2.py
app_final_really.py
app_final_really_fixed.py

😄

Git решает эту проблему иначе.

Он позволяет создавать историю изменений:

Версия 1
   ↓
Версия 2
   ↓
Версия 3
   ↓
Версия 4

Каждая такая сохранённая точка называется commit.

2. Git — это не GitHub

Очень важно не путать:

Git — система контроля версий.

GitHub — сервис, который позволяет хранить Git-репозитории на сервере и работать с ними совместно.

Условно:

Git
│
├── commits
├── branches
├── history
├── merge
└── rebase

GitHub
│
├── хранение репозитория
├── Pull Requests
├── Code Review
└── совместная работа

Git прекрасно работает без GitHub.

Можно создать Git-репозиторий на компьютере и вообще не подключать его к интернету.

3. Репозиторий

Репозиторий — это проект, история которого отслеживается Git.

Допустим:

my-project/

    main.py
    config.py
    README.md

Выполняем:

git init

Git создаёт:

my-project/

    .git/
    main.py
    config.py
    README.md

.git — это специальная директория, в которой Git хранит информацию о репозитории.

Не удаляй .git, если хочешь сохранить историю. 😄

4. Три главных состояния Git

Это, пожалуй, самая важная концепция сегодняшнего дня.

У нас есть:

Working Directory
       ↓
Staging Area
       ↓
Repository

Разберём каждое.

5. Working Directory

Это твоя обычная рабочая папка.

Например:

project/

    main.py
    user.py
    README.md

Ты открываешь main.py и меняешь:

print("Hello")

на:

print("Hello, world!")

Изменение пока существует только в рабочей директории.

Git его видит, но commit ещё не создан.

6. Staging Area

Теперь выполняем:

git add main.py

Мы говорим Git:

«Вот это изменение я хочу включить в следующий commit».

Изменение перемещается в Staging Area.

Схема:

Working Directory
      │
      │ git add
      ↓
Staging Area

Важно:

git add не создаёт commit.

Он только подготавливает изменения.

7. Repository

Теперь:

git commit -m "Update main"

Git создаёт новый commit.

Получается:

Working Directory
      │
      │ git add
      ↓
Staging Area
      │
      │ git commit
      ↓
Repository

Вот эту схему нужно знать практически наизусть:

Изменил → add → commit

8. Что такое commit?

Commit — это сохранённая точка истории проекта.

Например:

commit A
↓
Добавил README

commit B
↓
Добавил авторизацию

commit C
↓
Исправил ошибку

commit D
↓
Добавил регистрацию

Каждый commit имеет уникальный идентификатор — hash.

Например:

dfe79b9b8d95e05183a98c13837649dfbdf8a260

Обычно в командах достаточно короткой версии:

dfe79b9
9. Commit — это не просто сообщение

Когда ты пишешь:

git commit -m "Добавил авторизацию"

строка:

Добавил авторизацию

— это commit message.

Но сам commit содержит гораздо больше информации:

изменения;
автора;
дату;
родительский commit;
hash;
метаданные.

Условно:

Commit
│
├── Hash
├── Author
├── Date
├── Message
├── Parent
└── Changes
10. git status

Одна из самых полезных команд Git:

git status

Она отвечает:

«Что сейчас происходит с моим репозиторием?»

Например:

On branch main

Changes not staged for commit:
    modified: main.py

Это значит:

main.py изменён, но ещё не добавлен в staging.

Другой вариант:

Changes to be committed:
    modified: main.py

Это значит:

изменение уже находится в staging и попадёт в следующий commit.

А:

Untracked files:
    test.py

означает:

Git видит новый файл, но пока его не отслеживает.

11. Untracked

Допустим, ты создал:

test.py

Git показывает:

Untracked files:
    test.py

Чтобы начать отслеживание:

git add test.py

После этого файл попадёт в staging.

12. git add .

Можно добавить все изменения:

git add .

Точка означает:

текущая директория и её содержимое.

Например:

main.py
user.py
README.md

После:

git add .

все подходящие изменения будут подготовлены к commit.

⚠️ Но помни:

git add .

не означает:

«создай commit».

Это означает:

«подготовь изменения».

13. git commit

Теперь:

git commit -m "Add user authentication"

Создаёт commit из того, что находится в staging.

Очень важно:

Если у тебя есть:

A.py
B.py
C.py

и ты сделал:

git add A.py

а потом:

git commit -m "Update A"

в commit попадёт только A.py.

B.py и C.py не попадут.

14. git diff

Теперь представим:

Последний commit содержит:

print("Hello")

Ты изменил файл:

print("Hello, world!")

Команда:

git diff

покажет разницу.

Например:

- print("Hello")
+ print("Hello, world!")

- означает удалённую строку.

+ означает добавленную строку.

15. git diff --staged

А теперь:

git add main.py

Изменение уже в staging.

Если выполнить:

git diff

может ничего не показаться.

Почему?

Потому что между:

Working Directory

и:

Staging Area

разницы уже нет.

Но:

git diff --staged

покажет:

Какие изменения сейчас находятся в staging и попадут в следующий commit?

16. Очень важная схема

Запомни:

                  git add
                     ↓
Working Directory → Staging Area
                         ↓
                      git commit
                         ↓
                     Repository

А теперь:

git diff
   ↓
Working Directory
       ↕
Staging Area

и:

git diff --staged
        ↓
Staging Area
       ↕
последний commit
17. git log

Теперь мы хотим посмотреть историю.

git log

Например:

commit dfe79b9...
Author: Alex
Date: ...

    Updated lesson.txt

commit 242af50...
Author: Alex
Date: ...

    Add lesson.txt

Ты видишь историю commit'ов.

18. git log --oneline

Полный git log иногда слишком подробный.

Поэтому:

git log --oneline

Например:

dfe79b9 Updated lesson.txt
242af50 Add lesson.txt
a915b5b Initial commit

Это один из самых удобных вариантов просмотра истории.

19. HEAD

Теперь появляется важное понятие.

HEAD — это указатель на текущую позицию в истории.

Например:

a915b5b
    ↓
242af50
    ↓
dfe79b9
    ↑
   HEAD

Ты сейчас находишься на dfe79b9.

Если выполнить:

git log --oneline

можно увидеть:

dfe79b9 (HEAD -> main) Updated lesson.txt

Это означает:

HEAD
 ↓
main
 ↓
dfe79b9
20. Что такое main?

main — это ветка.

Пока достаточно понимать её как имя одной линии истории.

Например:

main
 ↓
A
 ↓
B
 ↓
C

Позже мы посвятим веткам целый день и разберём их очень подробно.

21. git show

Если мы хотим посмотреть конкретный commit:

git show dfe79b9

Git покажет информацию о нём и изменения, которые этот commit внёс.

То есть:

git log
   ↓
Какие commits существуют?

git show dfe79b9
   ↓
Что было внутри этого commit?
22. Remote и origin

Если репозиторий связан с GitHub, появляется понятие remote.

Например:

origin

Обычно origin — имя удалённого репозитория.

Можно посмотреть:

git remote -v

Например:

origin  https://github.com/user/project.git
origin  https://github.com/user/project.git
23. origin/main

Это уже интереснее.

У тебя есть:

main

локально.

И:

origin/main

который представляет состояние ветки main на удалённом репозитории с точки зрения последнего полученного Git состояния.

Например:

origin/main
     ↓
     A
     ↓
     B

main
     ↓
     A
     ↓
     B
     ↓
     C

Git может сказать:

Your branch is ahead of 'origin/main' by 1 commit.

То есть:

У тебя локально есть один commit, которого пока нет на remote.

24. git push

Чтобы отправить локальные commits на удалённый репозиторий:

git push

Схема:

Твой компьютер
      │
      │ git push
      ↓
    GitHub
25. git clone

Если репозиторий уже существует на GitHub:

git clone <repository>

Git скачает его на компьютер.

Схема:

GitHub
   │
   │ git clone
   ↓
Компьютер
26. Что происходит при обычной работе?

Типичный цикл:

1. Изменил файл
        ↓
2. git status
        ↓
3. git diff
        ↓
4. git add
        ↓
5. git diff --staged
        ↓
6. git commit
        ↓
7. git log
        ↓
8. git push

Не обязательно каждый раз выполнять абсолютно все команды, но логика именно такая.

🧠 Теперь проверяем понимание

Не запускай терминал. Ответь своими словами.

Задание 1

У тебя есть:

hello.py

Ты изменил его.

Что произойдёт после:

git status
Задание 2

Ты выполнил:

git add hello.py

Что изменилось?

И главное:

создался ли commit?

Задание 3

В чём разница:

git add hello.py

и:

git commit -m "Update hello"
Задание 4

Что показывает:

git diff

?

Задание 5

Что показывает:

git diff --staged

?

Задание 6

Что такое commit?

Не просто:

«сохранение».

Попробуй объяснить чуть подробнее.

Задание 7

Что означает:

HEAD -> main

?

Задание 8

У тебя:

main
    ↓
A
    ↓
B
    ↓
C

А origin/main находится на:

A
 ↓
B

Что означает:

Your branch is ahead of 'origin/main' by 1 commit.

?

⌨️ Практика — создаём репозиторий

Теперь руки к клавиатуре. 😎

Создай отдельную папку для обучения:

mkdir git-day1
cd git-day1

Инициализируй Git:

git init

Проверь:

git status
Практика 1 — первый файл

Создай:

lesson.txt

Напиши:

Я изучаю Git.
Сегодня мой первый день.

Теперь:

git status

Посмотри, что Git говорит про файл.

Практика 2 — первый staging

Выполни:

git add lesson.txt

Теперь:

git status

Обрати внимание, как изменился статус файла.

После этого:

git diff

Что получилось?

Практика 3 — посмотрим staging

Выполни:

git diff --staged

Ты должен увидеть содержимое изменения, которое сейчас подготовлено к commit.

Практика 4 — первый commit

Теперь:

git commit -m "Add lesson.txt"

И:

git status

Репозиторий должен сообщить, что рабочее дерево чистое, если других изменений нет.

Практика 5 — изменяем файл

Теперь добавь в lesson.txt:

Я уже понимаю основы staging area.

Не делай git add.

Сначала:

git status

Потом:

git diff

Посмотри, что Git обнаружил.

Практика 6 — staging

Теперь:

git add lesson.txt

И:

git diff

После этого:

git diff --staged

Сравни результаты.

Ты должен своими глазами увидеть:

До git add:

git diff
    ↓
показывает изменение


После git add:

git diff
    ↓
ничего

git diff --staged
    ↓
показывает изменение
Практика 7 — второй commit

Теперь:

git commit -m "Update lesson.txt"

После этого:

git log --oneline

Ты должен увидеть примерно:

XXXXXXXX Update lesson.txt
XXXXXXXX Add lesson.txt
Практика 8 — изучаем commit

Возьми hash второго commit и выполни:

git show <hash>

Например:

git show dfe79b9

Посмотри:

hash;
автора;
дату;
сообщение;
изменения.
⭐ Дополнительное задание

Теперь создай два файла:

notes.txt
test.txt

Но добавь в staging только:

git add notes.txt

Потом:

git status

Ты должен увидеть примерно:

Changes to be committed:
    new file: notes.txt

Untracked files:
    test.txt

Теперь сделай:

git commit -m "Add notes"

После этого test.txt не должен находиться в commit.

Проверь через:

git status
🥷 Задание на понимание

Представь:

A.txt
B.txt
C.txt

Все три файла были изменены.

Ты выполнил:

git add A.txt
git add B.txt
git commit -m "Update A and B"

Что произойдёт с:

A.txt
B.txt
C.txt

?

🔥 Задание повышенной сложности

Представь такую ситуацию:

Последний commit:
    A.txt = "Hello"

Ты изменил A.txt:
    A.txt = "Hello World"

git add A.txt

После этого снова изменил A.txt:
    A.txt = "Hello World!!!"

Теперь ответь:

Что будет содержать:

git diff

и что будет содержать:

git diff --staged

?

Это очень важный вопрос. Если ты его поймёшь, staging area перестанет быть для тебя абстрактным понятием.

📝 Что нужно прислать мне

Чтобы не растягивать День 1 на несколько сообщений, можешь выполнить всю практику сразу, а затем отправить мне:

Теория

Ответы на:

Что делает git add?
Что делает git commit?
Что показывает git diff?
Что показывает git diff --staged?
Что такое commit?
Что такое HEAD?
Что означает HEAD -> main?
Что означает ahead of origin/main by 1 commit?
Практика

И результаты:

git status
git log --oneline

А также ответ на задание повышенной сложности с A.txt.

Я разберу твои ответы, исправлю неточности и, если всё усвоено, закроем День 1 и перейдём к Дню 2 — Branches. 🌳🥋

🥋 День 2 — Branches: ветки, HEAD и git switch

Сегодня наша цель — перестать воспринимать ветку как «копию проекта» и начать видеть её так, как Git видит её на самом деле:

Ветка — это указатель на commit.

После сегодняшнего дня ты должен понимать, что происходит с HEAD, когда мы создаём ветку, переключаемся между ветками и делаем новые commit.

1. 🎯 Цели дня

Сегодня изучим:

что такое branch;
зачем вообще нужны ветки;
почему ветка — это не отдельная копия проекта;
git branch;
git switch;
старый git checkout;
HEAD;
как branch указывает на commit;
почему ветки двигаются;
почему HEAD перемещается;
создание ветки;
переключение между ветками;
удаление ветки;
как читать вывод git log;
detached HEAD — пока только познакомимся с понятием.

В конце будет практическое задание и экзамен по Дню 2.

2. 🧠 Главная идея дня

Представим историю:

A → B → C

У нас есть ветка main.

Она указывает на C:

A → B → C
         ↑
       main

Теперь мы создаём новую ветку:

git branch feature

Получается:

A → B → C
         ↑
       main
         ↑
      feature

Обрати внимание:

нового commit не появилось.

Мы просто создали ещё один указатель на существующий commit.

3. 🔥 Что такое branch на самом деле?

Очень распространённая ошибка новичка:

«Ветка — это копия проекта».

Нет.

В Git ветка — это указатель на определённый commit.

Например:

A → B → C
         ↑
       main

main можно мысленно представить как бумажную стрелку:

main ───────→ C

Создаём:

git branch feature

Теперь:

main ───────→ C
feature ────→ C

Обе ветки указывают на один commit.

4. 🤔 Тогда зачем нужны ветки?

Представь, что у тебя есть рабочий проект:

main
  ↓
A → B → C

Ты хочешь добавить новую функцию.

Можно делать изменения прямо в main.

Но это неудобно.

Лучше создать:

feature

И работать там:

main
  ↓
A → B → C
         ↑
      feature

Теперь делаешь commit:

A → B → C → D
         ↑   ↑
       main feature

Важный момент:

main остался на C.

А feature переместился на D.

5. 🧩 Ветка движется вместе с commit

Это фундаментальный принцип.

До commit:

A → B → C
         ↑
       feature

Делаем:

git commit -m "Add feature"

Получаем:

A → B → C → D
             ↑
          feature

Ветка feature автоматически переместилась на новый commit.

Почему?

Потому что commit был создан, пока мы находились на ветке feature.

6. 👑 А где здесь HEAD?

Вот здесь начинается самое интересное.

HEAD — это специальный указатель Git, который говорит:

Где я сейчас нахожусь?

Например:

A → B → C
         ↑
       main
         ↑
        HEAD

Мы находимся в main.

Git показывает:

HEAD -> main
7. Переключаемся на feature

Предположим:

A → B → C
         ↑
       main
         ↑
      feature

Выполняем:

git switch feature

Теперь:

A → B → C
         ↑
       main
         ↑
      feature
         ↑
        HEAD

То есть:

HEAD → feature → C

Теперь текущая ветка — feature.

8. 🧠 Очень важная схема

Запомни:

HEAD
 ↓
branch
 ↓
commit

Например:

HEAD
 ↓
feature
 ↓
C

Или:

HEAD
 ↓
main
 ↓
C

HEAD обычно указывает на текущую ветку, а ветка указывает на commit.

9. git branch

Теперь переходим к командам.

Выполни:

git branch

Например, Git может показать:

* main

Звёздочка:

*

означает:

Это текущая ветка.

Если есть две ветки:

  feature
* main

мы сейчас в main.

Если:

* feature
  main

мы сейчас в feature.

10. Создание ветки

Команда:

git branch feature

создаёт ветку feature.

Но есть важный нюанс:

она не переключает тебя на неё.

Например:

git branch feature
git branch

Получим:

  feature
* main

Ветка создана.

Но мы всё ещё в main.

11. Переключение

Для переключения:

git switch feature

Теперь:

  main
* feature
12. Создать и сразу переключиться

Очень удобная команда:

git switch -c feature

Она делает сразу две вещи:

1. создаёт feature
2. переключается на feature

То есть вместо:

git branch feature
git switch feature

можно:

git switch -c feature
13. Почему существует git checkout?

Исторически Git использовал:

git checkout

для нескольких разных операций.

Например:

git checkout feature

переключает ветку.

А:

git checkout -b feature

создаёт и переключает на новую ветку.

Современный Git рекомендует разделять эти операции:

git switch feature

и:

git switch -c feature

Почему это удобно?

Потому что назначение команды становится очевиднее:

switch → переключиться
restore → восстановить файл

А старый checkout был своего рода «многофункциональной командой».

Мы ещё встретим checkout, но в новых командах будем преимущественно использовать switch.

14. 🥋 Практическая модель

Создадим историю:

A → B → C
         ↑
        main

Создадим feature:

A → B → C
         ↑
     main
     feature

Переключимся:

A → B → C
         ↑
     main
     feature
         ↑
        HEAD

Создадим новый commit:

A → B → C → D
         ↑   ↑
       main feature
             ↑
            HEAD

Переключимся обратно:

git switch main

Получим:

A → B → C → D
         ↑   ↑
       main feature
       ↑
      HEAD

Обрати внимание:

D никуда не исчез.

Он просто находится в истории feature, а main пока указывает на C.

15. 😈 А что произойдёт, если сделать commit в main?

Продолжим:

A → B → C → D
         ↑   ↑
       main feature

Мы в main.

Делаем новый commit:

A → B → C → E
         ↑   ↑
       feature main
               ↑
              HEAD

Теперь история выглядит так:

        D ← feature
       /
A → B → C
       \
        E ← main

Это называется расхождением веток.

И именно здесь ветки начинают становиться по-настоящему полезными.

16. 🌳 Почему Git называют распределённой системой контроля версий?

Потому что история проекта может выглядеть как дерево:

             D ← feature
            /
A → B → C
            \
             E ← main

Позже эти линии можно объединить через merge.

Но merge мы подробно изучим завтра, в День 3.

Сегодня наша задача — научиться уверенно создавать и переключать ветки.

17. 🔍 git log --oneline --decorate

Сегодня добавим полезный вариант log:

git log --oneline --decorate

Например:

8f32abc (HEAD -> feature) Add login
91ab234 (main) Initial project

Это очень информативно.

Можно увидеть:

8f32abc
   ↑
commit

HEAD -> feature
   ↑
мы сейчас на feature

91ab234
   ↑
commit

main
   ↑
main сейчас указывает сюда
18. --decorate — что это?

--decorate позволяет показывать указатели около commit:

(HEAD -> feature)
(main)
(origin/main)

Например:

abc1234 (HEAD -> feature) Add login
def5678 (main) Initial commit

Можно буквально читать:

HEAD находится на feature, а feature находится на abc1234.

19. 🧠 Важное различие: branch ≠ commit

Это очень важно.

Если ты говоришь:

«Я нахожусь в commit abc1234»

это не обязательно означает, что ты находишься на ветке.

В обычной ситуации:

HEAD
 ↓
main
 ↓
abc1234

Но существует особый режим:

HEAD
 ↓
abc1234

без ветки.

Это называется:

Detached HEAD

Сегодня мы только познакомимся с ним.

Подробно разберём позже, когда будем изучать историю Git.

20. ⚠️ Detached HEAD

Представим:

A → B → C
         ↑
       main

Ты выполняешь:

git switch --detach B

Теперь:

A → B → C
    ↑   ↑
   HEAD main

HEAD больше не указывает на ветку.

Он непосредственно указывает на commit.

Поэтому:

HEAD → B

а не:

HEAD → main → B

Это называется detached HEAD.

Пока просто запомни:

Обычный режим: HEAD → branch → commit
Detached HEAD: HEAD → commit

Подробно разберём позже.

21. 🗑️ Удаление ветки

Когда ветка больше не нужна:

git branch -d feature

Git удалит локальную ветку feature, если считает, что её изменения уже не потеряются.

Есть и принудительное удаление:

git branch -D feature

Но с -D надо быть осторожным.

Почему?

Потому что ты можешь удалить указатель на commit, который больше не доступен через другую ветку.

Мы пока будем использовать:

git branch -d
22. ⚠️ Ветка не содержит отдельную копию файлов

Это очень важно.

Когда ты делаешь:

git branch feature

Git не создаёт:

project/
├── main-copy/
└── feature-copy/

Нет.

Есть одна история commit и дополнительные указатели:

          main
            ↓
A → B → C
            ↑
         feature

Это намного эффективнее.

23. 🧪 Практика — создаём лабораторию

Теперь руки к клавиатуре. 😎

Для этой практики рекомендую использовать отдельный чистый репозиторий, чтобы старые изменения из D:\git-studying не мешали.

В PowerShell:

cd D:\git-studying
mkdir git-day2
cd git-day2
git init

Проверь:

git status

Должно быть примерно:

On branch main

No commits yet

nothing to commit
24. Практика 1 — первый commit

Создай файл:

app.txt

Напиши:

Version 1

Затем:

git add app.txt
git commit -m "Initial version"

Проверь:

git log --oneline --decorate

Должно быть примерно:

abc1234 (HEAD -> main) Initial version
25. Практика 2 — создаём feature

Выполни:

git branch feature

Теперь:

git branch

Должно быть:

  feature
* main

Ответь себе:

Создался ли новый commit?

Нет.

Изменилась только структура указателей.

Было:

main → A

Стало:

main    → A
feature → A
26. Практика 3 — переключаемся

Выполни:

git switch feature

Проверь:

git branch

Теперь:

* feature
  main

А затем:

git log --oneline --decorate

Получишь примерно:

abc1234 (HEAD -> feature, main) Initial version

Вот это очень важная строка.

И feature, и main пока указывают на один и тот же commit.

27. Практика 4 — создаём новый commit в feature

Измени app.txt:

Version 1
Feature version

Затем:

git add app.txt
git commit -m "Add feature"

Посмотри:

git log --oneline --decorate

Получишь примерно:

def5678 (HEAD -> feature) Add feature
abc1234 (main) Initial version

Вот теперь произошло интересное.

abc1234 ← main

    ↓

def5678 ← feature
             ↑
            HEAD

feature ушла вперёд.

main осталась на старом commit.

28. Практика 5 — переключаемся обратно

Выполни:

git switch main

Теперь:

git log --oneline --decorate

Ты должен увидеть:

abc1234 (HEAD -> main) Initial version

А commit def5678 не исчез.

Он всё ещё существует:

abc1234 ← main
    ↓
def5678 ← feature

Просто текущая ветка main на него не указывает.

29. 🔥 Практика 6 — самое важное

Находясь в main, выполни:

git log --oneline --decorate --all

--all показывает историю всех refs, включая другие ветки.

Ты должен увидеть что-то вроде:

def5678 (feature) Add feature
abc1234 (HEAD -> main) Initial version

Это очень полезная команда для изучения истории.

30. Практика 7 — эксперимент

На main сейчас:

Version 1

На feature:

Version 1
Feature version

Переключись:

git switch feature

Посмотри содержимое app.txt.

Потом:

git switch main

Снова посмотри app.txt.

Ты должен увидеть разные версии файла.

Это и есть одно из практических преимуществ веток.

31. 🧠 Контрольные вопросы

Не подглядывай в предыдущий текст. Ответь своими словами.

Вопрос 1

Что такое branch?

Не «место для кода».

Попробуй дать техническое определение.

Вопрос 2

Есть:

A → B → C
         ↑
        main

Выполнили:

git branch feature

Сколько новых commit появилось?

Вопрос 3

После:

git branch feature

где находятся main и feature?

Вопрос 4

Что делает:

git switch feature
Вопрос 5

Что означает:

HEAD -> feature
Вопрос 6

Есть:

A → B → C
         ↑
       main

Мы сделали:

git switch -c feature

А затем commit D.

Как будет выглядеть история?

Вопрос 7

Почему после создания feature команда:

git branch feature

не создаёт commit?

32. 🔥 Задание повышенной сложности

Представь:

A → B → C
         ↑
       main

Создаём:

git switch -c feature

Получаем:

A → B → C
         ↑
   main  feature
           ↑
          HEAD

Делаем два commit:

D
E

Теперь история:

A → B → C → D → E
                  ↑
               feature

main всё ещё находится на C.

Теперь выполняем:

git switch main

Вопрос:

Где сейчас находятся:
HEAD?
main?
feature?
E?

И самое главное:

Исчезли ли commits D и E после переключения на main?

🥋 Финальный экзамен Дня 2

Ответь без командной подсказки:

1. Что такое branch в Git?

2. Чем git branch feature отличается от git switch feature?

3. Что делает git switch -c feature?

4. Что означает HEAD -> main?

5. Почему после создания нового commit ветка перемещается вперёд?

6. Если main находится на C, а feature на E, исчезнут ли D и E после git switch main?

7. Объясни схему:

HEAD
 ↓
feature
 ↓
E

своими словами.

🧘 Главная мантра Дня 2

Запомни её:

Branch — это указатель на commit.
HEAD — указатель на текущую ветку.
Commit двигает текущую ветку вперёд.

И ещё одна:

HEAD → branch → commit

Если эта модель станет для тебя естественной, merge, rebase, cherry-pick и даже сложные конфликты позже будут значительно понятнее.

Жду твои ответы на контрольные вопросы + выводы команд из практики, ученик. 🥋

🥋 DAY 3 — MERGE
🎯 Цель дня
К концу занятия ты должен понимать:
- что делает git merge;
- что такое Fast-Forward merge;
- что такое Three-Way Merge;
- когда появляется merge commit;
- почему при merge одна ветка «вливается» в другую;
- как читать историю после merge;
- почему git merge не переносит тебя автоматически на другую ветку;
- чем merge отличается от обычного git switch.
1. 🧠 Теория — зачем вообще нужен Merge?
Вчера мы научились создавать ветки.
У нас была примерно такая история:
A
│
B ← master

Создали feature:
A
│
B ← master
  ↑
feature

Затем сделали коммит в feature:
A
│
B ← master
 \
  C ← feature

Теперь представь, что работа над feature закончена.
Мы хотим получить её изменения в master.
Вот для этого существует:
git merge

То есть:
Merge объединяет историю текущей ветки с другой веткой.

Например:
git switch master
git merge feature

Здесь очень важно:
Мы находились на master.
Поэтому именно master является веткой, в которую мы вливаем feature.
2. 🔥 Самая важная мысль сегодняшнего дня
Запомни:
git merge feature

не означает:
«Переключись на feature».

И не означает:
«Сделай feature главной».

Это означает:
«Возьми изменения из feature и объедини их с той веткой, на которой я сейчас нахожусь».

Например:
A──B──C
    ↑  ↑
 master feature

Если выполнить:
git switch master
git merge feature

Git объединяет feature в master.
3. 🌿 Первый тип merge — Fast-Forward
Начнём с самого простого случая.
Представим:
A
│
B ← master
 \
  C ← feature

На самом деле здесь master просто находится позади feature.
История выглядит так:
A ── B ── C
     ↑    ↑
   master feature

Если feature содержит все коммиты master плюс несколько новых, Git может просто передвинуть указатель master.
До:
A ── B ── C
     ↑    ↑
   master feature

После:
A ── B ── C
          ↑
       master
       feature

Никакого нового коммита не создаётся.
Это называется:
Fast-Forward
То есть буквально:
«быстро перемотать указатель вперёд».

4. 🧠 Почему это возможно?
Потому что Git видит:
master
   ↓
   B
   │
   C
   ↑
feature

B является прямым предком C.
Поэтому Git говорит:
«Зачем мне создавать дополнительный commit? Просто передвину master на C.»

И всё.
5. 🧪 Практика №1 — Fast-Forward
Создай новый репозиторий:
D:\git-studying\git-day3

Перейди в него:
cd D:\git-studying\git-day3

Инициализируй:
git init

Проверь:
git status

У тебя, скорее всего, снова будет:
On branch master

Это нормально.
Создаём первый коммит
Создай файл:
app.txt

Содержимое:
Version 1

Затем:
git add app.txt
git commit -m "Initial version"

Проверь:
git log --oneline --decorate

Будет примерно:
A1B2C3D (HEAD -> master) Initial version

6. Создаём feature
Теперь:
git switch -c feature

Проверь:
git branch

Должно быть:
* feature
  master

Добавь в app.txt:
Version 1
Feature version

Сделай commit:
git add app.txt
git commit -m "Add feature"

Теперь:
git log --oneline --decorate --all

Примерно:
B2B2B2B (HEAD -> feature) Add feature
A1A1A1A (master) Initial version

И визуально:
A ── B
↑    ↑
master feature

7. 🔥 Теперь сам Merge
Переключаемся на master:
git switch master

Проверяем:
git log --oneline --decorate --all

Теперь:
B2B2B2B (feature) Add feature
A1A1A1A (HEAD -> master) Initial version

Теперь выполняем:
git merge feature

Git, скорее всего, напишет что-то вроде:
Fast-forward

После этого:
git log --oneline --decorate --all

Получим:
B2B2B2B (HEAD -> master, feature) Add feature
A1A1A1A Initial version

Обрати внимание! 👀
Раньше:
A ── B
↑    ↑
master feature

После merge:
A ── B
     ↑
     master
     feature

Новый commit не появился.
Git просто передвинул master.
8. ⚠️ Очень важный нюанс
Многие новички думают:
«Merge всегда создаёт новый commit».

❌ Нет.
Возможны разные варианты.
Первый:
Fast-Forward
A ── B
     ↑
master
feature

Нового commit нет.
Второй:
Three-Way Merge
Может появиться отдельный merge commit:
       C ── D
      /      \
A ── B        M
      \      /
       E ── F

Вот это уже гораздо интереснее.
9. 🧠 Three-Way Merge
Представим, что после создания feature мы продолжаем работать и в master, и в feature.
Получаем:
        C ← feature
       /
A ── B
       \
        D ← master

То есть ветки разошлись.
master получил свой commit:
D

feature получила свой:
C

Теперь Git не может просто передвинуть указатель.
Почему?
Потому что:
master → D
feature → C

Обе ветки содержат уникальные коммиты.
Git должен объединить две линии истории.
10. 🔀 Merge Commit
Когда Gitу нужно объединить такие истории, он может создать специальный commit:
        C
       / \
A ── B   M ← master
       \ /
        D

M — merge commit.
И вот здесь появляется очень важная особенность:
Обычный commit обычно имеет одного родителя:
B → A

А merge commit имеет двух родителей:
M
↙ ↘
C   D

То есть он говорит:
«Я объединяю две линии истории».

11. 🧠 Почему называется Three-Way Merge?
Git рассматривает три точки:
             feature
                ↓
                C
               /
              B  ← общий предок
               \
                D
                ↑
              master

Git сравнивает:
1. общий предок — B;
2. состояние feature — C;
3. состояние master — D.
Отсюда:
Three-Way Merge

Три состояния участвуют в объединении.
Это очень важно понять перед следующим днём, потому что Day 4 будет посвящён конфликтам.
12. 🥋 Практика №2 — настоящий Three-Way Merge
Теперь создадим ситуацию, где Git действительно должен будет объединить две ветки.
У нас уже есть:
A ── B

После предыдущего упражнения у тебя, скорее всего:
A ── B
     ↑
master
feature

Нам нужно сделать так, чтобы обе ветки получили свои собственные коммиты.
Шаг 1
На master измени app.txt:
Version 1
Master version

Сделай:
git add app.txt
git commit -m "Update master"

Теперь:
        feature
           ↓
A ── B ── C
     ↑
   master

Стоп — здесь направление не такое, потому что master получил новый commit.
Правильная схема:
A ── B ── C ← master
     \
      D ← feature

Но нам сначала нужно перейти в feature и сделать там отдельный commit.
Шаг 2
Переключись:
git switch feature

Измени app.txt, например:
Version 1
Feature version

И:
git add app.txt
git commit -m "Update feature"

Теперь история:
        C ← master
       /
A ── B
       \
        D ← feature

13. 🔥 Теперь самое главное
Переключись:
git switch master

И выполни:
git merge feature

Git должен создать merge commit или, если изменения затронули одни и те же строки, остановиться на конфликте.
Мы пока не будем глубоко разбирать конфликт — это тема Day 4.
Но если Git создаст merge commit, история будет примерно:
        C ──┐
       /    │
A ── B      M ← master
       \    │
        D ──┘

Проверь:
git log --oneline --decorate --graph --all

Вот эта команда сегодня особенно полезна:
git log --oneline --decorate --graph --all

Она позволит увидеть структуру ветвления прямо в терминале.
14. 🎨 Очень важная команда
Запомни:
git log --oneline --decorate --graph --all

Например:
*   7f123ab (HEAD -> master) Merge branch 'feature'
|\
| * 91abcde (feature) Update feature
* | 82def12 Update master
|/
* 1234567 Initial version

Теперь ты буквально видишь историю.
       Update master
      /
Initial
      \
       Update feature
             \
            Merge

15. 🧠 Ещё один важный нюанс
Когда ты выполняешь:
git merge feature

текущая ветка не меняется.
Например:
git switch master
git merge feature

После merge ты всё ещё находишься:
master

а не:
feature

Это принципиально важно.
Merge означает:
«Влить feature в текущую ветку»

а не:
«Перейти на feature».

16. 🥋 Ментальная модель
Хочу, чтобы у тебя в голове закрепилась такая картинка.
Branch
Это указатель:
master ──→ C

HEAD
Указывает на текущую ветку:
HEAD ──→ master ──→ C

Merge
Говорим:
git switch master
git merge feature

То есть:
             feature
                ↓
A ── B ──────── C
     ↑
   master

Git пытается сделать:
feature
   ↓
   C
  / \
 B   ...
 ↑
master

Если возможно просто передвинуть master → Fast-Forward.
Если ветки разошлись → Git объединяет две линии → Merge Commit.
17. ⚠️ Важные нюансы
Нюанс №1
git merge работает с текущей веткой.
git switch master
git merge feature

→ feature вливается в master.
Нюанс №2
Fast-Forward не создаёт новый commit.
A ── B
     ↑
 master
 feature

Нюанс №3
Если истории разошлись, может появиться merge commit.
      C
     / \
A ── B  M
     \ /
      D

Нюанс №4
Merge commit может иметь двух родителей.
Это одна из причин, почему Git способен хранить сложную структуру истории.
Нюанс №5
git merge не удаляет ветку.
После:
git merge feature

ветка feature всё ещё существует.
Удалять её можно отдельно:
git branch -d feature

Но сегодня этого делать не надо.
🧪 18. Проверка понимания
Не спеши смотреть ниже — сначала ответь сам. 🥋
Вопрос 1
Есть:
A ── B
     ↑
   master

Создали feature, сделали один commit:
A ── B ── C
     ↑    ↑
   master feature

Выполняем:
git switch master
git merge feature

Создастся ли новый merge commit? Почему?
Вопрос 2
Что делает:
git merge feature

если ты находишься на master?
Вопрос 3
После:
git switch master
git merge feature

на какой ветке ты останешься?
Вопрос 4
Чем отличается:
Fast-Forward
от
Three-Way Merge?
Вопрос 5
Почему в Three-Way Merge может появиться специальный merge commit?
🥋 19. Практическое задание дня
После теории выполни в git-day3:
Часть A
Создай:
A — Initial version

Часть B
Создай feature и сделай в ней commit.
Часть C
Сделай merge feature в master.
Часть D
Создай ситуацию, где master и feature разойдутся, то есть обе ветки получат свои коммиты.
Часть E
Сделай второй merge.
Часть F
Покажи:
git log --oneline --decorate --graph --all

И обязательно выполни:
git status

📝 20. Финальный экзамен Day 3
Ответь своими словами, без поиска:
1. Что такое git merge?
2. Что означает Fast-Forward?
3. Почему при Fast-Forward не создаётся новый commit?
4. Что такое merge commit?
5. Сколько родителей может иметь обычный commit? А merge commit?
6. Почему Three-Way Merge называется именно так?
7. Если я нахожусь на master и выполняю:
git merge feature

какая ветка является целевой?
8. После git merge feature я автоматически перейду на feature?
9. Удаляется ли feature после успешного merge?
10. Объясни своими словами разницу между:
A ── B ── C

и
      C ──┐
     /    │
A ── B    M
     \    │
      D ──┘

🥋 Главное правило сегодняшнего дня
Запомни одну фразу:
git merge X — это «влить X в текущую ветку».

И вторую:
Fast-Forward — просто передвинули указатель. Three-Way Merge — объединили две разошедшиеся линии истории.

Когда выполнишь практику, пришли мне вывод git log --oneline --decorate --graph --all и ответы на экзамен. Я разберу их как сэнсэй: где всё идеально, где есть неточность, и после этого засчитаем Day 3. 🥋

🥋 DAY 4 — MERGE CONFLICTS







opennana.com


Этап 1 · Основы Git · Урок 4 из 20
🎯 Цель дня
К концу занятия ты должен уметь:
- объяснить, почему возникают конфликты;
- читать конфликтные маркеры в файлах;
- понимать, что означают HEAD, ======= и >>>>>>>;
- самостоятельно разрешать конфликт;
- завершать merge после исправления файла;
- отменять незавершённое слияние через git merge --abort;
- проверять результат с помощью git status, git diff и git log.

1. 🧠 Теория: что такое Merge Conflict?
Вспомним прошлый урок. Мы научились объединять ветки:
git switch master
git merge feature


Иногда Git может объединить изменения автоматически. Но иногда он останавливается и сообщает:
CONFLICT (content): Merge conflict in app.txt
Automatic merge failed; fix conflicts and then commit the result.


Что произошло?
Представь, что после общего коммита обе ветки изменили одну и ту же строку файла.
Общий предок
Version 1



Ветка master
Version 1
Master version




Ветка feature
Version 1
Feature version





Обе ветки изменили одну и ту же область файла по-разному.

Git может определить, какие изменения были внесены в каждой ветке, но не всегда способен понять, какой вариант ты считаешь правильным.
Он не знает, что важнее: Master version, Feature version или обе строки сразу.
Поэтому Git останавливается и просит тебя принять решение.
Merge conflict — это ситуация, когда Git не может автоматически согласовать изменения.
Важная тонкость: конфликт может возникнуть не только при изменении одной строки. Например, одна ветка может удалить файл, а другая изменить его. Но сегодня сосредоточимся на конфликтах содержимого файлов.

2. 🔍 Как выглядят конфликтные маркеры?
Когда Git обнаруживает конфликт, он может записать в файл примерно следующее:
Version 1
<<<<<<< HEAD
Master version
=======
Feature version
>>>>>>> feature


Это не обычный текст твоего приложения. Git временно вставил специальные маркеры, чтобы показать конфликтующие варианты.
Разберём каждую часть.
<<<<<<< HEAD
Начало конфликтующего блока со стороны текущей ветки.
В нашем примере мы выполняли:
git switch master
git merge feature


Поэтому HEAD относится к текущей ветке master.
=======
Разделяет два конфликтующих варианта.
Всё выше разделителя — одна сторона, всё ниже — другая.
>>>>>>> feature
Показывает конец блока со стороны вливаемой ветки feature.
Итого:
<<<<<<< HEAD
Master version
=======
Feature version
>>>>>>> feature


Читается так:
- текущая ветка предлагает Master version;
- вливаемая ветка предлагает Feature version;
- Git не знает, какой вариант оставить.
Запомни: HEAD здесь обозначает текущую сторону слияния, а не обязательно «самую новую» или «самую правильную» версию.

3. 🥋 Как правильно разрешать конфликт?
Есть три основных шага:
1. Изучить конфликт. Понять, что изменилось в обеих ветках и какой результат нужен.
2. Отредактировать файл. Оставить нужное содержимое и удалить все конфликтные маркеры.
3. Добавить исправленный файл в Staging Area и завершить merge. Для этого используются git add и git commit.
Допустим, мы решили сохранить обе строки:
Version 1
Master version
Feature version


Тогда нужно полностью удалить:
<<<<<<< HEAD
=======
>>>>>>> feature


А также оставить только тот текст, который должен попасть в итоговый файл.
Можно выбрать только одну сторону, объединить обе или написать совершенно новый вариант. Главное — результат должен отражать твоё решение.
После редактирования файл должен содержать обычный текст, без маркеров.

4. 🧪 Практика №1 — разрешаем твой настоящий конфликт
У тебя в D:\git-studying\git-day3 уже возник конфликт в app.txt.
Ранее ты получил:
CONFLICT (content): Merge conflict in app.txt
Automatic merge failed


Это означает, что merge начался, но пока не завершился.
Шаг 1. Проверяем состояние
В PowerShell, находясь в D:\git-studying\git-day3, выполни:
git status


При незавершённом merge ты увидишь сообщение примерно такого вида:
On branch master
You have unmerged paths.
  (fix conflicts and run "git commit")


И файл app.txt будет указан как конфликтующий.
Теперь:
git diff


Эта команда поможет увидеть конфликтующие изменения. Открой также сам app.txt в редакторе.
Шаг 2. Изучаем содержимое
Судя по твоим предыдущим командам, в master ты записал:
Version 1
Master version


А в feature:
Version 1
Feature version


Если эти данные совпадают с тем, что ты видишь в файле, конфликтный блок будет похож на:
Version 1
<<<<<<< HEAD
Master version
=======
Feature version
>>>>>>> feature


Если содержимое отличается, ориентируйся на фактический текст в своём файле.
Шаг 3. Исправляем app.txt
Открой файл в редакторе и замени конфликтный блок на:
Version 1
Master version
Feature version


Сохрани файл.
Почему мы оставили обе строки? Для упражнения мы хотим сохранить изменения обеих веток. В реальном проекте решение зависит от смысла кода: иногда объединять обе версии нельзя, и нужно выбрать одну или написать корректный третий вариант.
Шаг 4. Проверяем исправление
Выполни:
git diff


Затем:
git status


Файл пока ещё может отображаться как неразрешённый конфликт. Это нормально: Git не считает, что конфликт разрешён, пока ты не добавишь исправленный файл в индекс.
Шаг 5. Отмечаем конфликт разрешённым
Выполни:
git add app.txt


И снова:
git status


Теперь app.txt должен исчезнуть из списка неразрешённых путей. Git обычно сообщает, что все конфликты исправлены и слияние можно завершить.
Важный нюанс: git add здесь не просто «добавляет файл». Команда помещает исправленную версию в Staging Area и тем самым сообщает Git, что конфликт в этом файле разрешён.
Шаг 6. Завершаем merge
Теперь:
git commit


Git может открыть редактор с подготовленным сообщением merge-коммита. Оставь сообщение по умолчанию и сохрани его, если редактор открылся.
Если редактор не открылся или Git сразу завершил коммит, проверь результат:
git status


И затем:
git log --oneline --decorate --graph --all


При успешном merge у тебя появится merge commit, у которого два родителя — коммиты двух объединившихся веток.
Упрощённо история будет выглядеть так:
*   M (HEAD -> master) Merge branch 'feature'
|\
| * F (feature) Feature app V2
* | D Master app
|/
* B Initial feature versuin
* A Initial version


Буквы M, F, D, B и A — условные обозначения коммитов, а не настоящие хеши.

5. 🔎 Что происходит внутри Git во время конфликта?
Во время merge Git использует общий предок и две вершины веток, чтобы вычислить итоговые изменения.
Если объединение не удаётся завершить автоматически, Git сохраняет состояние незавершённого слияния и позволяет тебе исправить конфликт.
До завершения merge ситуация выглядит примерно так:
             F ← feature
            /
A ── B ────
            \
             D ← master


Git пытается создать объединяющий коммит:
             F ──┐
            /    │
A ── B ─────     M ← master
            \    │
             D ──┘


Но пока конфликт не разрешён, M ещё не создан.
После исправления файла, git add app.txt и git commit merge завершается.
Почему нельзя сразу делать обычный commit?
Технически завершение merge как раз требует коммита, но сначала Git должен получить разрешённую версию каждого конфликтующего файла. Пока конфликт не разрешён, команда git commit обычно откажется завершать merge и попросит исправить конфликтующие пути.

6. 🧯 Как отменить незавершённый merge?
Представь, что ты начал merge, но передумал и хочешь вернуться к состоянию до его начала.
Если merge ещё не завершён, обычно можно выполнить:
git merge --abort


Эта команда пытается отменить текущую операцию слияния и восстановить состояние до её начала.
Проверь:
git status


Важно: git merge --abort не предназначен для отмены уже завершённого merge-коммита. Кроме того, если до начала merge были незакоммиченные изменения, восстановление может быть сложнее. Поэтому лучше начинать merge с чистого рабочего дерева.
В твоём текущем упражнении мы хотим научиться разрешать конфликт, поэтому не запускай git merge --abort — заверши практику через редактирование, git add и git commit.

7. ⚠️ Частые ошибки новичков
Ошибка №1. Оставить конфликтные маркеры в файле
Если в app.txt останутся:
<<<<<<< HEAD
=======
>>>>>>> feature


это не означает, что Git автоматически исправит файл при коммите.
Git может позволить добавить файл в индекс, даже если маркеры остались. Он не понимает смысл содержимого твоего приложения, поэтому проверяй файл вручную.
Ошибка №2. Сразу запускать git merge повторно
Если merge уже остановился на конфликте, второй запуск обычно не нужен. Сначала разреши или отмени текущий merge.
Ошибка №3. Думать, что git add создаёт коммит
Нет.
git add app.txt


помещает исправленную версию файла в Staging Area.
А:
git commit


завершает слияние, создавая merge commit.
Ошибка №4. Думать, что Git всегда выбирает текущую ветку
Нет. В конфликте Git не принимает за тебя смысловое решение. Текущая ветка обозначается HEAD, но ты можешь сохранить её версию, версию вливаемой ветки, обе версии или иной корректный вариант.
Ошибка №5. Путать merge conflict с неудачей Git
Конфликт — нормальная часть совместной разработки. Git не обязательно сломался: он остановился, потому что ему нужно твоё решение.

8. 🧠 Команды дня — краткая шпаргалка
Команда	Назначение
git status	Проверить состояние merge и список конфликтующих файлов
git diff	Посмотреть незастейдженные изменения, в том числе конфликтные
git diff --staged	Посмотреть изменения, уже добавленные в индекс
git add app.txt	Отметить исправленный файл как разрешённый
git commit	Завершить merge, создав коммит
git merge --abort	Отменить незавершённое слияние
git log --oneline --decorate --graph --all	Посмотреть историю и структуру веток

9. 🧪 Практика №2 — самостоятельное закрепление
После успешного завершения первого конфликта сделаем второй эксперимент. Чтобы не усложнять задачу, используй тот же репозиторий, но сначала убедись, что первый merge завершён и рабочее дерево чистое:
git status


Ожидаемый результат:
nothing to commit, working tree clean


Теперь создадим новую ветку:
git switch -c feature-conflict


Измени app.txt, заменив строку Master version на:
Feature conflict version


Сохрани файл и выполни:
git add app.txt
git commit -m "Change master line in feature"


Вернись в master:
git switch master


Измени ту же строку Master version на:
Master conflict version


Сохрани и выполни:
git add app.txt
git commit -m "Change master line"


Теперь выполни:
git merge feature-conflict


Если обе ветки изменили одну и ту же строку несовместимым образом, Git должен остановиться на конфликте.
Посмотри файл и самостоятельно разреши его, например, выбрав такой итог:
Version 1
Master conflict version
Feature conflict version
Feature version


Это лишь учебный пример: убедись, что итог соответствует фактическому содержимому твоего файла и что ты намеренно оставляешь нужные строки.
Затем:
git add app.txt
git commit


В конце проверь:
git status
git log --oneline --decorate --graph --all


Если у тебя получилась другая структура файла или Git объединил изменения автоматически, не пытайся искусственно создавать конфликт любой ценой — это тоже полезный результат, который можно разобрать.

10. 🥋 Проверка понимания
Сначала ответь на вопросы своими словами.
Вопрос 1. Почему Git не всегда может разрешить конфликт автоматически?
Вопрос 2. Что означает <<<<<<< HEAD?
Вопрос 3. Что означает =======?
Вопрос 4. Что означает >>>>>>> feature?
Вопрос 5. После ручного исправления файла почему нужно выполнить git add?
Вопрос 6. Какая команда завершает незавершённый merge после разрешения всех конфликтов?
Вопрос 7. Чем отличается git merge --abort от git commit во время слияния?
Вопрос 8. Может ли Git принять файл с оставшимися конфликтными маркерами в индекс? Почему всё равно важно проверять файл?
Вопрос 9. Если ты находишься на master и выполняешь git merge feature, какая сторона обозначается HEAD в обычном конфликтном блоке?
Вопрос 10. Объясни своими словами весь процесс от появления CONFLICT до успешного merge commit.

11. 🏆 Финальный экзамен Day 4
Теперь более практические ситуации.
Задача A
Git сообщает:
CONFLICT (content): Merge conflict in app.txt
Automatic merge failed


Какие три основных действия ты предпримешь, чтобы завершить merge?
Задача B
В файле осталось:
<<<<<<< HEAD
Hello from master
=======
Hello from feature
>>>>>>> feature


Ты хочешь сохранить только Hello from feature. Как должен выглядеть итоговый файл?
Задача C
Ты выполнил:
git add app.txt
git status


Файл больше не отображается как конфликтующий, но merge ещё не завершён. Что нужно сделать дальше?
Задача D
Ты начал merge, возник конфликт, и решил полностью отменить операцию. Какую команду использовать, если merge ещё не завершён?
Задача E
Почему команда git add app.txt сама по себе не гарантирует, что конфликт разрешён правильно?

🥋 Правило дня
Git объединяет изменения, но решение о смысле конфликтующего кода остаётся за разработчиком.

Сегодня твоя задача — завершить практику №1 в git-day3, выполнить практику №2, а затем прислать мне вывод:
git status
git log --oneline --decorate --graph --all


И ответы на экзамен. Я проверю их, укажу на неточности и после этого засчитаем Day 4. Осу, ученик! 🥋

День 5. Удалённые репозитории
Этап 1 · Основы Git · Урок 5 из 20

Сегодня разберём, как Git взаимодействует с другими репозиториями. При этом не будем отправлять твои учебные проекты в интернет — потренируемся на локальном удалённом репозитории на твоём компьютере. Всё безопасно и под контролем.
План тренировки

1. Теория: локальный и удалённый репозитории

Что такое remote, зачем нужен origin и почему origin/main — не то же самое, что main.




2. Получение изменений

git fetch против git pull: что загружается, что изменяется и когда.




3. Отправка изменений

git push, отслеживаемые ветки и связь между локальной веткой и удалённой.




4. Практика и экзамен

Создадим локальный remote, подключим его к репозиторию и проверим передачу коммитов в обоих направлениях.



Часть 1. Теория
1. Что такое удалённый репозиторий?
До сих пор ты работал с репозиториями, расположенными на твоём компьютере. Такой репозиторий называется локальным.

Удалённый репозиторий — это другой репозиторий Git, с которым твой репозиторий может обмениваться коммитами.

Он может находиться:
- на GitHub;
- на сервере компании;
- на другом компьютере;
- даже на том же компьютере, как мы сделаем сегодня.
Запомни: Git — это система контроля версий, а GitHub — один из сервисов для размещения Git-репозиториев. Git умеет работать и без GitHub.
2. Модель взаимодействия
Локальный репозиторий

Твои коммиты и ветки: main, feature

git push

Отправить

git fetch

Получить сведения и коммиты


Удалённый репозиторий

Например, репозиторий на GitHub

git pull получает изменения и интегрирует их в текущую ветку.

Есть важный нюанс: Git не поддерживает постоянную живую синхронизацию. Обычно ты явно выполняешь команду обмена данными.
3. Что такое origin?
Допустим, ты выполнил:
git remote add origin <URL>


Здесь:
- git remote — управление подключениями к другим репозиториям;
- add — добавить подключение;
- origin — имя, которое ты присваиваешь этому подключению;
- <URL> — адрес удалённого репозитория.
origin — не специальное ключевое слово Git. Это просто распространённое имя по умолчанию. Можно назвать подключение, например, backup или company.

Проверить подключения можно командами:
git remote
git remote -v


Первая покажет имена подключений, вторая — адреса для получения и отправки данных.
4. Разница между main и origin/main
Это одна из важнейших тем сегодняшнего урока.
Имя	Что означает
main	Локальная ветка на твоём компьютере
origin	Имя удалённого подключения
origin/main	Локальная ссылка, отражающая известное Git состояние удалённой ветки main
Представь, что на сервере появился новый коммит. Твоя ссылка origin/main не обязательно обновится мгновенно. Обычно Git обновляет её после git fetch или другой команды, которая получает сведения с remote.

И ещё: origin/main — не удалённая ветка, к которой ты подключён в реальном времени, а сохранённая локально информация о её состоянии.
5. Четыре главные команды
git fetch
Получает новые коммиты и обновляет ссылки на известное состояние remote. Сам по себе обычно не меняет файлы текущей ветки.

git pull
Получает изменения и интегрирует их в текущую ветку. Обычно это fetch плюс merge, хотя поведение может быть настроено иначе.

git push
Отправляет коммиты в удалённый репозиторий, если это разрешено и изменения можно принять.

git remote -v
Показывает адреса подключённых удалённых репозиториев.

Простой пример:
1. Выполнил git fetch origin.
2. Git получил новые данные, и origin/main переместился вперёд.
3. Твоя локальная ветка main осталась на прежнем коммите.
4. Затем ты можешь посмотреть изменения и интегрировать их, например, командой git merge origin/main.
А git pull обычно выполняет получение и интеграцию за один шаг.

Часть 2. Практика на твоём компьютере
Сейчас создадим два локальных репозитория: один будет играть роль сервера, второй — твоего рабочего репозитория.

Будем работать в PowerShell. Не используй для этого свои прежние учебные папки.
Шаг 1. Создай учебный репозиторий-сервер
Выполни команды по очереди:
cd D:\git-studying
mkdir git-day5
git init --bare D:\git-studying\remote-day5.git


--bare создаёт репозиторий без обычной рабочей папки с файлами. Это подходит для репозитория, который будет принимать и отдавать коммиты.
Шаг 2. Клонируй его в рабочую папку
git clone D:\git-studying\remote-day5.git D:\git-studying\git-day5
cd D:\git-studying\git-day5


Git может предупредить, что репозиторий пустой. Сейчас это нормально.

Проверь:
git remote -v
git branch -a


Ожидаемое наблюдение: подключение origin указывает на D:\git-studying\remote-day5.git. Ветка main или master пока может отсутствовать, потому что ещё нет ни одного коммита.

Важно: имя первой ветки зависит от настроек Git. В твоих прошлых упражнениях по умолчанию использовался master, поэтому далее будем ориентироваться на фактическое имя ветки, а не предполагать, что это обязательно main.
Шаг 3. Создай первый коммит
"Remote training v1" | Out-File -Encoding utf8 app.txt
git add app.txt
git commit -m "Initial remote training commit"


Посмотри состояние:
git status
git log --oneline --decorate


Затем проверь имя текущей ветки:
git branch --show-current


Шаг 4. Отправь коммит на сервер
Если команда выше показала master, выполни:
git push -u origin master


Если она показала main, выполни:
git push -u origin main


Флаг -u устанавливает связь отслеживания между твоей локальной веткой и соответствующей удалённой веткой. После этого в обычных случаях можно будет использовать просто git push и git pull.

Проверь:
git status
git branch -vv


В выводе git branch -vv должна появиться информация о связи текущей ветки с origin/master или origin/main.
Шаг 5. Подготовь изменение на стороне сервера
Для этого откроем второй рабочий клон того же локального сервера:
git clone D:\git-studying\remote-day5.git D:\git-studying\git-day5-peer
cd D:\git-studying\git-day5-peer


Добавь новую строку:
Add-Content app.txt "Change from peer"
git add app.txt
git commit -m "Add change from peer"


Определи имя ветки:
git branch --show-current


Теперь отправь изменения. Если ветка master:
git push origin master


Если ветка main:
git push origin main


На этом этапе сервер содержит новый коммит, но твой первый рабочий клон ещё может о нём не знать.
Шаг 6. Вернись в первый клон и выполни fetch
cd D:\git-studying\git-day5
git fetch origin
git status
git log --oneline --decorate --all --graph


Найди в истории коммит Add change from peer. Посмотри, где находится HEAD и где находится origin/master или origin/main.

Ожидаемый результат: ссылка origin/... указывает на новый коммит, а твоя локальная ветка пока может остаться на старом.

Теперь интегрируй полученные изменения:
git pull


Проверь файл:
Get-Content app.txt
git status


Ты должен увидеть обе строки, а рабочее дерево после успешной интеграции должно быть чистым.

Часть 3. Проверка понимания
Ответь своими словами, не подглядывая в теорию.
1. Чем `git fetch` отличается от `git pull`?

Fetch получает изменения, pull получает и интегрирует их в текущую ветку

Fetch удаляет локальные коммиты, pull сохраняет их

Это полностью одинаковые команды



2. Что такое `origin`?

Обязательное имя ветки GitHub

Обычно используемое имя удалённого подключения

Хеш последнего коммита



3. Что означает `origin/main`?

Локальную ветку main

Сохранённую локально ссылку на известное состояние удалённой main

Папку на сервере



4. Для чего нужен `git push`?

Отправить локальные коммиты в удалённый репозиторий

Создать новую рабочую папку

Удалить все изменения из Working Directory



5. Почему после `git fetch` файлы в текущей ветке могут не измениться?

Потому что fetch обычно не интегрирует полученные коммиты в текущую ветку

Потому что fetch не получает коммиты

Потому что Git никогда не меняет файлы


Проверить ответы
Часть 4. Финальное испытание 🥋
Когда выполнишь практику, пришли мне:
1. Вывод git remote -v из git-day5.
2. Вывод git branch -vv после первого git push.
3. Вывод git log --oneline --decorate --all --graph после git fetch.
4. Содержимое app.txt после git pull.
5. Ответы на пять вопросов выше.
Я проверю каждый результат, объясню возможные расхождения и, если всё верно, официально засчитаю День 5.

Помни, ученик: fetch — сначала разведка, pull — получение с интеграцией, push — отправка. Не путай их, и удалённые репозитории перестанут казаться магией!











Для практики Git пригодится и обучение программированию онлайн.

🥋 День 6 из 20. История Git
Тема: git log, git show, git diff и путешествие по истории проекта.
План сегодняшней тренировки
1. Теория: как Git хранит историю.
2. Визуальная модель истории коммитов.
3. Основные команды для исследования истории.
4. Сравнение коммитов и файлов.
5. Важные нюансы и типичные ошибки.
6. Практика в PowerShell.
7. Контрольные вопросы.
8. Финальный экзамен.
Часть 1. Теория
1. Что такое история Git?
Каждый раз, когда ты выполняешь git commit, Git сохраняет новую версию состояния проекта.

Например, у нас есть три коммита:
a1b2c3d  Initial version
    |
    v
e4f5g6h  Add login
    |
    v
i7j8k9l  Fix login bug

Представим, что последний коммит содержит исправленный код авторизации.

Благодаря истории Git мы можем выяснить:
- Как выглядел проект до исправления?
- Какие строки изменились?
- Кто создал коммит?
- Когда он был создан?
- Какой коммит был его родителем?
- Когда именно появилась ошибка?
Для этого нам не нужно хранить вручную папки вроде project_v1, project_v2, project_final и project_final_really_final.

Git позволяет исследовать историю проекта и переходить между его версиями.

Важный нюанс: коммит описывает зафиксированное состояние проекта, а не просто список команд, которые выполнил разработчик.
Часть 2. Команда git log
2.1. Посмотреть историю
Выполни в любом из своих учебных репозиториев:
cd D:\git-studying\git-day5
git log

Git покажет подробную историю коммитов.

Обычно в ней присутствуют:
- commit — хеш коммита;
- Author — автор;
- Date — дата создания коммита;
- сообщение коммита.
Например:
commit 48057b3...
Author: Student
Date:   Mon Oct 20 ...

    Add change from peer

Коммиты обычно показываются от новых к старым.

То есть сначала ты увидишь последний коммит, затем его предшественника и так далее.
2.2. Краткая история
Команда:
git log --oneline

Показывает каждый коммит в одну строку.

Например:
48057b3 Add change from peer
e960ada Initial remote training commit

Это удобный способ быстро разобраться в истории.

Обрати внимание: 48057b3 — сокращённый хеш. Он позволяет Git идентифицировать коммит, если сокращение однозначно в данном репозитории.

Полный хеш длиннее.
2.3. Показываем ветки и граф
Вот очень полезная команда:
git log --oneline --decorate --graph --all

Разберём параметры:
Параметр	Назначение
--oneline	Один коммит на строку
--decorate	Показывает имена веток и других ссылок
--graph	Рисует граф связей между коммитами
--all	Показывает историю всех доступных ссылок на коммиты, включая локальные и remote-tracking ветки


Например:
* 48057b3 (HEAD -> master, origin/master) Add change from peer
* e960ada Initial remote training commit

Здесь HEAD -> master означает, что текущая ветка — master.

А origin/master указывает на тот же коммит, что и локальная master.

Если ветки разойдутся, граф станет интереснее:
* aaaaaaa (HEAD -> master) Master change
| * bbbbbbb (feature) Feature change
|/
* ccccccc Initial commit

Из такого графа можно понять, что master и feature имеют общего предка, но затем получили разные коммиты.

Именно поэтому я рекомендую постепенно привыкнуть к этой команде. Она невероятно полезна при работе с ветками и слияниями.
Часть 3. Команда git show
3.1. Посмотреть конкретный коммит
Допустим, ты хочешь узнать, что именно изменил коммит 48057b3.

Выполни:
git show 48057b3

Git покажет информацию о коммите и внесённые изменения.

Например:
commit 48057b3...
Author: Student

    Add change from peer

diff --git a/app.txt b/app.txt
index ...
--- a/app.txt
+++ b/app.txt
@@ ...
 Remote training v1
+Change from peer

Обрати внимание на знаки:
- + — строка добавлена;
- - — строка удалена;
- строки без этих знаков в контексте diff помогают понять расположение изменений.
Важно: плюс или минус в выводе diff не означает, что строка сейчас присутствует или отсутствует в файле. Это описание изменения между сравниваемыми версиями.
3.2. Посмотреть только информацию о коммите
Если изменения файла тебя не интересуют:
git show --no-patch HEAD

Или:
git show --no-patch --pretty=fuller HEAD

Второй вариант показывает более подробные сведения об авторе и создателе коммита, а также даты.
3.3. Посмотреть определённый файл в коммите
Допустим, в истории есть коммит 48057b3, и ты хочешь посмотреть, каким был app.txt в этот момент.
git show 48057b3:app.txt

Обрати внимание на формат:
<коммит>:<путь-к-файлу>

Эта команда выводит содержимое файла из указанного коммита, не заменяя твой текущий файл на диске.

Это удобно, если ты хочешь сравнить старую и новую версии, не переключая ветки.
Часть 4. Команда git diff
Теперь переходим к одному из важнейших инструментов Git.
4.1. Сравнение двух коммитов
Допустим, у тебя есть:
e960ada Initial remote training commit
48057b3 Add change from peer

Хочешь узнать, что изменилось между ними?

Выполни:
git diff e960ada 48057b3

Git сравнит состояние проекта в первом коммите с состоянием во втором.

Удобная форма записи:
git diff <старый-коммит> <новый-коммит>

Знаки + и - показывают изменения при переходе от первого состояния ко второму.

Например:
 Remote training v1
+Change from peer

Это означает, что во второй версии появилась новая строка.
4.2. Почему порядок коммитов важен?
Посмотри на две команды:
git diff e960ada 48057b3

И:
git diff 48057b3 e960ada

Они сравнивают те же два коммита, но в обратном порядке.

В первом случае Git показывает изменения от старого состояния к новому.

Во втором — от нового состояния к старому.

Поэтому добавленные строки могут стать удалёнными, а удалённые — добавленными.

Запомни правило: git diff A B показывает, чем состояние B отличается от состояния A.
4.3. Сравнить текущую ветку с другим коммитом
Например:
git diff HEAD~1 HEAD

Здесь:
- HEAD — текущий коммит;
- HEAD~1 — первый родитель текущего коммита;
- HEAD~2 — первый родитель родителя и так далее.
Если история линейная, HEAD~1 обычно означает предыдущий коммит.

Но будь внимателен: у merge-коммита несколько родителей. Оператор ~ проходит по первым родителям.
4.4. Сравнение конкретного файла
Можно ограничить сравнение одним файлом:
git diff e960ada 48057b3 -- app.txt

Знак -- отделяет параметры команды от пути к файлу. Это помогает Git понять, что дальше указывается имя файла.

Такой приём полезен в больших проектах, когда не хочется видеть изменения во всех файлах сразу.
Часть 5. Четыре разных способа посмотреть изменения
Ученик, здесь часто путаются даже разработчики с опытом.

Давай сравним четыре команды:
Команда	Что показывает
git diff	Изменения в рабочей директории относительно Staging Area
git diff --staged	Изменения в Staging Area относительно HEAD
git show HEAD	Информацию о текущем коммите и его изменениях относительно первого родителя
git diff HEAD~1 HEAD	Разницу между предыдущим коммитом и текущим


Почему это важно?

Представь, что ты изменил файл, затем выполнил git add, а потом изменил его ещё раз.

Теперь часть изменений подготовлена к коммиту, а часть осталась только в рабочей директории.

Команды git diff и git diff --staged покажут разные части изменений.

А git show HEAD покажет уже зафиксированные изменения текущего коммита, а не твои незакоммиченные правки.
Часть 6. Важные нюансы
Нюанс 1. git log и git show решают разные задачи
git log помогает исследовать историю коммитов.

git show позволяет подробно изучить конкретный коммит.
Нюанс 2. --all не означает «показать абсолютно все когда-либо созданные коммиты»
Он показывает историю, достижимую от ссылок, которые Git учитывает при обходе. Коммиты, на которые больше не указывает ни одна ссылка, могут не отображаться в обычном git log --all.
Нюанс 3. Git не хранит просто последовательность копий папки
Git использует объекты и ссылки, чтобы описывать состояния проекта и связи между коммитами. Для пользователя коммит удобно представлять как снимок состояния, хотя внутреннее хранение устроено сложнее.
Нюанс 4. Коммит может быть не последним в истории ветки
Если ты находишься на feature, git log по умолчанию показывает историю, достижимую от текущей позиции HEAD. История другой ветки может отличаться.

Для обзора нескольких веток используй:
git log --oneline --decorate --graph --all

Нюанс 5. Не путай дату автора с датой создания коммита
В Git есть Author Date и Committer Date. Они часто совпадают, но могут различаться, например, после операций, переписывающих историю.
Часть 7. Практика в PowerShell
Теперь применим всё на практике.

Используем твой существующий репозиторий:
cd D:\git-studying\git-day5

Выполни команды по порядку.
Задание 1. Исследуй историю
git log
git log --oneline
git log --oneline --decorate --graph --all

Обрати внимание на различия в выводе.
Задание 2. Изучи последний коммит
git show HEAD
git show --no-patch --pretty=fuller HEAD

Ответь себе: какие данные показывает каждая команда?
Задание 3. Сравни коммиты
В твоей истории есть e960ada и 48057b3.

Выполни:
git diff e960ada 48057b3
git diff 48057b3 e960ada
git diff e960ada 48057b3 -- app.txt

Сравни результаты. Почему знаки + и - меняются местами при обратном сравнении?
Задание 4. Изучи старую версию файла
git show e960ada:app.txt
git show 48057b3:app.txt

Ты должен увидеть разницу между содержимым файла в двух коммитах.
Задание 5. Создай новое изменение
Добавь строку:
Add-Content app.txt "Day 6 practice"

Теперь выполни:
git diff
git status

Затем подготовь изменение:
git add app.txt
git diff
git diff --staged

Обрати внимание: после git add команда git diff может ничего не показать, потому что изменения переместились в Staging Area.

Пока не делай коммит. Сначала ответь на контрольные вопросы, чтобы закрепить разницу между рабочей директорией, индексом и историей.
Часть 8. Контрольные вопросы
Ответь своими словами.

1. Чем git log отличается от git show?

2. Что показывает команда git diff A B?

3. Почему при выполнении git diff B A знаки + и - могут поменяться местами?

4. Что показывает git show HEAD?

5. Чем отличаются git diff и git diff --staged?

6. Что означает HEAD~1?

7. Зачем нужен параметр --all в команде git log --oneline --graph --all?

8. Если ты выполнил git add app.txt, почему git diff может перестать показывать изменения в этом файле?

9. Какая команда покажет содержимое app.txt в коммите e960ada, не изменяя текущий файл на диске?

10. Что показывает команда git log --oneline --decorate --graph --all такого, чего не видно в обычном git log?
Финальное испытание 🥋
Чтобы завершить День 6, выполни практику и пришли мне:
1. Вывод git log --oneline --decorate --graph --all.
2. Вывод git diff e960ada 48057b3.
3. Результаты git diff и git diff --staged до и после git add.
4. Ответы на десять контрольных вопросов.
Я проверю результаты, отмечу сильные стороны и исправлю возможные ошибки.

Главный урок дня: Git — это не просто инструмент для сохранения кода. Это инструмент исследования истории проекта. Когда ты умеешь читать граф коммитов и сравнивать состояния, ты начинаешь понимать не только то, что изменилось, но и то, как проект пришёл к своему текущему состоянию.

Вперёд, ученик! 🥋

День 7. Отмена изменений
Команды git restore и git restore --staged

Научимся отменять изменения в рабочей папке и убирать файлы из Staging Area, не путая эти операции с удалением коммитов из истории.

Этап 2 · Уверенная работа с историей · День 7 из 20

И ещё одна маленькая деталь: в конце Дня 6 мы оставили изменение Day 6 practice подготовленным к коммиту в репозитории git-day5. Сегодня для практики создадим отдельный репозиторий, чтобы не затрагивать предыдущие упражнения.
Часть 1. Теория
1. Зачем нужна отмена изменений?
Представь ситуацию:

Ты работаешь над проектом, изменил файл, но потом понял, что:
- написал что-то неправильно;
- случайно удалил нужный код;
- добавил в Staging Area не тот файл;
- хочешь вернуться к последней сохранённой версии.
Git позволяет отменять изменения на разных этапах работы.

Но сначала вспомним три состояния:
Working Directory

Файлы, которые ты редактируешь

git add

Staging Area

Изменения, подготовленные к коммиту

git commit

Repository

Зафиксированные коммиты


Сегодня мы будем работать с первыми двумя состояниями. Коммиты из истории пока не трогаем.
2. Команда git restore
Главная задача этой команды — восстановить содержимое файла из другого состояния Git.

В простейшем случае:
git restore app.txt


Что произойдёт?

Представим:
1. В последнем коммите файл содержал Hello.
2. Ты изменил его на Hello World.
3. Изменение пока не добавлено в Staging Area.
4. Выполняешь git restore app.txt.
Результат: файл снова будет содержать Hello.

Внимание
 Изменение Hello World будет потеряно из рабочей директории. Если оно тебе ещё нужно, сначала сохрани его в другом месте.
Визуально
До команды:
Состояние	Содержимое
HEAD	Hello
Staging Area	Hello
Working Directory	Hello World

После git restore app.txt:
Состояние	Содержимое
HEAD	Hello
Staging Area	Hello
Working Directory	Hello

Git восстановил рабочую директорию из Staging Area.
3. Команда git restore --staged
Теперь другая ситуация.

Ты изменил файл и выполнил:
git add app.txt


Но затем понял, что не хочешь включать эти изменения в следующий коммит.

Можно выполнить:
git restore --staged app.txt


Что произойдёт?

Изменения будут убраны из Staging Area, но останутся в рабочей директории.
Визуально
До команды:
Состояние	Содержимое
HEAD	Hello
Staging Area	Hello World
Working Directory	Hello World

После git restore --staged app.txt:
Состояние	Содержимое
HEAD	Hello
Staging Area	Hello
Working Directory	Hello World

Файл теперь не подготовлен к коммиту, но твоя работа сохранена в рабочей директории.

Это очень полезная команда, если ты случайно выполнил git add для ненужного файла.
4. Главное различие
Команда	Что отменяет	Сохраняет ли изменения в рабочей папке?
git restore app.txt	Незастейдженные изменения файла	Нет
git restore --staged app.txt	Подготовку файла к коммиту	Да

Запомни простую ассоциацию:
- restore — восстановить рабочий файл.
- restore --staged — убрать подготовку к коммиту, не уничтожая рабочие изменения.

Часть 2. Важные нюансы
Нюанс 1. git restore --staged не удаляет коммит
Если ты уже выполнил:
git commit -m "My change"


то git restore --staged app.txt не отменит этот коммит.

Почему? Потому что коммит уже находится в истории, а Staging Area — это область подготовки следующего коммита.

Для отмены уже созданных коммитов у нас будет отдельный День 8 (reset) и День 9 (revert).
Нюанс 2. git restore по умолчанию использует Staging Area как источник
Когда ты пишешь:
git restore app.txt


Git восстанавливает файл из индекса (Staging Area).

А когда пишешь:
git restore --staged app.txt


Git восстанавливает индекс из HEAD — текущего коммита.

Это важное различие, которое стоит запомнить.
Нюанс 3. Можно восстановить несколько файлов
Например:
git restore app.txt notes.txt


Можно также указать путь к папке:
git restore src/


Будут восстановлены подходящие файлы по указанному пути.
Нюанс 4. Не путай restore с reset
Пока достаточно следующего правила:
- restore — работа с содержимым файлов и Staging Area.
- reset — работа с указателями истории и, в зависимости от режима, Staging Area и рабочей директорией.
Подробно reset разберём в следующий учебный день.

Часть 3. Практика в PowerShell
Создадим отдельный репозиторий.
Задание 1. Подготовка
Выполни:
cd D:\git-studying
mkdir git-day7
cd git-day7
git init


Проверь имя ветки:
git branch --show-current


Создай файл:
"Original version" | Out-File -Encoding utf8 app.txt
git add app.txt
git commit -m "Initial commit"


Теперь у нас есть исходная версия файла, сохранённая в истории.
Задание 2. Отменяем изменения в Working Directory
Измени файл:
"Changed version" | Out-File -Encoding utf8 app.txt


Посмотри:
git status
git diff
Get-Content app.txt


Ты должен увидеть незастейдженное изменение.

Теперь выполни:
git restore app.txt


Проверь:
Get-Content app.txt
git status


Ожидаемый результат:
Original version


Рабочее дерево должно стать чистым.

Что произошло? Git восстановил содержимое файла из Staging Area.
Задание 3. Убираем файл из Staging Area
Теперь снова изменим файл:
"Staged version" | Out-File -Encoding utf8 app.txt
git add app.txt


Проверь:
git status
git diff --staged


Теперь выполни:
git restore --staged app.txt


И снова проверь:
git status
git diff
git diff --staged
Get-Content app.txt


Ожидаемый результат:
- файл всё ещё содержит Staged version;
- изменения больше не находятся в Staging Area;
- git diff показывает изменение;
- git diff --staged ничего не показывает.
Это ключевой результат сегодняшней практики!
Задание 4. Комбинированная ситуация
Теперь усложним задачу.

Сначала подготовь одну версию:
"Version staged" | Out-File -Encoding utf8 app.txt
git add app.txt


Затем измени файл ещё раз, не выполняя git add:
"Version staged" | Out-File -Encoding utf8 app.txt
Add-Content app.txt "Version unstaged"


Теперь выполни:
git status
git diff
git diff --staged


Ты должен увидеть две разные картины:
- git diff --staged показывает подготовленную версию относительно последнего коммита;
- git diff показывает дополнительные изменения, которые появились после git add.
Здесь важно понять: Git хранит отдельно состояние индекса и состояние рабочего файла. Они могут отличаться одновременно.

Не выполняй пока git restore для этого файла. Сначала пришли мне вывод команд — разберём его вместе.

Часть 4. Проверка понимания
Ответь без запуска команд.

1. Ты изменил app.txt, но ещё не выполнил git add. Как отменить изменение?

2. Ты выполнил git add app.txt, но передумал включать файл в коммит. Как убрать его из Staging Area, сохранив изменения?

3. Удаляет ли git restore --staged app.txt изменения из рабочего файла?

4. Отменяет ли git restore app.txt уже созданный коммит?

5. Из какого состояния Git восстанавливает файл при обычном git restore app.txt?

6. Из какого состояния восстанавливается Staging Area при git restore --staged app.txt?

7. Чем git restore отличается от git reset? Пока достаточно объяснить на уровне назначения.
Часть 5. Финальный экзамен 🥋
Представь ситуацию:

В последнем коммите файл содержал:
A


Ты выполнил следующие действия:
Add-Content app.txt "B"
git add app.txt
Add-Content app.txt "C"


Теперь ответь:
1. Что содержит HEAD?
2. Что содержит Staging Area?
3. Что содержит Working Directory?
4. Что покажет git diff?
5. Что покажет git diff --staged?
6. Как убрать B из Staging Area, но оставить файл с A, B и C в рабочей директории?
7. Как после этого полностью вернуть файл к содержимому последнего коммита?

Что прислать с практики
Чтобы я мог проверить твою работу, пришли:
1. Вывод git status и git diff после первого изменения.
2. Результат после git restore app.txt.
3. Результат после git restore --staged app.txt.
4. Вывод трёх команд из задания 4.
5. Ответы на контрольные вопросы и финальный экзамен.
Небольшое напутствие сэнсэя:

Сегодня учимся не просто отменять изменения, а понимать, где именно они находятся. Это один из важнейших навыков Git. Если ты научишься уверенно различать Working Directory, Staging Area и Repository, дальнейшие темы станут гораздо понятнее.

Жду твои результаты, ученик! 🥋

🥋 День 8. Git Reset
1. Главная идея
Вспомним модель Git:
HEAD → master → Commit C

Текущий коммит


Staging Area

Подготовленные изменения


Working Directory

Текущие файлы на диске


git reset прежде всего перемещает текущую ветку на указанный коммит. Но в зависимости от режима он может также изменить Staging Area и Working Directory.

Допустим, у нас есть история:
A --- B --- C
          ↑
        master
        HEAD


Выполняем:
git reset <коммит-B>


Теперь ветка master указывает на B:
A --- B --- C
      ↑
    master
    HEAD


Коммит C больше не находится в истории текущей ветки. Но это не означает, что Git мгновенно и безвозвратно уничтожил его объект: некоторое время он может оставаться доступен, например, через reflog.
2. Три режима reset
Это самая важная часть сегодняшнего урока.
--soft — переместить только HEAD
git reset --soft HEAD~1


Что произойдёт:
- HEAD переместится на предыдущий коммит.
- Staging Area останется без изменений.
- Working Directory останется без изменений.
То есть изменения из отменённого коммита окажутся подготовленными к новому коммиту.
Сохраняет изменения
--mixed — переместить HEAD и очистить Staging Area
git reset --mixed HEAD~1


Что произойдёт:
- HEAD переместится назад.
- Staging Area будет приведена к новому HEAD.
- Working Directory останется без изменений.
Изменения из отменённого коммита останутся в файлах, но станут unstaged.
Режим по умолчанию
Если написать просто:
git reset HEAD~1


Git выполнит --mixed.
--hard — переместить HEAD и привести обе области к нему
git reset --hard HEAD~1


Что произойдёт:
- HEAD переместится назад.
- Staging Area будет приведена к новому HEAD.
- Working Directory тоже будет приведена к новому HEAD.
Опасно: изменения могут быть потеряны
Этот режим может уничтожить незакоммиченные изменения в отслеживаемых файлах. Не используй его без понимания последствий.
3. Сравнение режимов
Предположим, у нас есть коммиты A → B → C, и мы делаем reset на B.
Режим	HEAD	Staging Area	Working Directory
--soft	B	сохраняется	сохраняется
--mixed	B	как B	сохраняется
--hard	B	как B	как B

Запомни коротко:
- Soft — только указатель.
- Mixed — указатель и индекс.
- Hard — указатель, индекс и рабочие файлы.
4. Практика в отдельном репозитории
Создадим новый репозиторий, чтобы не затронуть предыдущие упражнения.
cd D:\git-studying
mkdir git-day8
cd git-day8
git init


Проверь ветку:
git branch --show-current


Теперь создадим три последовательных коммита.

Коммит A:
"Version A" | Out-File -Encoding utf8 app.txt
git add app.txt
git commit -m "Commit A"


Коммит B:
"Version B" | Out-File -Encoding utf8 app.txt
git add app.txt
git commit -m "Commit B"


Коммит C:
"Version C" | Out-File -Encoding utf8 app.txt
git add app.txt
git commit -m "Commit C"


Посмотри историю:
git log --oneline --decorate


Должно получиться примерно так:
ccccccc Commit C
bbbbbbb Commit B
aaaaaaa Commit A


5. Практическое задание №1 — --soft
Сначала запомни текущий коммит C, затем выполни:
git reset --soft HEAD~1


Теперь проверь:
git log --oneline
git status
git diff
git diff --staged
Get-Content app.txt


Ответь:
1. На каком коммите теперь находится HEAD?
2. Что показывает git status?
3. Почему git diff пустой или не пустой?
4. Почему git diff --staged показывает или не показывает изменения?
5. Какую версию файла ты видишь?
Важно: пока не выполняй git reset --mixed или --hard. Сначала разберём результаты --soft.
6. Проверка понимания
Ответь своими словами:
1. Что делает git reset в первую очередь?
2. Чем --soft отличается от --mixed?
3. Что происходит с Working Directory при --mixed?
4. Почему --hard считается опасным?
5. Что произойдёт, если выполнить git reset HEAD~1 без указания режима?
6. Чем git reset отличается от git restore?

Сегодня наша цель — не просто запомнить команды, а научиться видеть, как Git меняет три состояния: HEAD, Staging Area и Working Directory.

Жду результаты первого упражнения, ученик. Не торопись: в Git понимание важнее скорости. 🥋


Добрый день, ученик! Рад снова видеть тебя на тренировке. 🥋

Сегодня День 9 из 20 — git revert: безопасная отмена уже созданных коммитов.

На прошлом занятии мы изучили git reset, который перемещает указатель ветки назад. Сегодня освоим другой подход: отменим изменения коммита, но сохраним сам коммит в истории.

Это особенно важно, когда изменения уже отправлены на общий сервер и историю нельзя просто переписывать.
1. Что такое git revert
Представь ситуацию:

Ты написал программу, сделал коммит, отправил его на сервер. Позже обнаружил, что этот коммит содержит ошибку.

Есть два пути:
1. Переместить ветку назад с помощью reset.
2. Создать новый коммит, который отменяет изменения предыдущего, с помощью revert.
Сегодня изучаем второй вариант.

git revert не удаляет старый коммит. Он создаёт новый коммит, который выполняет обратные изменения.

Например, история до отмены:
A --- B
      ↑
    master


Коммит B добавил какую-то функциональность.

Выполняем:
git revert B


Получаем:
A --- B --- C
            ↑
          master


- A — исходное состояние.
- B — коммит с изменением.
- C — новый коммит, отменяющий изменение B.
Обрати внимание: B остался в истории!
2. Как работает git revert
Допустим, файл до изменений содержал:
Hello


Затем ты добавил строку:
Hello
Git is awesome


И сохранил это в коммите B.

Теперь выполняешь:
git revert B


Git создаёт новый коммит, который удаляет добавленную строку.

Файл снова содержит:
Hello


Но история выглядит так:
A — Initial commit
B — Add Git is awesome
C — Revert "Add Git is awesome"


Git не делает вид, что B никогда не существовал. Он сохраняет всю последовательность событий.
3. Основная команда
git revert <commit-hash>


Например:
git revert 2a6d423


Можно отменить последний коммит:
git revert HEAD


Чтобы Git не открывал редактор для подтверждения сообщения коммита, можно использовать:
git revert --no-edit HEAD


Git автоматически создаст коммит с сообщением примерно такого вида:
Revert "Add new feature"


4. Почему revert безопаснее для общей истории
Представь, что у тебя есть команда из трёх разработчиков.

Все уже получили коммит B:
A --- B


Если ты сделаешь reset и отправишь изменённую историю принудительно, другим разработчикам придётся разбираться с переписанной историей и синхронизацией своих веток.

Если же ты сделаешь revert:
A --- B --- C


Все сохраняют одинаковую историю. Новый коммит C просто отменяет эффект B.

Поэтому revert обычно предпочтительнее для отмены уже опубликованных коммитов.

Это не значит, что reset плохой. Просто у команд разные задачи.
5. Reset vs Revert
Критерий	git reset	git revert
Перемещает ветку назад	Да	Нет
Создаёт новый коммит	Нет	Да
Сохраняет старый коммит в истории ветки	Может убрать из текущей истории	Да
Подходит для опубликованной истории	Обычно нежелателен	Да
Основное назначение	Перемещение указателя и изменение состояний	Отмена изменений коммита

Запомни:
- reset — переместить указатель истории.
- revert — добавить новый коммит с обратными изменениями.
6. Важные нюансы
Нюанс №1. Revert может вызвать конфликт.

Если после отменяемого коммита другие коммиты изменили те же строки, Git может не суметь автоматически выполнить обратные изменения.

Тогда нужно:
1. Исправить конфликт вручную.
2. Выполнить git add.
3. Выполнить git revert --continue.
Чтобы отказаться от операции:
git revert --abort


Нюанс №2. Revert не удаляет весь последующий прогресс.

Он отменяет конкретные изменения. Если после B был коммит D, который зависит от B, отмена B может привести к неожиданному поведению программы.

Нюанс №3. Revert коммита слияния — особый случай.

Для merge-коммитов нужно указать основную родительскую линию с помощью -m. Эту тему подробно изучим отдельно, когда понадобится.

7. Практика — создаём репозиторий git-day9
Работаем отдельно от предыдущих упражнений.
Шаг 1. Создаём репозиторий
cd D:\git-studying
mkdir git-day9
cd git-day9
git init


Проверь ветку:
git branch --show-current


Шаг 2. Создаём первый коммит A
"Hello" | Out-File -Encoding utf8 app.txt
git add app.txt
git commit -m "Initial commit"


Проверяем:
Get-Content app.txt
git log --oneline


Шаг 3. Создаём второй коммит B
Добавим новую строку:
Add-Content app.txt "Git is awesome"
git add app.txt
git commit -m "Add Git is awesome"


Проверяем:
Get-Content app.txt
git log --oneline


Теперь файл должен содержать:
Hello
Git is awesome


История:
B Add Git is awesome
A Initial commit


Шаг 4. Отменяем коммит B через revert
Выполни:
git revert --no-edit HEAD


Затем:
git log --oneline --decorate
Get-Content app.txt
git status


Ожидаемый результат:
C Revert "Add Git is awesome"
B Add Git is awesome
A Initial commit


А содержимое файла:
Hello


Цель упражнения
Ты должен увидеть, что:
- B сохранился в истории.
- C появился как новый коммит.
- Файл вернулся к содержимому первого коммита.
- Рабочая директория чистая.
8. Практика №2 — отменяем не последний коммит
Теперь сделаем ещё один коммит D:
Add-Content app.txt "Another feature"
git add app.txt
git commit -m "Add another feature"


Посмотри историю:
git log --oneline


Теперь попробуй отменить конкретный коммит B, а не последний D:
git revert <хеш-коммита-B>


Подставь настоящий хеш B из своего git log.

Затем проверь:
git log --oneline --decorate
Get-Content app.txt
git status


Вопрос: что произойдёт с изменением D? Сохранится ли оно?

Подумай, прежде чем выполнять.
9. Проверка понимания
Ответь без запуска команд:
1. Что делает git revert?
2. Удаляет ли он отменяемый коммит из истории?
3. Создаёт ли revert новый коммит?
4. Почему revert безопаснее для общей истории?
5. В чём главное отличие reset от revert?
6. Что произойдёт, если отменяемый коммит изменил файл, который после него тоже меняли?
7. Как отменить последний коммит с помощью revert?
8. Можно ли отменить конкретный старый коммит, не отменяя последний?

Задача сэнсэя: выполни обе практики и ответь на вопросы. Особое внимание удели второй практике — отмене не последнего коммита. Это важный навык для реальной разработки.

Когда проверим результаты, засчитаем День 9 и перейдём к внутренней модели Git — HEAD, branch, commit, parent, detached HEAD и хэшам.

Источник программы: твой учебный план, раздел «День 9 — Revert». plan(20261124-002215).md
 🥋












Чем длиннее становится этот разговор, тем выше вероятность, что ChatGPT упустит детали из предыдущих сообщений. Перейдите на платный план, чтобы ChatGPT мог учитывать больше контекста в каждом разговоре.


🥋 Git Mastery — День 10
Указатели и внутренняя модель Git
Сегодня переходим от простого использования Git к пониманию того, как Git устроен внутри.

Это важный день: после него reset, revert, merge, rebase и checkout станут гораздо понятнее. Ты начнёшь видеть не просто команды, а перемещение указателей и создание объектов.

По нашему плану сегодня изучаем:

HEAD

Ветки (Branch)

Коммиты (Commit) и родительские коммиты (Parent commit)

Detached HEAD

Как Git хранит историю

Почему коммит — это снимок, а не просто список изменений

SHA-хеши и уникальные идентификаторы коммитов

Практика: визуально исследуем перемещение HEAD. 
plan(20261124-002215).md

Часть 1. Три главных элемента Git
Представь, что история Git — это цепочка объектов, а ветки и HEAD — указатели, которые помогают ориентироваться в этой цепочке.

Создадим условную историю:

История коммитов
A

Первый коммит

B

Второй коммит

C

Третий коммит

master → C
HEAD → master
Ветки указывают на коммиты, а HEAD указывает на текущую ветку.
1. Commit — коммит
Коммит — это объект Git, который описывает сохранённое состояние проекта.

У коммита есть:

снимок состояния файлов проекта;

ссылка на родительский коммит (кроме первого коммита);

автор и коммитер;

дата;

сообщение;

уникальный идентификатор — хеш.

Например:

commit C
Parent: B
Message: Add new feature
Коммит C знает, что его родитель — B.

2. Branch — ветка
Ветка — это не отдельная копия проекта и не папка.

Ветка — это указатель на конкретный коммит.

Например:

master → C
feature → B
Это означает:

master указывает на коммит C;

feature указывает на коммит B.

Когда ты создаёшь новый коммит в текущей ветке, Git передвигает её указатель на новый коммит.

3. HEAD — текущая позиция
В обычном режиме HEAD указывает на текущую ветку.

HEAD → master → C
То есть:

сейчас ты находишься на ветке master;

master указывает на коммит C;

следовательно, текущая позиция — C.

Если переключиться на feature:

HEAD → feature → B

master → C
HEAD переместился, но сами коммиты не изменились.

Важный нюанс: HEAD обычно указывает на ветку, но в режиме Detached HEAD указывает непосредственно на коммит. Об этом чуть позже.

Часть 2. Parent commit — родительский коммит
Каждый обычный коммит хранит ссылку на своего родителя.

Например:

A ← B ← C ← D
Если мы находимся на D:

HEAD указывает на текущую ветку;

ветка указывает на D;

родитель D — C;

родитель C — B;

родитель B — A.

Это объясняет знакомую тебе запись:

HEAD~1

Она означает родительский коммит на один уровень назад.

А:

HEAD~2

означает родителя на два уровня назад.

Для обычной линейной истории:

Выражение

Коммит

HEAD

D

HEAD~1

C

HEAD~2

B

HEAD~3

A

Но у merge-коммита обычно два родителя. Поэтому для точного перемещения по родителям существуют и другие обозначения, например HEAD^1 и HEAD^2. Их подробно разберём при необходимости в теме истории.

Часть 3. Detached HEAD
Важная тема
Обычно у нас такая схема:

HEAD → master → C
Но представь, что ты выполнил:

git switch --detach HEAD~1

Теперь:

HEAD → B

master → C
Что произошло?

Git переключил тебя непосредственно на коммит B.

HEAD больше не указывает на ветку.

Ты находишься в состоянии Detached HEAD — «отсоединённый HEAD».

Можно ли в этом состоянии работать?

Да! Можно:

смотреть файлы;

запускать проект;

исследовать старую версию;

создавать коммиты.

Но есть нюанс: если создать коммит в Detached HEAD, ни одна обычная ветка автоматически не передвинется на него.

Если после этого переключиться на другую ветку, созданный коммит может стать труднодоступным, если не сохранить на него ссылку.

Чтобы сохранить работу, можно создать ветку:

git switch -c my-rescue-branch

Теперь новый коммит будет закреплён за веткой.

Часть 4. Как Git хранит историю
Git хранит не просто текстовый список изменений. Он использует объекты.

Упрощённо важны четыре типа:

Объект

Что содержит

Blob

Содержимое файла

Tree

Структуру каталогов и ссылки на файлы

Commit

Ссылку на снимок проекта, родителей и метаданные

Tag

Ссылку на объект, часто на коммит

Коммит ссылается на объект Tree, который описывает состояние проекта.

Например:

Commit C
   |
   v
  Tree
  /  \
Blob  Blob
file1 file2
Если файл не изменился между двумя коммитами, Git может повторно использовать тот же объект содержимого. Не обязательно создавать новую копию содержимого файла при каждом коммите.

Почему коммит — это снимок, а не просто список изменений?
Допустим:

Коммит A: app.txt содержит Hello.

Коммит B: app.txt содержит Hello Git.

Коммит C: app.txt содержит Hello Git!.

Каждый коммит описывает полное состояние проекта на соответствующий момент. Git может эффективно использовать общие неизменившиеся объекты, чтобы не хранить бессмысленные дубликаты.

Поэтому git show B может показать разницу с родителем B, но сам коммит содержит ссылку на снимок состояния.

Часть 5. SHA-хеш коммита
Ты уже видел идентификаторы вроде:

a532e1d
e20f345
8b05b54
Это сокращённые отображения хешей коммитов.

Git вычисляет идентификатор на основе содержимого объекта коммита. В него входят, в частности:

ссылка на Tree;

родительские коммиты;

автор и коммитер;

временные метки;

сообщение коммита.

Поэтому если меняется содержимое коммита или его родитель, идентификатор тоже меняется.

Например, два коммита с одинаковым сообщением и одинаковыми файлами всё равно могут иметь разные хеши, если отличаются метаданные или родители.

Git использует SHA-1 в традиционном формате объектов, а также поддерживает SHA-256 в соответствующих репозиториях. Не нужно сейчас заучивать криптографию — главное понять, что хеш идентифицирует объект.

Часть 6. Практика — исследуем Git изнутри
Сейчас всё проверим руками. Создадим отдельный репозиторий, чтобы не затронуть предыдущие упражнения.

Шаг 1. Создаём репозиторий и коммиты
В PowerShell:

cd D:\git-studying
mkdir git-day10
cd git-day10

git init

Создай первый файл:

"Version A" | Out-File app.txt -Encoding utf8
git add app.txt
git commit -m "Commit A"

Второй коммит:

"Version B" | Out-File app.txt -Encoding utf8
git add app.txt
git commit -m "Commit B"

Третий коммит:

"Version C" | Out-File app.txt -Encoding utf8
git add app.txt
git commit -m "Commit C"

Теперь посмотри историю:

git log --oneline --decorate --all --graph

Должно получиться примерно так:

* abc1234 (HEAD -> master) Commit C
* def5678 Commit B
* 123abcd Commit A
Хеши у тебя будут другие — это нормально.

Шаг 2. Создаём вторую ветку
Переместимся на один коммит назад и создадим ветку:

git switch -c feature HEAD~1

Посмотри историю:

git log --oneline --decorate --all --graph

Теперь схема будет примерно такой:

* C (master)
|
* B (HEAD -> feature)
|
* A
Обрати внимание: master остался на C, а feature указывает на B.

Шаг 3. Исследуем HEAD
Выполни:

git status
git branch
git symbolic-ref HEAD
git rev-parse HEAD
git rev-parse master
git rev-parse feature

Что показывают команды:

Команда

Назначение

git status

Текущее состояние и ветка

git branch

Локальные ветки

git symbolic-ref HEAD

На какую ветку указывает HEAD

git rev-parse HEAD

Полный хеш текущего коммита

git rev-parse master

Хеш коммита ветки master

git rev-parse feature

Хеш коммита ветки feature

Шаг 4. Входим в Detached HEAD
Выполни:

git switch --detach master

Теперь ты находишься непосредственно на коммите C, но не на ветке master.

Проверь:

git status
git symbolic-ref HEAD
git rev-parse HEAD

Команда git symbolic-ref HEAD в Detached HEAD завершится ошибкой — это ожидаемо: HEAD больше не является символической ссылкой на ветку.

Вернись в обычный режим:

git switch master

Проверь:

git status
git log --oneline --decorate --all --graph

Практическая цель
Ты должен увидеть, что:

master указывает на C;

feature указывает на B;

при переключении веток перемещается HEAD;

в Detached HEAD HEAD указывает непосредственно на коммит.

Часть 7. Проверка понимания
Попробуй ответить без терминала. Это не экзамен, а проверка того, насколько хорошо уложилась модель.

1. В чём разница между HEAD и master?

2. Если HEAD → master → C, а ты выполняешь git switch feature, что изменится: коммиты, ветки или HEAD?

3. Что означает HEAD~2, если история линейная и текущий коммит — D?

4. В чём опасность создания коммита в Detached HEAD, если после этого переключиться на другую ветку?

5. Если два коммита содержат одинаковые файлы и одинаковое сообщение, обязательно ли у них будут одинаковые хеши? Почему?

6. Что хранит объект Tree, а что — Blob?

7. Почему Git может повторно использовать содержимое неизменившегося файла в нескольких коммитах?

Финальное задание Дня 10
Когда закончишь практику, пришли мне:

Вывод git log --oneline --decorate --all --graph.

Вывод git symbolic-ref HEAD в обычном режиме.

Что произошло с этой командой в Detached HEAD.

Ответы на семь вопросов выше.

Я проверю результаты, объясню ошибки, если они будут, и проведу финальный экзамен.

Запомни главную мысль сегодняшнего занятия:

Git — это не просто набор команд для сохранения файлов. Это система объектов и указателей. Ветки указывают на коммиты, HEAD показывает текущую позицию, а история строится через связи между коммитами.

Вот эту модель мы будем использовать на следующих занятиях, особенно при изучении rebase. 🥋

🥋 Git Mastery — День 11
Git Rebase: перемещение коммитов и переписывание истории
Сегодня изучаем одну из важнейших и одновременно наиболее неправильно понимаемых команд Git — git rebase.

Ты уже умеешь работать с ветками, делать merge, разрешать конфликты и понимать, как устроены коммиты. Теперь разберём, как Git может перестроить историю так, будто твоя работа началась от другого коммита.

План занятия:
1. Что такое rebase.
2. Чем rebase отличается от merge.
3. Как Git технически выполняет rebase.
4. Почему после rebase меняются хеши.
5. Когда использовать rebase.
6. Когда rebase опасен.
7. Практика с двумя ветками.
8. Проверка понимания и финальное задание.
Часть 1. Зачем нужен rebase?
Представим ситуацию.

Ты работаешь над новой функцией в ветке feature, а в это время в master появляются новые коммиты.

Исходная история:
      C1---C2  feature
     /
A---B---D---E  master


Что здесь произошло?
- A — начальный коммит.
- B — общий коммит, от которого разошлись ветки.
- C1, C2 — твоя работа в feature.
- D, E — новые изменения в master.
Теперь ты хочешь включить изменения master в свою ветку feature.

Есть два основных способа:
- merge — объединить истории.
- rebase — перенести свои коммиты на новую основу.
Часть 2. Merge против Rebase
Вариант A. Используем merge
Если ты находишься в feature и выполняешь:
git merge master


Git объединяет две линии истории.

При обычном merge с расходящимися ветками получится:
      C1---C2------M  feature
     /             /
A---B---D---E-----/   master


M — merge-коммит.

Он имеет двух родителей:
- предыдущий коммит feature;
- вершину master.
История сохраняет факт того, что две ветки развивались параллельно, а затем были объединены.
Вариант B. Используем rebase
Теперь вместо merge выполним:
git rebase master


Git перестроит историю:
A---B---D---E---C1'---C2'  feature


Что произошло?
1. Git нашёл общий предок веток — B.
2. Определил коммиты твоей ветки после B: C1, C2.
3. Временно убрал их из текущей линии.
4. Переместил основание feature на E.
5. Повторно применил изменения C1 и C2 поверх E.
Обрати внимание на обозначения C1' и C2'.

Это уже новые коммиты, а не старые C1 и C2.
Главная разница
Merge
Сохраняет обе линии истории



Rebase
Перестраивает линию коммитов





Запомни:
- merge сохраняет исходные коммиты и при необходимости создаёт новый merge-коммит.
- rebase создаёт новые версии переносимых коммитов с новой основой.
Часть 3. Почему меняются хеши?
Это очень важный момент.

Допустим, у нас был коммит:
C1
Parent: B
Message: Add feature


После rebase он становится:
C1'
Parent: E
Message: Add feature


Содержимое изменения и сообщение могут остаться прежними, но родитель изменился.

А мы уже знаем: родитель входит в данные коммита, на основе которых вычисляется его SHA-хеш.

Поэтому:
C1 ≠ C1'


Даже если изменения файлов выглядят одинаково, это разные объекты Git с разными идентификаторами.

То же самое происходит с последующими коммитами: новый родитель первого переносимого коммита становится основой для второго, поэтому меняется и его хеш.

Важный вывод: rebase не просто передвигает указатель ветки. Он создаёт новые коммиты, повторно применяя изменения старых.
Часть 4. Когда использовать rebase?
Типичная ситуация:
- ты работаешь в своей локальной ветке feature;
- коллеги или другая работа продвинули master;
- ты хочешь обновить свою ветку перед Pull Request.
Тогда можно сделать:
git switch feature
git rebase master


После этого твоя работа будет основана на актуальной вершине master.

Это часто помогает получить более линейную историю.
Когда rebase опасен?
Главное правило:
Не переписывай общую историю без согласования
Представим:
1. Ты отправил ветку feature на общий сервер.
2. Коллега скачал её и начал строить свою работу на твоих коммитах.
3. Ты выполнил rebase и изменил хеши.
4. Теперь на сервере и у коллеги осталась старая история, а у тебя — новая.
Получается расхождение.

Может понадобиться принудительная отправка:
git push --force-with-lease


Но это отдельная операция с рисками. Она может заменить историю удалённой ветки. Сегодня мы её выполнять не будем.

Для общей опубликованной истории обычно безопаснее использовать merge или revert, если нужно сохранить прежние коммиты.

Практическое правило:
- Личная локальная ветка — rebase обычно подходит.
- Ветка, над которой уже работают другие, — сначала согласуй переписывание истории.
- Общая основная ветка — не делай rebase самовольно.
Часть 5. Практика — выполняем настоящий rebase
Создадим отдельный репозиторий:
cd D:\git-studying
mkdir git-day11
cd git-day11

git init


Шаг 1. Создаём начальный коммит A
"Version A" | Out-File app.txt -Encoding utf8

git add app.txt
git commit -m "Commit A"


Шаг 2. Создаём ветку feature
git switch -c feature


Добавляем свою работу:
"Feature change 1" | Out-File feature.txt -Encoding utf8

git add feature.txt
git commit -m "Feature commit 1"


Добавляем ещё один коммит:
"Feature change 2" | Out-File feature.txt -Append -Encoding utf8

git add feature.txt
git commit -m "Feature commit 2"


Теперь история:
git log --oneline --decorate --all --graph


Пример:
* C2 (HEAD -> feature) Feature commit 2
* C1 Feature commit 1
* A (master) Commit A


Шаг 3. Возвращаемся в master
git switch master


Создаём коммит, которого нет в feature:
"Master change" | Out-File master.txt -Encoding utf8

git add master.txt
git commit -m "Master commit B"


История теперь:
* B (HEAD -> master) Master commit B
| * C2 (feature) Feature commit 2
| * C1 Feature commit 1
|/
* A Commit A


У нас две ветки, которые разошлись после A.
Шаг 4. Запоминаем старые хеши
Выполни:
git rev-parse feature
git rev-parse feature~1


Скопируй оба хеша в заметки или временно сохрани в текстовый файл вне репозитория.

Это будут старые идентификаторы коммитов C2 и C1.
Шаг 5. Выполняем rebase
Переключись на feature:
git switch feature


Теперь:
git rebase master


Ожидаемый результат:
Successfully rebased and updated refs/heads/feature.


Шаг 6. Проверяем новую историю
git log --oneline --decorate --all --graph


Ожидаемая структура:
* C2' (HEAD -> feature) Feature commit 2
* C1' Feature commit 1
* B (master) Master commit B
* A Commit A


История стала линейной.
Шаг 7. Сравниваем старые и новые хеши
Выполни:
git rev-parse feature
git rev-parse feature~1


Сравни с хешами, которые записал до rebase.

Они должны отличаться.

Проверь также содержимое файлов:
Get-Content app.txt
Get-Content feature.txt
Get-Content master.txt


Все три файла должны присутствовать, а их содержимое — сохраниться.
Часть 6. Если во время rebase возникнет конфликт
Это нормальная ситуация: переносимый коммит может конфликтовать с новой основой.

Git сообщит о конфликте и остановит rebase.

Последовательность действий:
1. Открыть конфликтный файл.
2. Исправить конфликтные маркеры.
3. Сохранить итоговый вариант.
4. Добавить файл в индекс.
5. Продолжить rebase.
git add app.txt
git rebase --continue


Если передумал и хочешь вернуться к состоянию до rebase:
git rebase --abort


Если нужно пропустить текущий переносимый коммит:
git rebase --skip


Осторожно с --skip: он пропускает изменения текущего коммита. Используй его только если действительно хочешь их исключить.
Часть 7. Проверка понимания
Ответь своими словами:
1. В чём основное отличие merge от rebase?
2. Почему после rebase меняются хеши коммитов?
3. Если коммит после rebase содержит те же изменения файлов, является ли он тем же самым коммитом?
4. Почему опасно делать rebase ветки, которую уже скачали и используют коллеги?
5. Какая команда отменяет незавершённый rebase?
6. Какая команда продолжает rebase после разрешения конфликта?
7. Если ты находишься на feature и выполняешь git rebase master, какая ветка будет перестроена?
Финальное задание Дня 11
Когда закончишь, пришли:
- вывод git log --oneline --decorate --all --graph до rebase;
- старые хеши C1 и C2;
- вывод истории после rebase;
- новые хеши C1 и C2;
- содержимое трёх файлов;
- ответы на семь вопросов.
Я проверю и объясню каждый результат.

Главная мысль Дня 11:

merge объединяет истории, а rebase повторно применяет коммиты на новую основу, создавая новые коммиты с новыми хешами.

Сегодня твоя задача — не просто запомнить команду git rebase, а понять, почему Git переписывает историю и какую ответственность это накладывает на разработчика.

Вперёд, ученик! 🥋

🥋 Git Mastery — День 12
Interactive Rebase: редактирование истории коммитов
Сегодня научимся управлять историей Git более тонко. Обычный rebase переносит коммиты на новую основу, а Interactive Rebase позволяет изменять сами коммиты.

Представь: ты работал над задачей, сделал семь небольших коммитов, а перед Pull Request хочешь привести историю в порядок:
- объединить мелкие коммиты;
- исправить сообщения;
- убрать ненужные коммиты;
- изменить содержимое старого коммита;
- поменять порядок коммитов.
Именно для этого существует git rebase -i.

План занятия:
1. Что такое Interactive Rebase.
2. Как читать список коммитов.
3. Команды pick, reword, edit, squash, fixup, drop.
4. Как изменяются хеши.
5. Как разрешать конфликты.
6. Практика в отдельном репозитории.
7. Проверка понимания.
Часть 1. Что такое Interactive Rebase?
Команда:
git rebase -i HEAD~3


Открывает редактор со списком последних трёх коммитов, которые Git предлагает обработать.

Например, у тебя есть история:
D — Fix typo
C — Add validation
B — Add feature
A — Initial commit


Ты выполняешь:
git rebase -i HEAD~3


Git откроет примерно такой список:
pick abc1234 Add feature
pick def5678 Add validation
pick 9876543 Fix typo


Обрати внимание: коммиты расположены от старого к новому, хотя git log обычно показывает их от нового к старому.

Ты можешь изменить команды перед каждым коммитом.
Часть 2. Шесть основных команд
Это основа сегодняшнего занятия.
1. pick
Оставить

Использовать коммит без изменений.
pick abc1234 Add feature



2. reword
Переименовать

Сохранить изменения коммита, но изменить его сообщение.
reword abc1234 Add feature


Git откроет редактор сообщения коммита.

3. edit
Изменить

Остановиться на коммите, чтобы изменить его содержимое или сообщение.
edit abc1234 Add feature


Можно изменить файлы, выполнить git add, а затем:
git commit --amend
git rebase --continue



4. squash
Объединить

Объединить изменения текущего коммита с предыдущим и предложить отредактировать общее сообщение.
pick abc1234 Add feature
squash def5678 Add tests


Результат — один коммит вместо двух.

5. fixup
Объединить без сообщения

Объединить изменения с предыдущим коммитом, отбросив сообщение текущего.
pick abc1234 Add feature
fixup def5678 Fix typo


Итоговое сообщение останется Add feature.

6. drop
Удалить из истории

Удалить коммит из переписываемой истории.
drop abc1234 Temporary debug code


Изменения этого коммита не будут включены в итоговую историю, хотя последующие коммиты могут содержать те же изменения самостоятельно.


Squash против Fixup
Допустим, у нас:
A — Add feature
B — Add tests


С squash Git предложит сформировать общее сообщение, например:
Add feature with tests


С fixup итоговое сообщение будет просто:
Add feature


Запомни: squash сохраняет возможность объединить сообщения, fixup отбрасывает сообщение объединяемого коммита.
Часть 3. Почему меняются хеши?
Interactive Rebase переписывает историю.

Например, было:
A — B — C — D


Мы объединили C и D:
A — B — CD


Новый коммит CD получает новый хеш.

Но есть ещё один важный момент: если переписать B, то потомки B тоже обычно получат новые хеши, поскольку изменится их родительская цепочка.

Поэтому после Interactive Rebase нельзя считать старые SHA-хеши актуальными для переписанных коммитов.
Часть 4. Важные правила безопасности
Осторожно с переписыванием истории
Interactive Rebase может:
- удалить коммиты из текущей ветки;
- изменить их содержимое;
- объединить несколько коммитов в один;
- изменить хеши всех последующих коммитов.
Поэтому:
1. Не переписывай общую историю без согласования.
2. Перед сложным rebase можно создать резервную ветку.
3. Не закрывай редактор случайным образом, пока не понял, что происходит.
4. Если что-то пошло не так, часто можно использовать git rebase --abort.
5. Для восстановления уже завершённого неудачного rebase можно изучить git reflog.
Сегодня мы работаем только в локальном учебном репозитории.
Часть 5. Практика
Создаём отдельный репозиторий:
cd D:\git-studying
mkdir git-day12
cd git-day12

git init


Шаг 1. Создаём четыре коммита
Первый:
"Version A" | Out-File app.txt -Encoding utf8

git add app.txt
git commit -m "Initial commit"


Второй:
"Feature started" | Out-File feature.txt -Encoding utf8

git add feature.txt
git commit -m "Add feature"


Третий:
"Tests added" | Out-File tests.txt -Encoding utf8

git add tests.txt
git commit -m "Add tests"


Четвёртый:
"Typo fixed" | Out-File feature.txt -Append -Encoding utf8

git add feature.txt
git commit -m "Fix typo"


Посмотри историю:
git log --oneline --decorate


Ожидаемая структура:
D Fix typo
C Add tests
B Add feature
A Initial commit


Шаг 2. Объединяем два коммита через squash
Запусти:
git rebase -i HEAD~3


Откроется редактор.

Тебе нужно увидеть примерно следующее:
pick abc1234 Add feature
pick def5678 Add tests
pick 9876543 Fix typo


Измени второй и третий pick на squash:
pick abc1234 Add feature
squash def5678 Add tests
squash 9876543 Fix typo


Сохрани и закрой редактор.

Git предложит отредактировать итоговое сообщение. Можешь оставить:
Add feature with tests and typo fix


Сохрани и закрой редактор сообщения.

Если у тебя открылся Vim: нажми i для редактирования, затем Esc, введи :wq и нажми Enter. Если открылся другой редактор — используй его обычное сохранение и закрытие.
Шаг 3. Проверяем результат
git log --oneline --decorate


Ожидаемый результат:
NEW_HASH Add feature with tests and typo fix
OLD_HASH Initial commit


Вместо трёх отдельных коммитов теперь один.

Проверь файлы:
Get-Content app.txt
Get-Content feature.txt
Get-Content tests.txt


Все изменения должны остаться.
Шаг 4. Учимся менять сообщение — reword
Теперь создадим ещё два коммита:
"Documentation" | Out-File docs.txt -Encoding utf8

git add docs.txt
git commit -m "Add docs"

"More documentation" | Out-File docs.txt -Append -Encoding utf8

git add docs.txt
git commit -m "Update docs"


Посмотри историю:
git log --oneline


Запусти:
git rebase -i HEAD~2


В редакторе замени:
pick HASH Update docs


на:
reword HASH Update docs


Сохрани и закрой список.

Git откроет редактор сообщения. Замени его, например, на:
Improve documentation


Сохрани и закрой.

Проверь:
git log --oneline


Сообщение изменится, а хеш коммита — тоже.
Часть 6. Остальные команды — теория и короткие примеры
Пока не будем выполнять все варианты, но важно понимать их механику.
edit
Останавливает rebase на выбранном коммите.

Можно добавить файл или исправить существующий:
git add .
git commit --amend
git rebase --continue


fixup
В списке:
pick HASH Add feature
fixup HASH Fix typo


Второй коммит сольётся с первым, а его сообщение будет отброшено.
drop
В списке:
pick HASH Add feature
drop HASH Temporary debug code


Второй коммит будет исключён из новой истории.

Важный нюанс: если более поздние коммиты зависят от изменений удалённого коммита, результат может быть не таким, как ты ожидаешь. Иногда возникнут конфликты, иногда изменения сохранятся через последующие коммиты.
Часть 7. Проверка понимания
Ответь своими словами:
1. Что делает git rebase -i?
2. Чем squash отличается от fixup?
3. Что делает reword?
4. Чем edit отличается от reword?
5. Что делает drop?
6. Почему после объединения коммитов меняются хеши?
7. Почему опасно использовать Interactive Rebase в общей ветке?
8. Как отменить незавершённый Interactive Rebase?
Финальное задание Дня 12
Когда закончишь практику, пришли:
1. Историю до squash.
2. Содержимое списка Interactive Rebase, который ты редактировал.
3. Историю после squash.
4. Историю до и после reword.
5. Ответы на восемь вопросов.
Я проверю каждый этап и проведу финальный экзамен.

Главная мысль Дня 12:

git rebase -i позволяет редактировать историю коммитов: объединять, переименовывать, изменять и исключать их.

Ты уже научился создавать историю. Теперь учишься делать её чистой и понятной для других разработчиков.

Вперёд, ученик! 🥋


🥋 Git Mastery — День 13
Cherry-pick: перенос отдельных коммитов между ветками
Сегодня изучаем команду git cherry-pick.

Представь ситуацию:

У тебя есть две ветки:
- master — основная разработка;
- feature — разработка новой функции.
В feature ты сделал три коммита, но один из них содержит исправление бага, которое срочно нужно перенести в master.

Не хочется объединять всю ветку через merge. Не хочется и перестраивать историю через rebase.

Что делать?

Использовать cherry-pick — выбрать конкретный коммит и применить его изменения в текущей ветке.

Сегодня изучим:
1. Что делает cherry-pick.
2. Как он работает внутри.
3. Отличие от merge и rebase.
4. Как переносить несколько коммитов.
5. Как разрешать конфликты.
6. Практика.
7. Финальный экзамен.
Часть 1. Что такое Cherry-pick?
Допустим, история выглядит так:
              C1---C2---C3  feature
             /
A---B---D---E             master


Ветка feature содержит три коммита:
- C1 — Add feature;
- C2 — Fix critical bug;
- C3 — Update documentation.
Но нам нужен только C2.

Переключаемся на master:
git switch master


Выполняем:
git cherry-pick <hash-C2>


После этого история будет выглядеть примерно так:
              C1---C2---C3  feature
             /
A---B---D---E---C2'        master


Обрати внимание: появился новый коммит C2'.

Это не тот же самый коммит C2. Git создал новый коммит с изменениями, взятыми из C2, но с другим родителем.
Главное
cherry-pick:
- берёт изменения выбранного коммита;
- применяет их к текущей ветке;
- создаёт новый коммит;
- не перемещает исходный коммит;
- не объединяет целиком ветки.
Часть 2. Как работает cherry-pick внутри?
Вспомним устройство Git из Дня 10.

У каждого обычного коммита есть:
- снимок проекта;
- родитель;
- сообщение;
- автор и коммитер;
- SHA-хеш.
Допустим, есть:
A---B---C  feature
     \
      D---E  master


Мы хотим перенести C в master.

Git берёт изменения, которые коммит C внёс относительно своего родителя B, и пытается применить их к текущему состоянию E.

Если всё получилось:
A---B---C  feature
     \
      D---E---C'  master


Почему новый хеш?

Потому что родитель C' — это E, а не B.

Следовательно, C и C' — разные объекты Git.
Часть 3. Cherry-pick против Merge и Rebase
Это три разных инструмента для разных задач.
Merge
graphite.dev


Объединяет истории веток. При необходимости создаёт merge-коммит.

Rebase
medium.com


Переносит последовательность коммитов на новую основу, создавая новые коммиты.

Cherry-pick
docs.vultr.com


Переносит изменения выбранного коммита в текущую ветку.

Команда	Что переносит
merge	Историю другой ветки
rebase	Последовательность коммитов
cherry-pick	Отдельный выбранный коммит или несколько выбранных коммитов
Пример выбора:
- Нужно объединить всю работу ветки — merge.
- Нужно перестроить свою историю — rebase.
- Нужно забрать только одно исправление — cherry-pick.
Часть 4. Основные команды Cherry-pick
1. Перенос одного коммита
git cherry-pick abc1234


Применяет изменения коммита abc1234 к текущей ветке.
2. Перенос нескольких коммитов
git cherry-pick abc1234 def5678


Применит указанные коммиты в указанном порядке.
3. Перенос диапазона
git cherry-pick A..C


Перенесёт коммиты после A и до C включительно, если C является достижимым потомком A.

То есть в диапазоне A..C сам A не включается.
4. Перенос без автоматического создания коммита
git cherry-pick --no-commit abc1234


Применит изменения в Working Directory и Staging Area, но не создаст коммит автоматически.

Ты сможешь проверить изменения и сам выполнить:
git commit -m "Apply selected fix"


Часть 5. Конфликты при Cherry-pick
Как и merge или rebase, cherry-pick может вызвать конфликт.

Например, Git сообщает:
error: could not apply abc1234... Fix bug


Сначала проверяем:
git status


Затем:
1. Исправляем конфликтный файл.
2. Сохраняем его.
3. Добавляем исправленный файл в индекс.
4. Продолжаем операцию.
git add app.txt
git cherry-pick --continue


Другие команды:
git cherry-pick --abort


Отменяет текущую операцию cherry-pick.
git cherry-pick --skip


Пропускает текущий коммит при последовательном cherry-pick.

Не путай --skip и --continue: первое пропускает изменения текущего коммита, второе продолжает применение после разрешения конфликта.
Часть 6. Практика — переносим отдельный коммит
Создадим отдельный репозиторий:
cd D:\git-studying
mkdir git-day13
cd git-day13

git init


Шаг 1. Создаём начальный коммит A
"Version A" | Out-File app.txt -Encoding utf8

git add app.txt
git commit -m "Initial commit"


Шаг 2. Создаём ветку feature
git switch -c feature


Добавляем первую функцию:
"Feature 1" | Out-File feature1.txt -Encoding utf8

git add feature1.txt
git commit -m "Add feature 1"


Добавляем исправление бага:
"Bug fixed" | Out-File bugfix.txt -Encoding utf8

git add bugfix.txt
git commit -m "Fix critical bug"


Добавляем ещё одну функцию:
"Feature 2" | Out-File feature2.txt -Encoding utf8

git add feature2.txt
git commit -m "Add feature 2"


Посмотри историю:
git log --oneline --decorate --all --graph


Ожидаемая структура:
* C3 (HEAD -> feature) Add feature 2
* C2 Fix critical bug
* C1 Add feature 1
* A (master) Initial commit


Шаг 3. Запоминаем хеш исправления
Выполни:
git rev-parse HEAD~1


Это хеш коммита Fix critical bug.

Сохрани его — он понадобится дальше.
Шаг 4. Переключаемся на master
git switch master


Проверь историю:
git log --oneline --decorate --all --graph


В master пока только начальный коммит A.
Шаг 5. Выполняем cherry-pick
Подставь сохранённый хеш:
git cherry-pick <hash>


Например, если хеш был abc1234:
git cherry-pick abc1234


Git должен создать новый коммит с изменениями исправления бага.
Шаг 6. Проверяем историю
git log --oneline --decorate --all --graph


Ожидаемая структура:
* C3 (feature) Add feature 2
* C2 Fix critical bug
* C1 Add feature 1
| 
| * C2' (HEAD -> master) Fix critical bug
|/
* A Initial commit


Хеш C2' должен отличаться от исходного C2.
Шаг 7. Проверяем содержимое
Get-ChildItem
Get-Content bugfix.txt


В master должен присутствовать bugfix.txt, но файлов feature1.txt и feature2.txt там быть не должно.

Вот это и есть основная цель упражнения: забрать одно изменение, не перенося всю работу ветки.
Часть 7. Дополнительная практика — несколько коммитов
Теперь попробуй перенести сразу два коммита.

Находясь в master, выполни:
git cherry-pick <hash-C1> <hash-C3>


Но обрати внимание: C3 добавляет feature2.txt и не зависит от C1. Поэтому такой перенос допустим.

Проверь историю:
git log --oneline --decorate --all --graph


Теперь в master должны присутствовать:
- исправление бага;
- Feature 1;
- Feature 2.
При этом исходная ветка feature останется на прежнем месте.

Если не хочешь выполнять дополнительное упражнение, его можно оставить как задачу на самостоятельное закрепление.
Часть 8. Проверка понимания
Ответь своими словами:
1. Что делает git cherry-pick?
2. Почему после cherry-pick появляется новый хеш?
3. Перемещается ли исходный коммит из feature в master?
4. Чем cherry-pick отличается от merge?
5. Если ты находишься на master и выполняешь git cherry-pick abc1234, в какой ветке появится новый коммит?
6. Что делает git cherry-pick --continue?
7. Что делает git cherry-pick --abort?
8. В чём разница между git cherry-pick --no-commit и обычным cherry-pick?
Финальное задание Дня 13
Когда закончишь, пришли:
1. Историю до cherry-pick.
2. Хеш исходного коммита Fix critical bug.
3. Историю после cherry-pick.
4. Хеш нового коммита.
5. Список файлов в master.
6. Ответы на восемь вопросов.
Я проверю практику и теорию, затем проведём финальный экзамен.

Главная мысль Дня 13:

git cherry-pick позволяет перенести конкретное изменение из одного коммита в текущую ветку, не объединяя всю историю.

Ты уже освоил перенос целых последовательностей через rebase. Теперь учишься выбирать только нужные изменения.

Вперёд, ученик! 🥋