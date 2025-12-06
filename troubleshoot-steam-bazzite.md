# Решение проблемы запуска игры в Steam на Bazzite Linux

## Анализ проблемы

Из логов видно несколько проблем:

### Критическая проблема
```
wine: '/var/mnt/FE948F39948EF385/SteamLibrary/steamapps/compatdata/548430/pfx' is not owned by you
wineserver: /var/mnt/FE948F39948EF385/SteamLibrary/steamapps/compatdata/548430/pfx is not owned by you
```

**Это основная причина** - Wine не может работать с wine prefix, который не принадлежит текущему пользователю. Путь `/var/mnt/` указывает на внешний диск или раздел, который смонтирован с другими правами доступа.

### Некритические предупреждения
Ошибки `wrong ELF class` (ELFCLASS32/ELFCLASS64) - это нормальные предупреждения при работе Proton/Wine и обычно не мешают запуску игр.

## Особенности Bazzite

Bazzite - это игровой дистрибутив на основе Fedora, который:
- Использует **Flatpak** для Steam (изоляция приложений)
- Имеет встроенную поддержку Proton и игр
- Использует **immutable filesystem** (OSTree)
- Может иметь проблемы с доступом к внешним дискам из Flatpak-контейнера

## Решения

### Решение 1: Исправление прав доступа к wine prefix (рекомендуется)

Если игра установлена на внешнем диске, нужно изменить владельца wine prefix:

```bash
# Определите ваш UID (обычно 1000 для первого пользователя)
id -u

# Измените владельца wine prefix (замените UID на ваш)
sudo chown -R $(id -u):$(id -g) "/var/mnt/FE948F39948EF385/SteamLibrary/steamapps/compatdata/548430/pfx"

# Также проверьте права на всю директорию compatdata
sudo chown -R $(id -u):$(id -g) "/var/mnt/FE948F39948EF385/SteamLibrary/steamapps/compatdata/"
```

### Решение 2: Проверка монтирования диска

Проверьте, как смонтирован диск:

```bash
# Посмотрите точки монтирования
mount | grep "/var/mnt"

# Проверьте права доступа
ls -la /var/mnt/FE948F39948EF385/SteamLibrary/steamapps/compatdata/548430/
```

Если диск смонтирован с опциями `uid=` или `gid=`, возможно, нужно перемонтировать с правильными параметрами.

### Решение 3: Перемещение игры на домашний раздел

Если проблемы с правами продолжаются, переместите игру на домашний раздел:

1. В Steam: Правой кнопкой на игре → Свойства → Установленные файлы → Переместить папку установки
2. Выберите библиотеку на домашнем разделе (например, `~/.local/share/Steam/steamapps/`)

### Решение 4: Настройка Flatpak Steam (если используется)

Если Steam установлен через Flatpak, нужно предоставить доступ к внешнему диску:

```bash
# Проверьте, установлен ли Steam через Flatpak
flatpak list | grep steam

# Если да, предоставьте доступ к диску
flatpak override --user --filesystem=/var/mnt com.valvesoftware.Steam
```

### Решение 5: Пересоздание wine prefix

Если ничего не помогает, удалите и пересоздайте wine prefix:

```bash
# Удалите проблемный prefix (игра должна быть остановлена)
rm -rf "/var/mnt/FE948F39948EF385/SteamLibrary/steamapps/compatdata/548430"

# Запустите игру снова - Steam создаст новый prefix с правильными правами
```

**Внимание**: Это удалит сохранения игры, если они хранятся в wine prefix. Проверьте облачные сохранения в Steam.

## Дополнительная диагностика

### Проверка логов Steam

Получите более подробные логи:

```bash
# Запустите Steam из терминала для просмотра логов
steam 2>&1 | tee ~/steam.log

# Или для Flatpak Steam
flatpak run com.valvesoftware.Steam 2>&1 | tee ~/steam.log
```

### Проверка версии Proton

Убедитесь, что используется совместимая версия Proton:

1. В Steam: Библиотека → Правой кнопкой на игре → Свойства → Совместимость
2. Выберите "Принудительно использовать конкретный инструмент совместимости Steam Play"
3. Выберите последнюю версию Proton (например, Proton Experimental или Proton 9.x)

### Проверка системных требований

Убедитесь, что система соответствует требованиям:
- Видеодрайверы установлены и актуальны
- Vulkan работает: `vulkaninfo` или `vkcube`
- Проверьте ProtonDB для совместимости игры: https://www.protondb.com/app/548430

## Для Deep Rock Galactic (AppID 548430)

Согласно ProtonDB, Deep Rock Galactic обычно хорошо работает на Linux. Основная проблема - права доступа к wine prefix на внешнем диске.

## Быстрое решение (пошагово)

1. **Остановите Steam полностью**
2. **Исправьте права доступа:**
   ```bash
   sudo chown -R $(id -u):$(id -g) "/var/mnt/FE948F39948EF385/SteamLibrary/steamapps/compatdata/"
   ```
3. **Запустите Steam снова**
4. **Попробуйте запустить игру**

Если проблема сохраняется, попробуйте переместить игру на домашний раздел через настройки Steam.

## Полезные ссылки

- [Bazzite Documentation](https://universal-blue.org/bazzite/)
- [ProtonDB - Deep Rock Galactic](https://www.protondb.com/app/548430)
- [Steam Linux Support](https://github.com/ValveSoftware/steam-runtime)
