## Добавить новый язык в справочник

1. После входа в систему выбрать профиль системного администратора на главном экране.
![Выбор профиля System Admin](https://github.com/svininykh/etendo-translation-ru/blob/165159451701bce572a41de412b090ff656310ef/img/Etendo_ERP_Select_System_Admin.png)
2. В роли системного администратора выбрать в справочнике вкладку списка доступных языков.
![Список языков](https://github.com/svininykh/etendo-translation-ru/blob/165159451701bce572a41de412b090ff656310ef/img/Etendo_ERP_Language.png)
3. Создать новый язык, обязательно указав, что этот язык будет системным.
![Создание нового языка](https://github.com/svininykh/etendo-translation-ru/blob/3733d2e5d6b878c2aa48d7f2de5c23d9eac961be/img/Etendo_ERP_Create_New_Language.png)
4. Сохранить язык и запустить процесс его проверки в словаре метаданных приложения.
![Проверка языка](https://github.com/svininykh/etendo-translation-ru/blob/3733d2e5d6b878c2aa48d7f2de5c23d9eac961be/img/Etendo_ERP_Verify_Languages.png)
5. Успешно выполненный процесс верификации создаст новые записи для этого языка в базе данных приложения.
![Новый язык создан](https://github.com/svininykh/etendo-translation-ru/blob/3733d2e5d6b878c2aa48d7f2de5c23d9eac961be/img/Etendo_ERP_New_Language_Created.png)

## Импортировать перевод

1. Предварительно скачаем файлы с переводом и скопируем их в созданную заранее папку `attachments`.
```
./etendo_core/
  |-attachments
    |-lang
      |-ru_KZ
```
2. Переходим в раздел импорта и экспорта переводов.
![Меню процесса иморта и экспорта](https://github.com/svininykh/etendo-translation-ru/blob/3733d2e5d6b878c2aa48d7f2de5c23d9eac961be/img/Etendo_ERP_Menu_Import_Export.png)
3. Выбираем созданный заранее новый язык.
![Выбор языка](https://github.com/svininykh/etendo-translation-ru/blob/3733d2e5d6b878c2aa48d7f2de5c23d9eac961be/img/Etendo_ERP_Import_Select.png)
4. Запускаем процесс импортирования файлов перевода в приложение и ожидаем его успешного завершения.
![Импорт выполнен](https://github.com/svininykh/etendo-translation-ru/blob/3733d2e5d6b878c2aa48d7f2de5c23d9eac961be/img/Etendo_ERP_Import_Completed.png)
5. Выходим из приложения.
![Выход](https://github.com/svininykh/etendo-translation-ru/blob/3733d2e5d6b878c2aa48d7f2de5c23d9eac961be/img/Etendo_ERP_Logout.png)
6. Войдя вновь в приложение появится возможность выбрать новый язык.
![Выбор языка](https://github.com/svininykh/etendo-translation-ru/blob/3733d2e5d6b878c2aa48d7f2de5c23d9eac961be/img/Etendo_ERP_Select_Language.png)