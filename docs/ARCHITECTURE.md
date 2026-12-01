# StomChat — Архитектура системы (@docendo_bot)

## 1. Обзор и транспорт
**StomChat** (`@docendo_bot`, `https://t.me/docendo_bot`) — асинхронный Telegram AI-ассистент и клинический консилиум формата «врач — врачу» для стоматологического сообщества.

```mermaid
flowchart LR
    TG["Telegram (ЛС + Группа врачей)"] --> Listener["Telethon MTProto Event Loop (main.py)"]
    Listener --> Guard["Runtime Guard & TG Safety (tg_safety.py)"]
    Listener --> Media["Media Prep & 2x2 X-Ray (media_tools.py, visionproc.py)"]
    Listener --> STT["Voice & Video-Note STT: Gemini Multimodal -> Groq Whisper"]
    Listener --> Store[("SQLite WAL: stomat_bot.db / stomat_wiki.db / stomat_archive.db")]
    Media --> Vision["4-зонный Vision-аудит (vision.py)"]
    STT --> Assistant["Клинический ассистент и консилиум (assistant.py)"]
    Vision --> Assistant
    Store --> Assistant
    Assistant --> Cascade["LLM Cascade: Gemini / Groq / AgentRouter (gemini_client.py)"]
    Assistant --> Web["Web/PubMed Grounding (web_lookup.py, ddgs/tavily)"]
    Store --> Digest["Дневные и недельные обзоры (summarizer.py -> Telegraph + digest_pdf.py A4 PDF)"]
```

## 2. Ключевые подсистемы
- **Консилиум «врач — врачу» в ЛС и группе**: персональный контекст (до 30 последних сообщений диалога), память специализации/инструментов (`user_memory.py`) и живой срез групповых дискуссий (`<recent_group_discussions>`) с прямыми ссылками при релевантности.
- **4-зонный радиологический аудит (`vision.py`, `visionproc.py`)**: разбор ОПТГ, КЛКТ, прицельных снимков и клинических фото по 4 зонам (коронка и пульпарная камера, корневая система и каналы, периапикальный периодонт/PAI, смежные структуры) + `/xray` 2x2 HD-коллаж (Оригинал, CLAHE, Негатив, Шарп).
- **Голосовые сообщения и видео-кружки (`assistant.py`, `blocking_tools.py`)**: pre-flight проверка тишины через `ffmpeg volumedetect`, первичное распознавание через Gemini Multimodal (до 25 МБ), резервный фоллбек на Groq `whisper-large-v3-turbo` с фильтром галлюцинаций и стоматологической пост-коррекцией.
- **Chairside-инструменты (`anesthesia_calc.py`, `chairside_tools.py`)**: расчёт карпул анестетиков с педиатрическим (артикаин < 4 лет / < 15 кг запрещён, округление вниз) и кардио-лимитами эпинефрина (`0.04 мг` vs `0.20 мг`), оценка сложности эндо AAE (`/aae`), карта анатомии каналов FDI 11–48 (`/fdi`), торки и обороты файлов (`/torque`), SOS-протоколы у кресла (`/sos`).
- **Документация и поиск (`assistant.py`, `web_lookup.py`)**: генератор записей в амбулаторную карту Формы № 043/у для МИС (`/record`), чекер соматических рисков (`/rx`), 4-специалистный консилиум (`/concilium`), экспертиза ДМС (`/consultation`), поиск по локальной базе знаний (`/search`) и PubMed/Cochrane с фильтрацией рекламы клиник (`/web`).
- **Обзоры сообщества (`summarizer.py`, `digest_pdf.py`)**: ежедневные и еженедельные клинические дайджесты в Telegram, Telegraph (`html-telegraph-poster`) и печатные PDF-вестники A4 через Headless Chromium.

## 3. Поддержка и контакты
- Telegram-бот: [@docendo_bot](https://t.me/docendo_bot)
- Разработчик и техподдержка: [@matveyihinib](https://t.me/matveyihinib)
- Репозиторий: https://github.com/marko1olo/stomchat
