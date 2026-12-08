<h1 align="center">София Рахматуллина</h1>
<p align="center"><strong>Машинное обучение · ИТМО</strong></p>
<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-345F79?style=flat&logo=python&logoColor=white">
  <img alt="PyTorch" src="https://img.shields.io/badge/PyTorch-A84736?style=flat&logo=pytorch&logoColor=white">
  <img alt="scikit-learn" src="https://img.shields.io/badge/scikit--learn-486B78?style=flat&logo=scikitlearn&logoColor=white">
  <img alt="CatBoost" src="https://img.shields.io/badge/CatBoost-78622B?style=flat">
  <img alt="pandas" src="https://img.shields.io/badge/pandas-534A70?style=flat&logo=pandas&logoColor=white">
</p>

Учусь в ИТМО, занимаюсь машинным обучением. Особенно интересуюсь поиском, ранжированием и NLP. В проектах мне нравится разбирать случаи, когда метрики расходятся: например, шум в записи стал тише, а слова стало труднее разобрать.

## Avito ML Cup

Участвовала в задаче ранжирования. В наших экспериментах добавление признаков сходства и истории категорий повысило **NDCG@10 с 0,19244 до 0,21782** на официальной валидационной выборке. Обе версии CatBoost обучались на одинаковых 32 768 лентах.

## Избранные проекты

| Проект | Что внутри |
| --- | --- |
| [Раннее предупреждение о землетрясениях](https://github.com/minipeck/seismic-early-warning) | По сигналам восьми станций Random Forest и CatBoost оценивают, когда предупредить девятую о сильной тряске. Исследовала, как выбор порога влияет на число своевременных предупреждений и ложных тревог. |
| [Шумоподавление речи](https://github.com/minipeck/speech-denoising) | Обучила полносвязную и свёрточные сети восстанавливать речь по спектрограммам. На 210 тестовых записях выбранная модель повысила средний STOI на 0,032. В репозитории есть веса для обработки своего WAV-файла. |
| [ДТП в Брянской области](https://github.com/minipeck/bryansk-road-accidents) | Исследовала 10 114 ДТП за 2015–2025 годы. Проверила три статистические гипотезы и собрала дашборд на Streamlit, где можно сравнить периоды и типы происшествий и посмотреть их распределение на карте. |
