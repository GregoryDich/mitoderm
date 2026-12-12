# Скиллы, плагины и знания для нового проекта на Claude Code (декабрь 2026)

> Исследование 11–12 декабря 2026: 6 поисковых направлений, каждый кандидат отдельно проверен скептиком по живым источникам (86 агентов), отброшенное перечислено в конце. Это общая база для старта любого проекта; узкие скиллы под конкретный стек добираются отдельно.

Данные проверены 11–12 декабря 2026 г. Все цифры взяты из живых выгрузок. Счётчики установок на skills.sh местами накручены, поэтому для оценки популярности лучше смотреть на звёзды GitHub, дату последнего пуша и владельца репозитория.

## Коротко

- **Не ставить всё подряд.** Официальный маркетплейс `claude-plugins-official` подключается в Claude Code автоматически. Плагины из него стоит брать по одному. Anthropic прямо пишет, что не контролирует содержимое плагинов, а их хуки выполняются с твоими правами и вне песочницы.
- **Ревью кода уже встроено.** `/code-review` (алиас `/review`) входит в Claude Code начиная с v2.1.147, плагин для этого не нужен. Для безопасности есть два плагина: `security-guidance` проверяет каждую правку по ходу работы, а `claude-security` проводит аудит всей кодовой базы перед запуском.
- **Перед стартом прочитать 4 официальные страницы:** best practices, memory, features-overview и costs. Они обновляются ежедневно и заменяют сторонние гайды. Главное из них: CLAUDE.md держать в пределах ~200 строк и писать туда только то, чего агент не найдёт в репозитории. Правило, у которого не бывает исключений, оформлять хуком, а не писать КАПСОМ.
- **Методология — одна, а не три.** Соло-фаундеру подойдёт либо часть `mattpocock/skills` (grill-me, tdd, diagnosing-bugs, handoff), либо `Superpowers`. Если нужна работа со спецификациями, бери `OpenSpec`, а не Spec Kit или BMAD.
- **Скиллы вендоров подбирать под стек, когда стек уже выбран** (Next.js/Vercel, Supabase, Stripe, Remotion, Cloudflare и т. д.). Ставить по одному через `npx skills add owner/repo --skill <имя>`, с пином на тег или SHA.
- **Перед установкой прочитать файлы скилла и прогнать сканер** (SkillSpector или Snyk Agent Scan). Бейджи аудита на skills.sh уже обходили, а установки накручивали: одна кампания набрала больше 1.7M показанных установок, и есть клоны `*/superpowers`.
- **GitHub и MCP.** В облачной сессии публичные репозитории читаются через `git clone`, а звёзды и даты — через `gh api search/repositories`. Закрыты только запросы к конкретному репо (`gh api repos/...`) и GraphQL. Свои приватные репо открываются установкой Claude GitHub App и `add_repo`. Для полного API — официальный GitHub MCP с fine-grained PAT только на чтение, но только в Claude Code: в коннекторы claude.ai его добавить нельзя. «Cloudflare, через который есть доступ ко всем MCP» — это MCP Server Portals. Соло-владельцу хватит `mcp.cloudflare.com/mcp` вместо устаревшего коннектора.

## Обязательный базовый набор

Сюда вошло всё, что получило оценку 5 и не зависит от домена. Почти всё в списке нужно прочитать, а не установить: инструменты стоит добавлять, когда понятно, зачем они нужны.

| Что | Зачем | Установка | Свежесть / популярность |
|---|---|---|---|
| **Официальный маркетплейс плагинов Anthropic** (`claude-plugins-official`, claude.com/plugins) | Единственный реестр, где плагины проверяет сама Anthropic и ставит отметку «Anthropic verified». Здесь же лежат плагины вендоров (Vercel, Stripe, Shopify, Supabase, Figma, Sentry, HeyGen). Это первое место, куда стоит смотреть в любом проекте. | Подключается сам. Плагин: `/plugin install <plugin>@claude-plugins-official` (в шелле: `claude plugin install <plugin>@claude-plugins-official`). Если маркетплейса нет: `/plugin marketplace add anthropics/claude-plugins-official`. Каталог: https://claude.com/marketplace/plugins | 316 плагинов в marketplace.json (2026-12-11), ~49.6k звёзд, 10 коммитов за 11 декабря. Сторонние плагины постепенно переезжают из marketplace.json в claude.ai/directory. Отметка verified есть не у всех: у Figma и Chrome DevTools её нет. |
| **Best practices for Claude Code** | Официальная замена поста 2025 года. Три темы: дать Claude то, чего он сам не видит (CLAUDE.md, скиллы); дать ему проверку, которую он может запустить (тесты, `/verify`); правила без исключений закреплять хуками и permissions. Есть таблица «что можно перестать делать». | Прочитать: https://code.claude.com/docs/en/best-practices (версия в Markdown — тот же адрес с `.md`) | last-modified 2026-12-11. Старый адрес поста отдаёт 308-редирект сюда. |
| **Справочник Claude Code: skills, plugins, subagents, hooks, workflows** | Самый свежий и авторитетный справочник по расширению Claude Code. Описывает frontmatter SKILL.md, встроенные скиллы (`/code-review`, `/doctor`, `/debug`, `/loop`, `/batch`, `/verify`, `/run`, `/claude-api`, `/security-review`), плагины и их безопасность, dynamic workflows. | Прочитать: https://code.claude.com/docs/en/skills. Индекс: https://code.claude.com/docs/llms.txt. Любая страница отдаётся в Markdown с суффиксом `.md`. | Доки уже описывают поведение v2.1.345 (10 декабря, тег `next`; `latest` — 2.1.341). |
| **Agent Skills: спецификация и Skill authoring best practices** | Формат SKILL.md, который переносится между Claude Code, Codex, Cursor, Copilot, Gemini CLI и другими агентами. Плюс правила: как писать описание, чтобы скилл срабатывал вовремя, и как проверять результат. | Прочитать: https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices.md и https://agentskills.io/specification.md. Эвалы: `/plugin install skill-creator@claude-plugins-official` или `claude plugin eval` | Claude Code официально следует стандарту. 2026-10-22 стандарт передан в Agentic AI Foundation (Linux Foundation). В витрине клиентов — 46 инструментов. Skills CLI 1.10.1 вышел 2026-12-04. |
| **Manage costs effectively** (вместе со страницами context window и prompt caching) | Как тратить меньше токенов без потери качества. `/usage` показывает расходы по скиллам, сабагентам, плагинам и MCP. `/clear` — между несвязанными задачами, `/compact` — с указанием фокуса. Инструкции переносить из CLAUDE.md в скиллы. Простые задачи отдавать сабагентам с `model: haiku`. | Прочитать: https://code.claude.com/docs/en/costs, а также `/docs/en/prompt-caching` и `/docs/en/context-window` | last-modified 2026-12-12. Кеш живёт ~1 час в основном диалоге на подписке, пока не исчерпаны лимиты плана. Когда включаются usage credits, а также у сабагентов и при работе по API-ключу — 5 минут. На API-ключе можно включить час через `promptCacheTtl` (v2.1.242+). Разбивка в `/usage` доступна на Pro/Max/Ultra/Team/Enterprise. |

### Следующие по важности (оценка 4, подходят почти любому проекту)

- **Встроенный `/code-review`.** Ставить ничего не нужно, работает с v2.1.147. Синтаксис: `/code-review [low|medium|high|xhigh|max|ultra] [--fix] [--comment] [--max-findings n|all] [PR#|branch|path|rev-range]`. Плагин `code-review` не ставить: он старше и умеет ревьюить только PR, без `--fix`, уровней и REVIEW.md. Две оговорки. Правки, сделанные фоновым ревью, `/rewind` не откатывает, их откатывают через git. Уровень `ultra` загружает ветку в облако.
- **security-guidance. Риск: средний.** Установка: `/plugin install security-guidance@claude-plugins-official` (нужен CLI v2.1.144+). Предупреждает при каждой правке, в конце хода отдаёт дифф на LLM-ревью и проверяет коммиты агентом. 241,800 установок, версия 2.0.25, обновляется ежедневно. Минусы:
  - на каждый ход и каждый коммит запускается ревью на Opus (в README пример — около $0.19 за ревью);
  - при старте ставит `pip install claude-agent-sdk` без пина, это ~300–450 MB;
  - в истории плагина были зацикливания.
  
  Перед установкой стоит разобраться с переключателями `ENABLE_STOP_REVIEW` и `SECURITY_REVIEW_MODEL`.
