# Сторонние компоненты и лицензии

Актуальность: версия 1.2, 22 декабря 2026. Перечень основан на закреплённых исходниках и метаданных установленной среды. Это справочник, а не единая лицензия для всех компонентов. Лицензии сторонних авторов остаются в силе; разрешение на собственный код и материалы Repliki не предоставляется лицензиями зависимостей. Отдельная открытая лицензия на код приложения ещё не выбрана.

## Распознавание и разделение речи

| Компонент | Указанная лицензия | Источник и атрибуция |
|---|---|---|
| GigaAM, код | MIT | [salute-developers/GigaAM, закреплённая ревизия](https://github.com/salute-developers/GigaAM/tree/fc30525741be9c11e4d014814a2df3113730da19); GigaChat Team, Sber, © 2026 Giga |
| GigaAM v4 RNN-T MLX | MIT; части Zapformer Apache-2.0 | [порт Vasil Zakiev](https://huggingface.co/zvasil/GigaAM-v4-e2e-rnnt-mlx); [NOTICE](https://huggingface.co/zvasil/GigaAM-v4-e2e-rnnt-mlx/blob/main/NOTICE.md). Установщик закрепляет ревизию c77e669b5b10778185bef97cfec606f358b5031b и SHA-256 основных файлов. Оригинальный Zapformer: Xiaomi Corp., Daniel Povey, Zengwei Yao, [icefall](https://github.com/k2-fsa/icefall). |
| Speakrs 0.8.1 | Apache-2.0 | [avencera/speakrs](https://github.com/avencera/speakrs), [Python-пакет](https://pypi.org/project/speakrs/0.8.1/) |
| Speakrs model artifacts (Core ML, PLDA, WeSpeaker / pyannote) | В карточке upstream указана CC BY 4.0; segmentation-3.0 — MIT; WeSpeaker и community-1 — CC BY 4.0 | [карточка модели](https://huggingface.co/avencera/speakrs-models#license); конвертация и извлечение параметров — проект Speakrs; © CNRS, pyannote.audio — Hervé Bredin и участники, WeSpeaker. Ревизия используемых файлов 67f963b6a1d94fcd4678948237b3cc8bd69bf1d8. Точная карточка закреплённой ревизии дополнительно проверяется перед любой перепубликацией весов. |
| Pyannote segmentation | MIT | [pyannote/segmentation-3.0](https://huggingface.co/pyannote/segmentation-3.0) |
| WeSpeaker / speaker-diarization-community-1 | условия соответствующих весов, upstream Speakrs указывает CC BY 4.0 | [WeSpeaker port](https://huggingface.co/pyannote/wespeaker-voxceleb-resnet34-LM), [community-1](https://huggingface.co/pyannote/speaker-diarization-community-1), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Тестовый пример FLEURS | CC BY 4.0, Google FLEURS | [датасет и авторы](https://huggingface.co/datasets/google/fleurs), [публикация](https://arxiv.org/abs/2205.12446). Тест использует русский фрагмент; исходную запись и производные не включаем в публичный дистрибутив. |

## Инфраструктура

- [Sparkle 2.11.0](https://github.com/sparkle-project/Sparkle/releases/tag/2.11.0) — MIT и уведомления о вложенных компонентах. Используем оригинальную библиотеку; полный текст лицензии из исходного архива сохраняется в ресурсах приложения как Sparkle-LICENSE.txt. Не заменять его этой краткой сводкой.
- [Apple MLX](https://github.com/ml-explore/mlx) — MIT; [uv](https://github.com/astral-sh/uv) — MIT либо Apache-2.0; [Python](https://docs.python.org/3.13/license.html) — PSF License и лицензии включённых компонентов; [SQLite](https://sqlite.org/copyright.html) — public domain для исходного проекта. Прочие зависимости и версии — в [списке](DEPENDENCIES.md).

## FFmpeg — важное различие

- Пакет [imageio-ffmpeg 0.6.0](https://pypi.org/project/imageio-ffmpeg/0.6.0/) декларирует BSD-2-Clause. Но **это не лицензия FFmpeg**.
- Конкретный бинарник FFmpeg 7.1 arm64, получаемый при установке, собран с `--enable-gpl`; команда `ffmpeg -L` сообщила GNU GPL версии 2 или новее. Приложение запускает FFmpeg как отдельный процесс.
- Публичный выпуск не должен включать этот бинарник, готовый runtime или весовые файлы. Зависимости устанавливаются из их источников; лицензии и уведомления сохраняются. Если в будущем требуется распространять FFmpeg вместе с релизом, сначала проверить полные применимые требования GPL и предоставить соответствующие исходники и материалы воспроизводимой сборки. См. [официальные пояснения FFmpeg](https://ffmpeg.org/legal.html).

## Правила выпуска

При распространении компонента сохраняются его полный оригинальный текст лицензии, copyright, NOTICE и атрибуция. Список ссылок сам по себе не заменяет обязательные уведомления или исходный код. Проверяем лицензии и состав каждого фактического артефакта перед публикацией. Модели и runtime в релиз не помещаем. При изменении версии зависимости перепроверяем лицензию.

