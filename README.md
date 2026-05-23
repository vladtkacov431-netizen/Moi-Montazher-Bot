# Telegram Video Bot (Python)

## Файлы

| Файл | Описание |
|---|---|
| `bot.py` | Главный файл бота — все хендлеры, кнопки, меню |
| `processing.py` | FFmpeg + Whisper обработка видео |
| `sessions.py` | Сессии пользователей (в памяти) |
| `requirements.txt` | Python зависимости |
| `nixpacks.toml` | Конфиг для Railway (FFmpeg + Whisper + шрифты) |
| `Procfile` | Команда запуска |

## Настройка токена

Открой `bot.py`, строка 1:
```python
TOKEN = "СЮДА_ВАШ_ТОКЕН"
```
Замени на токен от @BotFather.

## Локальный запуск

```bash
pip install -r requirements.txt
python bot.py
```

Нужны: Python 3.12+, ffmpeg, whisper (`pip install openai-whisper`)

## Railway деплой

1. Создай новый проект на Railway
2. Загрузи этот ZIP или подключи GitHub репо
3. Нажми Deploy — Railway автоматически прочитает nixpacks.toml

## Возможности бота

- ✂️ Обрезка видео по времени
- 🔗 Склейка нескольких видео (обычная + crossfade переходы: 0.3/0.5/1.0/2.0 сек)
- 🎵 Добавление музыки (с зацикливанием видео если музыка длиннее)
- 🎼 Извлечение аудио из видео
- 📝 Наложение текста (сверху/центр/снизу)
- 🔇 Убрать звук
- 🤖 Авто субтитры через Whisper (uk/ru/en/auto)
  - 7 анимаций: без анимации, fade, pop, typewriter, word_group, zoom_bounce, blur_in
  - 5 стилей: classic, fire, neon, minimal, bold
  - 3 позиции + 4 размера + превью перед применением
- 🎬 18 эффектов монтажа с превью
- ✨ Улучшение видео (HD/FHD)
- 💧 Клеймо канала (полупрозрачный текст)
- 🖼 Фото → видео + музыка
