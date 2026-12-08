# Аналіз онлайн-курсів (MOOC)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nazarpidhaietskyi-pi2502-a11y/cloud-lab-pidhaietskyi/blob/main/notebooks/lab_analysis.ipynb)

## Опис проєкту

Навчальний проєкт до лабораторної роботи № 11 «Gemini Notebook, Google Colab і GitHub» (варіант 19).
Аналіз набору даних про онлайн-курси засобами Python (pandas, matplotlib): частка завершення курсів і зв’язок рейтингу з тривалістю.

## Структура репозиторію

- `notebooks/` — notebook з аналізом (`lab_analysis.ipynb`)
- `data/` — навчальний набір даних `mooc_courses.csv`
- `docs/` — діаграми та документи

## Як запустити

1. Натисніть кнопку **Open in Colab** вгорі.
2. Виконайте **Runtime → Run all** — дані читаються з `data/mooc_courses.csv` за raw URL.

## Дані

Набір **навчальний, синтетичний** (вигаданий): 30 курсів, стовпці
`course`, `enrolled`, `completed`, `rating`, `duration_h`.

## Результати

![Рейтинг і тривалість курсів](docs/chart.png)

- Короткі курси (≤15 год) завершують у середньому 56,7 % слухачів, довгі (>35 год) — 28,7 %.
- Кореляція рейтингу й тривалості: r = −0,81 (сильний від’ємний зв’язок).

## Автор

Підгаєцький Назар, група ПІ-25-02
