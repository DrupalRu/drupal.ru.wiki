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
После развёртки вы не увидите логотипа и дефолтного аватара пользователя. В будущем это будет исправлено, а пока, для абсолютного соответствия локальной версии продакшену, необходимо скачать два файла:
* http://drupal.ru/sites/default/files/default-avatar.png
* http://drupal.ru/sites/default/files/logo_2.svg

и положить их в свою локальную папку `sites/default/files`.