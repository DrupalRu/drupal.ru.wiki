# Требования к окружению 
_Необходима версия PHP 5.2 или выше._
_Установленные и доступные к вызову: git, drush_

# Пошаговая инструкция

## 1. Делаем форк 
  Для этого переходим на DrupalRu/drupal.ru и жмем кнопку  “Fork”

## 2. Делаем бранч для issue. Например: issue-62
  Для этого нажимаем dropdown [branch: master] и выбираем “stage”. Это необходимо для того, чтоб было минимум конфликта с уже принятыми PR. Так как мы принимаем PR на STAGE репозиторий.
  После этого опять выбираем [branch: stage] и в поле поиска вводим название нашего бранча, например “issue-62”
  появится текст: 
```
Create branch: issue-111
from ‘stage’
```
  Жмем на него.

## 3. Разворачиваем копию сайта на основе репозитория.

  Для этого шага вам надо:
  * GITHUB URL - URL вашего форка. Например: https://github.com/DrupalRu/drupal.ru
  * Branch name - имя созданного вами бранча. Если вы не делали форк, а используете https://github.com/DrupalRu/drupal.ru - пишите stage
  * DOCROOT - путь к папке где будет лежать корень друпал сайта, к которому вы будете обращаться через веб. В моем случае это /home/dev/domains/dev.drupal.ru/
  * MySQL хост. Для моего хостинга это localhost
  * MySQL пользователь. Для моего хостинга это dev_main
  * MySQL база данных. Для моего хостинга это dev_main
  * MySQL пароль. Для моего хостинга это SaKXv7889
  * Имя домена,например : dev.drupal.ru

  Так же надо будет предоставить
  * Имя главного пользователя. Можно admin
  * Имейл для главного пользователя
  * Пароль для главного пользователя

Скачиваем в любую директорию скрипт:

`https://raw.githubusercontent.com/DrupalRu/drupal.ru/stage/scripts/install.drupalru.php`

и запускаем его:
```
u12726@krypton2 ~ $ php install.drupalru.php
This is install script to create dev environment for drupal.ru  code
Provide url to your drupal.ru fork.
Example:https://github.com/Gormartsen/drupal.ru
: https://github.com/Gormartsen/drupal.ru
Branch name: stage
DOCROOT: /home/dev/domains/dev.drupal.ru/
MySQL Host: localhost
MySQL User: dev_main
MySQL DB: dev_main
MySQL Password: SaKXv7889
Domain: dev.drupal.ru
Drupal User name: dev
Drupal User email: dev@dev.drupal.ru
Drupal User Password: dev
```
 Готовый результат разворачивания можно посмотреть тут: http://dev.drupal.ru


# Известные баги:

 * настройки bueditor нужно вручную загружать из файла: data/Drupal.ru.bueditor.txt через SITENAME:/admin/config/content/bueditor/import После добавления, надо назначить импортную версию как версия по умолчанию.

# Что дальше.
После того, как вы развернули дев версию, вы можете начинать делать изменения в своем репозитории. Как только получите нужный результат и готовы внести вклад в основной код drupal.ru - вам надо сделать PR через интерфейс github на бранч drupalru/stage. Пожалуйста не посылайте PR на master. Все PR проверяются на STAGE бранче, перед запуском в продакшн.