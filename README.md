### English Description (Для международного репозитория)

## AnyDesk Reset & Restore Script

A Windows batch script designed to completely reset the AnyDesk application while preserving your personal settings (specifically the `user.conf` file).

### 🚀 What does it do?

This script performs a "clean start" for AnyDesk, which is a common troubleshooting step for resolving connection issues, service errors, or unexpected behavior. It does this by:

1. **Forcefully stops** any running AnyDesk processes.
2. **Clears** the shared program data (`%programdata%`) and user-specific data (`%appdata%`) folders.
3. **Creates a backup** of your critical configuration file (`user.conf`).
4. **Launches AnyDesk** briefly to regenerate default system service settings.
5. **Restores** your backed-up `user.conf` file, bringing back your custom ID and settings.
6. **Restarts AnyDesk** with your original configuration but a freshly initialized service state.

### 🛠️ Use Cases

- Fixing "Waiting for valid incoming session" or connection timeouts.
- Resolving issues where the AnyDesk service fails to start.
- Resetting the AnyDesk address (ID) while keeping other preferences.
- Troubleshooting general client instability or glitches.

### ⚠️ Important Notes

- **Run as Administrator:** The script requires Administrator privileges to kill the process and write to the `%programdata%` directory.
- **Temporary Disconnection:** You will be disconnected from AnyDesk during the script's execution.
- **Backup:** The script automatically backs up your `user.conf` file. Your custom alias, password, and other user settings will be restored.
- **Compatibility:** Tested on Windows 10 and 11. Assumes AnyDesk is installed in the default `Program Files (x86)` directory.

### 🚀 How to Use

1. **Download** the `reset_anydesk.bat` file.
2. **Right-click** on the file and select **"Run as administrator"**.
3. Wait for the script to complete. A command window will show its progress.
4. The script will pause at the end with the message "Press any key to continue...". Once finished, your AnyDesk should restart with a new service state and your old settings.

---

### Русское Описание (Для русскоязычной аудитории)

## Скрипт для сброса и восстановления AnyDesk

Пакетный скрипт для Windows, предназначенный для полного сброса приложения AnyDesk с сохранением ваших персональных настроек (файла `user.conf`).

### 🚀 Что делает этот скрипт?

Этот скрипт выполняет "чистый запуск" AnyDesk, что является стандартным методом устранения неполадок, таких как проблемы с подключением, ошибки службы или некорректная работа программы. Он работает следующим образом:

1. **Принудительно останавливает** все запущенные процессы AnyDesk.
2. **Очищает** папки с общими данными программы (`%programdata%`) и пользовательскими данными (`%appdata%`).
3. **Создает резервную копию** вашего критически важного файла конфигурации (`user.conf`).
4. **Запускает AnyDesk** на короткое время, чтобы пересоздать настройки системной службы по умолчанию.
5. **Восстанавливает** ваш резервный файл `user.conf`, возвращая ваш кастомный ID и настройки.
6. **Перезапускает AnyDesk** с вашей оригинальной конфигурацией, но в новом, чистом состоянии службы.

### 🛠️ Для чего это нужно?

- Исправление ошибок "Waiting for valid incoming session" и таймаутов подключения.
- Решение проблем, когда служба AnyDesk не запускается.
- Сброс AnyDesk ID (адреса) с сохранением других предпочтений.
- Устранение нестабильной работы клиента или различных сбоев.

### ⚠️ Важные примечания

- **Запуск от Администратора:** Скрипт требует прав Администратора для завершения процессов и записи в директорию `%programdata%`.
- **Временное отключение:** Вы будете отключены от AnyDesk на время выполнения скрипта.
- **Резервная копия:** Скрипт автоматически создает бекап вашего файла `user.conf`. Ваш пользовательский алиас, пароль и другие настройки будут восстановлены.
- **Совместимость:** Протестировано на Windows 10 и 11. Предполагается, что AnyDesk установлен в стандартную директорию `Program Files (x86)`.

### 🚀 Как использовать

1. **Скачайте** файл `reset_anydesk.bat`.
2. **Нажмите правой кнопкой мыши** на файле и выберите **"Запуск от имени администратора"**.
3. Дождитесь завершения работы скрипта. Окно командной строки будет показывать его прогресс.
4. В конце скрипт остановится с сообщением "Press any key to continue...". После завершения ваш AnyDesk перезапустится с новым состоянием службы и старыми настройками.
