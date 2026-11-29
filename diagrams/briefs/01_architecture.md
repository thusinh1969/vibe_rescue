# Vibe Rescue — kiến trúc: một lệnh, hai chế độ (0 AI và AI có duyệt)

Vẽ kiến trúc tổng thể của Vibe Rescue v0.8-preview (biến repo Git xa lạ thành bản bàn giao có dẫn nguồn), nhãn tiếng Việt, giữ nguyên tên file/lệnh/thư mục.

Nguồn đã đọc (2026-11-29): `/home/parallels/medlc/vibe_rescue/README.md`, `AGENTS.md`, `PLAN.md`, `STATUS.md`, `config.toml`, `docs/PIPELINE.md`, `docs/GUIDE.md`, `scripts/vr.py`, `scripts/rescue_voyage.py`, `scripts/logic_atlas.py`, `scripts/repo_explorer.py`, `scripts/handoff.py`, `scripts/fanout.py`, `scripts/merge_findings.py`, `scripts/delta_gate.py`, `scripts/plan_check.py`, `scripts/rescue_loop.py`, `scripts/guards.py`, `tools/manifest.toml`, `agents/*.md`.

## Câu chuyện trên hình
Một lệnh `./vr` có 6 lệnh con: `doctor`, `explore`, `check`, `report`, `fix`, `ai`. EXPLORE và CHECK chạy **hoàn toàn offline, 0 AI**: bản đồ + bản bàn giao + finding có file:line. REPORT/PLAN/REPAIR là các bước AI **tùy chọn**, và mọi sửa đổi phải qua owner duyệt. Repo mục tiêu chỉ được đọc file Git-tracked; không chạy code target.

## Chín khối chính (trái → phải)

1. **Repo mục tiêu (Git)** — chỉ đọc file `git ls-files`; mọi artifact ghi vào `VIBE_RESCUE/` và `.rescue/`.
2. **Đội ngũ + `./vr`** — CLI vào; `vr` tự dựng `.venv` (Python ≥3.11, `tree-sitter-language-pack==0.13.0`).
3. **`scripts/vr.py`** — điều phối 6 lệnh; ghi `VIBE_RESCUE/state.json` + `START_HERE.md`; `VIBE_RESCUE/.gitignore` chứa `*` để Git của target sạch.
4. **EXPLORE (0 AI)** — `logic_atlas.py` map 7 ngôn ngữ (Python, JavaScript/TypeScript, Rust, Go, Java, PHP, C#) từ file Git-tracked, sinh `atlas/INDEX.md` + `manifest.json` (exit 2 = partial/INCOMPLETE); `repo_explorer.py --generic` chỉ Python: tài liệu → khối chức năng → callsite → journey, sinh `architecture.html/json`, `source-explorer.html`; `handoff.py` viết bản bàn giao EN + VI.
5. **`VIBE_RESCUE/` — bản bàn giao** — `START_HERE.md`, `handoff.html` + `handoff.vi.html`, `HANDOFF.md`, `REVIEW_WORKSHEET.md`, `architecture.html`, `source-explorer.html`, `atlas/INDEX.md`, `check/findings.md`; sau bước AI có `report/README.md` + `report/PROPOSALS.md`.
6. **`scripts/rescue_voyage.py` — 6 stage** — MAP → PROVE → REVIEW → PLAN → REPAIR → LOCK; artifact dưới `.rescue/voyage/`; `vr check` chạy `map,prove`, `vr report` chạy `map,prove,review`, `vr fix` chạy `map,prove,review,plan,repair`.
7. **PROVE — scanner tất định** — `fanout.py` chạy song song, `merge_findings.py` gộp/dedupe; danh mục pin một nơi trong `tools/manifest.toml` (ruff, vulture, radon, bandit, jscpd, knip, dependency-cruiser, markdownlint, deptry, import-linter, semgrep, archgraph; binary tải riêng: trivy, gitleaks, osv-scanner, lychee, vale, ast-grep).
8. **AI roles (tùy chọn)** — `config.toml`: `[roles.write]=claude`, `[roles.verify]=codex`, `[roles.audit]=claude`; hoặc `scripts/openai_agent.py` cho mọi server kiểu OpenAI. Prompt từng vai trong `agents/`: advisor, executor, reviewer, orchestrator, crosscheck + 8 auditor ngách (architecture, api, assets, dependencies, docs, infra, security, tests).
9. **Cổng an toàn** — `delta_gate.py` chỉ chặn finding MỚI; `plan_check.py` kiểm diff ⊆ Scope và plan đúng khung; `rescue_loop.py` chạy worktree → executor → scope/gate → reviewer (APPROVE | REVISE | BLOCK, tối đa 3 vòng); `guards.py` tạo backup tag, chạy probe trước/sau, so SHA.

## Kho bằng chứng (annotation, không phải khối)
`.rescue/voyage/` chứa `map/recon.json`, `prove/findings.json` + `findings.sarif`, `baseline/findings.json`, `review/README.md` + `PROPOSALS.md` + `EVIDENCE/`, `PLAN-*.md`, `approvals/*.json`, `logs/`, `REVERT.md`.

## Cạnh có nhãn
- Repo mục tiêu → EXPLORE: "file Git-tracked (chỉ đọc)".
- Đội ngũ/`./vr` → `vr.py`: "doctor · explore · check · report · fix · ai".
- `vr.py` → EXPLORE: "explore (atlas + handoff)".
- EXPLORE → `VIBE_RESCUE/`: "ghi START_HERE · handoff EN/VI · architecture.html · atlas/INDEX.md".
- `vr.py` → `rescue_voyage`: "check = map,prove · report = +review · fix = +plan,repair".
- `rescue_voyage` → PROVE: "fan-out scanner".
- PROVE → Repo mục tiêu: "checker chỉ đọc; lần đầu lưu baseline".
- `rescue_voyage` → AI roles: "REVIEW (auditor) · PLAN (advisor) · REPAIR (executor)".
- AI roles → Cổng an toàn: "plan_check · verdict APPROVE/REVISE/BLOCK".
- Cổng an toàn → Repo mục tiêu: "worktree riêng + backup tag; merge do owner".
- Cổng an toàn → `rescue_voyage`: "kết quả vòng lặp".
- `rescue_voyage` → LOCK: "rulesync drift (annotation)".

## Ghi chú bắt buộc trên hình
- "EXPLORE/CHECK không chạy code target, không gọi LLM."
- "Scanner skipped/failed = NOT checked, không phải sạch."
- "AI chỉ viết báo cáo/plan/sửa; một plan = một outcome; im lặng = dừng."
- "Bản bàn giao là bằng chứng có dẫn nguồn, không phải kết luận an toàn."

Không bịa thêm thành phần, scanner, cổng hay số liệu.
