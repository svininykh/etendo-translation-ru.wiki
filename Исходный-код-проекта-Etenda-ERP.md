# Получить базовый исходный код

Репозитарий проекта на GitHub

https://github.com/etendosoftware/etendo_core

## Клон репозитария

Получить самую свежую версию исходного кода проекта можно из официального репозитария проекта.

Для получения конкретной версии кода использую теги для релизов:
```bash
git clone --branch <tag_name> --single-branch --depth 1 <repository_url>
```
Пример:
```bash
git clone --branch 26.2.8 --single-branch --depth 1 https://github.com/etendosoftware/etendo_core.git
```

Переходим в рабочую папку проекта
```bash
$ cd etendo_core
```

## Конфигурация
1. Для сборки и развертывания экземпляра Etendo Core необходимо настроить переменные конфигурации, а для этого нужно создать копию файла `gradle.properties.template`.
```bash
cp gradle.properties.template gradle.properties
```
2. Вы можете отредактировать файл `gradle.properties`, обновив переменные в нём или использовать значения по-умолчанию.
```bas
nano gradle.properties
```