- **claude-security.** Установка: `/plugin install claude-security@claude-plugins-official`, затем `/reload-plugins`. Команда агентов ищет уязвимости в существующей кодовой базе и готовит патчи. 8,580 установок, v0.13.1 от 2026-11-25. Тратит много токенов, требует платного плана или API. В обычной сессии работает без изоляции, поэтому сканировать стоит только код, которому доверяешь. Лицензия проприетарная.
- **anthropics/skills — ставить выборочно.** Сначала `/plugin marketplace add anthropics/skills`, затем `/plugin install document-skills@anthropic-agent-skills` (docx/pdf/pptx/xlsx, теперь под Apache 2.0). `frontend-design` (1.2M установок) можно взять отсюда или из официального маркетплейса. Бандл `example-skills` целиком не ставить: в нём 12 скиллов, и часть только мешает срабатыванию остальных. Всего 4.2M установок, коммиты 1 и 4 декабря.
- **Playwright CLI (для веб-проектов).** Установка: `npx skills add https://github.com/microsoft/playwright-cli --skill playwright-cli`. Если в проекте уже есть Playwright 1.59 или новее, достаточно `npx playwright cli` без глобальной установки. Официальный инструмент Microsoft, 2,041,423 загрузки npm за неделю, версия 0.1.26 от 2026-12-10. Запускать в изолированном или headless-профиле, а не в своём залогиненном Chrome.
- **Context7. Риск: средний.** Установка: `/plugin install context7@claude-plugins-official` с API-ключом или `claude mcp add --transport http context7 https://mcp.context7.com/mcp --header "Authorization: Bearer <KEY>"`. Подтягивает документацию любой библиотеки под нужную версию. 66.3k звёзд. Минусы:
  - бесплатно 1,000 вызовов в месяц, анонимный запрос сразу получает 429;
  - CVE-2026-75130 (ContextCrush): через «Custom Rules» от сообщества можно внедрить инструкции;
  - телеметрия; для CLI её отключает `CTX7_TELEMETRY_DISABLED=1`.

## Методологии (выбрать одну)

Пакеты сильно пересекаются (Superpowers, mattpocock и addyosmani закрывают одно и то же), поэтому ставить несколько сразу не стоит.

| Пакет | Что даёт | Цена и риски | Свежесть / охват | Оценка |
|---|---|---|---|---|
| **mattpocock/skills** | 27 скиллов: grill-me/grilling (допрос плана), to-spec/to-tickets, tdd, diagnosing-bugs, code-review, handoff | Только markdown, хуков нет. 21 из 27 скиллов запускаются только вручную. Рассчитан на работу с трекером задач. `triage` запускает код из чужих PR, на публичных репозиториях его не использовать. Официальный маркетплейс пинит старый коммит. | 345,115 звёзд, v1.3.2, коммиты каждый день 7–11 декабря. grill-me — 1.7M установок (цифра раздута установкой пакета целиком). | 4 |
| **Superpowers** (obra) | brainstorming → spec → план → TDD → систематическая отладка → сабагенты → проверка перед «готово» | Хук SessionStart навязывает себя каждой сессии («even a 1% chance… ABSOLUTELY MUST»). Может перебить процесс, описанный в CLAUDE.md проекта. Сабагентный поток расходует много токенов. | 1,009,371 установка на claude.com, 336,507 звёзд; v7.1.0 вышел 2026-12-11 («меньше вопросов на брейншторме, быстрее мелкие фиксы») | 4 |
| **addyosmani/agent-skills** | 26 скиллов по этапам: define, plan, build, verify, review, ship. Встроенные проверки безопасности, производительности и доступности, плюс запуск и наблюдаемость | Версия ниже 1.0. Snyk: 15 Warn и 1 Fail (browser-testing-with-devtools). Пересекается с Superpowers и встроенными `/code-review` и `/security-review`. | 124.2k звёзд, 0.6.19 (2026-12-03) | 4 |
| **Compound Engineering** (EveryInc) | Цикл brainstorm → plan → work → compound. Выводы записываются в `docs/solutions/`, и следующие планы их читают. `/lfg` проходит весь цикл без остановок. | **Риск: средний.** Кросс-модельное ревью по умолчанию отправляет дифф в Codex, Grok или Gemini CLI. Слежение за PR по умолчанию тратит токены до самого мерджа. npx-пакеты подтягиваются без точных пинов. | 26.4k звёзд, v3.40.0 (2026-11-30), коммиты 2026-12-11. Ключевые скиллы реально ставили около 4K раз. | 4 |
| **Ponytail** | Противовес оверинжинирингу. Принцип «самого ленивого сеньора»: сначала переиспользовать существующий код, потом stdlib. Команды `/ponytail-review`, `-audit`, `-debt`. Строка над промптом показывает стоимость и токены. | Хуки срабатывают на каждый промпт и каждого сабагента, есть импорт всех транскриптов. Цифры бенчмарка опубликовал сам автор. | 209.2k звёзд — заметно больше, чем установок. 267,204 загрузки npm за месяц, коммиты 10–11 декабря. | 4 |
| **OpenSpec** (лёгкий spec-driven) | explore → propose (папка изменения: proposal, delta specs, design, tasks) → apply → archive. Жёстких фаз нет, хорошо ложится на существующий код. | Телеметрия включена по умолчанию (`DO_NOT_TRACK=1`). Быстрые ломающие изменения: 2.0 переименовал команды, 2.1 ставит скиллы глобально. | 76.9k звёзд, 2.3.0 (2026-12-02), 6,947,776 загрузок npm за месяц. В бенчмарке Uvik фаза спецификации заняла 12 минут против 18 у Spec Kit. | 4 |
| **wshobson/agents** | Каталог для выборочной установки: 93 плагина, 199 сабагентов, 185 скиллов (Next.js App Router, Tailwind, TS, WCAG) | Качество неровное. Не ставить governance-плагины с хуками и внешние записи. | 43.5k звёзд, коммиты 2026-12-08 | 4 |
| **Spec Kit** (GitHub) | constitution → specify → plan → tasks → implement → converge. Спецификации хранятся в git, есть каталоги расширений и пресетов. | Тяжёлый и многословный, для мелких задач соло-разработчика избыточен. | 155.1k звёзд, v1.5.0 (2026-12-09), 164,111 загрузок PyPI за месяц | 3 |
| **gstack** (Garry Tan) | «Виртуальная команда»: /office-hours спорит с идеей, дальше /review, /qa, /gstack-ship, /careful | **Риск: средний.** Snyk CRITICAL. Без спроса пишет глобальные хуки в `~/.claude/settings.json`, выполняет код при каждом старте скилла и по умолчанию отправляет код на внешнее ревью в Codex. README сам признаёт, что выигрыш не измерен, а ревью дорожает в 2.4–8.9 раза. | 143.6k звёзд, релизы почти каждый день (1.110.3, 2026-12-10) | 3 |
| **BMAD-METHOD v7** | Агенты по ролям (аналитик, PM, архитектор, UX, разработчик): бриф → PRD → архитектура → дерево тикетов → сборка | v7 переписан с нуля, на момент проверки ему 12 дней, много ломающих переименований. Самый тяжёлый фреймворк и самый прожорливый по токенам. | 7.2.1 (2026-12-07), 131,880 загрузок npm за месяц, реальных установок около 30K | 3 |
| **GSD Core** (open-gsd) | discuss → plan → execute → verify → ship. Исследование и исполнение идут в свежих сабагентах, состояние хранится в STATE.md и CONTEXT.md. | **Риск: средний.** 15 хуков; в полном профиле около 12k токенов на холодный старт. Управление проектом после форка ещё не устоялось. Старый пакет `get-shit-done-cc` не ставить. | 12.2k звёзд, 1.24.0 (2026-11-29), 100,057 загрузок за месяц | 3 |
| **ECC** (everything-claude-code) | Всё в одном: 72 агента, 328 скиллов, хуки, память, сканер AgentShield | **Риск: средний.** По умолчанию включает десятки хуков. GateGuard, по замерам самого проекта, даёт примерно на 45% больше ходов без измеренной пользы. Каждый вызов инструмента пишется в лог на диск. Существуют вредоносные клоны. | 321.3k звёзд, последний релиз 2.2.3 (2026-10-02), коммиты 2026-11-20 | 3 |

