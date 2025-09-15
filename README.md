# AlwaysInstallElevated Privilege Escalation Suite

Набор скриптов для тестирования уязвимости AlwaysInstallElevated в учебной среде GOAD.

## 📁 Структура проекта

```
LPE/
├── expl_AlwaysInstallElevated.bat    # Основной эксплойт скрипт
├── create_msi_linux.sh               # Linux генератор MSI (msfvenom)
├── create_msi_vbscript.bat           # Windows генератор MSI (VBScript)
├── LICENSE.md                        # Лицензия и правовые условия
└── README.md                         # Этот файл
```

## 🔧 Использование

### 1. Создание MSI файлов

#### На Linux (с msfvenom):
```bash
chmod +x create_msi_linux.sh
./create_msi_linux.sh
```

#### На Windows (VBScript метод):
```cmd
create_msi_vbscript.bat
```

### 2. Перенос файлов

Скопируйте созданные MSI файлы на целевую Windows машину в ту же директорию, где находится основной эксплойт.

### 3. Запуск эксплойта

```cmd
expl_AlwaysInstallElevated.bat
```

## 📋 Описание компонентов

### `expl_AlwaysInstallElevated.bat`
Основной скрипт эксплойта, который:
- Проверяет наличие уязвимости AlwaysInstallElevated
- Ищет готовые MSI файлы в текущей директории
- Использует несколько методов повышения привилегий:
  - MSI установка с повышенными правами
  - Registry Hijacking через eventvwr
  - PowerShell с обходом политик
  - Планировщик задач
- Автоматически создает пользователя-администратора
- Очищает следы после выполнения

### `create_msi_linux.sh`
Linux скрипт для создания MSI файлов через msfvenom:
- Создает несколько вариантов MSI файлов
- Поддерживает создание reverse shell
- Генерирует информационный файл
- Интерактивный интерфейс для настройки параметров

### `create_msi_vbscript.bat`
Windows скрипт для создания MSI через VBScript/PowerShell:
- Не требует внешних зависимостей
- Создает MSI файлы программно
- Несколько методов генерации (VBScript, PowerShell)
- Работает на чистых Windows системах

## ⚠️ Требования

### Для уязвимости AlwaysInstallElevated:
Оба реестровых ключа должны быть установлены в 1:
- `HKLM\SOFTWARE\Policies\Microsoft\Windows\Installer\AlwaysInstallElevated`
- `HKCU\SOFTWARE\Policies\Microsoft\Windows\Installer\AlwaysInstallElevated`

### Для создания MSI:
- **Linux**: msfvenom (Metasploit Framework)
- **Windows**: встроенные VBScript/PowerShell

## 🎯 Созданные MSI файлы

### От msfvenom (Linux):
- `adduser_simple.msi` - Простое добавление пользователя
- `adduser_admin.msi` - Добавление в администраторы через cmd
- `adduser_powershell.msi` - Добавление через PowerShell
- `reverse_shell.msi` - Обратный шелл (опционально)

### От VBScript (Windows):
- `adduser_vbscript.msi` - Основной VBScript метод
- `adduser_simple_vbs.msi` - Упрощенный VBScript
- `adduser_powershell.msi` - PowerShell генератор

## 🔒 Безопасность

- Используется только в изолированных учебных средах
- Автоматическая генерация случайных имен пользователей
- Очистка временных файлов и следов
- Резервное копирование настроек реестра

## 📖 Примеры использования

### Быстрый старт:
1. На Linux: `./create_msi_linux.sh`
2. Скопировать MSI файлы на Windows
3. На Windows: `expl_AlwaysInstallElevated.bat`

### Проверка уязвимости:
```cmd
reg query "HKLM\SOFTWARE\Policies\Microsoft\Windows\Installer" /v AlwaysInstallElevated
reg query "HKCU\SOFTWARE\Policies\Microsoft\Windows\Installer" /v AlwaysInstallElevated
```

### Настройка уязвимости (для тестирования):
```cmd
reg add "HKLM\SOFTWARE\Policies\Microsoft\Windows\Installer" /v AlwaysInstallElevated /t REG_DWORD /d 1 /f
reg add "HKCU\SOFTWARE\Policies\Microsoft\Windows\Installer" /v AlwaysInstallElevated /t REG_DWORD /d 1 /f
```

## 🚀 Возможности

- ✅ Автоматическое обнаружение уязвимости
- ✅ Множественные векторы атаки
- ✅ Кроссплатформенное создание MSI
- ✅ Детальное логирование
- ✅ Автоочистка следов
- ✅ Цветной вывод для удобства
- ✅ Проверка успешности операций

---

## ⚖️ Правовые условия

**ВАЖНО**: Перед использованием обязательно ознакомьтесь с [LICENSE.md](LICENSE.md)

- ✅ **Разрешено**: Использование в учебных целях, авторизованное тестирование, изолированные лаборатории
- ❌ **Запрещено**: Неавторизованный доступ, нарушение законов о кибербезопасности
- 📚 **Цель**: Образование и исследование безопасности
- 🏛️ **Соответствие**: УК РФ ст. 272-273, CFAA (США), Computer Misuse Act (UK)

**Примечание**: Данные скрипты предназначены исключительно для образовательных целей и тестирования в изолированных средах типа GOAD. Не используйте их в продакшн системах или без соответствующих разрешений. Пользователь несет полную ответственность за соблюдение применимых законов.
