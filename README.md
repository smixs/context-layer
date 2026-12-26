<p align="center">
  <img src="assets/social-preview.png" width="100%" alt="context-layer: не заставляйте агента угадывать. Соберите ему карту, словарь и проверки">
</p>

<p align="center">
  <a href="#установка"><img alt="Claude Code skill" src="https://img.shields.io/badge/Claude_Code-skill-F25C1F?style=for-the-badge&labelColor=141414"></a>
  <a href="#установка"><img alt="Codex ready" src="https://img.shields.io/badge/Codex-ready-8B6CF2?style=for-the-badge&labelColor=141414"></a>
  <a href="#установка"><img alt="Cursor ready" src="https://img.shields.io/badge/Cursor-ready-C5EE4E?style=for-the-badge&labelColor=141414"></a>
  <a href="#установка"><img alt="Gemini CLI ready" src="https://img.shields.io/badge/Gemini_CLI-ready-9FE3C8?style=for-the-badge&labelColor=141414"></a>
  <a href="LICENSE"><img alt="CC BY 4.0 license" src="https://img.shields.io/badge/license-CC_BY_4.0-EEEEEC?style=for-the-badge&labelColor=141414"></a>
</p>

<h3 align="center">Скилл, который собирает агенту контекстный слой: один AGENTS.md, карту проектов, словарь ваших слов и проверки.<br>Агент перестаёт угадывать и начинает работать по-вашему.</h3>

<p align="center">
  <a href="#что-это"><b>Что это</b></a> ·
  <a href="#установка"><b>Установка</b></a> ·
  <a href="#как-запустить"><b>Как запустить</b></a> ·
  <a href="#лучшие-практики-ax"><b>Практики AX</b></a> ·
  <a href="#семь-шагов"><b>Семь шагов</b></a> ·
  <a href="#что-получится"><b>Что получится</b></a> ·
  <a href="#источники"><b>Источники</b></a> ·
  <a href="#in-english"><b>English</b></a>
</p>

## Что это

Контекстный слой - всё, что агент читает до начала работы: правила, карта проектов, словарь ваших слов, скиллы и проверки. Когда слоя нет, агент не переспрашивает, а уверенно угадывает. Этот скилл для Claude Code, Codex, Cursor и Gemini CLI собирает слой за вас:

- находит все файлы с правилами в ваших папках и показывает, где правила повторяются и спорят друг с другом;
- сводит их в один AGENTS.md: короткую карту примерно на сто строк вместо простыни;
- добавляет карту проектов, словарь ваших слов и проверки, которые ловят ошибку агента раньше вас.

**Для кого:** для всех, у кого правила для агента разрослись по нескольким файлам (`CLAUDE.md`, `AGENTS.md`, `GEMINI.md`, `.cursorrules`), а агент всё равно делает по-своему. Подарок зрителям вебинара «Не заставляйте агента угадывать» (НейроМастерская, 17 декабря 2026).

## Установка

Одна команда в папке проекта:

```bash
npx skills add smixs/context-layer
```

Установщик спросит, для каких агентов ставить. Можно сразу указать своего:

| Агент | Команда | Куда ляжет скилл |
|---|---|---|
| **Claude Code** | `npx skills add smixs/context-layer -a claude-code` | `.claude/skills/ax/` |
| **Codex** | `npx skills add smixs/context-layer -a codex` | `.agents/skills/ax/` |
| **Cursor** | `npx skills add smixs/context-layer -a cursor` | `.agents/skills/ax/` |
| **Gemini CLI** | `npx skills add smixs/context-layer -a gemini-cli` | `.agents/skills/ax/` |

Добавьте `-g`, чтобы скилл работал во всех проектах, а не только в текущем.

<details>
<summary><b>Без npx: скопировать папку руками</b></summary>

```bash
git clone https://github.com/smixs/context-layer.git /tmp/context-layer
cp -R /tmp/context-layer/ax ~/.agents/skills/   # Codex, Cursor, Gemini CLI и другие
cp -R /tmp/context-layer/ax ~/.claude/skills/   # Claude Code
```

Другой агент: положите папку `ax` в его папку скиллов (смотрите документацию агента). Можно и без установки: скажите агенту «прочитай ax/SKILL.md и сделай по нему».

</details>

## Как запустить

Откройте агента в папке, которую хотите привести в порядок, и напишите:

> **собери мне контекстный слой**

Короткая команда - `ax`: агент посмотрит папку, ничего не меняя, и покажет, где ему приходится угадывать. Сработают и такие просьбы:

```text
сделай AX для нашей утилиты: агент путает команды
переведи мои CLAUDE.md на AGENTS.md
агент угадывает и не слушается правил, почисти их
сожми мой AGENTS.md в карту на сто строк
```

В Codex назовите скилл прямо: `$ax собери мне контекстный слой`. Новые версии Codex по умолчанию подбирают скилл по имени, а не по описанию. В Claude Code можно набрать `/ax`.

