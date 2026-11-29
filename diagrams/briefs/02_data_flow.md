# Vibe Rescue — luồng dữ liệu: repo vào → bản đồ/quét → bằng chứng → handoff

Vẽ **data-flow** bốn làn, nhãn tiếng Việt, theo đúng thứ tự thời gian: repo Git vào, scan/map, bằng chứng, handoff. Dùng đúng 4 bước và 4 làn dưới đây; không thêm bước/làn.

Nguồn đã đọc: `/home/parallels/medlc/vibe_rescue/README.md` ("What you get"), `AGENTS.md`, `docs/PIPELINE.md`, `docs/GUIDE.md`, `scripts/vr.py` (`cmd_explore`, `cmd_check`), `scripts/logic_atlas.py`, `scripts/repo_explorer.py`, `scripts/handoff.py`, `scripts/fanout.py`, `scripts/merge_findings.py`, `scripts/rescue_voyage.py` (`_stage_map`, `_stage_prove`).

## Làn (trên → dưới)
- **NGƯỜI DÙNG** (mã `USR`)
- **ENGINE** (mã `ENG`)
- **BẰNG CHỨNG** (mã `EVD`)
- **ĐẦU RA** (mã `OUT`)

## Bước (trái → phải)
- **01 · REPO VÀO**
- **02 · QUÉT / BẢN ĐỒ**
- **03 · BẰNG CHỨNG**
- **04 · HANDOFF**

## Ô có nội dung
- **USR / 01** — "Đội ngũ chạy `./vr explore|check`" · phụ: "`doctor` kiểm môi trường trước".
- **USR / 04** — "Đọc `START_HERE.md`" · phụ: "chuyển cho thành viên mới".
- **ENG / 01** — "`vr.py` nhận repo" · phụ: "chỉ file Git-tracked · tự dựng `.venv`".
- **ENG / 02** — "`logic_atlas.py` + `repo_explorer.py`" · phụ: "cây file · khối chức năng · callsite · journey".
- **ENG / 03** — "`fanout.py` + `merge_findings.py`" · phụ: "scanner song song · dedupe `(tool|rule|file|line)`".
- **ENG / 04** — "`handoff.py`" · phụ: "sinh EN + VI · giữ `REVIEW_WORKSHEET.md` khi chạy lại".
- **EVD / 02** — "`VIBE_RESCUE/atlas/` + `.rescue/voyage/map/`" · phụ: "`manifest.json` · `recon.json` · coverage".
- **EVD / 03** — "`.rescue/voyage/prove/`" · phụ: "`findings.json` · `findings.sarif` · baseline lần đầu".
- **EVD / 04** — "`VIBE_RESCUE/`" · phụ: "`START_HERE` · `handoff` · `architecture.html` · `atlas/INDEX.md`".
- **OUT / 04** — "Bản bàn giao có dẫn nguồn" · phụ: "mục đích · khối · journey · unknown · việc phải kiểm".

## Mũi tên có nhãn
1. USR/01 → ENG/01: "repo + lệnh".
2. ENG/01 → ENG/02: "file Git-tracked".
3. ENG/02 → EVD/02: "map + coverage".
4. EVD/02 → ENG/03: "map làm ngữ cảnh".
5. ENG/03 → EVD/03: "finding chuẩn hoá".
6. EVD/03 → ENG/04: "`findings.md`".
7. ENG/04 → EVD/04: "ghi artifact".
8. EVD/04 → OUT/04: "đóng gói EN/VI".
9. OUT/04 → USR/04: "mở / bàn giao".

## Ghi chú trên hình
- "Nhánh `fix` có owner duyệt plan/thi hành và quyết merge; không vẽ trong luồng explore/check này."
- "EXPLORE + CHECK = 0 AI; AI chỉ vào ở `report`/`fix`."
- "Exit 2 = bản đồ partial — `atlas/manifest.json` nói phần thiếu."
- "Finding là bằng chứng để xem, không phải chứng minh có bug."
- "Không có scanner nào chạy được ⇒ ghi NOT checked, không ghi sạch."

Không bịa thêm bước, làn, tool hay số liệu.
