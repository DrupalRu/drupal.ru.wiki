# Требования к хостингу
_Необходима версия PHP 5.2 или выше._
_Установленные и доступные к вызову: git, drush, wget_
_SSH доступ._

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

## 3. Клонируем код на хостинг.
  Для этого нам нужен SSH доступ на хостинг.
  Заходим по SSH и в удобном для вас месте создаем папку github:

```
mkdir github
cd github
```
  после этого можно клонировать вашу копию репозитория. ССылку для клонирования вы можете найти на странице вашего fork-а
```
git clone https://github.com/Gormartsen/drupal.ru.git
```
  переходим в директорию drupal.ru и сменяем бранч на ваш новый бранч (в моем случае issue-62):
```
cd drupal.ru
git checkout issue-62
```

## 4. Разворачиваем копию сайта на основе репозитория.

  Для этого шага вам надо:
  * GITHUB DIR - путь к содержимому репозитория. В моем случае это: /home/u12726/github/drupal.ru/
  * DOCROOT - путь к папке где будет лежать корень друпал сайта, к которому вы будете обращаться через веб. В моем случае это /home/u12726/domains/u12726.krypton2.vps-private.net/
  * MySQL хост. Для моего хостинга это localhost
  * MySQL пользователь. Для моего хостинга это u12726_main
  * MySQL база данных. Для моего хостинга это u12726_main
  * MySQL пароль. Для моего хостинга это SaKXv7889
  * Имя домена, для моего хостинга: u12726.krypton2.vps-private.net

  Так же надо будет предоставить
  * Имя главного пользователя. Можно admin
  * Имейл для главного пользователя
  * Пароль для главного пользователя

Запускаем скрипт инстала и вводим нужные значения:
```
u12726@krypton2 ~/github/drupal.ru $ php scripts/install.drupalru.php
This is install script to create dev environment for drupal.ru  code
GITHUB DIR: /home/u12726/github/drupal.ru/
DOCROOT: /home/u12726/domains/u12726.krypton2.vps-private.net/
MySQL Host: localhost
MySQL User: u12726_main
MySQL DB: u12726_main
MySQL Password: 5uHSaKXv
Domain: u12726.krypton2.vps-private.net
Drupal User name: admin
Drupal User email: gor@me.com
Drupal User Password: JHNJKnjt5
```
 Готовый результат разворачивания можно посмотреть тут: http://u12726.krypton2.vps-private.net/


# Известные баги:

 * настройки navbar сейчас не импортируются нормально. Нужно вручную пересохранить  fixed-top и “show xx time”
 * блоки пока что не выставляются как на оригинальном сайте. Будет отдельная доработка в этом направлении.
 * настройки bueditor нужно вручную загружать из файла: data/Drupal.ru.bueditor.txt через SITENAME:/admin/config/content/bueditor/import После добавления, надо назначить импортную версию как версия по умолчанию.

# Что дальше.
После того, как вы развернули дев версию, вы можете начинать делать изменения в своем репозитории. Как только получите нужный результат и готовы внести вклад в основной код drupal.ru - вам надо сделать PR через интерфейс github на бранч drupalru/stage. Пожалуйста не посылайте PR на master. Все PR проверяются на STAGE бранче, перед запуском в продакшн.

![Drupal.ru logo](https://raw.githubusercontent.com/DrupalRu/drupal.ru-logo/master/logos/blue_logo.png)