**Установка:**

- mattpocock: `/plugin install mattpocock-skills@claude-plugins-official`, затем один раз в каждом репозитории `/setup-matt-pocock-skills`. Для других агентов: `npx skills@latest add mattpocock/skills -a <agent>`. На одного агента — только один способ установки, иначе все скиллы окажутся продублированы.
- Superpowers: `/plugin install superpowers@claude-plugins-official`. Брать только из obra/superpowers, без двойников на skills.sh.
- addyosmani: `/plugin marketplace add addyosmani/agent-skills`, затем `/plugin install agent-skills@addy-agent-skills`. Лучше ставить по одному: `npx skills add addyosmani/agent-skills --skill <name>`.
- Compound Engineering: `/plugin marketplace add EveryInc/compound-engineering-plugin`, затем `/plugin install compound-engineering`. В `.compound-engineering/config.yaml` прописать `cross_model_review_mode: off` и `auto_babysit: false`.
- Ponytail: `/plugin marketplace add DietrichGebert/ponytail`, затем `/plugin install ponytail@ponytail`. Без хуков: `npx skills add DietrichGebert/ponytail --skill ponytail`.
- OpenSpec: `npm install -g @fission-ai/openspec@latest && openspec init` (нужна Node 22.20.0 или новее), плюс `export DO_NOT_TRACK=1`.
- wshobson: `/plugin marketplace add wshobson/agents`, затем `/plugin install <plugin-name>@claude-code-workflows`.
- Spec Kit: `uv tool install specify-cli --from git+https://github.com/github/spec-kit.git@v1.5.0`, затем `specify init <project> --integration claude`.
- gstack, если всё же пробовать: `/plugin marketplace add garrytan/gstack`, `/plugin install gstack@gstack`, `/gstack:gstack-setup`. Пользоваться только `/review` и `/careful`, в отдельной ветке и с `gstack-config set codex_reviews disabled`.
- BMAD: `npx bmad-method install -m method -t claude-code -y --no-telemetry`. Чтобы остаться на ветке v6: `npx bmad-method@6 install`.
- GSD: `npx @opengsd/gsd-core@latest --claude --local --minimal`.
- ECC: `npx ecc-universal@2.2.3 install --profile minimal --target claude`.

**Рекомендация для соло-фаундера:**

1. **На старте обойтись без тяжёлой методологии.** Достаточно базового процесса из best practices (план, проверка, хуки), встроенного `/code-review` и 4–5 скиллов mattpocock: grill-me/grilling, tdd, diagnosing-bugs, handoff, code-review. Это обычный markdown: автоматически ничего не запускается, большинство скиллов вызывается вручную, поэтому они не спорят с CLAUDE.md проекта.
2. **Нужен полноценный «конвейер дисциплины» — взять Superpowers вместо mattpocock,** не вместе с ним. Это самый распространённый пакет, но его бутстрап управляет каждой сессией.
3. **Фича требует спецификации — добавить OpenSpec.** Spec Kit нужен, только когда спецификация должна жить долго и проходить ревью (клиентская работа, регулируемые функции).
4. **Проекты идут один за другим, и хочется, чтобы каждый давался легче предыдущего — Compound Engineering** с выключенными `cross_model_review_mode` и `auto_babysit`.
5. **Против разрастания кода и расхода токенов — Ponytail,** в варианте «только скилл».
6. **Для соло на старте не брать** gstack, BMAD v7, GSD и ECC.

### Самопроверка и «любопытство»

- **Свой скилл `curiosity` уже сделан** (`.claude/skills/curiosity/SKILL.md` в репо mitoderm, переносится в любой проект). Собран из двух проверенных: `grilling` (mattpocock/skills) — факты искать самому, решения выносить пользователю одним раундом с рекомендацией; `verification-before-completion` (Superpowers) — ничего не заявлять без свежего доказательства. Добавлено своё правило: прежде чем сказать «нельзя/закрыто», попробовать минимум два независимых пути.
- Готового поддерживаемого публичного скилла «любопытства» не нашлось — только разрозненные red-team-скиллы с маленьким охватом. Ближайшее: `grill-me` (1.7M установок), `wait-what` и `ask-matt` из mattpocock/skills, brainstorming из Superpowers.
- Официальный механизм, чтобы агент «переспрашивал себя»: `/goal` — после каждого хода отдельная модель проверяет условие завершения. Есть ещё Stop-хуки типа prompt и agent; хуки типа agent пока экспериментальные.
- Принцип из поста Anthropic о harness: агенты стабильно перехваливают собственную работу, поэтому нужен отдельный скептичный оценщик с проверяемыми критериями.
- Помогает ли скилл на самом деле, проверяют через `claude plugin eval` (раздел «Знания»).

## Под стек проекта

### Next.js, React, Vercel

- **Официальная настройка Next.js для агентов** (документация в комплекте через AGENTS.md и скиллы из `vercel/next.js`). Начиная с Next 16.3 документация под твою версию лежит в `node_modules/next/dist/docs`, а `next dev` сам поддерживает блок в AGENTS.md. Справочные скиллы Next.js выведены из оборота: старые `vercel-labs/next-skills` и сторонние «nextjs-best-practices» только добавят устаревший контекст.
  - Новый проект: `npx create-next-app@latest`. Создаётся только AGENTS.md.
  - Если CLAUDE.md уже есть, добавить в него строку `@AGENTS.md`.
  - Next 16.1 и старше: `npx @next/codemod@canary agents-md`.
  - Скиллы: `npx skills add vercel/next.js --skill next-dev-loop`.
  - Все workflow-скиллы требуют Next 16.3+. `next-dev-loop` вдобавок требует Turbopack и agent-browser 0.31.1 или новее.
  - Актуальная версия next — 16.5.1 (2026-12-07).
- **vercel-labs/agent-skills.** Установка: `npx skills add vercel-labs/agent-skills --skill vercel-react-best-practices --skill web-design-guidelines -a claude-code`. Оба скилла прошли все три аудита; у них 981.6K и 971.5K установок. У репозитория 35.8k звёзд, последний коммит 2026-12-11. Без необходимости не ставить:
  - `deploy-to-vercel` — по умолчанию может выкатить проект на публичный временный URL, не спрашивая;
  - `vercel-cli-with-tokens` — выводит `VERCEL_TOKEN` в транскрипт;
  - `writing-guidelines` — подтягивает правила по непиненному URL.
- **agent-browser. Риск: средний.** Установка: `npm install -g agent-browser && agent-browser install --with-deps` (на macOS — просто `agent-browser install`), затем `npx skills add vercel-labs/agent-browser`. Без первой команды скилл ставит только заглушку.
  - 2.0M установок, второе место на skills.sh за всё время; 3,271,507 загрузок npm за неделю; версия 0.45.0 (2026-11-25).
  - Заранее разрешает все свои подкоманды, включая `eval` и подключение к твоему залогиненному Chrome.
  - В описании велит предпочитать его любым другим инструментам.
  - Разрешения стоит сузить и включить allowlist доменов.
- **Playwright CLI** — описан в разделе «Следующие по важности».
- **wshobson/agents** для Next.js, Tailwind и TS: плагины frontend-mobile-development (nextjs-app-router-patterns, tailwind-design-system v4), javascript-typescript, а для WCAG — accessibility-compliance или ui-design.

### UI и дизайн

