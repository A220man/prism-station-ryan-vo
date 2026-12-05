# Product development plan

Each round completes one feature or repair. Future items are planned, not implemented claims.

## Current round

llm-integration

## Roadmap

### core-skeleton — FastAPI/React skeleton with auth, DB, and CI

Status: done

Acceptance:
- FastAPI app starts and serves health endpoint
- React app builds and serves frontend
- SQLite database with migrations
- OIDC/Keycloak auth configuration
- Docker Compose with backend, frontend, Keycloak
- CI workflow runs backend and frontend tests

Implementation: `backend/app/main.py`, `backend/app/api/health.py`, `backend/app/api/auth.py`, `backend/app/api/skills.py`, `backend/app/core/config.py`, `backend/app/core/database.py`, `backend/app/core/security.py`, `backend/app/models/skill.py`, `backend/app/services/skill_service.py`, `backend/requirements.txt`, `backend/Dockerfile`, `backend/tests/test_main.py`, `frontend/package.json`, `frontend/vite.config.ts`, `frontend/tsconfig.json`, `frontend/index.html`, `frontend/src/main.tsx`, `frontend/src/App.tsx`, `frontend/src/api/client.ts`, `frontend/src/components/Layout.tsx`, `frontend/src/pages/Health.tsx`, `frontend/src/pages/SkillsList.tsx`, `frontend/src/pages/SkillDetail.tsx`, `frontend/src/pages/SkillForm.tsx`, `frontend/src/pages/Login.tsx`, `frontend/src/pages/Register.tsx`, `frontend/src/index.css`, `frontend/Dockerfile`, `frontend/nginx.conf`, `compose.yaml`, `.github/workflows/ci.yml`, `portfolio.json`, `README.md`, `LICENSE`, `CHANGELOG.md`, `pyproject.toml`, `.gitignore`, `.env.example`

Tests: `backend/tests/test_main.py`, `frontend/src/test/health.test.tsx`

### skill-crud — Skill CRUD API and UI

Status: done

Acceptance:
- Create, read, update, delete skills via API
- Skill model with name, description, version, content, platform targets
- React forms for skill management
- Pagination and filtering
- Auto-generate slug from name (optional explicit slug with conflict detection)

Implementation: `backend/app/api/skills.py`, `backend/app/services/skill_service.py`, `backend/app/models/skill.py`, `frontend/src/pages/SkillForm.tsx`, `frontend/src/pages/SkillsList.tsx`, `frontend/src/pages/SkillDetail.tsx`

Tests: `backend/tests/test_main.py::TestSkillEndpoints::test_create_skill`, `backend/tests/test_main.py::TestSkillEndpoints::test_create_skill_duplicate_slug`, `backend/tests/test_main.py::TestSkillEndpoints::test_list_skills`, `backend/tests/test_main.py::TestSkillEndpoints::test_get_skill`, `backend/tests/test_main.py::TestSkillEndpoints::test_update_skill`, `backend/tests/test_main.py::TestSkillEndpoints::test_delete_skill`

### skill-validation — Skill validation engine

Status: done

Acceptance:
- Validate skill structure (required fields, version format)
- Check for duplicate skills
- Validate platform-specific references
- Report validation errors with line numbers

Implementation: `backend/app/services/skill_service.py`, `backend/tests/test_main.py`

Tests: `backend/tests/test_main.py::TestSkillEndpoints::test_validate_skill_missing_sections`, `backend/tests/test_main.py::TestSkillEndpoints::test_validate_skill_invalid_version`, `backend/tests/test_main.py::TestSkillEndpoints::test_validate_skill_invalid_platform`, `backend/tests/test_main.py::TestSkillEndpoints::test_validate_skill_deprecated_api`, `backend/tests/test_main.py::TestSkillEndpoints::test_validate_skill_unnecessary_available_check`, `backend/tests/test_main.py::TestSkillEndpoints::test_validate_skill_valid_available_check`

### skill-search — Skill search and discovery

Status: done

Acceptance:
- Full-text search across skill content
- Filter by platform (iOS, macOS, visionOS, watchOS, tvOS)
- Filter by skill category/tags
- Export skills as markdown/JSON

Implementation: `backend/app/api/skills.py`, `backend/app/services/skill_service.py`, `frontend/src/pages/SkillsList.tsx`, `frontend/src/api/client.ts`

Tests: `backend/tests/test_main.py::TestSkillEndpoints::test_search_skills`

### llm-integration — LLM-powered skill analysis

Status: done

Acceptance:
- Analyze skill for best practices (optional, advisory)
- Suggest improvements for cross-platform compatibility
- Detect deprecated API usage
- Provider-agnostic LLM adapter (OpenAI-compatible, Anthropic, Gemini, Ollama)

Implementation: `backend/app/services/llm_service.py`, `backend/app/api/llm.py`, `backend/app/main.py`

Tests: `backend/tests/test_main.py::TestLLMEndpoints::test_llm_status_unavailable`, `backend/tests/test_main.py::TestLLMEndpoints::test_llm_analyze_unavailable`, `backend/tests/test_main.py::TestLLMEndpoints::test_llm_cross_platform_unavailable`, `backend/tests/test_main.py::TestLLMEndpoints::test_llm_deprecated_apis_unavailable`, `backend/tests/test_main.py::TestLLMEndpoints::test_llm_analyze_unauthorized`, `backend/tests/test_main.py::TestLLMEndpoints::test_mock_provider_general_advisory_for_plain_content`

