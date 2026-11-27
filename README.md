Интернет-магазин свечей ручной работы.

## Технологии
- Node.js + Express
- Supabase 
- HTML, tailwind.css, JavaScript
- Docker
- GitHub Actions

## Функционал
- Каталог свечей с фильтрами по аромату, воску и цене
- Карточка товара с описанием
- Корзина и оформление заказа
- Регистрация и вход
- Личный кабинет с историей заказов
- Избранное

# Деплой AromaHome

## Схема архитектуры
[Браузер] -> (HTTPS 443) -> [Nginx] -> (HTTP 3000) -> [Node.js App] -> [Supabase (Cloud)]

## Таблица сервисов
| Сервис | Технология | Внутренний порт | Продакшен-сервер |
| :--- | :--- | :--- | :--- |
| app | Node.js (Express) | 3000 | node (server/index.js) |
| nginx | Nginx | 80, 443 | Nginx |

## Переменные окружения и секреты
- `DATABASE_URL` — строка подключения к Supabase (секрет)
- Сертификаты в папке `certs/` (секрет)

## Команды для запуска и остановки
- Запуск: `docker compose up --build -d`
- Остановка: `docker compose down`
- Просмотр логов: `docker compose logs -f`

## Скриншоты
![docker compose ps](deploy/screenshots/ps.png)
![Сайт с замочком](deploy/screenshots/site.png)
![Network API](deploy/creenshots/network.png)
![Docker Desktop](deploy/screenshots/docker.png)

## Список ошибок и способы их устранения
В ходе выполнения работы критических ошибок при запуске Docker Compose не возникло. 
Были устранены следующие нюансы на этапе подготовки:
1. Конфликт портов: старые контейнеры с прошлых практических занятий занимали порт 3000. Решение: удалены через Docker Desktop.
2. Отсутствие mkcert в PATH: после установки потребовался перезапуск терминала для применения изменений.

## Что нужно изменить для реального сервера?
1. Арендовать сервер (VPS).
2. Зарегистрировать реальный домен (например, `aromahome.ru`).
3. Получить настоящий SSL-сертификат через Let's Encrypt.
4. Настроить GitHub Actions для автоматического деплоя (CD).

## Аудит веб-приложения AromaHome (SEO, аналитика, Lighthouse, Core Web Vitals)

Аудит выполнен для проекта `AromaHome` в локальном продакшен-окружении (`https://aromahome.localhost`, Docker Compose с сервисами `app` и `nginx`) в режиме инкогнито на устройстве **Desktop**[cite: 16, 20, 41]. Скриншоты размещены в каталоге `deploy/screenshots/`.

![Состояние сервисов Docker Compose](deploy/screenshots/docker.png)
![Проверка сетевых запросов в Network](deploy/screenshots/network.png)

### 1. Список проверенных страниц и режим проверки

| Страница | Тип страницы | Как проверялась | Категории Lighthouse |
| :--- | :--- | :--- | :--- |
| `index.html` (`/`) | Публичная, есть в `sitemap.xml` | Окно инкогнито, замеры «до» и «после» | Все 4 (Performance, Accessibility, Best Practices, SEO) |
| `catalog.html` (`/catalog.html`) | Публичная, есть в `sitemap.xml` | Окно инкогнито, замеры «до» и «после» + живые метрики (`Performance`) | Все 4 |
| `about.html` (`/about.html`) | Публичная, есть в `sitemap.xml` | Окно инкогнито, замеры «до» и «после» | Все 4 |
| `delivery.html` (`/delivery.html`) | Публичная, есть в `sitemap.xml` | Окно инкогнито, замеры «до» и «после» | Все 4 |
| `contacts.html` (`/contacts.html`) | Публичная, есть в `sitemap.xml` | Окно инкогнито, замеры «до» и «после» | Все 4 |
| `product.html?id=1` | Публичная страница товара | Окно инкогнито, замеры «до» и «после» | Все 4 |
| `login.html`, `cart.html`, `account.html` | Служебные / приватные (`noindex` / закрытые от индексации) | Окно инкогнито (без личных данных пользователей на скриншотах) | Без категории SEO[cite: 16, 20, 41] |

---

### 2. Результаты Lighthouse («ДО» и «ПОСЛЕ»)

