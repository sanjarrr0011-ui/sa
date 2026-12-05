# sa — набор скиллов Claude Code для создания сайтов

Скиллы лежат в `.claude/skills/`, правила работы — в `CLAUDE.md`.
Когда этот репозиторий подключён к сессии Claude Code, всё подхватывается автоматически.

| Скилл | Откуда | Зачем |
|---|---|---|
| `project-director` | свой | Определяет тип сайта, дизайн, стек, нужные скиллы, план, проверка |
| `ui-ux-pro-max` | nextlevelbuilder/ui-ux-pro-max-skill | Дизайн-системы, палитры, шрифты, стили |
| `frontend-design` | anthropics/skills | Оригинальный, не шаблонный дизайн |
| `react-best-practices` | vercel-labs/agent-skills | Скорость и качество React / Next.js |
| `web-design-guidelines` | vercel-labs/agent-skills | Проверка UI, адаптивности, доступности |
| `brainstorming`, `writing-plans`, `executing-plans`, `systematic-debugging`, `verification-before-completion` | obra/superpowers | Планирование, работа по этапам, отладка, контроль качества |
| `webapp-testing` | anthropics/skills | Проверка сайта в браузере через Playwright |
| `seo-audit` | coreyhaines31/marketingskills | SEO |

Motion, shadcn/ui и Tailwind CSS — это библиотеки, а не скиллы: они ставятся в сам проект сайта, когда он нужен.

## Как пользоваться на своём компьютере
Скопируй папку `.claude/skills` в `~/.claude/skills` (для всех проектов) или в папку `.claude/skills` конкретного проекта.
