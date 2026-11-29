# Privacy Policy — Avi

**Effective Date:** November 29, 2026  
**Application:** Avi (`com.projectzero.avi`)  
**Contact:** `support@example.com` *(replace with your real contact email before publishing)*

---

## 1. Overview

Avi is a user-configured VPN and proxy client for Android powered by Xray-core. Your privacy is a core design principle of the app: **Avi does not require an account, does not collect personal data, and does not transmit telemetry, analytics, or crash reports to the developer or any third party.**

All configurations, subscriptions, routing rules, and preferences remain strictly on your device.

---

## 2. Data Collection & Sharing

- **No Personal Data Collected:** Avi does not collect your name, email address, phone number, location, contacts, or browsing history.
- **No Analytics or Ads:** Avi contains no advertising SDKs, no third-party tracking libraries, and no analytics or crash-reporting services.
- **No Cloud Backups:** Android cloud backup and device-to-device data extraction are explicitly disabled (`allowBackup="false"`), ensuring your local configurations and databases are not automatically uploaded to external cloud storage.

---

## 3. Use of Android `VpnService`

Avi uses the Android `VpnService` API as its core functionality to create a device-level encrypted network tunnel (via Xray-core) and route network traffic to proxy/VPN endpoints **explicitly added and configured by the user**.

- Avi does **not** bundle built-in VPN servers.
- Avi does **not** inspect, log, store, sell, or monetize your network traffic, nor does it manipulate traffic for advertising purposes.
- All traffic between your device and your configured endpoint is encrypted according to the protocol you configure (such as TLS, Reality, or AEAD).
- Because you connect to third-party or self-hosted servers of your own choosing, any data handled by those servers is governed by the privacy policy of your chosen server/subscription provider.

---

## 4. Permissions Explained

Avi requests only the permissions required for its features:

- **Installed Applications (`QUERY_ALL_PACKAGES`):** Used strictly on-device to display your installed applications inside the **Per-App Split Tunneling** picker so you can choose which apps use or bypass the VPN tunnel. Your list of installed apps is never stored externally or transmitted off your device.
- **Camera (`CAMERA`):** Used solely on-device to scan QR codes containing proxy links or subscription URLs. No images or video frames are saved or transmitted.
- **Network & Internet (`INTERNET`, `ACCESS_NETWORK_STATE`):** Used to connect to your configured proxy servers, check server latency (ping), and download user-configured HTTPS subscriptions or routing geodata files (`geosite.dat`, `geoip.dat`).
- **Notifications & Foreground Service (`POST_NOTIFICATIONS`, `FOREGROUND_SERVICE`):** Used to display the active VPN connection status notification required by Android.

---

## 5. Optional Subscription Device Headers (`x-hwid`)

When fetching or refreshing a user-added HTTPS subscription URL, Avi offers an **optional** setting to send a scoped, cryptographically hashed device identifier (`x-hwid`, derived via HMAC from Android ID and scoped to that specific subscription origin) along with basic OS version and device model headers.

- This option is **disabled by default**.
- It is sent **only** if you explicitly enable it in settings, and **only** over HTTPS to the subscription server you configured (never to the developer or third-party networks).

---

## 6. Local Storage & Data Deletion

All profiles, subscription links, routing rules, and local diagnostic logs are stored exclusively on your device (with sensitive local configuration data encrypted on-device). You can delete individual profiles or subscriptions inside the app at any time, or permanently erase all app data by clearing Avi's app storage in Android Settings or uninstalling the app.

---

## 7. Children's Privacy

Avi is not directed to children under the age of 13 and does not knowingly collect any personal information from children or adults.

---

## 8. Changes to This Privacy Policy

We may update this Privacy Policy from time to time to reflect changes in the app or applicable policies. Any updates will be published at this URL with a revised effective date.

---

## 9. Contact Us

If you have any questions about this Privacy Policy or Avi's privacy practices, please contact us at:  
**Email:** `support@example.com` *(replace with your real contact email)*

---
---

# Политика конфиденциальности — Avi

**Дата вступления в силу:** 29 ноября 2026 г.  
**Приложение:** Avi (`com.projectzero.avi`)  
**Контакт:** `support@example.com` *(замените на ваш реальный email перед публикацией)*

---

## 1. Общие положения

Avi — это клиент VPN/прокси для Android на базе Xray-core, настраиваемый пользователем. Конфиденциальность — базовый принцип приложения: **Avi не требует регистрации, не собирает персональные данные и не отправляет аналитику, телеметрию или отчёты о сбоях разработчику или третьим лицам.**