| Страница | Performance («ПОСЛЕ») | Accessibility («ПОСЛЕ») | Best Practices («ПОСЛЕ») | SEO («ПОСЛЕ») | Скриншот «ДО» | Скриншот «ПОСЛЕ» |
| :--- | :---: | :---: | :---: | :---: | :--- | :--- |
| `index.html` | 91 | 100 | 96 | 66 | `![index до](deploy/screenshots/indexbefore.jpg)` | `![index после](deploy/screenshots/indexafter.jpg)` |
| `catalog.html` | 92 | 100 | 96 | 66 | `![catalog до](deploy/screenshots/catalogbefore.jpg)` | `![catalog после](deploy/screenshots/catalogafter.jpg)` |
| `about.html` | 98 | 100 | 96 | 66 | `![about до](deploy/screenshots/aboutbefore.jpg)` | `![about после](deploy/screenshots/aboutafter.jpg)` |
| `delivery.html` | 100 | 100 | 96 | 63 | `![delivery до](deploy/screenshots/deliverybefore.jpg)` | `![delivery после](deploy/screenshots/deliveryafter.jpg)` |
| `contacts.html` | 99 | 100 | 96 | 66 | `![contacts до](deploy/screenshots/contactsbefore.jpg)` | `![contacts после](deploy/screenshots/contactsafter.jpg)` |
| `product.html?id=1` | 98 | 100 | 96 | 66 | `![product до](deploy/screenshots/product1before.jpg)` | `![product после](deploy/screenshots/product1after.jpg)`[cite: 2, 3, 4, 5, 6, 7, 41] |

---

### 3. Сравнение «ДО» и «ПОСЛЕ»

* **Целостность шаблонов и сборка стилей:** восстановлены полные HTML-файлы `index.html`, `cart.html` и `account.html`, пересобран `public/css/output.css` через `npm run build:css`, сервисы перезапущены в Docker Compose[cite: 4, 41].
* **Доступность (`Accessibility`):** достигнуто значение **100** на всех проверенных страницах за счёт контрастности, подписей элементов управления, семантической разметки и структуры заголовков[cite: 2, 3, 4, 5, 6, 7].
* **Производительность (`Performance`):** удержана в зелёной зоне (**91–100**) на всех шести страницах[cite: 2, 3, 4, 5, 6, 7].

---

### 4. Живые метрики Core Web Vitals и раздел Interactions (`Performance`)

Замер выполнен на странице `catalog.html` в окне инкогнито на вкладке **Performance** (`Local metrics`) после перезагрузки и работы с фильтрами, ползунком цены и сортировкой[cite: 38, 41]:

| Метрика | Значение | Оценка | Комментарий |
| :--- | :---: | :---: | :--- |
| **LCP** (Largest Contentful Paint) | 0.64 s | Хорошо | Быстрая отрисовка ключевого элемента (`img.w-full.h-full.object-cover`) |
| **CLS** (Cumulative Layout Shift) | 0.00 | Хорошо | Сдвигов макета во время загрузки не зафиксировано |
| **INP** (Interaction to Next Paint) | 48 ms | Хорошо | Самое долгое взаимодействие — работа с ползунком цены (`input#price-range-input`)[cite: 30, 38] |

В списке **Interactions** зафиксированы отклики на действия пользователя (`pointer` по фильтрам, ползунку цены и сортировке в диапазоне `8–48 ms`)[cite: 38].

![Живые метрики и Interactions](deploy/screenshots/localmetrics.jpg)

---

### 5. Ручные проверки

| Проверка | Страница / ресурс | Результат | Комментарий |
| :--- | :--- | :---: | :--- |
| Атрибут `lang` у `<html>` | Основные HTML-страницы | Есть | Указан `lang="ru"` |
| Теги `<title>` и `<meta name="description">` | Публичные страницы | Есть | Настроены заголовки и описания; SEO Lighthouse (63–66) указывает на зоны улучшения |
| Директива `noindex` | `login.html`, `cart.html`, `account.html` | Есть | Служебные и приватные страницы закрыты от индексации |
| Файл `robots.txt` | `/robots.txt` | Есть | Доступен по корню сайта, содержит директивы и ссылку на `sitemap.xml` |
| Файл `sitemap.xml` | `/sitemap.xml` | Есть | Доступен по корню сайта, перечисляет публичные страницы |
| Навигация с клавиатуры (`Tab`) | Главная и основные страницы | Проверено | Фокус последовательно проходит по интерактивным элементам |
| Мобильная адаптивность (`Ctrl+Shift+M`) | Все страницы | Частично / требует доработки | Вёрстка ориентирована на десктоп; адаптация под узкие экраны вынесена в нерешённые задачи[cite: 16, 20, 33, 34, 35, 36] |

