# Политика конфиденциальности NetCheck

**Дата вступления в силу: [ЗАПОЛНИТЕ ДАТУ ПЕРЕД ПУБЛИКАЦИЕЙ]**

Этот документ должен быть размещён по публичной ссылке (URL) — она указывается
при подаче приложения во все магазины (Google Play, RuStore, AppGallery,
Galaxy Store, GetApps и другие). Как разместить — см. `README.md`, раздел
"Куда положить политику конфиденциальности".

---

## Коротко

NetCheck не требует регистрации и не собирает персональные данные на
серверах разработчика. Вся история тестов и настройки хранятся **только на
вашем устройстве**, в зашифрованном виде. Приложение показывает рекламу
(баннеры и полноэкранные объявления) через сервис Yandex Mobile Ads —
подробности ниже. Собственной аналитики и покупок внутри приложения нет.

## 1. Кто мы

Разработчик приложения NetCheck: **[УКАЖИТЕ ВАШЕ ИМЯ / НАЗВАНИЕ ИП ИЛИ
ОРГАНИЗАЦИИ]**.
Контакт для вопросов о конфиденциальности: **[УКАЖИТЕ EMAIL]**.

## 2. Какие данные обрабатывает приложение

### 2.1. Данные, которые НЕ собираются
NetCheck не запрашивает регистрацию и не привязывает данные к личности
пользователя. У приложения нет собственного сервера-бэкенда, на который
что-либо отправлялось бы. Приложение не использует средства аналитики
(Google Analytics, Firebase Analytics и т.п.) — единственный сторонний SDK
в приложении — рекламный, описан в п. 2.6.

### 2.2. Результаты теста скорости (хранятся локально, в зашифрованном виде)
Результаты каждого теста (скорость загрузки/отдачи, пинг, джиттер, потери
пакетов, оценка качества, тип сети — Wi-Fi/моб. сеть) сохраняются **только
в локальной базе данных на вашем устройстве**, полностью зашифрованной
(AES-256, SQLCipher) — сам файл базы данных на диске представляет собой
непрозрачные зашифрованные байты. Ключ шифрования создаётся случайно на
вашем устройстве при первой установке и хранится в защищённом системном
хранилище ключей Android (Keystore), недоступном даже при прямом доступе к
файлам приложения. Данные никогда не передаются разработчику или третьим
лицам и не покидают устройство. Их можно удалить в любой момент кнопкой
«Очистить» на вкладке «История» или полным удалением приложения.

### 2.3. Настройки приложения
Выбранная тема оформления и акцентный цвет также хранятся локально в
зашифрованном виде (AES-256/GCM, ключ — в Android Keystore) и не передаются
никуда.

### 2.4. Сетевой трафик во время теста скорости
Чтобы измерить реальную скорость интернета, приложение отправляет и
принимает тестовые данные напрямую с вашего устройства на публичную
инфраструктуру **speed.cloudflare.com** (сервис компании Cloudflare, Inc.),
по защищённому соединению HTTPS. Это тот же принцип, на котором работают
независимые сервисы измерения скорости. Разработчик NetCheck не
перехватывает, не логирует и не хранит этот трафик — соединение идёт
напрямую между устройством пользователя и серверами Cloudflare. Обработка
данных на стороне Cloudflare регулируется их собственной политикой
конфиденциальности: https://www.cloudflare.com/privacypolicy/

### 2.5. Геолокация / имя Wi-Fi сети
На экране «Сеть» приложение может показать имя (SSID) текущей Wi-Fi сети.
Из-за требований самой операционной системы Android для этого нужно
разрешение:
- на Android 13 и новее — специальное разрешение **«Устройства поблизости»
  (NEARBY_WIFI_DEVICES)**, которое технически НЕ связано с геолокацией;
- на Android 12 и старее — разрешение **«Геолокация»
  (ACCESS_FINE_LOCATION)**, единственный способ получить SSID на этих
  версиях ОС.

**Важно: NetCheck не запрашивает, не определяет, не сохраняет и не передаёт
координаты устройства.** Разрешение используется исключительно для того,
чтобы прочитать текстовое имя сети и отобразить его на экране. Разрешение
запрашивается не при первом запуске, а только когда пользователь сам
открывает вкладку «Сеть» и нажимает кнопку «Разрешить»; без этого
разрешения все остальные функции приложения (в том числе тест скорости)
работают в полном объёме.

