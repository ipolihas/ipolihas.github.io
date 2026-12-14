# Безпека Club Manager

Club Manager — застосунок для тренера аматорської футбольної команди. Його
розробляє ФОП Полігас Іван Миколайович, Україна. English version below.

## Які версії підтримуються

Виправлення безпеки виходять лише для останньої версії Club Manager — тієї,
що в Google Play, або файлу APK останньої версії, який надсилає розробник.
Старіші версії не оновлюються: щоб отримати виправлення, оновіть застосунок.

## Як повідомити про вразливість

Напишіть на **ivpolihas@gmail.com** з темою «Security». Не відкривайте
публічних issue і не публікуйте подробиць, доки вразливість не виправлено.

У листі опишіть:

- що саме не так і чим це загрожує;
- як це повторити: кроки, а за потреби файл чи код, який це показує;
- версію застосунку (Налаштування → «Допомога і про застосунок») і модель
  телефона з версією Android.

Не надсилайте справжніх даних гравців: щоб показати проблему, досить
вигаданих.

## Що буде далі

- Протягом 7 днів розробник підтвердить, що отримав ваше повідомлення.
- Розробник перевірить проблему й напише, чи підтверджує її і що робитиме.
- Виправлення вийде в найближчому оновленні в Google Play і на GitHub;
  розробник повідомить вам, коли воно вийде.
- Винагород за знайдені вразливості немає. Якщо захочете, розробник подякує
  вам у примітках до оновлення — з ім'ям чи нікнеймом, як скажете.

## Що сюди належить

- Застосунок Club Manager для Android (`com.ivpolihas.clubmanager`).
- Сайт https://ipolihas.github.io/.
- Збірка й підпис випусків: файли APK і AAB.

Вразливістю не вважаються:

- незашифрований файл резервної копії: так задумано, і про це сказано в
  [Політиці конфіденційності](https://ipolihas.github.io/privacy/);
- проблеми, для яких потрібен чужий розблокований телефон, root-доступ чи
  змінена прошивка;
- вразливості самих Android, Google Play чи GitHub — про них повідомляйте
  Google чи GitHub.

## Як перевірити файл APK

Контрольні суми SHA-256 файлів APK і AAB і відбиток SHA-256 сертифіката
підпису є в описі кожного випуску на GitHub. Репозиторій закритий, тож
розробник надсилає їх разом із файлом APK. Перевірити отриманий файл можна
так (тут — для версії 0.9.3):

```sh
sha256sum ClubManager-0.9.3.apk                    # Linux
shasum -a 256 ClubManager-0.9.3.apk                # macOS
certutil -hashfile ClubManager-0.9.3.apk SHA256    # Windows
```

Сертифікат показує команда `apksigner verify --print-certs ClubManager-0.9.3.apk`
з Android SDK Build Tools. Якщо суми чи відбиток не збігаються з тими, що
надіслав розробник, не встановлюйте файл і повідомте його.

Контакт для повідомлень опубліковано також у
https://ipolihas.github.io/.well-known/security.txt, а правила коротко — на
сторінці https://ipolihas.github.io/support/#security.

---

# Club Manager security

Club Manager is an app for coaches of amateur football teams, developed by
Ivan Polihas, individual entrepreneur (FOP), Ukraine.

## Supported versions

Security fixes are made only for the latest version of Club Manager — the one
on Google Play, or the latest APK the developer sends. Older versions are not
updated: to get a fix, update the app.

## Reporting a vulnerability

E-mail **ivpolihas@gmail.com** with the subject “Security”. Please do not open
a public issue or publish details until the vulnerability is fixed.

In the message, describe:

- what is wrong and what it puts at risk;
- how to reproduce it: the steps and, if needed, a file or code that shows it;
- the app version (Settings → “Help and about”) and the phone model with its
  Android version.

Do not send real players' data: made-up data is enough to show the problem.

## What to expect

- The developer confirms receipt within 7 days.
- The developer checks the problem and tells you whether it is confirmed and
  what will be done.
- The fix comes in the next update on Google Play and GitHub; the developer
  tells you when it is out.
- There are no bounties. If you wish, the developer will thank you in the
  update notes, by name or nickname as you prefer.

## Scope

- The Club Manager Android app (`com.ivpolihas.clubmanager`).
- The website https://ipolihas.github.io/.
- How releases are built and signed: the APK and AAB files.

Not counted as vulnerabilities:

- the backup file not being encrypted: this is by design and stated in the
  [privacy policy](https://ipolihas.github.io/privacy/);
- problems that need someone else's unlocked phone, root access or modified
  firmware;
- vulnerabilities in Android, Google Play or GitHub themselves — report those
  to Google or GitHub.

## Checking an APK file

The SHA-256 checksums of the APK and AAB files and the SHA-256 fingerprint of
the signing certificate are in the notes of each GitHub release. The
repository is private, so the developer sends them together with the APK. To
check the file you received (version 0.9.3 as the example):

```sh
sha256sum ClubManager-0.9.3.apk                    # Linux
shasum -a 256 ClubManager-0.9.3.apk                # macOS
certutil -hashfile ClubManager-0.9.3.apk SHA256    # Windows
```

`apksigner verify --print-certs ClubManager-0.9.3.apk`, from the Android SDK
Build Tools, shows the certificate. If a checksum or the fingerprint does not
match the ones the developer sent, do not install the file and tell the
developer.

The contact for reports is also published at
https://ipolihas.github.io/.well-known/security.txt, and the rules in short on
https://ipolihas.github.io/support/#en-security.
