# Поворот видео — приложение для телефона

Приложение для Android (и iOS): открывает видео из галереи и поворачивает его
на любой угол 0–360° прямо во время просмотра, плюс приближение и перемещение.
Построено на Capacitor: код интерфейса лежит в `www/index.html`.

## Способ 1. Получить APK без Android Studio (через GitHub)
1. Создайте на github.com пустой репозиторий и загрузите в него все файлы этой папки
   (включая скрытую папку `.github`).
2. Откройте вкладку Actions → «Build Android APK» → Run workflow (или просто сделайте push).
3. Через несколько минут скачайте `video-rotate-apk` из результатов сборки, распакуйте
   и установите `app-debug.apk` на телефон (разрешите установку из неизвестных источников).

## Способ 2. Собрать на компьютере
Нужны Node.js 18+ и Android Studio.
```
npm install
npx cap add android
npx cap sync android
npx cap open android      # затем Run ▶ или Build → Build APK
```

## iOS
Нужен Mac с Xcode: `npx cap add ios && npx cap sync ios && npx cap open ios`.

## Изменение интерфейса
Правьте `www/index.html`, затем `npx cap sync`.

## Если папки `.github` не видно
Папки, начинающиеся с точки, скрыты на телефоне и при загрузке через сайт GitHub.
В корне лежит копия `android.yml`. В репозитории нажмите Add file → Create new file,
в поле имени введите `.github/workflows/android.yml` (слэши создадут папки)
и вставьте содержимое файла `android.yml`.
