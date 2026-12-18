# Расписание Сигнала

Афиша событий Сигнала и соседних площадок Калининграда. Из открытых постов [@signalkld](https://t.me/signalkld) собираются веб-страница и календарь с общей датой обновления.

[Открыть афишу](https://alexhenderson555.github.io/signal-schedule/) · [Подписаться на календарь](https://alexhenderson555.github.io/signal-schedule/signal.ics) · [События для проверки](review.md)

![Афиша Сигнала](og.png)

Чтобы получать изменения, добавьте адрес `https://alexhenderson555.github.io/signal-schedule/signal.ics` в календарное приложение как подписку по URL. Импорт скачанного файла сохранит только текущие события.

## Как это работает

Дважды в день (05:00 и 15:00 UTC) GitHub Actions (`.github/workflows/update.yml`) запускает цепочку:

1. `fetch.py` читает публичную ленту канала и сохраняет афиши в `images/` (WebP).
2. `extract.py --write` разбирает свежие посты через Gemini в `events.json`. Каждое событие обязано
   нести цитату из поста, иначе оно отбрасывается. Разобранные посты кешируются в `cache.json`.
   Ручные поправки лежат в `overrides.json` и переживают обновления.
3. `build.py` вшивает данные в `index.html` и собирает `signal.ics`.
4. `review.py` пишет `review.md`: события, на которые стоит посмотреть глазами.
5. `make_og.py` рисует превью для ссылки (`og.png`).

Если разбор упал или вернул подозрительно мало событий, изменения не коммитятся и сайт остаётся прежним.

## Локально

```
pip install -r requirements.txt
python fetch.py 10
python extract.py --write      # нужен GEMINI_API_KEY в окружении
python build.py && python review.py && python make_og.py
```