### 2.6. Реклама (Yandex Mobile Ads)
Приложение показывает рекламу через SDK **Yandex Mobile Ads** (Рекламная
сеть Яндекса): небольшой баннер внизу каждого экрана и, изредка,
полноэкранное объявление при активном взаимодействии с приложением
(переключение между разделами или повторный запуск теста скорости —
реклама показывается не хаотично, а по предсказуемому счётчику действий).
Баннер всегда занимает собственное, заранее отведённое место на экране и
не перекрывает кнопки или текст приложения.

Для показа и подбора рекламы этот SDK может использовать **рекламный
идентификатор устройства (Advertising ID)** — обезличенный идентификатор,
который можно в любой момент сбросить или ограничить в настройках Android
(Настройки → Google/Конфиденциальность → Реклама). NetCheck не связывает
этот идентификатор с именем, email или другими персональными данными —
такими данными приложение просто не располагает. Обработка данных на
стороне рекламного SDK регулируется политикой конфиденциальности Яндекса:
https://yandex.ru/legal/confidential/

## 3. Разрешения приложения и зачем они нужны

| Разрешение | Зачем нужно |
|---|---|
| INTERNET | Отправка тестовых запросов для измерения скорости и загрузка рекламы |
| ACCESS_NETWORK_STATE | Определить, подключены ли вы к сети, и её тип (Wi-Fi/моб.) |
| ACCESS_WIFI_STATE | Прочитать технические параметры Wi-Fi (скорость канала, частота, уровень сигнала) |
| NEARBY_WIFI_DEVICES (Android 13+) / ACCESS_FINE_LOCATION (Android ≤12) | Только чтобы показать имя (SSID) текущей Wi-Fi сети; координаты не используются |
| Рекламный идентификатор (AD_ID) | Добавляется автоматически SDK Yandex Mobile Ads для показа и персонализации рекламы |

Приложению не требуются разрешения на камеру, микрофон, контакты, SMS,
телефон, хранилище фото/видео и другие подобные.

## 4. Передача данных третьим лицам

Разработчик NetCheck не продаёт, не передаёт и не публикует какие-либо
данные пользователей самостоятельно. Взаимодействие с внешними сторонами
ограничено: (а) прямым сетевым запросом с устройства пользователя к
публичной инфраструктуре Cloudflare для целей самого теста скорости (см.
п. 2.4), и (б) обработкой рекламного идентификатора устройства сервисом
Yandex Mobile Ads для показа рекламы (см. п. 2.6).

## 5. Дети

Приложение не предназначено специально для детей. Поскольку приложение
показывает рекламу, важно учитывать её отдельно: реклама в приложении не
таргетируется на детскую аудиторию, и приложение не заявлено как
предназначенное для детей.

## 6. Хранение и удаление данных

Все данные приложения (история тестов, настройки) хранятся локально в
песочнице приложения на устройстве Android и автоматически удаляются при
удалении приложения. Также историю можно очистить вручную в любой момент.
Рекламный идентификатор устройства управляется на уровне самой ОС Android
(можно сбросить или ограничить в настройках телефона в любой момент).

## 7. Изменения политики

Мы можем обновлять эту политику при изменении функциональности приложения.
Актуальная версия всегда доступна по указанной при публикации ссылке.

## 8. Связь с нами

По вопросам, связанным с данной политикой или обработкой данных, пишите на
**[УКАЖИТЕ EMAIL]**.

---
---

# Privacy Policy (English)

**Effective date: [FILL IN BEFORE PUBLISHING]**

## Summary

NetCheck requires no account and does not collect personal data on the
developer's servers. All test history and settings are stored **only on
your device**, in encrypted form. The app displays ads (banners and
occasional full-screen ads) via the Yandex Mobile Ads service — details
below. There is no in-app analytics or in-app purchases.

## 1. Data we do NOT collect

NetCheck does not require sign-up and does not tie any data to your
identity. The app has no backend server of its own to send data to, and
does not integrate analytics tools (no Google Analytics, Firebase
Analytics, etc.) — the only third-party SDK in the app is the advertising
SDK described in section 2.6.

