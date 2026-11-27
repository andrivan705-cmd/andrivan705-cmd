# Привет! Я - Андрей Иванов

## О себе

Перехожу в Data Science/Machine Learning из коммерческого инженерного проектирования сложных систем. Мне интересно проверять гипотезы на цифрах и доводить модели до продакшена, где их эффект можно измерить на реальных сценариях.

## Контакты

- Telegram — [@andr_iv7](https://t.me/andr_iv7)
- Email — [andr.ivan705@gmail.com](mailto:andr.ivan705@gmail.com)

## Стек технологий

| Направление | Технологии |
| --- | --- |
| Языки и БД | `Python`, `SQL` (`PostgreSQL`), `Bash` |
| Анализ данных и A/B-тесты | `Pandas`, `NumPy`, `SciPy`, `Statsmodels`, `Matplotlib`, `Seaborn` |
| Классический ML | `Scikit-learn`, `CatBoost`, `XGBoost`, `LightGBM`, `Optuna` |
| Deep Learning и NLP | `PyTorch`, `Hugging Face Transformers` (`DistilBERT`, `BiomedBERT`), `Hugging Face Datasets`, `NLTK` |
| Backend и продакшен | `FastAPI`, `Pydantic`, `SQLAlchemy`, `Uvicorn` |
| Инструменты | `Git`, `GitHub`, `Jupyter Notebook`, `Google Colab` |

## 🎓 Образование и курсы

* **МГТУ им. Н. Э. Баумана** — Магистратура (факультет Э4) и Бакалавриат (факультет Э10)
* **Karpov.Courses — Инженер машинного обучения / Start ML** — полный цикл разработки и вывода ML/DL-моделей в продакшен (Python, SQL, классический ML, Deep Learning, FastAPI, A/B-тестирование)

## Мои проекты 👇:

| Название проекта | Описание проекта | Стек |
| :--- | :--- | :--- |
| **Проект 1**<br>Сервис персональных рекомендаций постов ([github](https://github.com/andrivan705-cmd/pet_project_rec_system.git)) | Построение рекомендательной системы (от SQL-бейзлайна и XGBoost до CatBoost с текстовыми эмбеддингами DistilBERT) и REST API сервиса. Проведение двухнедельного онлайн A/B-теста: проверка SRM, бакетирование (100 бакетов), t-тест Уэлча и критерий Манна–Уитни. Прирост онлайн HitRate@5 на +1.318 п.п. (с 70.665% до 71.983%, p < 0.001). | `Python`, `FastAPI`, `PostgreSQL`, `Pandas`, `NumPy`, `SciPy`, `Scikit-learn`, `XGBoost`, `CatBoost`, `Transformers (DistilBERT)` |
| **Проект 2**<br>Сегментация очагов поражения кожи ([github](https://github.com/andrivan705-cmd/pet_project_cv_segmentation.git)) | Построение пайплайна бинарной сегментации дерматоскопических снимков ISIC 2016 (891 пара после очистки дублей по pHash). Реализация архитектуры U-Net со skip-связями и комбинированной функции потерь Dice + Focal Loss, подбор порога бинаризации на валидации (0.55) и анализ ошибок по размерам очагов (<5%, 5–20%, >20%). На тесте достигнуты Dice 0.8758 и IoU 0.7957. | `Python`, `PyTorch`, `OpenCV`, `Albumentations`, `ImageHash`, `NumPy`, `Matplotlib`, `Seaborn` |
| **Проект 3**<br>Классификация предложений медицинских аннотаций PubMed ([github](https://github.com/andrivan705-cmd/pubmed-medical-text-classification)) | Классификация и структурная разметка предложений PubMed RCT20k по пяти риторическим секциям (`BACKGROUND`, `OBJECTIVE`, `METHODS`, `RESULTS`, `CONCLUSIONS`). На тесте BiomedBERT достиг Macro F1 0,8214 (+6,89 п. п. к бейзлайну 0,7525) и Accuracy 0,8771. Инференс на Tesla T4 занял 1,44 мс на текст при батче из 64 предложений. Проведены аудит утечек между сплитами и анализ ошибок на стыке секций. Модель предназначена для структурирования медицинских текстов, не ставит медицинский диагноз и не заменяет врача. | `PyTorch`, `Transformers`, `BiomedBERT`, `TF-IDF`, `LogisticRegression`, `scikit-learn`, `Hugging Face Datasets` |
| **Проект 4**<br>Распознавание медицинской речи и терминов (ASR) ([github](https://github.com/andrivan705-cmd/pet_project_asr_medical_speech)) | Сравнение Wav2Vec2-base и Whisper-small.en на англоязычной медицинской речи по WER, CER, RTF и доле ошибок на медицинских терминах. На тесте после дообучения Whisper WER снизился с 9.28% до 5.19%, доля ошибок на медицинских терминах — с 16.23% до 5.41%. Проведён анализ замен, вставок и удалений. | `Whisper`, `Wav2Vec2`, `PyTorch`, `Hugging Face`, `jiwer` |


