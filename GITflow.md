# **Создание функциональной ветки** 🆕

Начало создания новой функции:

```bash
git checkout master
git checkout -b feature/(название-в-kebab-case)
```

Окончание создания новой функции:

```bash
git checkout master
git merge feature/(название-в-kebab-case)
```

# **Создание ветки исправления** 🔧

## **Создание ветки исправления от master**

Создания блока исправлений:

```bash
git checkout master
git checkout -b fix/(название-в-kebab-case)
```

Завершение блока исправлений:

```bash
git checkout master
git merge fix/(название-в-kebab-case)
git branch -D fix/(название-в-kebab-case)
```

## Формат комитов

В качестве style guide мы используем [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/)

### [Правила Pull Requests](https://github.com/Sirius-pro-dev/Sirius-X/wiki/Pull-Request-Rules)