## 2. Speed test results (stored locally, encrypted)

Each test result (download/upload speed, ping, jitter, packet loss, quality
score, network type) is saved **only in a local, fully encrypted database on
your device** (AES-256, SQLCipher) — the database file on disk is opaque
encrypted bytes. The encryption key is generated randomly on your device at
first install and stored in Android's protected system Keystore, inaccessible
even with direct access to the app's files. Data is never transmitted to the
developer or any third party. You can delete it anytime via the "Clear"
button on the History tab, or by uninstalling the app.

## 3. App preferences

Selected theme and accent color are also stored locally in encrypted form
(AES-256/GCM, key in Android Keystore) and never transmitted anywhere.

## 4. Network traffic during a speed test

To measure real internet throughput, the app sends and receives test data
directly from your device to the public **speed.cloudflare.com**
infrastructure (operated by Cloudflare, Inc.) over HTTPS — the same approach
used by independent speed-test tools. The developer does not intercept, log,
or store this traffic; the connection is directly between your device and
Cloudflare's servers. Cloudflare's own privacy policy applies to their side
of that connection: https://www.cloudflare.com/privacypolicy/

## 5. Location / Wi-Fi network name

The "Network" screen can display the name (SSID) of your current Wi-Fi
network. Due to Android OS requirements, this needs a permission:
- Android 13+: the **Nearby Wi-Fi Devices** permission (NEARBY_WIFI_DEVICES),
  which is technically unrelated to location;
- Android 12 and below: the **Precise Location** permission
  (ACCESS_FINE_LOCATION), the only way to obtain the SSID on these OS
  versions.

**NetCheck does not request, determine, store, or transmit your device's
coordinates.** The permission is used solely to read the network's text name
for display. It is requested only when you open the "Network" tab and tap
"Allow" — not on first launch — and every other feature of the app,
including the speed test, works fully without it.

## 6. Advertising (Yandex Mobile Ads)

The app displays ads via the **Yandex Mobile Ads** SDK (Yandex Advertising
Network): a small banner at the bottom of each screen, and occasionally a
full-screen ad tied to active use of the app (switching between sections or
restarting the speed test — ads are shown on a predictable action counter,
not randomly). The banner always occupies its own reserved space on screen
and never covers app buttons or text.

To select and serve ads, this SDK may use your device's **Advertising ID**
— a resettable, non-personal identifier you can reset or limit anytime in
Android settings (Settings → Google/Privacy → Ads). NetCheck does not link
this identifier to a name, email, or other personal data — the app simply
does not have such data. Data handling on the ad SDK's side is governed by
Yandex's own privacy policy: https://yandex.com/legal/confidential/

## 7. Permissions and their purpose

| Permission | Purpose |
|---|---|
| INTERNET | Send test requests to measure speed, and load ads |
| ACCESS_NETWORK_STATE | Detect connection presence/type (Wi-Fi/mobile) |
| ACCESS_WIFI_STATE | Read Wi-Fi technical parameters (link speed, frequency, signal) |
| NEARBY_WIFI_DEVICES (Android 13+) / ACCESS_FINE_LOCATION (Android ≤12) | Only to display current Wi-Fi SSID; coordinates are never used |
| Advertising ID (AD_ID) | Added automatically by the Yandex Mobile Ads SDK to show and personalize ads |

## 8. Third-party sharing

The developer does not sell, share, or publish any user data directly.
External interaction is limited to: (a) a direct network request from the
user's device to Cloudflare's public infrastructure for the speed test
itself (see section 4), and (b) processing of the device's advertising
identifier by Yandex Mobile Ads to serve ads (see section 6).

## 9. Children

The app is not directed at children. Because the app displays ads, note
that ads are not targeted at children, and the app is not declared as
"designed for children."

## 10. Data retention and deletion

All app data (test history, settings) is stored locally in the app's sandbox
on the Android device and is automatically deleted when the app is
uninstalled. History can also be cleared manually at any time. The device
advertising identifier is managed at the Android OS level and can be reset
or limited anytime in phone settings.

## 11. Changes to this policy

We may update this policy as app functionality changes. The current version
is always available at the URL provided in the store listing.

## 12. Contact

For questions about this policy or data handling, contact:
**[FILL IN YOUR EMAIL]**.
