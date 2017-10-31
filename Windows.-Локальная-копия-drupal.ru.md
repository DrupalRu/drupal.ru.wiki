* Делаем форк репозитория (сверху справа под иконкой профиля "Fork")
* Клонируем свой новый репозиторий
`git clone git@github.com:<your username>/drupal.ru.git`
* Качаем дамп отсюда
`http://drupal.ru/sites/default/files/drupalru-dump.sql.gz`
и заливаем его в свою базу любыми привычными способами

Авторизация под админом: 
* Login: `admin`
* Password: `111`


# Проблемы
1) При развёртывании сайта на OpenServer не будут прогружаться css и js, это связано с [временным каталогом](https://github.com/DrupalRu/drupal.ru/issues/770). В качестве решения нужно авторизоваться, зайти на страницу `admin/config/media/file-system`, стереть значение у "Временный каталог" и нажать кнопку "Сохранить"<br/>
ИЛИ<br/>
можно прописать в settings.php<br/>
`$conf['file_temporary_path'] = '/путь/к/tmp';`<br/>
`например $conf['file_temporary_path'] = 'c:/openserver/userdata/temp/';`

2) После развёртки вы не увидите логотипа и дефолтного аватара пользователя. В будущем это будет исправлено, а пока, для абсолютного соответствия локальной версии продакшену, необходимо скачать два файла:
* http://drupal.ru/sites/default/files/default-avatar.png
* http://drupal.ru/sites/default/files/logo_2.svg

и положить их в свою локальную папку `sites/default/files`.