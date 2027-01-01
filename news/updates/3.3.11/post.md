# Обновление 3.3.11

![Баннер](./assets/cover.png)

## Что нового

Улучшена оптимизация, добавлено управление громкостью интерфейса, логирование, улучшение безопасности и интерфейса.

## Добавлено

## - Громкость интерфейса

![Громкость](./assets/volume.png)

- Добавлена возможность регулировать громкость звуков интерфейса. ([Issue](https://github.com/launcherdev11/rust-launcher/issues/14) от [KaVoshnik](https://github.com/KaVoshnik))

## Улучшено

## - Оформление лаунчера

![Оформление](./assets/oformlenie-launchera.png)
![Оформление](./assets/oformlenie-launchera-1.png)
![Оформление](./assets/oformlenie-launchera-2.png)

- Фон, панели и прочие элементы интерфейса теперь используют оттенки выбранного акцентного цвета.

## - Поддержка Linux

-  `.mrpack` теперь можно открывать в **16Launcher** прямо из файлового менеджера. ([fix(linux): update Arch Linux PKGBUILD/desktop entry and fix file:// URI path handling]((https://github.com/launcherdev11/rust-launcher/pull/20) от [casha-cashu](https://github.com/casha-cashu))

## - Компактная панель загрузок
- Панель загрузок перенесена вниз. В ней видны прогресс, скорость и объём скачанных данных. При нажатии будет показана очередь.
  
![Компактная](./assets/kompaktnaya-panel.png)
![screenshot-3](./assets/screenshot-3.png)

## Безопасность

- Теперь при установке сборок **CurseForge** лаунчер пропускает файлы, которые архив пытается распаковать за пределами папки сборки.
- При синхронизации комнаты лаунчер проверяет архивы модов на наличие скриптов и исполняемых файлов для Linux и macOS. Если такой файл найден, установка архива блокируется.
- На Linux и macOS доступ к файлам аккаунтов, профилей и сохранённых токенов ограничен текущим пользователем.
- В описаниях модов усилена фильтрация HTML-разметки.

([fix(security): fix CurseForge ZipSlip, restrict secret file perms, harden HTML sanitizer and release .env loading](https://github.com/launcherdev11/rust-launcher/pull/19) от [casha-cashu](https://github.com/casha-cashu))

# Исправлено

### -Исправлен импорт сборок по локальным ссылкам `file://`, в том числе когда в названии папки или файла есть пробелы. 


Нашли баг? Сообщите об этом в нашем [Discord](https://discord.gg/55Y95EfsHM) или откройте issue на [GitHub](https://github.com/launcherdev11)!

Хотим выразить благодарность за поддержку проекта нашим бустерам: Forgetich, karatelka220, AsukaPrime, Aegis_patris, D1kson16, buxanochka, void_lord. Благодаря вашей финансовой поддержке проект развивается значительно быстрее и получает больше возможностей становиться лучше.

Если вы хотите поддержать проект и помочь его дальнейшему развитию, вы можете стать [нашим бустером на Boosty](https://boosty.to/16steyy)! Для бустеров предусмотрена награда в виде эксклюзивного бейджа **«Спонсор»** в лаунчере и благодарность в списках обновлений!
