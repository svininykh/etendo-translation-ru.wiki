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

# Конфигурация
1. Для сборки и развертывания экземпляра Etendo Core необходимо настроить переменные конфигурации, а для этого нужно создать копию файла `gradle.properties.template`.
```bash
cp gradle.properties.template gradle.properties
```
2. Вы можете отредактировать файл `gradle.properties`, обновив переменные в нём или использовать значения по-умолчанию.
```bash
nano gradle.properties
```
3. Запускаем создание конфигурационных файлов.
```bash
./gradlew setup
```
Иногда перед запускам этой команды требуется задать значение переменной `$JAVA_HOME`
```bash
export JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64
```

4. Запускаем создание первоначальной базы данных и сборку исходного кода.
```bash
./gradlew install
```
5. Размещаем Etendo в Tomcat:
```bash
./gradlew smartbuild
```
Эта команда разместит содержимое папки `webContent` в `tomcat/webapps`, а для этого может потребуется задать значение переменной `$CATALINA_HOME`.
```bash
export CATALINA_HOME=/opt/apache-tomcat-9.0.91
```

6. По итогу, запуcrftv Tomcat и открываем [https://localhost:8080/etendo]
7. По-умолчанию при первоначальной установки для подключения логин `admin` и пароль `admin`

![Etendo Login Screen](https://github.com/svininykh/etendo-translation-ru/blob/165159451701bce572a41de412b090ff656310ef/img/Etendo_ERP_Login_Screen.png)



