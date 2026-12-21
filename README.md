## Aleksei Shubin — AI Product Specialist

AI-сервисы и автоматизация бизнеса: от поиска проблемы в процессах до работающего решения, которым каждый день пользуются люди.

- 15+ лет в digital и e-commerce: руководил интернет-магазином на 15 000+ товаров, вёл разработку сайтов и сервисов.
- С 2025 года создаю AI-продукты для торговой компании: LLM-ассистенты, распознавание речи, компьютерное зрение, интеграции с CRM, 1С и банками.
- Работаю полным циклом: интервью с сотрудниками → приоритеты → минимальная версия → замеры → доработка по обратной связи.
- Сервисы работают на сайте магазина [alto-parket.ru](https://alto-parket.ru): чат-бот, подбор покрытия по фото, примерка пола.
- СПбГУ, прикладная математика и процессы управления (диплом с отличием) · Karpov.Courses «Инженер машинного обучения».

### Проекты

| Проект | Что решает | Результат |
|---|---|---|
| [**Визуальный поиск товаров по фото (напольные покрытия)**](https://github.com/ShubaAlex/floor-photo-search) | Похожие товары каталога по фото клиента: классификатор рисунка укладки и материала (SigLIP 2 + DINOv2) на 10 613 фото, размеченных вручную; маска пола, цвет в CIELAB | Рисунок: точность 0,953 на незнакомых коллекциях, материал 0,996; «свой» товар на первой странице: 35 → 57 %; работает на сайте: [alto-parket.ru/podbor-po-foto](https://alto-parket.ru/podbor-po-foto/) |
| [**RAG-консультант интернет-магазина**](https://github.com/ShubaAlex/rag-shop-chatbot) | База знаний из голосовых, видео и статей, две версии ответа: RAG (гибридный поиск multi-vector + BM25, RRF) и CAG (вся база в запросе, кэширование у провайдера); интенты, подбор по каталогу, калькулятор, память диалога, оценка нейросетями-судьями | Поиск: нужный раздел в топ-3 у 98 % вопросов; серьёзных ошибок вдвое меньше (22 → 11 из 80); CAG: 0 серьёзных ошибок против 11 у RAG на 122 сценариях; память: 13 → 33 из 40; ответ ~0,04–0,11 ₽; версия с CAG работает на [alto-parket.ru](https://alto-parket.ru) |
| [**AI-Floor**](https://github.com/ShubaAlex/ai-floor-visualizer) | Примерка выбранного пола на фото комнаты в нужной укладке и направлении | ~1,5 ₽ за картинку, разметка маски для дообучения; работает в карточке товара на [alto-parket.ru](https://alto-parket.ru) |
| [**Расшифровка звонков AmoCRM**](https://github.com/ShubaAlex/amocrm-call-transcriber) | Звонок → текст → выжимка и поля сделки. LangGraph, LangChain, fallback-провайдеры | Работает в продакшене, код открыт, 28 тестов |
| [**DeepSeal**](https://github.com/ShubaAlex/deepseal-sales-assistant) | Ассистент отдела продаж в Telegram и Max: КП, счета в 1С, доставки, платёжки, голосовые команды | КП 15 → 2,5 мин, счёт 9,5 → 3,5 мин, до 25 пользователей в день |
| [**Контроль оплат и отгрузок**](https://github.com/ShubaAlex/payment-shipment-control) | Сверка выписок, касс и эквайринга со счетами, платёжки поставщикам из почты, бот команды | 800 тыс. ₽ расхождений найдено до отгрузки, ~40 ПП в день автоматически |
| [**Аналитика продаж с 2015 года**](https://github.com/ShubaAlex/sales-analytics-dashboard) | 11 лет таблиц, 1С и CRM → единая база и дашборд на 14 вкладок с доступом по ролям | Метрики по менеджерам, брендам, клиентам и повторным покупкам |
| [Рекомендательная система постов](https://github.com/ShubaAlex/Post-recommendation-system) | Учебный проект: персонализация ленты по профилю и активности пользователя | Karpov.Courses |

### Стек

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white) ![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?logo=langchain&logoColor=white) ![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white) ![ONNX](https://img.shields.io/badge/ONNX_Runtime-005CED?logo=onnx&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white) ![Telegram](https://img.shields.io/badge/Telegram_Bot_API-26A5E4?logo=telegram&logoColor=white) ![Google Sheets](https://img.shields.io/badge/Google_Sheets_API-34A853?logo=googlesheets&logoColor=white)

LLM (OpenAI-совместимые API, DeepSeek), Speech-to-Text, DINOv2, SigLIP 2, сегментация (ADE20K), AmoCRM API, 1С OData, API банков, ECharts.

### Контакты

Telegram [@shuba_alex](https://t.me/shuba_alex) · lexshubin@gmail.com · Санкт-Петербург / Батуми

---

**In English.** AI Product Specialist with 15+ years in digital and e-commerce. Since 2025 I build AI services for a trading company — LLM assistants, speech-to-text, computer vision, integrations with CRM, ERP and banks — from finding the problem in a process to a tool people use every day. Projects above: visual search by photo (floor pattern and material classifier on 10,613 hand-labelled photos, colour matching, live on the store website), RAG/CAG chatbot with intent routing, catalog search, a purchase calculator and dialog memory, floor visualizer, call transcription (LangGraph), sales assistant, payment reconciliation, sales analytics. The chatbot, search by photo and floor visualizer are live on [alto-parket.ru](https://alto-parket.ru).