---

### 6. Сравнение с сайтом-аналогом в PageSpeed Insights

Для сравнения выбран сайт тематики ароматов и свечей **`https://aromateplo.ru/`** (`pagespeed.web.dev`)[cite: 37, 39, 40]:

* **Полевые данные (CrUX):** отсутствуют («Нет данных») для анализируемого URL[cite: 39, 40].
* **Компьютер (Desktop Lighthouse):** Performance — **80**, Accessibility — **83**, Best Practices — **96**, SEO — **100**; FCP — **0,6 сек.**, LCP — **2,3 сек.**[cite: 39].
* **Мобильные устройства (Mobile Lighthouse):** Performance — **59**, Accessibility — **87**, Best Practices — **96**, SEO — **100**; FCP — **2,2 сек.**, LCP — **11,5 сек.**[cite: 40].

| Показатель | `AromaHome` (Desktop, локальный прод) | `aromateplo.ru` (Desktop, PSI) | `aromateplo.ru` (Mobile, PSI) |
| :--- | :---: | :---: | :---: |
| **Performance** | 91–100 | 80 | 59 |
| **Accessibility** | 100 | 83 | 87 |
| **Best Practices** | 96 | 96 | 96 |
| **SEO** | 63–66 | 100 | 100 |
| **LCP (в живых метриках / PSI)** | 0.64 s (`catalog.html`) | 2,3 сек. | 11,5 сек.[cite: 2, 3, 4, 5, 6, 7, 38, 39, 40] |

![Сравнение в PageSpeed Insights — 1](deploy/screenshots/compare1.jpg)
![Сравнение в PageSpeed Insights — 2](deploy/screenshots/compare2.jpg)
![Скриншот PageSpeed Insights](deploy/screenshots/ps.png)
![Скриншот сайта-аналога](deploy/screenshots/site.png)[cite: 41]

**Выводы по сравнению:**
1. По доступности (`Accessibility` **100** против **83** на десктопе) и производительности в десктопном режиме (`91–100` против `80`) наш проект показывает более высокие оценки за счёт чистой разметки и отсутствия тяжёлых сторонних виджетов/попапов[cite: 2, 3, 4, 5, 6, 7, 39].
2. У сайта-аналога на мобильных устройствах LCP достигает **11,5 сек.** (Performance **59**), что отражает влияние крупного контента и эмуляции мобильной сети[cite: 40].
3. Поисковая оптимизация (`SEO` **100** у аналога против **63–66** у `AromaHome`) и адаптивная мобильная вёрстка остаются сильными сторонами сайта-аналога и точками роста для нашего проекта[cite: 2, 3, 4, 5, 6, 7, 39, 40].

---

### 7. Найденные проблемы, приоритеты и оставшиеся задачи

| Приоритет | Проблема | Страница / область | Влияние | Сложность | Статус / способ исправления |
| :---: | :--- | :--- | :---: | :---: | :--- |
| 1 | Обрыв HTML-файлов и рассинхрон собранного CSS | `index.html`, `cart.html`, `account.html`, `output.css` | Высокое | Средняя | **Исправлено:** восстановлены HTML-файлы, пересобран Tailwind CSS, перезапущены контейнеры[cite: 4, 41] |
| 2 | Доступность и базовые SEO-файлы | Все страницы, `robots.txt`, `sitemap.xml` | Высокое | Низкая | **Исправлено:** добавлены `robots.txt`, `sitemap.xml`, `noindex`, `aria`-атрибуты и контраст[cite: 13] |
| 3 | Невысокая оценка SEO в Lighthouse (63–66) | Все публичные страницы | Среднее | Низкая | **Осталось:** расширить метаописания и проверить рекомендации Lighthouse по SEO[cite: 2, 3, 4, 5, 6, 7, 16] |
| 4 | Отсутствие полноценной мобильной адаптивности | Все страницы | Высокое | Высокая | **Осталось:** проект не публикуется в сеть; адаптация под узкие экраны вынесена в дальнейшее развитие[cite: 13, 16, 36] |