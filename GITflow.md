# **Создание функциональной ветки** 🆕

Начало создания новой функции:

```bash
git checkout master
git checkout -b feature/(название ветки)
```

Окончание создания новой функции:

```bash
git checkout master
git merge feature/(название ветки)
```

---

# **Создание ветки исправления** 🔧

## **Создание ветки исправления от develop**

Создания блока исправлений:

```bash
git checkout master
git checkout -b fix/(название ветки)
```

Завершение блока исправлений:

```bash
git checkout master
git merge fix/(название ветки)
git branch -D fix/(название ветки)
```

## **Создание ветки исправления от master**

Создания блока исправлений:

```bash
git checkout master
git checkout -b hotfix/(название ветки)
```

Завершение блока исправлений:

```bash
git checkout master
git merge hotfix/(название ветки)
```