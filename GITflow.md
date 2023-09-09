# **Создание функциональной ветки** 🆕

Начало создания новой функции:

```bash
git checkout develop
git checkout -b feature/(название ветки)
```

Окончание создания новой функции:

```bash
git checkout develop
git merge feature/(название ветки)
```

---

# Создание ветки выпуска  📤

Создание релиза:

```bash
git checkout develop
git checkout -b release/(версия релиза)
```

Завершение релиза:

```bash
git checkout master
git merge release/(версия релиза)
```

---

# **Создание ветки исправления** 🔧

## **Создание ветки исправления от develop**

Создания блока исправлений:

```bash
git checkout master
git checkout -b fix/(название ветки)
```

Завершение  блока исправлений:

```bash
git checkout master
git merge fix/(название ветки)
git checkout develop
git merge fix/(название ветки)
git branch -D fix/(название ветки)
```

## **Создание ветки исправления от master**

Создания блока исправлений:

```bash
git checkout master
git checkout -b hotfix/(название ветки)
```

Завершение  блока исправлений:
```bash
git checkout master
git merge hotfix/(название ветки)
git checkout develop
git merge hotfix/(название ветки)
```