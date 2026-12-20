# LR6
Лабораторная работа №6 — **Система контроля версий**

**Выполнил:** 4514 Рогозин К.Д.  
**Репозиторий:** https://github.com/hiter34/LR6  
**Ветка с отчётом:** `report`

---

## Ход выполнения работы

### 1. Исходный репозиторий и создание Fork (пп. 1–2)
Изучен исходный репозиторий `https://github.com/Kurtyanik/LR6/`, выполнена его копия (**Fork**) в личный аккаунт GitHub со всеми ветками (`master` и `branch1`).

![Исходный репозиторий](screenshots/01_origins.png)
![Страница репозитория](screenshots/02_repo_page.png)
![Создание Fork](screenshots/03_forking_repo.png)
![Личный профиль и форк](screenshots/04_my_page.png)

### 2. Настройка Git и клонирование репозитория (пп. 3–5)
Найдена noreply-почта GitHub, создана локальная папка проекта, выполнено клонирование собственного форка и локальная настройка `user.name` (`4514 Рогозин К.Д.`) и `user.email`.

![Поиск email в GitHub](screenshots/05_looking_for_email.png)
![Создание папки проекта](screenshots/06_creating_folder.png)
![Клонирование репозитория](screenshots/07_cloning_repo.png)

### 3. Добавление файла через веб-интерфейс GitHub и `git pull` (п. 6)
Через интерфейс GitHub создан файл `from_github.txt`, после чего изменения подтянуты в локальный репозиторий командой `git pull`.

![Создание файла на GitHub](screenshots/08_creating_file.png)
![Обновлённый репозиторий на GitHub](screenshots/09_forked_repo_page.png)
![Подтягивание изменений через git pull](screenshots/10_pulling_from_repo.png)

### 4. Слияние `branch1` в `master` и разрешение конфликта (пп. 7–10)
Просмотрены ветки и история коммитов, выполнена попытка слияния `branch1` в `master`, которая привела к конфликту в файле `mergefile.txt`. Конфликт разрешён с помощью визуального редактора слияния в **CLion**, слияние завершено коммитом, локальная ветка `branch1` удалена.

![Попытка слияния и конфликт](screenshots/11_merge_attempt.png)
![Содержимое конфликтного файла](screenshots/12_reading_file.png)
![Подготовка к разрешению конфликта в CLion](screenshots/13_resolve_prep.png)
![Окно разрешения конфликта](screenshots/14_resolving_commit.png)
![Процесс слияния ревизий](screenshots/15_resolve_proceeding.png)
![Завершение разрешения конфликта](screenshots/16_resolve_finishing.png)
![Завершение merge-коммита](screenshots/17_merging.png)
![Результат слияния в истории](screenshots/20_merge_result.png)

### 5. Серия коммитов и откат коммита (пп. 11–12)
Создан файл `notes.txt`, последовательно выполнены 3 коммита с осмысленными комментариями. Затем последний коммит с нежелательной строкой откачен с помощью **`Revert Commit` (`git revert`)**.

![Создание файла notes.txt](screenshots/21_creating_notes.png)
![Первый коммит в notes.txt](screenshots/22_commiting_1line.png)
![Второй коммит в notes.txt](screenshots/23_commiting_2line.png)
![Третий коммит в notes.txt](screenshots/24_commiting_3line.png)
![Откат третьего коммита и граф истории](screenshots/25_reverting_3line.png)

### 6. Создание ветки для отчёта (п. 13)
Создана отдельная ветка `report` для размещения скриншотов и отчёта в `README.md`.

![Создание ветки report](screenshots/26_creating_branch.png)

---

## Лог выполненных команд (без результатов)

```text
git clone https://github.com/hiter34/LR6.git .
git config user.name "4514 Рогозин К.Д."
git config user.email "68299210+hiter34@users.noreply.github.com"
git branch -a
git pull
git checkout branch1
git log master
git log branch1
git log --oneline --graph --decorate --all
git checkout master
git show
git merge branch1
type mergefile.txt
git status
git log --oneline --graph -n 5
git commit -m "Merge branch1 into master and resolve conflict in mergefile.txt"
git branch -d branch1
git add notes.txt
git commit -m "Add first line to notes.txt"
git commit -m "Add second line to notes.txt"
git commit -m "Add temporary line to revert in notes.txt"
git revert --no-edit HEAD
git checkout -b report
git log --all --date=short --pretty=format:"%h %ad %an %s"
git add screenshots
git commit -m "Add screenshots for report"
git add README.md
git commit -m "Add report draft to README.md"
git commit -m "Add command log and formatted git history to README.md"
git push origin master
git push -u origin report
```

---

## История операций (сокращённый хэш, дата, автор, комментарий)

Команда:
```text
git log --all --date=short --pretty=format:"%h %ad %an %s"
```

Результат (до финальных коммитов оформления отчёта):
```text
9dfdbc4 2026-12-20 4514 Рогозин К.Д. Revert "Add temporary line to revert in notes.txt"
1ddba46 2026-12-20 4514 Рогозин К.Д. Add temporary line to revert in notes.txt
18365f8 2026-12-20 4514 Рогозин К.Д. Add second line to notes.txt
8cca006 2026-12-20 4514 Рогозин К.Д. Add first line to notes.txt
a727450 2026-12-20 4514 Рогозин К.Д. Merge branch1 into master and resolve conflict in mergefile.txt
6b317ed 2026-12-20 Kirill Rogozin Create from_github.txt
921f53b 2020-11-21 Kurtyanik Обновление информации
0f9f50d 2020-11-21 Kurtyanik Заполнил файл
c08a654 2020-11-21 Kurtyanik Файл создан пустым
3c6e913 2020-11-21 Kurtyanik Initial commit
```