### Настройка

В файле `profiles/drupalru/themes/druru/gulpfile.js` меняем параметр `proxy: 'http://drupalru.lndo.site'` на адрес установленной локальной копии сайта.

### Использование

В корне сайта:

`cd profiles/drupalru/themes/druru`  
`npm install` — установка зависимостей

Далее:  
`gulp` — компиляция стилей  
или  
`gulp dev` — компиляция, постоянное слежение за измененными less-файлами с автокомпиляцией и обновлением окна браузера

В результате в каталоге css будут созданы файлы style.css и style.css.map.