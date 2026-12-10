# Beyond Prompting

[English](README.md) · **Русский**

Полевые заметки и рабочие методы, которые помогают получать от ИИ-агентов реальный и проверенный результат: ясные цели, проверка, границы полномочий и повторяемые skills. Материал для тех, кто уже работает с агентами вроде Claude Code, Codex или Hermes и ищет практику, которую можно применить; для операторов Hermes, которым нужны установка и базовый уровень безопасности; и для агентов, которым дали ссылку на этот репозиторий.

Методы выросли из долгой ежедневной работы с кастомизированным [Hermes Agent](https://hermes-agent.nousresearch.com/). Общая практика подходит любому агенту с инструментами; отдельный раздел о Hermes описывает установку, эксплуатацию и hardening.

**Независимая публикация Данила. Это не официальная документация Nous Research или Hermes Agent, и Nous Research её не одобряла.**

## С чего начать

- **Вам нужны идеи.** Прочитайте [«За пределами промптинга»](readings/beyond-prompting.ru.md), затем выберите материал из каталога ниже.
- **Вы хотите, чтобы агент перенял практику.** Дайте ему [агентский вход](practice/agent-start.ru.md) ([EN](practice/agent-start.en.md)). В нём есть read-only запрос на адаптацию, список маршрутов, запасные пути при нехватке возможностей и проверочные случаи. Агент должен читать только нужный маршрут, а не загружать всю коллекцию в системный промпт.
- **У вас работает Hermes.** Начните с [Hardening Hermes Agent](hermes/hardening.md) (на английском) или, для новой установки, с [эталонной установки](hermes/setup-reference.ru.md).
- **Непонятен термин.** Загляните в [словарь](practice/glossary.ru.md).

Что проверено и что нет — в [VALIDATION.md](VALIDATION.md); что менялось — в [CHANGELOG.md](CHANGELOG.md) (оба на английском).

## Каталог

Область: **Переносимое** работает с любым агентом; **Hermes** относится только к Hermes Agent. EN и RU — языки, на которых есть текст.

| Документ | Что он даёт | Для кого | Область | Языки |
| --- | --- | --- | --- | --- |
| **Эссе** | | | | |
| [За пределами промптинга](readings/beyond-prompting.ru.md) | Чему опытному пользователю ИИ учиться дальше: цели, проверка, инструменты, workflows, полномочия, skills. | Люди | Переносимое | [EN](readings/beyond-prompting.en.md), RU |
| [От способности к полномочию](readings/principles-from-hermes-in-practice.ru.md) | Девять принципов эксплуатации долгоживущего агента, с источниками. | Люди | Переносимое | [EN](readings/principles-from-hermes-in-practice.en.md), RU |
| [Один агент по умолчанию](readings/single-agent-by-default.ru.md) | Основанный на исследованиях тест: когда делегирование окупает координационные издержки. | Люди | Переносимое | [EN](readings/single-agent-by-default.en.md), RU |
| **Практика** | | | | |
| [Агентский вход](practice/agent-start.ru.md) | Запрос на адаптацию, список маршрутов, запасные пути и синтетические проверочные случаи. | Агенты | Переносимое | [EN](practice/agent-start.en.md), RU |
| [Рабочие циклы](practice/operating-loops.ru.md) | Контракты делегирования, продолжения, коррекций, приёмки, неоднозначных результатов и состояний отказа. | Люди, агенты | Переносимое | [EN](practice/operating-loops.en.md), RU |
| [Эффективные контроллеры](practice/efficient-controllers.ru.md) | Меньше лишних вызовов модели за счёт гейтов по событиям, компактного текущего состояния и кеша промпта, без потери владения результатом. | Люди | Переносимое | [EN](practice/efficient-controllers.en.md), RU |
| [Тесты, гейты и ревью](practice/tests-gates-and-reviews.ru.md) | Раунды проверки с финишной чертой, закрытые друг от друга проверяющие, гейты с положительными доказательствами, отгороженные тесты, таргетные и полные прогоны и пять ловушек в одну строку. | Люди, агенты | Переносимое | [EN](practice/tests-gates-and-reviews.en.md), RU |
| [Ревью чужих репозиториев](practice/reviewing-other-repos.ru.md) | Два независимых прохода, состязательный проход и доказательство для каждого утверждения до публикации. | Люди | Переносимое | [EN](practice/reviewing-other-repos.en.md), RU |
| [Извлечение уроков за неделю](practice/weekly-learning-extraction.ru.md) | Превратить неделю сессий в проверенные уроки и небольшие разрешённые исправления. | Люди | Переносимое | [EN](practice/weekly-learning-extraction.en.md), RU |
| [Словарь](practice/glossary.ru.md) | Рабочие термины этих руководств простыми словами. | Люди, агенты | Переносимое | [EN](practice/glossary.en.md), RU |
| **Hermes** | | | | |
| [Hardening Hermes Agent](hermes/hardening.md) | Базовый уровень безопасности и эксплуатации: полномочия, профили, секреты, инструменты, approvals, gateway, MCP, задания без присмотра, восстановление, обновления, приёмочные тесты. | Операторы | Hermes | EN |
| [Эталонная установка](hermes/setup-reference.ru.md) | От пустого хоста до работающей Docker-установки с закреплённым digest; передача установки другому человеку. | Операторы | Hermes | [EN](hermes/setup-reference.en.md), RU |
| [Эксплуатация](hermes/operations.ru.md) | Как месяцами держать систему здоровой: проверки, тревожные признаки, обновление и откат, хранилище состояния, бэкапы, алерты. | Операторы | Hermes | [EN](hermes/operations.en.md), RU |
| [Identity, память и контекст](hermes/identity-memory-context.ru.md) | Что класть в SOUL, архитектурные заметки, память, skills и заметки; лимиты размера; самоизменяемая identity в Git. | Операторы | Hermes | [EN](hermes/identity-memory-context.en.md), RU |
| [Hermes и coding agent](hermes/coding-agent-operator.ru.md) | Рабочий контракт для coding agent, который обслуживает развёртывание Hermes. | Операторы, coding agents | Hermes | [EN](hermes/coding-agent-operator.en.md), RU |
| [Форк Hermes простыми словами](hermes/fork.ru.md) | Что форк Данила меняет по сравнению с upstream, чего он стоит и когда достаточно стандартного upstream. | Операторы | Hermes | [EN](hermes/fork.en.md), RU |
| [Локальное распознавание речи](hermes/local-speech-to-text.ru.md) | Почему одна установка перешла с Whisper на Parakeet для шумных голосовых и как повторить тест. | Операторы | Hermes | [EN](hermes/local-speech-to-text.en.md), RU |
| **Skills** | | | | |
| [contribution-review](skills/contribution-review/SKILL.md) | Проверить каждое техническое утверждение до публикации ревью, PR, issue или комментария в чужом репозитории. | Агенты | Переносимое | EN |
| [public-contribution-integrity](skills/public-contribution-integrity/SKILL.md) | Проверить любой публичный push, PR, issue, комментарий или релиз на происхождение, приватность и точность публикации. | Агенты | Переносимое | EN |
| [simplify-system](skills/simplify-system/SKILL.md) | Read-only ревью одного разросшегося поведения: к одному источнику истины и одному пути решения. | Агенты | Переносимое | EN |
| [archive-gated-destructive-cleanup](skills/archive-gated-destructive-cleanup/SKILL.md) | Классифицировать, архивировать и проверить перед любым массовым удалением. | Агенты | Переносимое | EN |
| [weekly-learning-extraction](skills/weekly-learning-extraction/SKILL.md) | Извлечь уроки из недели сессий и предложить минимальные исправления. | Агенты | Переносимое | EN |
| [runtime-automation-governance](skills/runtime-automation-governance/SKILL.md) | Проверить cron jobs, hooks, plugins и сервисы: реальные возможности, расписание, владение и пути алертов. | Агенты | Переносимое, примеры для Hermes | EN |
| [memory-skill-boundary-hygiene](skills/memory-skill-boundary-hygiene/SKILL.md) | Держать всегда загружаемую память маленькой и переносить факты к их владельцам. | Агенты | Переносимое, примеры для Hermes | EN |
| [live-state-store-maintenance](skills/live-state-store-maintenance/SKILL.md) | Диагностировать, сохранить, починить и сжать живое SQLite-хранилище сессий, не повредив его. | Агенты | Переносимое, примеры для Hermes | EN |
| [hermes-hardening](skills/hermes-hardening/SKILL.md) | Процедура для агента к руководству Hardening Hermes Agent: оценка, план, применение, проверка. | Агенты | Hermes | EN |
| **Шаблоны** | | | | |
| [SOUL.template.md](templates/SOUL.template.md) | Каркас файла identity агента. | Операторы | Hermes | EN |
| [ARCHITECTURE.template.md](templates/ARCHITECTURE.template.md) | Каркас заметок о каналах, маршрутизации и владении. | Операторы | Hermes | EN |
| [compose.example.yaml](templates/compose.example.yaml) | Пример Docker Compose с пояснениями для эталонной установки. | Операторы | Hermes | EN |

## Как пользоваться skills

Каждый skill — это папка с файлом `SKILL.md` в открытом формате [Agent Skills](https://agentskills.io/specification). Skill можно прочитать как документ, ничего не устанавливая. Установка — постоянное изменение вашего агента: сначала прочитайте skill и устанавливайте его, только если действительно этого хотите. Агенту для установки нужен явный мандат. Убедитесь, что установщик вашего агента поддерживает приведённый ниже синтаксис в вашей версии, и никогда не обходите его сканирование и подтверждение.

### Hermes

```bash
hermes skills install djagya/beyond-prompting/skills/hermes-hardening
```

Вместо `hermes-hardening` подставьте имя любого skill из каталога. Hardening skill начинайте с read-only оценки:

```text
/hermes-hardening Assess this Hermes deployment. Do not change state.
```

Установка skill или чтение репозитория делают процедуру доступной, но **не** разрешают менять развёртывание.

### Claude Code

Скопируйте папку skill в `~/.claude/skills/<name>/` для всех своих проектов или в `.claude/skills/<name>/` внутри одного проекта ([документация Claude Code о skills](https://code.claude.com/docs/en/skills)):

```bash
git clone https://github.com/djagya/beyond-prompting.git
mkdir -p ~/.claude/skills
cp -R beyond-prompting/skills/contribution-review ~/.claude/skills/
```

После этого Claude Code использует skill, когда задача совпадает с его описанием, или вы вызываете его командой `/contribution-review`.

### Codex и другие агенты

Codex читает skills из `~/.agents/skills/<name>/` для пользователя и из `.agents/skills/<name>/` в репозитории ([документация Codex о skills](https://developers.openai.com/codex/skills)). Для любого другого агента с поддержкой Agent Skills скопируйте папку в каталог skills вашего агента.

### Репозиторий как контекст проекта

Чтобы использовать весь репозиторий как контекст, клонируйте его и работайте внутри checkout: совместимый агент найдёт корневой [`AGENTS.md`](AGENTS.md). Репозиторий следует двум открытым соглашениям: [`AGENTS.md`](https://agents.md/) для инструкций проекта и [`SKILL.md`](https://agentskills.io/specification) для процедур, написанных по [рекомендациям для авторов skills](https://agentskills.io/skill-creation/best-practices). Голая ссылка на репозиторий — справочный материал, а не разрешение действовать; если запрошенное действие неясно, агенту по умолчанию следует ограничиться read-only оценкой.

## Лицензия

Весь текст (эссе, руководства и корневые документы) распространяется по лицензии [CC BY 4.0](LICENSE): его можно использовать и переделывать с указанием Данила как автора и ссылкой на этот репозиторий. Скрипт проверки, skills и шаблоны распространяются по [лицензии MIT](LICENSE-CODE), поэтому их можно копировать в свою установку.

## Участие

Исправления, контрпримеры и отчёты о вашей собственной установке приветствуются. См. [CONTRIBUTING.md](CONTRIBUTING.md); вклад распространяется на тех же лицензионных условиях. О проблемах безопасности сообщайте приватно, как описано в [SECURITY.md](SECURITY.md).

## Авторство и происхождение

Данил и Sera разработали эти материалы на основе общего опыта практики. Sera — кастомизированный ИИ-ассистент на базе Hermes — помогала с синтезом, черновиками, переводом, редактурой и проверкой процедур. Ответственность за опубликованный текст несёт Данил.

Названия **отбор до канонизации (selection before canonization)** и **инверсия смыслового владения (Semantic Ownership Inversion)** обозначают закономерности, замеченные в этой практике. Мы не претендуем на первенство открытия. Методы также опираются на устоявшуюся практику assurance cases, распределённых систем, архитектуры ПО и безопасности ИИ, цитируемую в эссе.