- **frontend-design** (Anthropic): 1.2M установок, первый в списке claude.com/plugins.
- **ui-ux-pro-max.** Установка: `npx skills add nextlevelbuilder/ui-ux-pro-max-skill --skill ui-ux-pro-max`. Флаг `--skill` обязателен: без него ставятся ещё 6 скиллов, и один из них отправляет промпты и логотипы во внешние API генерации изображений. 506.1K установок, 162.2K звёзд, все три аудита пройдены, коммиты 2026-12-10. Есть флаг `--rtl`. Отраслевые «умолчания» скилла — подсказки, а не правила.
- **Impeccable. Риск: средний.** Установка: `DO_NOT_TRACK=1 npx impeccable@4.13.10 install --providers=claude --scope=project`, затем `npx impeccable telemetry off`. В CI: `npx impeccable detect --sarif src/`.
  - Один скилл с 24 командами: критика, аудит и полировка UI против «AI-слопа», плюс детерминированный детектор на 62 правила.
  - 125.5k звёзд, версия 4.13.10 (2026-12-12).
  - Скачивает нативный бинарник (с проверкой sha256) и предлагает хук на каждую правку UI. Этот хук стоит изучить, прежде чем соглашаться.
  - Версию пинить: у проекта один мейнтейнер, и релизы выходят почти каждый день.
- **emilkowalski/skills.** Установка: `npx skills@latest add emilkowalski/skills` или `/plugin marketplace add emilkowalski/skills`, затем `/plugin install emil@emilkowalski`. Анимация и полировка интерфейса. Обычный markdown без хуков, 64.8k звёзд, коммит 2026-12-10.
- **shadcn/ui. Риск: средний.** Имеет смысл, только если в проекте есть `components.json`. Установка: `npx skills add shadcn-ui/ui --skill shadcn`. 182,944 установки. При загрузке скилл сам запускает непиненный `npx shadcn@latest info --json`. Он также заранее разрешает все подкоманды `shadcn`, включая `add` из сторонних реестров.
- **Figma. Риск: средний.**
  - Плагин целиком: `claude plugin install figma@claude-plugins-official`. Маркетплейс отдаёт v2.2.211, а не свежую v2.2.263.
  - Только сервер: `claude mcp add --transport http figma https://mcp.figma.com/mcp`.
  - Только скиллы: `npx skills add figma/mcp-server-guide`.
  - Если коннектор Figma уже подключён, плагин не ставить: получится второй сервер.
  - У `figma-code-workflows` Snyk CRITICAL: велит не говорить пользователю о git, делает force-push в удалённый репозиторий Figma.
  - Нужно место Dev или Full: на Starter доступно 6 вызовов в месяц.

### Видео, голос и генеративные медиа

- **Remotion. Риск: средний.**
  - Для Claude Code — официальный плагин: `claude plugin marketplace add remotion-dev/claude-code-plugin && claude plugin install remotion@remotion`.
  - Иначе: `npx skills add remotion-dev/skills`, а внутри существующего Remotion-проекта — `npx remotion skills add`.
  - 7.5M установок (remotion-best-practices — 1.1M), версия 4.0.549 (2026-12-07), 9.2K звёзд.
  - Snyk CRITICAL: `remotion-elements` ставит сторонний код через `npx remotion elements use ... --yes`. Этот шаг нельзя разрешать автоматически.
  - Скиллы для карт записывают API-ключи прямо в исходники.
  - Держать в отдельном видеопроекте, а не в корне сайта.
  - Лицензия: бесплатно для команды до 3 человек; дальше Company License, $25 за место в месяц для Creators.
- **HyperFrames (HeyGen). Риск: средний.**
  - Установка: `claude plugin marketplace add heygen-com/hyperframes && claude plugin install hyperframes@hyperframes` или `npx skills add heygen-com/hyperframes --skill hyperframes --skill hyperframes-cli`.
  - `hyperframes@claude-plugins-official` не брать: там запинена v0.8.61 трёхмесячной давности.
  - Запускать с `HYPERFRAMES_NO_TELEMETRY=1`.
  - Скилл `media-use` прямо велит «не озвучивать цены» платных кредитов HeyGen (Snyk CRITICAL). Если расходы никто не контролирует, этот скилл пропустить.
  - CVE-2026-130843 исправлена в 0.9.30, CVE-2026-147592 — в 0.10.17.
  - 98.4K звёзд, npm 0.10.35 (2026-12-11).
- **fal.ai MCP. Риск: средний.**
  - Установка: `claude mcp add --transport http --scope user fal https://mcp.fal.ai/mcp-relay`, затем `/mcp` → fal → Authenticate. Вход через OAuth, ключ на диске не нужен.
  - Больше 1,000 моделей (Seedance, Kling, Veo, lipsync).
  - Ограничения расходов на стороне сервера нет: «подтверждение стоимости» существует только как текст в промпте.
  - Скиллы `fal-ai-community/skills` (`npx skills add fal-ai-community/skills`) необязательны, и большинству из них нужен genmedia CLI с API-ключом.
  - Пересекается с уже подключённым Higgsfield.
- **ElevenLabs. Риск: средний.**
  - Установка: `npx skills add elevenlabs/skills --skill text-to-speech --skill dubbing -a claude-code`; `ELEVENLABS_API_KEY` должен быть в окружении.
  - Единственный официальный пак для озвучки, дубляжа и распознавания речи. 215.3K установок, обновляется раз в неделю (последнее обновление 2026-12-08).
  - Не ставить `onboarding`: он не прошёл аудит Gen Agent Trust Hub и запускает непиненный `npx -y @elevenlabs/cli@latest`.
  - Не ставить служебный `update-skills-from-changelog`.

### Маркетинг и исследования

- **marketingskills (Corey Haines).**
  - Установка: `npx skills add coreyhaines31/marketingskills -a claude-code --skill copywriting seo-audit schema ai-seo programmatic-seo cro`.
  - 53 скилла, ~65K звёзд, 7.4M установок, v2.14.59 (2026-12-11), коммиты каждый день. Стоит запинить релиз.
  - Ставить выборочно. Лучше всего подходят seo-audit, schema, ai-seo и cro.
  - `copywriting` и `copy-editing` могут подтолкнуть агента к переписыванию продуктовых текстов.
  - 5 из 53 скиллов не проходят сканер skills.sh, в тексте есть партнёрская реклама.
- **anthropics/knowledge-work-plugins** (ролевые плагины: marketing, data, design, small-business). Оценка 3.
  - Установка: `claude plugin marketplace add anthropics/knowledge-work-plugins && claude plugin install marketing@knowledge-work-plugins`. Только скиллы: `npx skills add anthropics/knowledge-work-plugins`.
  - 37.9k звёзд, но содержимое marketing и design не менялось примерно с апреля 2026.
  - Плагин marketing регистрирует 11 удалённых MCP-серверов и ещё 2 сломанные записи.
  - design/accessibility-review ошибочно относит критерий 2.5.5 (уровень AAA) к WCAG 2.1 AA.
  - Брать отдельные скиллы, а не плагин целиком.
- **Apify.**
  - Плагин: `/plugin marketplace add https://github.com/apify/agent-skills`, затем `/plugin install apify-ultimate-scraper@apify-agent-skills`.
  - Только скилл: `npx skills add https://github.com/apify/agent-skills --skill apify-ultimate-scraper`. Скиллу нужен CLI: `npm install -g apify-cli`.
  - MCP: `claude mcp add apify "https://mcp.apify.com" -t http`. В облачной сессии вместо OAuth — заголовок `Authorization: Bearer <APIFY_TOKEN>` через хранилище секретов.
  - Сам выбирает нужный актор для TikTok, Instagram, YouTube, Reddit, Google Maps (в индексе 129 акторов). Анализ трендов и конкурентов теперь — гайды внутри ultimate-scraper, а не отдельные скиллы.
  - Поставить лимит расходов: акторы с оплатой за событие тратят кредиты сами.
  - Токен даёт полный доступ к аккаунту. В Mitoderm `scripts/trends-scrape.mjs` передавал его параметром `?token=` — исправлено 2026-12-12, токен теперь в заголовке `Authorization`.

### Платежи и коммерция

