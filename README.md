# Flutter Project - Инструкция по запуску

## 1. Установка зависимостей
Открой терминал и выполни команду:
```
flutter pub get
```

## 2. Запуск на Android
1. Установи Android Studio или Android SDK.  
2. Подключи устройство или запусти эмулятор:  
```
flutter devices
```  
3. Запусти приложение:  
```
flutter run
```

## 3. Запуск на iOS
1. Установи Xcode и настрой симулятор.  
2. Перейди в папку ios и установи зависимости:  
```
cd ios
pod install
cd ..
```  
3. Запусти на iOS-симуляторе:  
```
flutter run
```  
⚠ Для запуска на реальном устройстве нужен Apple Developer Account и настройка подписей в Xcode.

## 4. Проверка работы
После запуска появится главный экран приложения.  
Используй `hot reload (r)` или `hot restart (R)` для быстрой разработки.

## 5. Сборка приложения
**Android (APK / AppBundle):**
```
flutter build apk --release
flutter build appbundle --release
```

**iOS:**
```
flutter build ios --release
```
(Проект откроется в Xcode для сборки `.ipa`).

## 6. Полезные команды
- Проверить устройства:  
```
flutter devices
```

- Проверить наличие проблем:  
```
flutter doctor
```

- Очистить кеш:  
```
flutter clean
flutter pub get
```
