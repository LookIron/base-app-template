# {PROJECT_NAME}

{PROJECT_DESCRIPTION}

## Quick Start

```bash
# 1. Install dependencies
cd app/client && bun install
cd ../server && uv sync --all-extras

# 2. Configure environment
cp .env.sample .env
# Edit .env with your values

# 3. Start the application
./scripts/start.sh
```

## Stack

- **Frontend**: React + TypeScript + Vite (bun)
- **Backend**: Python + FastAPI (uv)
- **E2E Tests**: Playwright
- **ADW**: AI Developer Workflow system

## Claude Code Commands

| Command | Description |
|---------|-------------|
| `/prime` | Load project context |
| `/start` | Start dev servers |
| `/install` | Install dependencies |
| `/health_check` | System status |
| `/feature` | Plan a new feature |
| `/bug` | Plan a bug fix |
| `/implement <plan>` | Implement a plan |
| `/test` | Run unit tests |
| `/test_e2e` | Run E2E tests |
| `/commit` | Create a commit |
| `/pull_request` | Create a PR |

## ADW Workflows

Automated end-to-end development workflows via `adws/`:

```bash
# Full SDLC (plan → build → test → review → document)
python3 adws/adw_sdlc_iso.py --issue-number 1 --model-set base

# Zero-touch execution (auto-merge)
python3 adws/adw_sdlc_zte_iso.py --issue-number 1 --model-set base

# Individual stages
python3 adws/adw_plan_iso.py --issue-number 1
python3 adws/adw_build_iso.py --issue-number 1 --adw-id <id>
```

See `AGENTIC_CODING.md` for full ADW documentation.

## Project Structure

```
{PROJECT_NAME}/
├── app/
│   ├── client/      # Frontend
│   └── server/      # Backend
├── adws/            # AI Developer Workflow system
├── .claude/         # Claude Code configuration
├── scripts/         # Utility shell scripts
├── specs/           # Feature plans
├── agents/          # ADW output
├── trees/           # Isolated worktrees
└── ai_docs/         # LLM reference docs
```
