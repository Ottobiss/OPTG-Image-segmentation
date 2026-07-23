# OPTG Image Segmentation

Учебный проект по автоматической сегментации и детекции анатомических структур и патологий на ортопантомограммах (ОПТГ). Выполнен в рамках летней программы Университета Иннополис.

## Структура проекта

Проект разделён на два направления: сегментация анатомических структур (нумерация зубов по FDI) и сегментация патологий.

---

### Направление 1 — Анатомические структуры

Модели обучены на датасете DENTEX (MICCAI 2023) с использованием YOLOv8n и YOLOv8n-seg.

| Архив | Содержимое |
|---|---|
| `predictions.zip` | Результаты предсказаний на валидационной выборке |
| `teeth_bundle.zip` | Скрипты обучения и конфигурации датасета |

**Метрики на валидации DENTEX:**
- Детекция: mAP@50 = 0.933
- Сегментация: Mask mAP@50 = 0.898, Dice = 0.888

---

### Направление 2 — Патологии

#### Базовая модель (31 класс патологий)

Скрипты для инференса предобученной модели на тестовых данных находятся в архиве `OPG segmentation.zip`.

Данные, веса модели и результаты предсказаний доступны по ссылке:  
[Яндекс Диск](https://disk.yandex.ru/d/8y__oYh46WdZ9A)

#### Альтернативная архитектура — PerioDet (MICCAI 2025)

Реализация архитектуры PerioDet с механизмами BDA (Background-Denoising Attention) и IDC (IoU-Dynamic Calibration) для детекции апикального периодонтита на датасете PerioXrays.

| Ноутбук | Описание |
|---|---|
| [periodet-testing](https://www.kaggle.com/code/ottobiss/periodet-testing) | Обучение модели |
| [periodet-inference](https://www.kaggle.com/code/ottobiss/periodet-inference) | Инференс и оценка метрик |

---

## Датасеты

- **DENTEX** — [HuggingFace](https://huggingface.co/datasets/ibrahimhamamci/DENTEX) — анатомические структуры, FDI-нумерация
- **PerioXrays** — [HuggingFace](https://huggingface.co/datasets/XiaochengFang/PerioXrays) — апикальный периодонтит, 3673 снимка

---
