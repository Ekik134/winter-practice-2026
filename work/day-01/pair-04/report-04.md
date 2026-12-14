# Зимняя академия · 4 курс · День 01 · Пара 04

**Результат проверки**  
Подтверждено в Realtime

**Репозиторий сайта на GitHub**  
https://github.com/Ekik134/a4-analytics-lab-ekik

**Production URL**  
https://a4-analytics-lab-ekik.vercel.app/

**Ссылка Telegram с метками**  
https://a4-analytics-lab-ekik.vercel.app/?utm_source=telegram&utm_medium=social&utm_campaign=winter_post

**Ссылка VK с метками**  
https://a4-analytics-lab-ekik.vercel.app/?utm_source=vk&utm_medium=social&utm_campaign=winter_post

**Проверка трёх файлов и ID**  
Home - путь: 
https://a4-analytics-lab-ekik.vercel.app/index.html, tid: G-EC6LB3TSF8, en: page_view, статус: 204 No Content
Abount - путь: 
https://a4-analytics-lab-ekik.vercel.app/about.html, tid: G-EC6LB3TSF8, en: page_view, статус: 204 No Content
Contacts - путь: 
https://a4-analytics-lab-ekik.vercel.app/contacts.html, tid: G-EC6LB3TSF8, en: page_view, статус: 204 No Content

**Что увидели в Realtime? Какие подтверждения отсутствуют?**  
В realtime: 2 (чуть позже 3) сеанса, переходы по страницам сайта. page_view не отображается адекватно, почему-то отображается просто общей ссылкой на сайт.

**Что показала проверка? Если нашли ошибку, как изменился результат после исправления?**  
Проверка показала, что переходы некорректно записываются, т.к почему-то не распознаётся page_view как отдельный параметр. Попробовала вставить строчку     gtag('config', 'G-EC6LB3TSF8'); (у меня почему-то гугл аналитика сама строку не вставляла), но это вообще ни на что не повлияло....
