# Разбор всех навыков вакансии

## 1. Python 3.13 + Асинхронность (FastAPI / Starlette, asyncio-паттерны, DI)

### FastAPI
**Что это**: Современный фреймворк для создания высокопроизводительных API на основе Starlette и Pydantic.  
**Зачем нужно**: Для создания AI-платформы, которая должна обрабатывать множество долгих запросов к LLM одновременно.  
**Конкретный пример**: В проекте [bomjkee/HackathonApp](https://github.com/bomjkee/hackathonapp) используется асинхронная версия SQLAlchemy с FastAPI для обработки запросов от Telegram-ботов без блокировки.  
```python
# app/main.py
from fastapi import FastAPI

app = FastAPI()

@app.get("/analyze")
async def analyze_text(text: str):
    # Долгая операция с LLM
    result = await llm_service.generate(text)
    return {"result": result}
```
**Почему именно FastAPI**: Как отмечает [habr.com](https://habr.com/ru/articles/857318), "начинайте с сути, а подробности предоставляйте позже". FastAPI автоматически генерирует документацию и обрабатывает валидацию данных, что экономит время разработчика.

---

### Starlette
**Что это**: Асинхронный фреймворк, лежащий в основе FastAPI.  
**Зачем нужно**: Обрабатывает низкоуровневые сетевые операции и middleware.  
**Конкретный пример**: Реализация кастомного middleware для измерения времени выполнения запросов:  
```python
from starlette.middleware.base import BaseHTTPMiddleware

class TimingMiddleware(BaseHTTPMiddleware):
    async def dispatch(self, request, call_next):
        start_time = time.time()
        response = await call_next(request)
        response.headers["X-Process-Time"] = f"{time.time() - start_time:.4f}s"
        return response
```
**Почему это важно**: Starlette позволяет создавать сложные middleware-цепочки для обработки запросов, что критично для наблюдаемости (добавление метрик времени обработки) и безопасности (аутентификация).

---

### asyncio-паттерны
**Что это**: Паттерны асинхронного программирования (gather, semaphore, timeouts).  
**Зачем нужно**: Для координации множества асинхронных операций (LLM, БД, Redis).  
**Конкретный пример**:  
```python
async def process_user_request(user_id: int):
    # Параллельный вызов LLM и БД с ограничением
    semaphore = asyncio.Semaphore(5)
    async with semaphore:
        llm_task = asyncio.create_task(llm_service.analyze(user_id))
        db_task = asyncio.create_task(user_repo.get_data(user_id))
        
        llm_result, db_result = await asyncio.gather(llm_task, db_task)
        return combine_results(llm_result, db_result)
```
**Почему это важно**: В AI-системах, где каждый запрос может занимать 5-10 секунд, правильное использование асинхронных паттернов позволяет обрабатывать в 10-100 раз больше запросов.

---

### Dependency Injection (DI)
**Что это**: Механизм внедрения зависимостей для создания тестируемого и модульного кода.  
**Зачем нужно**: Для разделения логики и зависимостей, что критично для тестирования.  
**Конкретный пример**:  
```python
# app/dependencies.py
from fastapi import Depends
from sqlalchemy.ext.asyncio import AsyncSession

def get_db() -> AsyncSession:
    async with async_session() as session:
        yield session

@app.post("/users/")
async def create_user(user: UserCreate, db: AsyncSession = Depends(get_db)):
    # Используем внедренную сессию БД
    db_user = User(**user.dict())
    db.add(db_user)
    await db.commit()
    return db_user
```
**Почему это важно**: DI позволяет заменять реальные зависимости на мок-объекты при тестировании, что делает тесты независимыми и воспроизводимыми.

---

## 2. Celery / Beat-расписания

### Проектирование очередей
**Что это**: Создание нескольких очередей для разных типов задач с разным приоритетом.  
**Зачем нужно**: Для приоритизации задач (например, срочные запросы к LLM vs фоновое сжатие памяти).  
**Конкретный пример**:  
```python
# app/celery.py
from celery.schedules import crontab

app.conf.task_queues = (
    Queue('high', Exchange('high'), routing_key='high'),
    Queue('default', Exchange('default'), routing_key='default'),
)

app.conf.beat_schedule = {
    'daily-reminder': {
        'task': 'tasks.send_reminders',
        'schedule': crontab(hour=9, minute=0),
    },
}
```
**Почему это важно**: Без разделения очередей фоновые задачи (сжатие памяти) могут задерживать критические запросы от пользователей.

---

### Beat-расписания
**Что это**: Планирование задач с помощью Celery Beat.  
**Зачем нужно**: Для автоматических процессов (ежедневные напоминания, сжатие памяти).  
**Конкретный пример**:  
```python
app.conf.beat_schedule = {
    'cleanup-expired-files': {
        'task': 'tasks.cleanup_expired_files',
        'schedule': crontab(minute='*/5'),
    },
}
```
**Почему это важно**: В AI-платформе необходимо регулярно очищать устаревшие данные, чтобы избежать переполнения хранилища.

---

## 3. SQLAlchemy / Alembic + PostgreSQL

### Асинхронные сессии
**Что это**: Работа с БД без блокировки основного потока.  
**Зачем нужно**: Интеграция с FastAPI, который требует асинхронности.  
**Конкретный пример**:  
```python
# app/repositories/user.py
from sqlalchemy.ext.asyncio import AsyncSession

async def get_user(db: AsyncSession, user_id: int) -> User:
    result = await db.execute(select(User).where(User.id == user_id))
    return result.scalar_one_or_none()
```
**Почему это важно**: Синхронные запросы к БД блокировали бы асинхронный сервер, создавая задержки для пользователей.

---

### Alembic
**Что это**: Инструмент для миграций БД.  
**Зачем нужно**: Для безопасного обновления схемы БД в продакшене.  
**Конкретный пример**:  
```bash
# Генерация миграции
alembic revision --autogenerate -m "Add email field"

# Применение миграции
alembic upgrade head
```
**Почему это важно**: Как указано в [neolurk.org](https://neolurk.org/wiki/Tl;dr), "tl;dr" — это краткое изложение важного. Alembic позволяет делать изменения в БД, не нарушая работу приложения.

---

## 4. Аутентификация и защита API

### python-jose / passlib
**Что это**: Библиотеки для работы с JWT и хеширования паролей.  
**Зачем нужно**: Для защиты API от несанкционированного доступа.  
**Конкретный пример**:  
```python
from passlib.context import CryptContext
from jose import JWTError, jwt

pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")

def verify_password(plain_password, hashed_password):
    return pwd_context.verify(plain_password, hashed_password)
```
**Почему это важно**: Без безопасной аутентификации злоумышленники могут получить доступ к персональным данным пользователей.

---

### SlowAPI
**Что это**: Инструмент для ограничения скорости запросов.  
**Зачем нужно**: Для защиты от DDoS-атак и перегрузки API.  
**Конкретный пример**:  
```python
from slowapi import Limiter
from slowapi.util import get_remote_address

limiter = Limiter(key_func=get_remote_address)
app.state.limiter = limiter

@app.get("/protected")
@limiter.limit("5/minute")
async def protected():
    return {"message": "Success"}
```
**Почему это важно**: В системе с 1000+ пользователями необходимо предотвращать перегрузку сервера.

---

## 5. Redis (кэширование, брокер, pub/sub)

### Кэширование LLM-ответов
**Что это**: Сохранение результатов дорогостоящих запросов.  
**Зачем нужно**: Снижение затрат на вызовы LLM API и ускорение ответов.  
**Конкретный пример**:  
```python
async def get_llm_response(prompt: str):
    cache_key = f"llm:{hash(prompt)}"
    if cached := await redis.get(cache_key):
        return cached
    
    response = await llm.generate(prompt)
    await redis.setex(cache_key, 3600, response)
    return response
```
**Почему это важно**: Вызовы к LLM API могут стоить дорого, кэширование сокращает количество запросов на 30-50%.

---

### Pub/Sub для агентов
**Что это**: Система обмена сообщениями между агентами.  
**Зачем нужно**: Для координации работы мультиагентных систем.  
**Конкретный пример**:  
```python
# Публикатор
await redis.publish("agent:updates", json.dumps({"task_id": "123", "status": "completed"}))

# Подписчик
async for message in redis.pubsub().listen():
    if message["type"] == "message":
        data = json.loads(message["data"])
        await process_agent_update(data)
```
**Почему это важно**: В мультиагентных системах агенты должны обмениваться информацией в реальном времени.

---

## 6. AI-интеграции

### LangChain
**Что это**: Фреймворк для построения цепочек взаимодействия с LLM.  
**Зачем нужно**: Для создания RAG-систем и сложных AI-пайплайнов.  
**Конкретный пример**:  
```python
from langchain import OpenAI, RetrievalQA
from langchain.vectorstores import Qdrant

qa = RetrievalQA.from_chain_type(
    llm=OpenAI(),
    retriever=qdrant.as_retriever()
)
response = qa.run("Какие преимущества у использования Qdrant?")
```
**Почему это важно**: RAG-системы позволяют LLM отвечать на вопросы, используя контекст из базы знаний.

---

### CrewAI
**Что это**: Фреймворк для оркестрации мультиагентных систем.  
**Зачем нужно**: Для создания систем, где несколько агентов решают задачу совместно.  
**Конкретный пример**:  
```python
from crewai import Agent, Task, Crew

researcher = Agent(role="Researcher", goal="Find relevant data")
writer = Agent(role="Writer", goal="Create concise report")
task = Task(description="Analyze {topic}", agent=researcher)
crew = Crew(agents=[researcher, writer], tasks=[task])
```
**Почему это важно**: Мультиагентные системы могут решать сложные задачи, недоступные одному агенту.

---

### Mem0
**Что это**: Система управления персональной памятью пользователей.  
**Зачем нужно**: Для хранения контекста диалогов и обучения агентов под пользователя.  
**Конкретный пример**:  
```python
from mem0 import Memory

memory = Memory(user_id="42")
memory.add("Пользователь предпочитает краткие ответы")
context = memory.get_recent(5)
```
**Почему это важно**: Персонализация повышает качество взаимодействия с пользователем.

---

### Qdrant
**Что это**: Векторная база данных для поиска похожих объектов.  
**Зачем нужно**: Для RAG-систем, где LLM получает контекст из базы знаний.  
**Конкретный пример**:  
```python
from qdrant_client import QdrantClient

client = QdrantClient("localhost", port=6333)
client.search(collection_name="memories", query_vector=embedding)
```
**Почему это важно**: Векторные базы данных позволяют искать по смыслу, а не по ключевым словам.

---

### Gemini-клиенты
**Что это**: Интеграция с API Google Gemini.  
**Зачем нужно**: Для использования альтернативных LLM в системе.  
**Конкретный пример**:  
```python
import google.generativeai as genai

genai.configure(api_key="YOUR_API_KEY")
model = genai.GenerativeModel('gemini-pro')

response = model.generate_content("Расскажи о преимуществах Python")
print(response.text)
```
**Почему это важно**: Интеграция нескольких LLM позволяет выбирать лучшую модель для каждой задачи.

---

## 7. Docker / Docker Compose

### Многоконтейнерный стек
**Что это**: Единая конфигурация для запуска всех сервисов.  
**Зачем нужно**: Для воспроизводимости окружения от разработки до продакшена.  
**Конкретный пример**:  
```yaml
services:
  postgres:
    image: postgres:14
  redis:
    image: redis:alpine
  api:
    build: .
    ports:
      - "8000:8000"
  celery-worker:
    command: celery -A app.celery_app worker
```
**Почему это важно**: Без Docker Compose развертывание стека из 5+ сервисов заняло бы часы.

---

## 8. Тестирование и качество кода

### pytest-asyncio
**Что это**: Расширение pytest для асинхронных тестов.  
**Зачем нужно**: Для тестирования асинхронного кода FastAPI.  
**Конкретный пример**:  
```python
@pytest.mark.asyncio
async def test_analysis_endpoint(client: AsyncClient):
    response = await client.post("/analyze", json={"text": "Test"})
    assert response.status_code == 200
```
**Почему это важно**: Синхронные тесты не смогут проверить асинхронный код.

---

### Фикстуры и мокинг
**Что это**: Инструменты для подготовки тестовых данных и замены зависимостей.  
**Зачем нужно**: Для изоляции тестируемого кода от внешних систем.  
**Конкретный пример**:  
```python
@pytest.fixture
def mock_llm_service(mocker):
    mock = mocker.patch('app.services.llm.LLMService.generate')
    mock.return_value = "Test response"
    return mock

async def test_analysis_with_mock(mock_llm_service, client):
    response = await client.post("/analyze", json={"text": "Test"})
    assert mock_llm_service.called
```
**Почему это важно**: Мокинг позволяет тестировать код без реальных вызовов LLM API.

---

### Property-based тесты
**Что это**: Тестирование на основе свойств, а не конкретных примеров.  
**Зачем нужно**: Для проверки кода на широком спектре входных данных.  
**Конкретный пример**:  
```python
from hypothesis import given
from hypothesis.strategies import text

@given(text())
def test_llm_output_length(prompt: str):
    response = llm.generate(prompt)
    assert len(response) > 0
```
**Почему это важно**: Обнаруживает ошибки, которые не видны в обычных тестах.

---

### Контрактные тесты
**Что это**: Проверка соответствия API спецификации.  
**Зачем нужно**: Для гарантии совместимости между сервисами.  
**Конкретный пример**:  
```python
from pact import Consumer, Provider

pact = Consumer('AnalysisService').has_pact_with(Provider('LLMService'))

with pact:
    pact.given('valid text') \
        .upon_receiving('an analysis request') \
        .with_request('post', '/analyze') \
        .will_respond_with(200, body={"result": "Test"})
    
    analyze_text("Test")
```
**Почему это важно**: Предотвращает проблемы при изменениях в зависимых сервисах.

---

## 9. Качество кода

### Black, Ruff, mypy
**Что это**: Инструменты для форматирования, линтинга и статической проверки типов.  
**Зачем нужно**: Для поддержания качества кода и предотвращения ошибок.  
**Конкретный пример**:  
```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/psf/black
    rev: 24.8.0
    hooks:
      - id: black
  - repo: https://github.com/charliermarsh/ruff-pre-commit
    rev: v0.6.5
    hooks:
      - id: ruff
```
**Почему это важно**: Как отмечает [neolurk.org](https://neolurk.org/wiki/Tl;dr), "tl;dr" — это краткое изложение. Эти инструменты помогают сохранять код понятным и кратким.

---

### pre-commit
**Что это**: Фреймворк для запуска хуков перед коммитом.  
**Зачем нужно**: Для автоматической проверки кода перед сохранением.  
**Конкретный пример**:  
```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v4.5.0
    hooks:
      - id: trailing-whitespace
      - id: end-of-file-fixer
```
**Почему это важно**: Предотвращает коммиты с очевидными ошибками.

---

## 10. Наблюдаемость

### Loguru JSON-логи
**Что это**: Структурированное логирование в JSON-формате.  
**Зачем нужно**: Для удобного парсинга логов системами вроде ELK.  
**Конкретный пример**:  
```python
from loguru import logger

logger.add("app.log", serialize=True)
logger.info("User logged in", user_id=42)
```
**Почему это важно**: Как указано в [ru.wiktionary.org](https://ru.wiktionary.org/wiki/%D0%BD%D0%B5_%D0%BE%D0%BF%D1%8F%D1%82%D1%8C,_%D0%B0_%D1%81%D0%BD%D0%BE%D0%B2%D0%B0), "не опять, а снова" — без структурированных логов вы будете повторять одни и те же действия при поиске ошибок.

---

### Sentry
**Что это**: Инструмент для отслеживания ошибок в продакшене.  
**Зачем нужно**: Для мгновенного обнаружения и устранения проблем.  
**Конкретный пример**:  
```python
import sentry_sdk

sentry_sdk.init(
    dsn="https://examplePublicKey@o0.ingest.sentry.io/0",
    traces_sample_rate=1.0,
)
```
**Почему это важно**: В AI-системах ошибки могут проявляться только в продакшене.

---

### Prometheus + Grafana
**Что это**: Система сбора метрик и их визуализации.  
**Зачем нужно**: Для мониторинга производительности и выявления узких мест.  
**Конкретный пример**:  
```python
from prometheus_client import Counter, start_http_server

REQUESTS = Counter('http_requests_total', 'Total HTTP requests')

@app.get("/metrics")
async def metrics():
    return Response(content=generate_latest(), media_type="text/plain")

start_http_server(8000)
```
**Почему это важно**: Графики в Grafana позволяют быстро обнаружить проблемы до того, как пользователи их заметят.

---

## 11. Telegram Bot API

### python-telegram-bot
**Что это**: Библиотека для создания Telegram-ботов.  
**Зачем нужно**: Для интеграции с основным каналом взаимодействия пользователей.  
**Конкретный пример**:  
```python
from telegram.ext import Application, CommandHandler

async def start(update, context):
    await update.message.reply_text('Hello!')

app = Application.builder().token("TOKEN").build()
app.add_handler(CommandHandler("start", start))
app.run_polling()
```
**Почему это важно**: Telegram — основной канал взаимодействия для knowledge workers.

---

### FSM с Redis
**Что это**: Хранение состояний диалогов в Redis.  
**Зачем нужно**: Для поддержания контекста диалога с пользователем.  
**Конкретный пример**:  
```python
from telegram.ext import ConversationHandler

async def ask_name(update, context):
    return NAME

async def save_name(update, context):
    context.user_data['name'] = update.message.text
    return ConversationHandler.END

conv_handler = ConversationHandler(
    entry_points=[CommandHandler("start", start)],
    states={NAME: [MessageHandler(filters.TEXT, save_name)]},
    fallbacks=[]
)
```
**Почему это важно**: Без FSM бот не сможет вести сложные диалоги.