# Strata Disk Analyzer privacy policy

**Meuf · Strata 0.11 for Windows** · [Українська](#українська)

### What the app processes

Strata reads local drive information, folder and file names, paths, timestamps, sizes, file identifiers and allocation metadata to show disk usage. It checks supported browser profile folders, cache and cookie database files, and running browser processes to preview possible cleanup and skip busy profiles. It does not need to read the text of your documents or the values of individual cookies for that preview. The optional NTFS helper in the portable release can read metadata for protected Windows paths after you approve an elevation prompt.

### Where information goes

Strata processes scan data on your PC. The app does not send file lists, file contents or scan history to Meuf, run advertising trackers or require a Strata account. Windows, the Microsoft Store, WebView2 and services you use to share files may operate under their own privacy settings and policies. Opening a folder or copying a path hands that path to Windows. If you share an issue on GitHub, the information you submit is public and subject to [GitHub’s privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

### Local storage and controls

The app stores preferences, exclusions, local WebView2 data and optional history in its local Windows app data. The portable version uses `%LOCALAPPDATA%\Strata`. Disk history is enabled by default. It can include folder paths, drive identifiers, allocated sizes, totals, scan times and changes. Each drive and scan mode keeps up to 24 recent measurements plus daily points for up to 90 scan days. The latest comparison baseline includes folder paths. Optional cleanup history keeps up to 50 reports with times, categories, counts, skipped items and sizes. Optional command-line diagnostics may create separate local reports.

Disable saving in Settings and use the separate history controls to clear disk history or cleanup reports. Disabling future saves does not erase previous entries. Preferences and separate diagnostic reports remain until removed. Cleanup permanently removes selected data only after confirmation. Deleting cookie databases can sign you out. Moving items to the Recycle Bin from disk analysis is a separate operation.

### Contact

For questions, use [Strata support](https://github.com/Vadum4567890/strata-disk/issues). Do not include private files, unsanitized reports, account information or personal paths.

## Українська

**Політика конфіденційності Strata Disk Analyzer · Meuf · версія 0.11 для Windows**

Програма читає відомості про диски, назви й шляхи файлів та папок, час зміни, розміри, ідентифікатори та метадані розміщення. Для попереднього перегляду очищення вона перевіряє папки профілів браузерів, файли кешу й баз cookies, а також запущені браузери. Для цього не потрібно читати вміст документів або значення окремих cookies. У портативній версії додатковий процес може читати метадані захищених шляхів NTFS після вашого дозволу Windows.

Strata аналізує дані на вашому ПК. Вона не передає Meuf списки файлів, їхній вміст або історію сканувань, не використовує рекламних трекерів і не вимагає облікового запису Strata. Windows, Microsoft Store, WebView2 та інші служби мають власні налаштування конфіденційності. Під час відкриття папки чи копіювання шляху його отримує Windows.

В локальних даних програми зберігаються параметри, винятки, дані WebView2 та історія. Портативна версія використовує `%LOCALAPPDATA%\Strata`. Історія дисків увімкнена початково. Вона містить шляхи папок, ідентифікатори дисків, розміри, підсумки, час вимірювань і зміни. Для кожного диска і режиму зберігаються до 24 останніх вимірів та денні знімки за період до 90 днів сканування. Остання база порівняння містить шляхи папок. За бажанням можна зберігати до 50 звітів про очищення з часом, категоріями, кількістю об’єктів, пропусками й розмірами. Діагностика з командного рядка може створювати окремі локальні звіти.

Запис історії можна вимкнути в налаштуваннях. Історію дисків та очищень можна видалити окремо. Вимкнення запису залишає попередні записи. Параметри та окремі звіти залишаються до видалення. Очищення назавжди видаляє вибрані дані після підтвердження. Видалення cookies може завершити сеанси на сайтах. Переміщення до Кошика з аналізу дисків є окремою дією.

[Підтримка Strata](https://github.com/Vadum4567890/strata-disk/issues). Звернення на GitHub публічні, до них застосовується [політика GitHub](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement). Не додавайте особисті дані, приватні шляхи, файли або звіти без перевірки.
