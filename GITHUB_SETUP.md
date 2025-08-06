# Инструкции для загрузки на GitHub

## Шаги для создания репозитория на GitHub:

### 1. Создание репозитория на GitHub
1. Перейдите на https://github.com
2. Нажмите "New repository" или "+" → "New repository"
3. Название репозитория: `AKDPI`
4. Описание: `AKDPI - Android application for DPI bypass based on ByeByeDPI`
5. Выберите "Public" или "Private"
6. **НЕ** ставьте галочки на "Add a README file", "Add .gitignore", "Choose a license"
7. Нажмите "Create repository"

### 2. Подключение локального репозитория к GitHub
После создания репозитория на GitHub, выполните следующие команды:

```bash
# Добавить удаленный репозиторий
git remote add origin https://github.com/YOUR_USERNAME/AKDPI.git

# Отправить основную ветку
git push -u origin main

# Отправить ветку релиза
git push origin release/v1.6.4

# Отправить тег
git push origin v1.6.4
```

### 3. Создание релиза на GitHub
1. Перейдите в раздел "Releases" на GitHub
2. Нажмите "Create a new release"
3. Выберите тег `v1.6.4`
4. Заголовок: `AKDPI v1.6.4`
5. Описание:
```
## AKDPI v1.6.4

### 🔄 Переименование
- **Название приложения изменено** с "ByeByeDPI" на "AKDPI"
- Обновлены все строковые ресурсы для отображения нового названия
- Изменены уведомления и заголовки приложения

### 📱 Функциональность
- Сохранена вся функциональность оригинального приложения
- Поддержка VPN и Proxy режимов
- Тестирование прокси с различными стратегиями
- Настройки десинхронизации DPI

### 🔐 Безопасность
- APK подписан собственным сертификатом
- Сертификат: CN=AKDPI, OU=Development, O=AKDPI
- Срок действия сертификата: до 23.12.2052

### 📦 Файлы
- `AKDPI-v1.6.4-final.apk` - финальная подписанная версия (2.8MB)

### 🚀 Установка
1. Скачайте APK файл
2. Разрешите установку из неизвестных источников
3. Установите приложение
4. Приложение будет отображаться как "AKDPI"

### 📋 Системные требования
- Android 5.0+ (API 21)
- Поддержка архитектур: arm64-v8a, armeabi-v7a, x86, x86_64

### 🔧 Технические детали
- Версия: 1.6.4
- Код версии: 1604
- Target SDK: 34
- Min SDK: 21
- Подпись: SHA384withRSA, 2048-bit key

---
*Этот релиз основан на оригинальном проекте ByeByeDPI v1.6.4 с измененным названием.*
```

6. Загрузите файл `releases/AKDPI-v1.6.4-final.apk`
7. Нажмите "Publish release"

### 4. Альтернативный способ через GitHub CLI
Если у вас установлен GitHub CLI:

```bash
# Авторизация
gh auth login

# Создание репозитория
gh repo create AKDPI --public --description "AKDPI - Android application for DPI bypass based on ByeByeDPI"

# Отправка кода
git push -u origin main
git push origin release/v1.6.4
git push origin v1.6.4

# Создание релиза
gh release create v1.6.4 releases/AKDPI-v1.6.4-final.apk --title "AKDPI v1.6.4" --notes-file releases/README.md
```

## Структура репозитория:
```
AKDPI/
├── app/                    # Исходный код приложения
├── releases/              # Файлы релизов
│   ├── AKDPI-v1.6.4-final.apk
│   └── README.md
├── .gitignore            # Исключения для git
└── README.md             # Основной README
```

## Примечания:
- APK файл подписан и готов к установке
- Все изменения названия применены
- Репозиторий содержит полный исходный код
- Готов к публикации на GitHub 