Все профили, подписки, правила маршрутизации и настройки хранятся исключительно на вашем устройстве.

---

## 2. Сбор и передача данных

- **Отсутствие сбора персональных данных:** Avi не собирает ваше имя, адрес электронной почты, номер телефона, геолокацию, контакты или историю посещений.
- **Нет рекламы и аналитики:** В приложении отсутствуют рекламные SDK, сторонние трекеры, сервисы аналитики и автоматической отправки краш-логов.
- **Отключено облачное резервное копирование:** Системное резервное копирование и извлечение данных Android отключены (`allowBackup="false"`), поэтому локальные базы данных и конфигурации не выгружаются автоматически в облачные хранилища.

---

## 3. Использование Android `VpnService`

Avi использует системный API Android `VpnService` в качестве основной функции приложения для создания зашифрованного сетевого туннеля на уровне устройства (через Xray-core) и маршрутизации трафика к прокси-/VPN-серверам, **которые пользователь добавляет и настраивает самостоятельно**.

- Avi **не содержит** встроенных VPN-серверов.
- Avi **не анализирует, не логирует, не хранит, не продаёт и не монетизирует** сетевой трафик пользователя, а также не внедряет рекламу.
- Весь трафик между устройством и указанным вами сервером шифруется в соответствии с выбранным протоколом (например, TLS, Reality, AEAD).
- Поскольку вы подключаетесь к сторонним или собственным серверам по вашему выбору, обработка трафика на стороне этих серверов регулируется политикой конфиденциальности вашего провайдера.

---

## 4. Используемые разрешения

Avi запрашивает только те разрешения, которые необходимы для работы заявленных функций:

- **Список установленных приложений (`QUERY_ALL_PACKAGES`):** Используется исключительно локально на устройстве для отображения списка приложений в разделе **раздельного туннелирования (Split Tunneling)**, чтобы вы могли выбрать, какие приложения работают через VPN, а какие — напрямую. Список приложений никогда не передаётся за пределы устройства.
- **Камера (`CAMERA`):** Используется только локально для сканирования QR-кодов с конфигурациями или ссылками подписок. Фотографии и видео не сохраняются и не передаются.
- **Интернет и состояние сети (`INTERNET`, `ACCESS_NETWORK_STATE`):** Используются для подключения к добавленным серверам, измерения задержки (ping) и загрузки добавленных пользователем HTTPS-подписок или файлов маршрутизации (`geosite.dat`, `geoip.dat`).
- **Уведомления и фоновый сервис (`POST_NOTIFICATIONS`, `FOREGROUND_SERVICE`):** Используются для отображения постоянного уведомления о статусе VPN-подключения, как того требует Android.

---

## 5. Опциональная передача идентификатора устройства (`x-hwid`)

При загрузке или обновлении добавленной пользователем HTTPS-подписки в Avi предусмотрена **опциональная** настройка отправки криптографически хешированного идентификатора устройства (`x-hwid`, вычисляемого через HMAC на основе Android ID отдельно для конкретного домена подписки), а также заголовков версии ОС и модели устройства.

- По умолчанию эта опция **выключена**.
- Данные отправляются **только** если пользователь сам включит эту настройку, и **только** по HTTPS на указанный пользователем сервер подписки (никогда — разработчику или сторонним сетям).

---

## 6. Локальное хранение и удаление данных

Все профили, ссылки подписок, правила маршрутизации и локальные диагностические журналы хранятся только на вашем устройстве (чувствительные локальные данные дополнительно шифруются). Вы можете в любой момент удалить отдельные подписки и профили внутри приложения либо полностью удалить все данные через очистку хранилища приложения в настройках Android или удаление Avi.

---

## 7. Конфиденциальность детей

Приложение Avi не предназначено для детей младше 13 лет и не осуществляет намеренный сбор персональных данных детей или взрослых.

---

## 8. Изменения в Политике конфиденциальности

Мы можем периодически обновлять настоящую Политику конфиденциальности при изменении функциональности приложения или требований платформ. Актуальная версия всегда публикуется по этому адресу с указанием даты обновления.

---

## 9. Контакты

Если у вас есть вопросы по поводу настоящей Политики конфиденциальности, свяжитесь с нами:  
**Email:** `support@example.com` *(замените на ваш реальный email)*
