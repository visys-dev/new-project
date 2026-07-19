# new-project

Навчальний Git-репозиторій для завдання `PROM-42164`.

## Мета

Створити публічний GitHub-репозиторій, окрему гілку `development`, додати інструкцію до `README.md`, закомітити зміни та об’єднати їх із гілкою `main`.

## 1. Створення каталогу проєкту

```bash
mkdir new-project
cd new-project
```

## 2. Ініціалізація Git-репозиторію

```bash
git init -b main
```

Перевірка поточної гілки:

```bash
git branch --show-current
```

Очікуваний результат:

```text
main
```

## 3. Створення README.md

```bash
echo "# new-project" > README.md
```

## 4. Підготовка файлу до коміту

```bash
git add README.md
git status
```

## 5. Створення початкового коміту

```bash
git commit -m "init"
```

## 6. Авторизація в GitHub CLI

```bash
gh auth login
```

Перевірка авторизації:

```bash
gh auth status
```

## 7. Створення публічного репозиторію GitHub

```bash
gh repo create new-project --public --source=. --remote=origin --push
```

Команда:

* створює публічний репозиторій `new-project`;
* додає віддалений репозиторій `origin`;
* відправляє гілку `main` на GitHub.

Перевірка:

```bash
git remote -v
git status
```

## 8. Створення гілки development

```bash
git switch -c development
```

Перевірка:

```bash
git branch
```

Активна гілка позначається символом `*`.

Очікуваний результат:

```text
* development
  main
```

## 9. Внесення змін у README.md

Після редагування файлу потрібно підготувати його до коміту:

```bash
git add README.md
```

Перевірити підготовлені зміни:

```bash
git status
git diff --cached
```

## 10. Створення Smart Commit

```bash
git commit -m "PROM-42164 #comment Added step-by-step Git repository instructions"
```

У повідомленні коміту:

* `PROM-42164` — номер завдання Jira;
* `#comment` — команда Jira Smart Commit;
* наступний текст — коментар до завдання.

## 11. Відправлення development на GitHub

```bash
git push -u origin development
```

Параметр `-u` встановлює зв’язок між локальною гілкою `development` і віддаленою гілкою `origin/development`.

## 12. Об’єднання development із main

Перейти до гілки `main`:

```bash
git switch main
```

Оновити локальну гілку:

```bash
git pull origin main
```

Об’єднати зміни з `development`:

```bash
git merge --no-ff development -m "Merge development into main"
```

Відправити результат на GitHub:

```bash
git push origin main
```

## 13. Фінальна перевірка

```bash
git status
git branch -a
git log --oneline --graph --decorate --all
```

Очікуваний стан:

```text
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean
```

## 14. Отримання посилання на README.md

```bash
gh repo view --json url --jq '.url + "/blob/main/README.md"'
```

Отримане посилання потрібно додати до Jira Ticket `PROM-42164` як результат виконання завдання.