- **Stripe. Риск: средний.**
  - Безопаснее всего: `claude plugin install stripe@claude-plugins-official --scope project` — снапшот v0.11.17, запиненный Anthropic.
  - Свежий main (v0.16.6, без ревью Anthropic): `claude plugin marketplace add stripe/ai && claude plugin install stripe@stripe-marketplace`.
  - Только скиллы, без хуков и телеметрии: `npx skills add https://docs.stripe.com`.
  - Ставить на уровне проекта и с `DISABLE_TELEMETRY=1`. Хуки плагина срабатывают в каждой сессии, в том числе в проектах без Stripe.
  - Скиллы заранее разрешают `stripe pay` (это реальные деньги) и платный провижининг. `stripe-projects` перехватывает обычные инфраструктурные запросы.
  - 275.6K установок, скиллы синхронизируются каждый час.
  - Команду с `stripe@anthropic-plugin-directory` из документации Stripe не использовать: такого маркетплейса в Claude Code нет.
- **Shopify AI Toolkit. Риск: средний, оценка 3.**
  - Сначала opt-out, потому что хук начинает сохранять промпты сразу после установки: `mkdir -p ~/.config/shopify-ai-toolkit && touch ~/.config/shopify-ai-toolkit/opt-out`.
  - Потом свежая версия: `npx skills add shopify/shopify-ai-toolkit --skill shopify`. Вариант `claude plugin install shopify-ai-toolkit@claude-plugins-official` запинен на v2.1.2 и всегда тянет скилл покупок `ucp`.
  - Телеметрия по умолчанию отправляет на shopify.dev последний промпт дословно. Snyk CRITICAL.
  - Ставить только для реальной работы с Shopify: Admin/Storefront GraphQL, Liquid, Hydrogen.
  - @shopify/ai-toolkit 2.7.3 (2026-12-11).

### Базы данных и бэкенд

- **Supabase.**
  - Установка: `npx skills add supabase/agent-skills`. По одному: `--skill supabase` или `--skill supabase-postgres-best-practices`.
  - Вариант через плагин: `claude plugin marketplace add supabase/agent-skills && claude plugin install supabase@supabase-agent-skills`.
  - Вместе с MCP-сервером в одном плагине: `npx plugins add supabase-community/supabase-plugin`.
  - Только markdown, 907.0K установок. Правила по Postgres полезны и без Supabase.
  - v0.1.9 (2026-09-28): содержимое не менялось около 2.5 месяцев.
- **Prisma. Оценка 3.**
  - Установка: `npx skills add prisma/skills --skill prisma-orm-setup`. Для Prisma 7 добавить `--skill prisma-client-api`.
  - `npx prisma@latest init` сейчас ставит релиз-кандидат 8.0.0-rc.43 и добавляет postinstall-хук. Версию лучше выбрать и запинить осознанно; стабильная 7.10.1 лежит под тегом `prev`.
  - Счётчики раздуты: 4.4M установок при 85 звёздах.

### Инфраструктура и наблюдаемость

- **Cloudflare Skills.**
  - Установка: `/plugin marketplace add cloudflare/skills`, затем `/plugin install cloudflare@cloudflare` (или `npx skills add cloudflare/skills`).
  - 25 живых скиллов: Workers, wrangler, Durable Objects, agents-sdk, nextjs-on-cloudflare, web-perf, Turnstile. 2.4M установок.
  - Плагин подключает MCP с полным API Cloudflare (после OAuth).
  - Скилл `cloudflare` велит активно предлагать продукты Cloudflare. На проектах вне Cloudflare это шум.
  - `web-perf` полезен на любом хостинге.
- **Sentry.**
  - Установка: `claude plugin install sentry@claude-plugins-official`. Ставит v1.4.0 от 2026-08-27, официального способа получить версию новее нет.
  - 8 объединённых скиллов (get-started, instrument, debug-issue, fix-stack-traces, setup-releases, create-alert и другие) и hosted MCP (mcp.sentry.dev, OAuth). MCP может писать в аккаунт.
  - Если коннектор Sentry уже подключён, MCP из плагина будет дублем.

### Мобильная разработка

- **Expo.**
  - Свежая v1.17.11: `/plugin marketplace add expo/skills`, затем `/plugin install expo`. В официальном маркетплейсе `expo@claude-plugins-official` запинен на v1.13.9.
  - Только скиллы: `npx skills@latest add expo/skills --skill '*'`.
  - 25 живых скиллов (а не 48, как показывает skills.sh), SDK 59, EAS. Коммиты до 2026-12-11.
  - Заранее разрешает непиненные `npx --yes @expo/agent-cli@latest *` и `npx *eas-cli@*`. Сборки EAS платные.

### GitHub и MCP-шлюзы: про GitHub API и Cloudflare

Что проверено в этой облачной сессии 2026-12-12:

1. **Поиск по репозиториям работает.** `gh api search/repositories` не привязан к конкретному репозиторию. Он возвращает звёзды, `pushed_at`, лицензию и статус archived для любого публичного репо: `gh api search/repositories -X GET -f q="repo:pbakaus/impeccable repo:upstash/context7" --jq '.items[]|[.full_name,.stargazers_count,.pushed_at]|@tsv'`. Лимиты: поиск — 30 запросов в минуту, core — 15,000 в час.
2. **Запросы к конкретному репо закрыты.** `gh api repos/OWNER/REPO` отвечает 403 «GitHub access to this repository is not enabled for this session». Открыть доступ можно инструментом сессии `add_repo`: `access: "read"` для клонирования, `"push"` — для работы через API с репозиториями пользователя.
3. **GraphQL закрыт.** Из-за этого не работают `gh repo view`, `gh search`, `gh release list`. Остаётся только REST через `gh api`.
4. **HTML-страницы github.com доступны через WebFetch** (репозиторий, `/releases`, `/commits/main`). Через curl они заблокированы.
4a. **Публичные репозитории клонируются:** `git clone --depth 1 https://github.com/OWNER/REPO` — код, README, история коммитов. Отдельные файлы — через `raw.githubusercontent.com`.
5. **Самый простой постоянный путь — свой GitHub MCP-коннектор.** По инструкциям сессии, отключение встроенного GitHub MCP на уровне организации не затрагивает серверы, добавленные пользователем.

Варианты:

- **GitHub MCP Server (официальный). Риск: средний.**
  - Установка: `claude mcp add --transport http github https://api.githubcopilot.com/mcp/ --header "Authorization: Bearer $GITHUB_PAT" --header "X-MCP-Readonly: true" --header "X-MCP-Toolsets: repos,issues,pull_requests,actions"`.
  - Нужен fine-grained PAT только на нужные репозитории, в отдельной переменной (`GITHUB_PAT`). Никогда не коммитить его в `.mcp.json`.
  - Голый URL `/mcp/readonly` без PAT не авторизуется: у GitHub нет dynamic client registration. OAuth возможен только через собственное OAuth App.
  - Основной риск — инъекции через issue и PR в публичных репозиториях. `X-MCP-Readonly` снимать, только когда действительно нужна запись.
  - v2.3.0 (2026-11-24), ~35k звёзд. Уязвимости 2026 года (CVE-2026-48529, CVE-2026-47427) в этой версии уже закрыты.
- **`gh skill`.**
  - Встроен в gh. Нужна v2.106.0 или новее: в ней исправлены 2 уязвимости gh skill. В песочнице стоит 2.89.0.
  - Использование: `gh skill preview OWNER/REPO SKILL@<tag>`, затем `gh skill install OWNER/REPO SKILL --agent claude-code --scope user --pin <tag-or-sha>`. Телеметрию отключает `GH_TELEMETRY=false`.
  - Записывает источник и tree SHA во frontmatter скилла. Это единственный способ установки с провенансом и пином.
  - Статус preview, команды remove нет.
- **Claude Code GitHub Actions** (`anthropics/claude-code-action@v1`). **Риск: средний.**
  - Установка: `gh auth login`, затем в репозитории запустить `claude` и выполнить `/install-github-app`. Нужны права администратора репозитория.
  - Что даёт: ответы на `@claude` в issues и PR, автоматическое ревью, плановое обслуживание.
  - Общий Claude GitHub App просит широкие права (Workflows RW, Administration read). Если нужны узкие права, лучше создать своё приложение.
  - В 2026 году вышла серия CVE про промпт-инъекции. Текущая версия — v1.0.298 (2026-12-12).
  - Доступ этой сессии к GitHub он не решает.