Раньше скилл назывался `context-layer`. Если ставили его до 26 декабря 2026, удалите старую папку `context-layer` и поставьте заново той же командой.

## Лучшие практики AX

AX (agent experience) - то же, что UX, только для агента. В UX правило «не заставляй думать», в AX - «не заставляй угадывать» (don't make me guess). Кроме сборки контекстного слоя скилл умеет ещё три вещи:

| Просьба | Что сделает агент | Подробности |
|---|---|---|
| «какие лучшие практики AX?» | двенадцать правил, у каждого причина | [`SKILL.md`](ax/SKILL.md) |
| «сделай наш CLI, API или сайт удобным для агента» | проверит ошибки, вывод, параметры и опасные действия на настоящей задаче | [`tools-and-services.md`](ax/references/tools-and-services.md) |
| «агент врёт, что готово, и не слушается» | найдёт причину по симптому и предложит лечение | [`symptoms.md`](ax/references/symptoms.md) |

## Семь шагов

<p align="center">
  <img src="assets/steps.png" width="100%" alt="Семь шагов скилла: опись, один источник, корень-карта, карта проектов, словарь, вложенные файлы и скиллы, проверки, итоговый отчёт">
</p>

Агент идёт по шагам по порядку и после каждого показывает, что изменил.

| Шаг | Что делает агент | Подробности |
|---|---|---|
| **1. Опись** | Все файлы правил, сколько в них строк, где дубли и противоречия. До вашего «да» агент ничего не меняет. | [`inventory.md`](ax/references/inventory.md) |
| **2. Один источник правды** | Всё переезжает в AGENTS.md. Claude Code читает AGENTS.md, только если рядом нет CLAUDE.md, поэтому два файла незаметно расходятся. Старые файлы агент удаляет только с вашего согласия. | [`one-source.md`](ax/references/one-source.md) |
| **3. Корень - карта** | Корневой AGENTS.md сжимается примерно до ста строк. В нём таблица «делаешь X - читай Y», подробности лежат в других файлах. | [`root-map.md`](ax/references/root-map.md) |
| **4. Карта проектов** | `MOC.md`: для каждого проекта где лежит, в каком состоянии, кто отвечает, и одна строка о том, зачем туда заглядывать. | [`project-map.md`](ax/references/project-map.md) |
| **5. Словарь** | `glossary.md`: ваши слова, которые модель поймёт по-своему: внутренние названия, жаргон команды. Значения агент спрашивает у вас и сам их не придумывает. | [`glossary.md`](ax/references/glossary.md) |
| **6. Вложенные файлы и скиллы** | Отдельный AGENTS.md получает только папка, которая правда отличается от остальных. Повторяющиеся процедуры (выпуск версии, отчёт) становятся скиллами. | [`nesting-and-skills.md`](ax/references/nesting-and-skills.md) |
| **7. Правила в проверки** | Всё, что может проверить машина, уходит в линтер, тест или хук. В тексте остаются только решения, где нужно суждение. В конце агент чистит повторы и крик капсом и показывает, сколько строк было и сколько стало. | [`checks-and-audit.md`](ax/references/checks-and-audit.md) |

### Почему агент всё время спрашивает вас

Каждый шаг идёт отдельным коммитом в git, поэтому любой шаг можно откатить. Строки, которые агент написал сам, он отдаёт вам на подтверждение. Причина в исследовании ETH Zurich ([arXiv 2602.11988](https://arxiv.org/abs/2602.11988)): с файлами правил агенты чаще проваливали задачи, а работа стоила больше чем на 20% дороже. Хуже всех оказались файлы, которые сгенерировала сама модель. Авторы советуют писать правила руками и только самое нужное.

## Что получится

| Было | Стало |
|---|---|
| Несколько файлов правил, которые повторяют и опровергают друг друга | Один `AGENTS.md`, старые файлы удалены или сведены к ссылке, с вашего согласия |
| Длинная простыня, которую агент читает каждый раз целиком | Корень примерно на сто строк: таблица «делаешь X - читай Y» |
| Агент ищет нужный проект наугад | `MOC.md`: путь, состояние, кто отвечает, зачем туда идти |
| Модель понимает ваши слова по-своему | `glossary.md`: значения дали вы, а не модель |
| «Не забудь прогнать тесты» строкой в правилах | Линтер, тест или хук, который падает с понятной подсказкой |

Примерно так выглядит папка после прогона:

```text
ваша-папка/
├── AGENTS.md         карта на сто строк: «делаешь X - читай Y»
├── MOC.md            проекты: где лежит, состояние, кто отвечает
├── glossary.md       ваши слова и их значения
├── billing/
│   └── AGENTS.md     только то, чем эта папка отличается
└── .agents/skills/   повторяемые процедуры: выпуск версии, отчёт
```

В конце агент присылает один отчёт: таблицу «было и стало» (файлы, строки, сколько строк агент читает на старте), что куда переехало, какие проверки добавлены, какие вопросы остались, дату следующей сверки и как откатить каждый шаг.

## Что внутри

Скилл лежит в папке [`ax/`](ax/). Вход - [`SKILL.md`](ax/SKILL.md): он ведёт агента по шагам и на каждом шаге отправляет в нужный справочник.

| Файл | О чём |
|---|---|
| [`SKILL.md`](ax/SKILL.md) | проверка «где агент угадывает», практики AX, семь шагов с условием готовности, частые ошибки |
| [`inventory.md`](ax/references/inventory.md) | где искать файлы правил, какой инструмент что читает и когда, форма отчёта |
| [`one-source.md`](ax/references/one-source.md) | как свести всё в AGENTS.md и проверить, что каждый агент его правда читает |
| [`root-map.md`](ax/references/root-map.md) | что оставить в корне, что вынести, таблица «делаешь X - читай Y» |
| [`project-map.md`](ax/references/project-map.md) | формат `MOC.md` и как не дать карте устареть |
| [`glossary.md`](ax/references/glossary.md) | какие слова собирать и как спрашивать их значения |
| [`nesting-and-skills.md`](ax/references/nesting-and-skills.md) | когда папке нужен свой AGENTS.md и когда процедура становится скиллом |
| [`checks-and-audit.md`](ax/references/checks-and-audit.md) | правила в проверки, проверка карты, финальная чистка и отчёт |
| [`tools-and-services.md`](ax/references/tools-and-services.md) | AX утилит, API, MCP и сайтов: ошибки, вывод, параметры, опасные действия |
| [`symptoms.md`](ax/references/symptoms.md) | симптом, причина, лечение: агент забывает, срезает углы, не понимает, путается в инструментах |
| [`sources.md`](ax/references/sources.md) | откуда взято каждое утверждение скилла |

Работает в Claude Code, Codex, Cursor, Gemini CLI и любом агенте, который читает `SKILL.md`.

## Источники

Каждое утверждение скилла опирается на источник, полный список в [`sources.md`](ax/references/sources.md). Главные:

- [Evaluating AGENTS.md](https://arxiv.org/abs/2602.11988), ETH Zurich и LogicStar: файлы правил чаще мешают, чем помогают, и делают работу дороже.
- [Harness engineering](https://openai.com/index/harness-engineering/), OpenAI: AGENTS.md примерно на сто строк, «карта, а не энциклопедия», линтеры с подсказкой, как исправить.
- [Память Claude Code](https://code.claude.com/docs/en/memory) и [хуки](https://code.claude.com/docs/en/hooks), Anthropic: как Claude Code читает CLAUDE.md и AGENTS.md и как хук останавливает действие.
- [GEMINI.md](https://geminicli.com/docs/cli/gemini-md/), [инструкции Copilot](https://docs.github.com/en/copilot/concepts/prompting-and-context/custom-instructions), [скиллы Codex](https://learn.chatgpt.com/docs/build-skills.md): как файлы правил читают другие агенты.

## Лицензия

[CC BY 4.0](LICENSE). Пользуйтесь, меняйте и делитесь, в том числе в коммерческих проектах, с указанием автора, подробнее в [NOTICE](NOTICE).

## Автор

**Сергей Шима**, основатель [Majento.ai](https://majento.ai). Пишу о том, как работать с ИИ-агентами, в Telegram-канале [Aimasters.me](https://t.me/aimastersme).

Ещё мои открытые скиллы: [visual-story](https://github.com/smixs/visual-story) (фильмы, деки и живые схемы) и [visual-skills](https://github.com/smixs/visual-skills) (промпты для картинок и видео).

## In English

**ax** (repository `context-layer`) is an agent skill for agent experience. UX says "don't make me think"; AX says "don't make me guess". It holds twelve AX best practices, a review for tools, APIs and sites, a symptom table for agents that misbehave, and it builds the context layer of your folders or repo: everything an agent reads before it starts to guess. It merges `CLAUDE.md`, `GEMINI.md`, `.cursorrules` and Copilot instructions into one `AGENTS.md`, cuts the root to a map of about 100 lines, adds a project map (`MOC.md`), a glossary of your own terms (`glossary.md`), nested files and skills, and turns rules a machine can verify into checks. One step, one git commit; every line the agent writes itself waits for your yes.

```bash
npx skills add smixs/context-layer
```

Then tell your agent: *"ax"* or *"build my context layer"*. Works in Claude Code, Codex, Cursor, Gemini CLI and any agent that reads `SKILL.md`. License: [CC BY 4.0](LICENSE), attribution required.

<p align="center">
  <sub>Сергей Шима · <a href="https://majento.ai">Majento.ai</a> · <a href="https://t.me/aimastersme">t.me/aimastersme</a> · <a href="https://github.com/smixs/visual-story">visual-story</a> · <a href="https://github.com/smixs/visual-skills">visual-skills</a> · context-layer</sub>
</p>
