## Коротко
* Сделать форк
* Скачать код
`git clone git@github.com:<your username>/drupal.ru.git`
* Скачать дамп и залить его в свою базу
`http://drupal.ru/sites/default/files/drupalru-dump.sql.gz`

## Настройка локального окружения _Alpha_

Для упрощённого развёртывания и синхронизации баз в последующем, можно настроить локальное окружение используя скрипт.
### Необходимый софт
* drush 7+

***
**Не используйте этот скрипт если нет чёткого понимания его работы!!!**
***
```sh
REPO="git@github.com:mbaev/drupal.ru.git"
SITE_PARENT="/var/www"
DB_NAME="drupal_loc"
DB_USER="root"
DB_PASS="111"

#---- Processing ----#
SITE="$SITE_PARENT/dru.loc"

git clone "$REPO" "$SITE"

printf "<?php
\$aliases['loc'] = array(
  'root' => '$SITE',
  'uri' => 'dru.loc',
);
" >> ~/.drush/dru.aliases.drushrc.php

mkdir "$SITE/sites/local"

printf "<?php
\$databases = array(
  'default' => array(
    'default' => array(
      'database' => '$DB_NAME',
      'username' => '$DB_USER',
      'password' => '$DB_PASS',
      'host'     => 'localhost',
      'port'     => '',
      'driver'   => 'mysql',
      'prefix'   => '',
    ),
  ),
);
\$conf['temp_path'] = sys_get_temp_dir();
" >> $SITE/sites/local/settings.php"

printf "<?php
\$sites['dru.loc'] = 'local';
" >> $SITE/sites/local.sites.php

sh "$SITE/profiles/drupalru/scripts/sync/sync-db.sh @dru.loc"
```