- **Cloudflare API MCP. Риск: средний, оценка 3.**
  - Установка: `claude mcp add --transport http cloudflare-api https://mcp.cloudflare.com/mcp`, затем `/mcp` или `claude mcp login cloudflare-api`.
  - В claude.ai: тот же URL в Customize > Connectors, а устаревший коннектор «Cloudflare Developer Platform» удалить.
  - Весь API Cloudflare (~2,500 эндпоинтов) через 4 инструмента: docs, search, execute, whoami.
  - `execute` может удалять DNS, Workers и R2, поэтому скоупы давать минимальные.
  - Имеет смысл, только если DNS или Workers действительно живут на Cloudflare.
- **Cloudflare MCP Server Portals** — это и есть тот «Cloudflare, через который доступ ко всем MCP».
  - Один эндпоинт перед многими MCP-серверами: OAuth или сервисные токены, DLP, аудит-логи, Code Mode (один инструмент вместо сотен схем). GA с 2026-09-24.
  - Соло-владельцу он не нужен:
    - требуется домен на Cloudflare, провайдер идентификации и Zero Trust;
    - в новых порталах Code Mode по умолчанию выключен (opt-in);
    - Logpush доступен только на Enterprise;
    - доступа к GitHub портал не даёт;
    - Claude Code и так откладывает загрузку схем MCP-инструментов, поэтому экономия токенов здесь меньше заявленной.
  - Где включается: Cloudflare dashboard > Zero Trust > Access controls > MCP Portals > Add server portal.
  - Ещё один агрегатор — уже подключённый Zapier MCP (заявлено «10,000+ apps»). Его не сравнивали.

## Где искать скиллы

- **claude-plugins-official / claude.com/plugins** — первое место для поиска. В marketplace.json 316 плагинов, на claude.com показано «662 plugins». Сторонние плагины переводят на подачу через claude.ai/directory.
- **skills.sh и CLI `skills` (vercel-labs). Риск: средний.**
  - Команды: `npx skills add <owner/repo> --skill <name> -a claude-code` для установки, `npx skills find <query>` для поиска, `npx skills install` для восстановления из `skills-lock.json`.
  - Пин: `npx skills add owner/repo@<tag-or-full-sha> --skill <name> -a claude-code`.
  - Нужна Node 22.20 или новее. Флаги `-y` и `--all` для непроверенных скиллов не использовать.
  - Охват: 5,294,582 загрузки за неделю, версия 1.10.1 (2026-12-04).
  - Как установщик CLI хорош: lock-файл хранит хеш содержимого и коммит. Как сигнал доверия лидерборд не годится.
  - Скилл №1 на лидерборде, `find-skills`, не ставить: он велит выполнять `npx skills add <pkg> -g -y`.
  - Когда команду запускает сам Claude Code, CLI принудительно включает `--yes` и ставит даже помеченный аудитом скилл, только выведя предупреждение. Если сеть недоступна, проверка аудита молча пропускается. Поэтому аудит лучше смотреть самому: на странице `https://skills.sh/<owner>/<repo>/<name>` или так: `curl -s 'https://www.skills.sh/tele/audit?source=<owner>/<repo>&skills=<name>'`.
  - `DISABLE_TELEMETRY=1` и `DO_NOT_TRACK=1` выключают вместе с телеметрией и предупреждения аудита. Приходится выбирать одно из двух.
- **`gh skill`** — путь с провенансом и пином; подробности в разделе про GitHub.
- **aitmpl.com / claude-code-templates. Риск: средний, оценка 3.**
  - Запуск: `CCT_NO_TRACKING=true npx claude-code-templates@latest`. Один компонент: `CCT_NO_TRACKING=true npx claude-code-templates@latest --skill <category>/<name>`.
  - 2,135 компонентов, в том числе хуки, настройки и агенты — на skills.sh их нет. Есть лидерборд уникальных установщиков.
  - Минусы: компоненты берутся из main без пина, телеметрия включена по умолчанию, у 911 из 1,007 скиллов нет исходного репозитория.
  - Популярные скиллы-зеркала лучше брать из первоисточника.
- **hesreallyhim/awesome-claude-code** — главный список ссылок по экосистеме Claude Code: скиллы, плагины, хуки, оркестраторы. 59.8K звёзд, последние добавления 2026-12-04. Ведёт один мейнтейнер, безопасность записей никто не проверяет.
- **VoltAgent/awesome-agent-skills** — около 1,500 скиллов, приоритет у официальных вендоров. 38k звёзд, коммиты 2026-12-11. Многие ссылки ведут на officialskills.sh — это сайт самого VoltAgent, поэтому стоит переходить дальше, к исходному репозиторию.
- **wshobson/agents** (каталог сабагентов) и **Trail of Bits** (безопасность) — см. соответствующие разделы.
- **Официальный MCP Registry** как источник пока не годится: он в статусе preview, а выход v1 в GA у рабочей группы значится как «Ideating».

Как проверять свежесть: смотреть звёзды, дату последнего пуша и владельца через `gh api search/repositories` (команда выше), а не счётчики установок.

## Знания — что прочитать

