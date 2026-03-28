---
name: "Soc Ops - Social Bingo Game"
description: "Python FastAPI + HTMX social bingo mixer game. Full-stack development with test-driven workflow."
---

# Soc Ops Workspace Instructions

## Project Overview

**Soc Ops** is an interactive social bingo game for in-person mixers. Players find people matching questions and get 5-in-a-row to win. Built with FastAPI (backend), Jinja2 templates (server-side rendering), and HTMX for dynamic interactions.

- **Repository**: [DevMercyy/my-soc-ops-python](https://github.com/DevMercyy/my-soc-ops-python)
- **Tech Stack**: Python 3.13+, FastAPI, HTMX, Jinja2
- **Package Manager**: `uv` (unified Python packaging)
- **Lab Guide**: [Copilot Dev Days - Agent Lab](./workshop/README.md)

## Essential Quick Start

```bash
# Install dependencies
uv sync

# Run tests  
uv run pytest

# Start dev server (auto-reload on :8000)
uv run uvicorn app.main:app --reload --host 0.0.0.0 --port 8000

# Lint code
uv run ruff check .
```

**Note**: Do NOT use VS Code Simple Browser. HTMX requires a full browser. Use `$BROWSER http://localhost:8000` to open in your default browser.

## Project Structure

```
app/
├── main.py              # FastAPI app, routes (/, /start, /toggle, /reset)
├── models.py            # GameState, game data models  
├── game_logic.py        # Core game rules & bingo logic
├── game_service.py      # Session management (GameSession, get_session)
├── data.py              # Question & card data
├── static/
│   ├── css/app.css      # Custom CSS utilities (see css-utilities.instructions.md)
│   └── js/htmx.min.js   # HTMX library (no build step)
└── templates/
    ├── base.html        # Layout wrapper
    ├── home.html        # Start screen
    └── components/      # Reusable HTMX components
        ├── game_screen.html
        ├── bingo_board.html
        ├── bingo_modal.html
        └── start_screen.html

tests/
├── test_api.py          # Route/endpoint tests (8 tests)
└── test_game_logic.py   # Game rules & logic tests (17 tests)

.github/
├── instructions/        # Detailed instructions (linked below)
├── prompts/             # Task-specific prompts
└── workflows/           # CI/CD workflows
```

## Architecture & Patterns

### Backend: FastAPI + Sessions
- **Session Management**: Cookie-based sessions via `SessionMiddleware` (session_id in request.session)
- **Templates**: Jinja2 with `TemplateResponse` for server-side rendering
- **Routing Pattern**: Each game action returns HTML (home → start → game_screen → components)
- **State**: `GameSession` objects stored in memory, keyed by session_id

### Frontend: HTMX + Custom CSS
- **No build step**: HTMX injected via `<script>` tag in base.html
- **Styling**: Custom CSS utility classes (Tailwind-like, see css-utilities.instructions.md)
- **Components**: Reusable HTML templates for board, modal, game screen
- **Interactions**: POST to `/toggle/{square_id}` and `/reset` for AJAX-like updates

### Testing
- **API Tests** (`test_api.py`): FastAPI TestClient, routes & HTML responses
- **Logic Tests** (`test_game_logic.py`): Game rules, bingo detection, card generation (25 total tests, all passing)
- **Run**: `uv run pytest` (or `uv run pytest tests/test_game_logic.py` for specific module)

## Development Guidelines

### Code Style
- **Linter**: ruff (E, F, I, N, W rules)
- **Target**: Python 3.13
- **Line Length**: 88
- **Imports**: Organized via ruff's import sorting (I rule)
- **Naming**: PEP 8 (snake_case functions, PascalCase classes)

### Frontend Design
See [frontend-design.instructions.md](.github/instructions/frontend-design.instructions.md):
- **Aesthetic**: Creative, distinctive (avoid AI slop)
- **Typography**: Unique font choices
- **Color**: Cohesive palettes with CSS variables
- **Motion**: CSS animations for micro-interactions
- **Complexity**: Match design to implementation

### CSS Utilities
See [css-utilities.instructions.md](.github/instructions/css-utilities.instructions.md) for available layout, spacing, sizing, and color classes.

### General Rules
See [general.instructions.md](.github/instructions/general.instructions.md):
- **No Simple Browser**: Always use a real browser (`$BROWSER <url>`)

## Related Resources

- **Lab Guide**: [workshop/](./workshop/) folder for offline reading of all 5 steps
- **Docs**: [docs/](./docs/) folder contains example HTML docs (likely for reference or docs site)
- **Solution Branches**: [.solutions/](./.solutions/) folder with step-by-step solutions

## Available Prompts

- `/setup` - Bootstrap dev environment (dependencies, tests, server)
- `/cloud-explore` - Cloud deployment guidance (TBD based on prompts)

## Common Tasks

### Add a New Game Feature
1. **Model**: Add fields to `GameState` in `models.py`
2. **Logic**: Implement in `game_logic.py` or `game_service.py`
3. **Route**: Add endpoint in `main.py` (or extend existing)
4. **Template**: Create or update Jinja2 template in `templates/`
5. **Test**: Write tests in `tests/test_game_logic.py` or `tests/test_api.py`
6. **Lint**: `uv run ruff check .`

### Styling Changes
1. Update or add CSS classes in `app/static/css/app.css`
2. Apply classes in Jinja2 templates
3. Test in browser (NEVER simple browser)

### Debug via Tests
1. Run full suite: `uv run pytest`
2. Run specific file: `uv run pytest tests/test_api.py -v`
3. Run single test: `uv run pytest tests/test_api.py::test_home -v`

## Known Constraints

- **Session Storage**: In-memory (resets on server restart). Consider Redis for production.
- **No Database**: All data in `data.py` (questions, card templates)
- **Browser Requirement**: HTMX requires real browser; no Simple Browser support

## Support & References

- **Issue Templates**: See `.github/` for contribution guidelines
- **License**: Check LICENSE file
- **Contributing**: See CONTRIBUTING.md

---

**Questions?** Refer to workshop guides, check existing tests for examples, or start with `/setup` prompt to verify environment.
