# Onesteam-cmd

Разрабатываю backend-, AI- и game-dev проекты с упором на архитектуру, автоматизацию, воспроизводимость и проверяемое поведение систем.

Основные направления: **C# / .NET, Python, C++, Unreal Engine, Docker, LLM integration, data pipelines и runtime tooling**.

## Проекты

### [AI Sandbox Engine](https://github.com/Onesteam-cmd/AI-Sandbox-Engine)

Модульное AI-ядро для игровых симуляций с детерминированным состоянием мира и provider-neutral AI pipeline.

- C# / .NET 10
- детерминированный authoritative world state
- typed commands / events / identities
- perception, conversation, prompt budgeting и structured model pipeline
- Host Runtime с admission / selection / acknowledgement / settlement / recovery semantics
- 782 автоматических теста

### [CS Demo Coach](https://github.com/Onesteam-cmd/cs-demo-coach)

Многоуровневый анализатор матчей Counter-Strike 2 по demo-файлам: от парсинга событий до тактического контекста и структурированного AI-assisted review.

- Python / PowerShell
- awpy / demoparser2
- pandas / NumPy / Parquet
- mechanics, utility, trade, macro и tactical analyzers
- progress tracking и HTML dashboard
- versioned JSON contracts, round cards и optional LLM judge

### [Media Streaming Project](https://github.com/Onesteam-cmd/media-streaming-project)

Self-hosted медиасервис с поиском, загрузкой и потоковым воспроизведением.

- Python / FastAPI
- Docker
- React Native / Expo
- интеграция с внешними источниками и media pipeline
- авторизация, медиатека и streaming API

## Технологии

`C#` · `.NET 10` · `Python` · `C++` · `PowerShell` · `Unreal Engine` · `Docker` · `WSL` · `Git` · `xUnit` · `FastAPI` · `React Native` · `JSON contracts` · `LLM orchestration`

Сейчас основной развиваемый проект — интеграция AI Sandbox Engine с Unreal Engine и построение поверх него процедурной detective simulation.