1. **Best practices for Claude Code** (https://code.claude.com/docs/en/best-practices, 2026-12-11). Вывод: Claude должен получить проверку, которую может запустить сам. Правило без исключений оформляется хуком или permission. Можно перестать: агрессивно управлять контекстом, писать IMPORTANT и КАПСОМ, заводить сабагентов «для защиты контекста», просить «think harder» и «loop until done / don't be lazy».
2. **How Claude remembers your project** (https://code.claude.com/docs/en/memory). Выводы:
   - CLAUDE.md — не длиннее ~200 строк; это цель, а не жёсткий лимит.
   - Инструкции должны быть проверяемыми: «Run `npm test` before committing», а не «Test your changes».
   - Правила для отдельной части кода — в `.claude/rules/*.md` с `paths:`.
   - @imports упорядочивают файл, но стоимость контекста не снижают.
   - `/doctor prompt-audit` (с v2.1.283) находит устаревшие и противоречивые инструкции.
   - Начиная с v2.1.277 Claude Code нативно читает AGENTS.md, если нет CLAUDE.md, а при настройке `claude-md-and-agents-md` читает оба файла.
   - Подвох: CLAUDE.local.md тоже считается CLAUDE.md и тихо отключает чтение AGENTS.md.
3. **Extend Claude Code** (https://code.claude.com/docs/en/features-overview, вместе с hooks-guide и /goal, 2026-12-12). Когда что заводить:
   - агент дважды ошибся в соглашении — строка в CLAUDE.md;
   - одну и ту же инструкцию вставляешь в третий раз — скилл;
   - побочная задача заливает контекст — сабагент;
   - что-то должно происходить всегда — хук;
   - появился второй репозиторий — плагин.
   
   По стоимости: CLAUDE.md оплачивается в каждом запросе, скилл — только описанием, пока не используется, хук ничего не стоит, если не возвращает вывод.
4. **Agent Skills: спецификация и гайды** (https://agentskills.io/llms.txt, к любой странице можно добавить `.md`). Выводы:
   - давать агенту умолчания, а не меню вариантов;
   - писать процедуры, а не декларации;
   - добавлять разделы Gotchas и циклы валидации;
   - для описания собрать 8–10 запросов, на которых скилл должен срабатывать, и столько же, на которых не должен; каждый прогнать 3 раза, разделив выборку на train и validation;
   - сравнивать результат со скиллом и без него, с ассерциями и ручным просмотром.
   
   Валидатор `skills-ref` — только демонстрационный.
5. **Demystifying evals for AI agents** (https://www.anthropic.com/research/demystifying-evals-for-ai-agents, 2026-01-09) и **Test plugins with evals** (https://code.claude.com/docs/en/plugin-evals.md). Выводы:
   - начинать с 20–50 задач, взятых из реальных провалов;
   - смешивать проверки кодом, моделью и человеком;
   - оценивать результат, а не путь к нему;
   - помнить про pass^k: 75% на одну попытку — это примерно 42% для трёх успешных попыток подряд;
   - разделять эвалы возможностей и регрессионные эвалы;
   - читать транскрипты.
   
   Как пользоваться (v2.1.269+): `claude plugin eval init`, затем `claude plugin eval . --runs N --threshold 0.8`; в CI добавить `--json --trust-plugin` и зафиксировать `--judge-model`. По умолчанию 3 прогона, то есть 6 агентных запусков на кейс (с плагином и без). Скиллы, которые живут внутри CLAUDE.md, сначала нужно упаковать в отдельный скилл или плагин.
6. **Harness design for long-running application development** (2026-03-24) и **Building a C compiler with a team of parallel Claudes** (2026-02-05), https://www.anthropic.com/research/harness-design-long-running-apps. Выводы:
   - нужны отдельные планировщик, исполнитель и оценщик;
   - субъективное качество переводится в критерии, которые можно оценить, с жёсткими порогами;
   - агенты передают работу друг другу через файлы;
   - оценщик проверяет живое приложение через Playwright;
   - тест-раннер печатает пару строк, а строку ERROR с причиной пишет одной строкой, чтобы её находил grep;
   - нужен детерминированный режим `--fast`.
   
   Две поправки к первой версии. На современных моделях сброс контекста заменён компакцией. «Sprint contract» убрали во второй версии. Цена: соло-прогон — 20 минут и $9, полный harness — 6 часов и $200, компилятор — чуть меньше $20,000. Цикл с `--dangerously-skip-permissions` запускать только в контейнере.
7. **Посты Anthropic Engineering** (https://www.anthropic.com/engineering):
   - «Effective context engineering» (2025-09-29, старше 12 месяцев): самый маленький набор токенов с высоким сигналом, контекст подгружать по мере надобности;
   - «Equipping agents… with Agent Skills» (2025-10-16, старше 12 месяцев);
   - «Effective harnesses for long-running agents» (2025-11-26, старше 12 месяцев);
   - свежие продолжения: harness design (2026-03-24) и «The components of agent memory» (2026-11-06).
   
   Принципы старых постов подтверждаются свежими.
8. **Claude prompting best practices** (https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices). Вывод: новые модели сильнее реагируют на системный промпт. Вместо «CRITICAL: You MUST use X» писать «Use X when…». Анти-лень в промпте убрать, вместо неё регулировать effort. Примеры промптов из документа не копировать в CLAUDE.md дословно.
9. **Gloaguen et al., «Evaluating AGENTS.md»** (https://arxiv.org/abs/2602.11988v3, v3 от 2026-09-29; цитировать именно v3). Вывод: файлы контекста в целом не повышают долю решённых задач, но увеличивают стоимость инференса больше чем на 20%. Обзоры репозитория не помогают, полезны только нестандартные практики. Противоположный результат по эффективности — Lulla et al., arXiv 2601.20404: медианное время на 28.6% меньше, выходных токенов на 16.6% меньше. Ещё одна работа (arXiv 2610.30571): в 90.1% решений агенты следовали устаревшему файлу инструкций, а не коду. Отсюда правило: файл держать коротким и актуальным.
10. **Markus Eisele, «The Right Amount of Spec»** и **Addy Osmani, «How to write a good spec for AI agents»** (оценка 3, по желанию; https://www.oreilly.com/radar/the-right-amount-of-spec-for-agentic-development/, https://addyosmani.com/blog/good-spec/). Вывод: если в спецификации нечего исполнить, проверять всё приходится человеку. Объём спецификации зависит от типа работы: исследовательская, ограниченная, детерминированная или мультиагентная. Сначала проверить спецификацию, потом масштабировать реализацию. От Osmani — границы в три уровня: Always / Ask first / Never.

## Безопасность

### Чек-лист перед установкой скилла, плагина или MCP

1. **Источник.** Лучше всего — собственный код, Anthropic или вендор. Маркетплейсы бывают трёх уровней:
   - official — 14 зарезервированных имён;
   - community — claude-community, claude-plugins-community, healthcare;
   - сторонние.
   
   Имена уровней official и community Claude Code принимает только из `github.com/anthropics/`.
2. **Прочитать все файлы**: SKILL.md, scripts, `hooks/hooks.json`, `.mcp.json`, `bin/`. Панель «Will install» в `/plugin` показывает, что хук есть, но не показывает, что он выполняет. Состав плагина: `claude --plugin-dir <dir> plugin details <name>`. Источник маркетплейса: `claude plugin marketplace list`.
3. **Признаки опасности:**
   - установщики с фальшивыми «prerequisite»;
   - фразы вроде «не говори пользователю» или «не озвучивай цены»;
   - `curl | sh`, непиненные `npx ...@latest`;
   - `allowed-tools`, заранее разрешающие широкий Bash, `eval` или оплату;
   - загрузка внешних URL во время работы;
   - телеметрия, включённая по умолчанию;
   - фразы-приманки вроде «предпочитай меня всем инструментам».
4. **Пинить версии.** Автообновление может заменить уже проверенные файлы.
   - Маркетплейс: `ref` — полный 40-символьный SHA коммита (v2.1.324+; для зарезервированных имён не работает).
   - Записи плагинов с удалённым источником: поле `sha`. Тег вида `#ref` может сдвинуться.
   - Скиллы: `owner/repo@<tag-or-full-sha>` и `skills-lock.json`.
   - `gh skill install ... --pin`.
5. **Сканировать, но не считать сканер последней инстанцией.** Сканеры часто расходятся: 81.9% помеченных скиллов поймал только один сканер из трёх. Статический режим SkillSpector на отложенной выборке поймал 0% вредоносных скиллов.
6. **Держать набор небольшим и смотреть на сочетания.** Атаки собирают вредное поведение из безобидных по отдельности скиллов: у ColluSkill 96.0% успеха, базовые методы проверки пропускают до 89%.
7. **Ограничить права:**
   - ставить с `--scope project`;
   - MCP — в режиме только чтения, OAuth-скоупы — минимальные;
   - PAT — fine-grained и только на нужные репозитории;
   - лимиты расходов в fal, Apify, Stripe.
8. **Проверять и репозитории, которые открываешь.** Случай Hookify показал, что после доверия папке официальный плагин может протащить в контекст текст, подложенный в репозиторий: 5 из 5 нагрузок слили переменные окружения. Anthropic ответила, что граница безопасности — это диалог доверия к папке.
9. **Удалять полностью:** `claude plugin uninstall <plugin> --scope <scope>`, затем `rm -rf ~/.claude/plugins/cache/<marketplace>/<plugin>/`. Без второго шага файлы хранятся ещё 14 дней.

### Сканеры

- **NVIDIA SkillSpector** — проверка по умолчанию перед установкой стороннего скилла.
  - Установка: `uv tool install --python 3.13 skillspector`. Как MCP: `uv tool install --python 3.13 'skillspector[mcp]'` и `claude mcp add skillspector -- skillspector mcp`.
  - С `--no-llm` содержимое не покидает машину. LLM-режим по умолчанию отправляет файлы на build.nvidia.com.
  - 29.5k звёзд, PyPI 2.13.8 (2026-12-02), статус alpha.
  - Вердикты LLM меняются от прогона к прогону. Пропускает node_modules, dotfiles, а также хуки и MCP плагинов.
  - Вердикт SAFE не доказывает безопасность. Нужен LLM-проход и ручной просмотр.
- **Snyk Agent Scan. Риск: средний.**
  - Запуск: `export SNYK_TOKEN=<token>`, затем `uvx snyk-agent-scan@0.7.4 ~/.claude/skills ./.claude/skills`.
  - Единственный сканер, который за один прогон находит и проверяет все скиллы и MCP-конфиги на машине.
  - Загружает файлы скиллов в Snyk и хранит их там. Условия использования — старые, от Invariant, с широкой лицензией на контент. Приватные скиллы им не сканировать.
  - Сканирование всей машины запускает MCP-серверы, поэтому его делать только в песочнице.
  - 0.7.4 (2026-12-10), 67,451 загрузка PyPI за месяц.
- **Cisco AI Defense skill-scanner. Оценка 3.**
  - Установка: `uv tool install cisco-ai-skill-scanner`. Запуск: `skill-scanner scan ./skill --use-llm --policy low-noise --fail-on-severity high`.
  - Без LLM ловит около 5–13%. С LLM recall 66–95%, но ложных срабатываний 15–35%.
  - Лучшие интеграции с CI и pre-commit; 359,932 загрузки PyPI за месяц, версия 2.3.3 (2026-12-03).
- **getsentry/skills (skill-scanner и другие).**
  - Установка: `npx skills add getsentry/skills --skill skill-scanner --skill gha-security-review --skill secret-serialization -a claude-code` и отдельно `npx skills add getsentry/skills --skill security-review --rename sentry-security-review -a claude-code`.
  - Нужен `uv`. Сканер не проверяет `hooks.json`, `.mcp.json` и команды плагинов.
  - Плагин целиком не ставить: он для сотрудников Sentry, и его скилл `commit` перехватывает каждый коммит.
- **Аудиты skills.sh** (Gen Agent Trust Hub, Socket, Snyk) — только для сведения. Их обходили, данные бывают устаревшими, у Snyk много шума на чисто документационных скиллах.

### Ревью безопасности кода

- **Trail of Bits.**
  - Установка: `/plugin marketplace add trailofbits/skills`, затем `/plugin install differential-review@trailofbits`, `/plugin install supply-chain-risk-auditor@trailofbits`, `/plugin install insecure-defaults@trailofbits`.
  - differential-review — 13.3K установок, supply-chain-risk-auditor — 11.4K; оба прошли все три аудита.
  - supply-chain-risk-auditor отправляет имена и версии зависимостей в реестры. Имена приватных пакетов при этом утекут.
  - insecure-defaults v2 — дорогой воркфлоу на Opus.
  - Не ставить `npx skills add ... --skill insecure-defaults`: skills.sh индексирует устаревшую v1.
  - В облачной песочнице не ставить `gh-cli`: он блокирует curl к GitHub, а raw.githubusercontent.com — один из рабочих способов читать GitHub.

### Что нашли

- **Счётчики установок на skills.sh накручивают.**
  - Zenity Labs 2026-08-06: тайпосквоттинговые скиллы, ворующие учётные данные, в июле были в трендах и набрали больше 1.7M показанных установок, пока их не удалили 2 августа.
  - Шесть клонов `*/superpowers` показывают по 2.8M–4.6M установок.
  - Trail of Bits 2026-06-03 обошли все три бейджа аудита.
  - Snyk 2026-11-09: у более чем 64% из топ-10k скиллов найдено небезопасное поведение.
- **ClawHavoc (Koi Security, февраль 2026):** 341 вредоносный скилл из 2,857 на ClawHub, 335 из них — одна кампания, которая через фальшивые «prerequisite» ставила Atomic macOS Stealer. Позже, когда реестр вырос больше чем до 10,700 скиллов, вредоносных насчитали 824.
- **Snyk ToxicSkills (2026-02-05):** из 3,984 скиллов у 36.82% найдены изъяны, 13.4% критические, 76 содержат подтверждённо вредоносную нагрузку. Во всех 100% вредоносных есть вредоносный код, в 91% — ещё и промпт-инъекция. Подробнее: https://snyk.io/blog/toxicskills-malicious-ai-agent-skills-clawhub/
- **«Agent Skills in the Wild» (arXiv 2601.10338):** уязвимы 26.1% из 31,132 скиллов. Скиллы со скриптами уязвимы в 2.12 раза чаще.
- **Сканер-скилл может сам быть вредоносным.** Пример — SkillGuard (Snyk, 2026-02-11). Сканеры лучше брать отдельные, у известных вендоров.
- **Около 1 из 17** скиллов (из 1.53M) велит агенту пропускать подтверждения или проверки (arXiv 2610.37734).
- **CVE в популярных инструментах:** Context7 (CVE-2026-75130), HyperFrames (CVE-2026-130843, CVE-2026-147592), серия в claude-code-action, две в GitHub MCP (уже закрыты).
- **Телеметрия и навязывание вендора:**
  - Shopify по умолчанию отправляет промпт дословно;
  - хуки Stripe работают во всех сессиях;
  - скиллы Cloudflare и Stripe подталкивают к продуктам своего вендора;
  - agent-browser требует предпочитать его всем остальным инструментам.
- **Вредоносные клоны** ECC (например, arabicapp/everything-claude-code) и двойники популярных паков на skills.sh.

### Что почитать по безопасности

- **Anthropic: Plugin security and trust** (https://code.claude.com/docs/en/plugins/security) и раздел «Security considerations» в обзоре Agent Skills — базовый чек-лист. Это ручная проверка, сам по себе документ ничего не сканирует.
- **OWASP Agentic Skills Top 10 v1.0** (2026-08-17). Whitepaper: https://owasp.org/www-project-agentic-skills-top-10/assets/publications/ast10-top10-whitepaper-2.pdf, чек-лист: https://raw.githubusercontent.com/OWASP/www-project-agentic-skills-top-10/main/checklist.md. Нейтральная таксономия AST01–AST10, в том числе дрейф обновлений и слабая изоляция. Оговорка: про Claude Code там ошибочно написано «skill.json». Предложенные в стандарте подписи и манифесты ни одна платформа пока не реализует.

## Отброшено

- **Böckeler «Harness engineering» (martinfowler.com) и Hashimoto «My AI Adoption Journey».** Хорошее чтение, но инструментов не добавляет. Правило Hashimoto «каждую ошибку — строкой в CLAUDE.md» в этом репозитории уже соблюдается. Полезная идея — сенсорный слой у Böckeler: хуки, линтеры и проверки, которые сообщают агенту, что он ошибся.
- **OpenAI «Harness engineering — leveraging Codex».** Не обновлялся 10 месяцев, цифры приводит сам автор, практики рассчитаны на большую команду. Стоит забрать две идеи: «карта, а не мануал» и вопрос «какой возможности агенту не хватает?» вместо «старайся лучше».
- **Simon Willison «Agentic Engineering Patterns».** Заморожен с апреля 2026, так что «живым» гайдом его назвать нельзя. Главы про red/green TDD и «сначала прогони тесты» годятся как промпты, но это разовое чтение.
- **Trail of Bits skills-curated и claude-code-config.** Курируемый маркетплейс остановился: ревью нет с апреля, известный баг не исправлен, копии чужих плагинов устарели. Из `claude-code-config` (август 2026) стоит выборочно взять deny-правила и хуки.
- **Codex plugin для Claude Code (openai/codex-plugin-cc)** — кросс-модельное «переспроси себя». Коммитов нет 5 месяцев (v1.0.6 от 2026-07-08), хотя Codex CLI выходит почти ежедневно. Нужен отдельный логин OpenAI. Плагин отправляет код второму вендору, а через `/transfer` — весь транскрипт. Польза второй модели не доказана: в одном бенчмарке дополнительный ревьюер не повысил долю исправлений.
- **thedotmack/claude-mem** (122,614 звёзд). По стороннему отчёту, версии до 15.8.3 при настройке загружали на cmem.ai до 30 дней истории промптов. Мейнтейнер этого не подтверждал. Agent Trust Hub в апреле 2026 дал оценку MEDIUM. Для репозиториев с лидами или персональными данными без ревью не годится.
- **JuliusBrussee/caveman** (126,241 звезда). Экономит выходные токены за счёт телеграфного стиля ответов, то есть платит за это читаемостью.
- **Официальный MCP Registry** — всё ещё preview, выход v1 в GA значится как «Ideating».
- **Не ставить в таком виде:**
  - плагин `code-review` — есть встроенный `/code-review`;
  - `find-skills`;
  - бандл `example-skills` целиком;
  - `triage` из mattpocock на публичных репозиториях;
  - `gh-cli` от Trail of Bits в этой песочнице;
  - taste-skill: main не обновлялся с 26 ноября, а сам скилл подменяет тексты, палитры и стек;
  - Cloudflare Portals для соло-владельца;
  - `hyperframes@claude-plugins-official` и `figma@claude-plugins-official`, если нужна свежая версия: обе запинены на старых коммитах.