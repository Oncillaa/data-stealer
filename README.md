![Python](https://img.shields.io/badge/Python-3.11-blue)
![License](https://img.shields.io/badge/License-MIT-green)

# 📦 Data Stealer

Демонстрация того какие данные может украсть вредоносное ПО.

## Возможности

- Пароли Chrome, Edge, Firefox
- WiFi пароли
- Discord токены
- Telegram сессии
- FileZilla FTP пароли
- Скриншот экрана
- Информация о системе

## Технологии

- Python 3.11
- sqlite3, winreg, win32crypt

## Установка

```bash
git clone https://github.com/Oncillaa/data-stealer.git
cd data-stealer
pip install pywin32 pyaes
python data_stealer.py
```

## ⚠️ Только для образовательных целей

## 🔧 Как это работает

1. Собирает информацию о системе
2. Извлекает пароли из браузеров
3. Собирает WiFi пароли
4. Ищет токены Discord и Telegram
5. Делает скриншот
6. Сохраняет всё в отчёт

## ⚠️ Ограничения

- Требует Windows
- Некоторые пароли зашифрованы (v10/v11)
- Firefox требует мастер-пароль

## 🔜 Планы

- [ ] Расшифровка Chrome v20
- [ ] Сбор из Opera и Brave
- [ ] Отправка на удалённый сервер
