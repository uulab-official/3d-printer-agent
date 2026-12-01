# Changelog

## 0.47.0 — 2026-12-01

- **Edit a dimension on the model.** A dimension tag in the 3D view whose measured length is exactly a millimetre field of the current draft (a tray's width, a cup's diameter, a hook's height…) has a firmer outline and a text cursor; clicking it opens a small editor over the tag. Enter or clicking away applies the value, Esc cancels, and a value outside the field's range stays in the editor marked red. The value goes into the same field through the same change path as typing, so the live preview, the draft history (undo) and the generated-file state follow. Lengths that are not a field (a name tag's size follows its text, a keycap's width is in key units) or a mesh that no longer matches the fields stay plain labels.

## 0.46.0 — 2026-11-26

- **Undo and redo.** The studio header has 되돌리기 and 다시 하기 buttons, and ⌘/Ctrl+Z, ⇧⌘/Ctrl+Shift+Z (or Ctrl+Y) step through the current draft's dimension, text and colour changes. A pause ends a step, so a held − / + button or a slider drag is one step; an edit after an undo drops the redo branch; up to 100 steps are kept. Restored values go through the same change path as typing, so the live preview follows them and an older generated file never looks current. Choosing another template, plate, plan or pasted setting starts a new history. Inside a text or number box the browser's own undo still applies; the buttons are disabled while work is running.

## 0.45.0 — 2026-11-25

- **A clear viewport.** Nothing covers the model any more. The printer choice moves out of the viewport into a 프린터 section at the top of the studio's settings panel, with the plate source underneath; the first-run welcome card sits at the top of that panel instead of floating over the 3D view. At the bottom of the viewport only two one-line chips remain: the plate fit with a coloured status dot (green fits, amber needs turning, orange too large) and the preview caption, which is shorter. Their whole text is a tooltip (and the fit sentence expands on hover or keyboard focus); the rotate and zoom hint moved into the canvas tooltip. Every control, its id and its behaviour is unchanged.

## 0.44.0 — 2026-11-24

- **The studio is an application.** The modeling studio fills the window in a dark desktop-tool layout and never scrolls on desktop; the app menu folds into an icon rail. It has a header with three real tabs — 준비 (settings panel, viewport, file result), 시작점 (starting points) and 출력 · 기록 (Studio preparation and slicing on the left, sending to a printer and the outcome record on the right) —, and a status bar with the progress steps and the next action. On 준비 the settings sit in a left panel of sections (플레이트, the command bar, 템플릿, 치수) that scrolls on its own, the viewport takes the rest and the generated-file result opens on the right. At 1180 px and narrower the result moves under the workspace; at 940 px and narrower the viewport comes first. Every control, its id and its behaviour is unchanged (the generate button belongs to the dimension form through `form="model-form"`). Tabs follow the ARIA tab pattern (arrow keys move between them). Anything that scrolls to, focuses or links to a control in another tab opens that tab first, generating returns to 준비 to show the result, and a dot on 출력 · 기록 marks waiting sending or outcome work. The local connection, storage and update panel opens from a header button as a popover (click elsewhere or Esc closes it); the first-run welcome floats over the viewport.
- **Pro-tool craft.** Icon toolbar with tooltips (views, dimension/overhang toggles, zoom, reset, PNG); the dimension panel is a property list (label · value with − / +, the slider below) whose descriptions are tooltips, so nothing moves under the pointer; the request box is a one-line command bar; templates and plates carry line pictograms, and each plate shows its colour. The viewport renders at twice the pixel density for smooth edges, adds soft contact shadows, gives plates a visible thickness, a lit background and a coloured axis gizmo.
- **Plates.** The studio keeps several plates, like the plates of a slicer project. 플레이트 at the top of the settings panel lists them with their template and size; + 플레이트 추가 adds one, × removes one, and a plate opens from the list or by clicking it in the viewport. Each plate keeps its own template and dimensions (remembered in this browser, up to 16) and, during the session, its preview and generated job; only the open plate is edited, and files are still generated one plate at a time. The viewport draws up to two plates on each side of the open one, each on its own plain square plate (or the chosen printer plate) with a 플레이트 N tag; the open plate is outlined in blue. Switching plates asks first only when slicer or outcome work would be lost, and no "previous model" outline carries over between plates.
- **Example plates.** 예시로 채우기 adds ready-made plates: 키캡 세트 (Esc 1u tilted 6°, A, ♥, Tab 1.5u, Enter 2.25u, a blank 6.25u spacebar tilted −4°, each in its own colour) and 생활 소품 (a rounded three-cell tray, a two-colour MINSU name tag, a cup with a drain hole, a rounded phone stand and wall hook, a six-slot cable comb and an inset frame). They are drafts checked by the same rules as any other draft.
- **Rounded edges (모서리 둥글기).** A new optional `corner_radius` field: on a tray it rounds the four outer corners and the cavity follows with the wall thickness kept (0.5 mm up to half the short side less 1 mm; dividers are trimmed to the rounded outline); on a wall hook and a phone stand it rounds every edge of the side profile (0.3 mm up to just under half the thinner plate). Edits such as “모서리 둥글기 2mm로” set it. Like the keycap tilt, 0 is omitted from canonical parameters, so earlier jobs, recipes and review hashes keep their exact shape.
- **One dark theme.** Every screen now uses the studio's dark palette (panels, cards, inputs, notices, badges and the import viewer); the page declares `color-scheme: dark`. Model outlines darken the part colour instead of drawing black lines, so engraved legends read cleanly.
- **Studio layout on every screen.** The other seven screens use the same frame as the modeling studio: a compact title row, a wide main column and a side panel that stays in view with its own scroll. 재료 설정 keeps the profile file, its inheritance and the review in the middle, with 내 프린터와 재료 (and the review button) and the saved work on the side; 필라멘트 재고 lists spools beside the add/edit form; 구매 비교 shows where to buy beside the price comparison; 가진 모델 점검 puts the file on one row above a large view beside the orientation list; 프린터 상태 places Bambu Lab and Klipper side by side; 작업 기록 filters from a left rail; 용어·안내 keeps the five steps on the left of the glossary. At 940 px and narrower each screen is one column in its working order. Every control, its id and its behaviour is unchanged; the usage-condition fields belong to the profile form through `form="profile-form"`, so editing them still invalidates the review.

## 0.43.0 — 2026-11-23

- **Modeling studio.** The 모델 만들기 page is now 모델링 스튜디오: the 3D view sits in the middle at nearly full window height, the templates form a compact list on the left, and the dimensions are in a panel on the right with the generate button kept in reach; the request box is a single bar above them. Starting points, the step guide, Studio preparation, sending to a printer and outcome records follow below the studio. At 1180 px and narrower the templates become a horizontal strip, and at 940 px and narrower everything stacks with the view first. Every existing control and its behaviour is unchanged.
- **Live preview.** While the draft changes (typing a dimension, a template, a planned request, an applied edit or pasted settings) the studio redraws the same validated solid as a mesh about half a second later, keeping the camera where it was. It is labelled 실시간 미리보기 · 파일 생성 전 and stores nothing: no job, file, download or slice. An invalid value shows 치수 확인 필요 instead of an old shape, and a superseded preview is dimmed until the new one arrives. Generating still makes and checks the real files; a pending preview finishes first so it never takes the CAD lock from it. The 실시간 미리보기 switch turns it off, remembered in this browser only. New `POST /api/models/preview` returns the mesh only and shares the CAD lock (busy → 409 `resource_busy`).

## 0.42.0 — 2026-11-23

- **Tilted keycaps keep the full side wall.** In 0.41.0 the lower long wall of a tilted keycap was thinner than the chosen wall (1.12 mm at 6°, 0.90 mm at −10°, 0.78 mm at ±12° for a 1.3 mm wall) and its outside bent into a ledge above a hollow. The shell is now lofted through six sections that follow one wall profile (each side moves in 2.7 mm · s^1.25 at height fraction s, the corner radius grows from 1.2 to 2.9 mm, and a tilted key turns each section by tilt · s about its own centre), so the wall leans in smoothly all the way up; on tilted keys the cavity also narrows so the lower wall keeps the chosen thickness (measured 1.31 mm at 6°, −10° and ±12°). Flat keys keep the same cavity, outer size and rules; the outer shell differs slightly from 0.41.0. Earlier jobs keep their stored files and reproduction source.
- **Chamfered stem entry.** The cross hole opens 0.3 mm wider on each side at the bed and narrows to its size 0.3 mm up, so first-layer spread does not close the opening; the cross size above it, the clearance rule and the stem fit review are unchanged.

## 0.41.0 — 2026-11-22

- **Sculpted keycaps.** The keycap shell is now a smooth loft through the base, a slightly fuller middle (0.4 mm past a straight taper at half height) and a 0.9 mm rounded shoulder into the top, with 1.2 mm base and 2.9 mm top corner radii; the rim of the cylindrical dish is rounded to 0.4 mm (skipped only if the CAD kernel refuses the fillet). Outer size, stem, cross hole, stabilizers, legend and every rule are unchanged; earlier keycap jobs keep their stored files and reproduction source.
- **Keycap row tilt (sculpt).** A new 윗면 기울기 field (−12 to 12°, 0 by default) tilts the top, dish and legend about the left-right axis through the top centre; positive faces the typist like upper-row keys, negative faces away. The height stays the height at that axis; the cavity stops below the lower edge, and a tilt too steep for the height is refused with the option to reduce it. Requests (“ESC 키캡 윗면 기울기 6도”, “뒤로 4도 기울여”) and edits (“기울기 2도 줄여줘”, “기울기 0도로”) set it. Like an unchosen colour, a flat 0° tilt is omitted from canonical parameters, so earlier keycap jobs, recipes and review hashes keep their exact shape. No specific profile's row angles are claimed.
- **Smooth preview shading.** Each triangle corner is shaded from the averaged normal of neighbouring triangles that bend less than 30°, blended across the triangle, with a soft highlight; curved surfaces (keycap shoulders, cups, rounded tags) no longer look faceted, and sharp edges stay sharp.

## 0.40.0 — 2026-11-22

- **Preview on a printer's plate.** Below the model preview, 출력판에 놓아 보기 places the model on a chosen plate: the 15 Bambu Lab models and the Snapmaker U1. The plate is drawn to scale under the model with a grid, the build-volume corners and, where they exist, the purge-chute exclusion corner (X1/P1) and the region both nozzles reach on two-nozzle models (X2D, H2D, H2D Pro, H2C). A line under the preview says whether the model fits, how much it exceeds the plate in width, depth or height, or that a 90° turn on the plate makes it fit; the plate outline turns red when it does not. The imported-model check uses the same plate for the chosen placement. The choice is remembered in this browser only.
- Plate sizes come from `printable_area`, `printable_height`, `bed_exclude_area` and `extruder_printable_area` of the 0.4 mm machine definitions in Bambu Studio 02.09.01.70 (inheritance resolved), and from Snapmaker's U1 specification page (270 × 270 × 270 mm). `printer_beds.py` records the source of each entry; the view is a visual reference, and the slicer settings used for a real slice remain the authority (brim, supports and purge are not included).
- When the model fits, the line also gives the room left in width, depth and height; a legend explains the dashed two-nozzle region, the red exclusion corner and the size source. The plate fills more of the view, and its name sits at the far corner, away from the zoom tools.
- A printer status read that reports a known Bambu Lab product name fills an empty plate choice with that printer's plate (a chosen plate is never replaced).
- A download button in the preview tools saves the current view as a PNG.

## 0.39.0 — 2026-11-22

- **Klipper printers through Moonraker (read-only).** The printer view has a new Klipper card (Snapmaker U1, Voron, Sovol, Elegoo Neptune 4, Qidi and other Klipper printers): IP, port (default 7125) and an optional API key that is used for one read and never stored or returned. `printer_moonraker.py` sends only four fixed `GET` requests (`/server/info`, `/printer/info`, `/printer/objects/list`, `/printer/objects/query`) to private IP literals and reports each stage separately: unreachable, access rejected (401/403), not Moonraker, Klipper not ready, reporting. The status uses the same print-state vocabulary as Bambu; it lists every reported toolhead with its temperature and marks the active one, and the remaining time is an estimate from elapsed time and progress, labelled as such. Klipper reports no filament types, so material slots, inventory links and sending stay Bambu-only. A changed address or port dims the previous result until it is read again. Reads that got no answer do not count toward the 2-second interval, so a corrected key can be tried at once.
- `scripts/fake_moonraker.py`: a synthetic four-toolhead Moonraker server for demos and tests (labelled synthetic; nothing is printed).
- Glossary: Klipper·Moonraker (36 terms).
- Verified against the synthetic server only. On 2026-11-22 no host on the local network (192.168.0.0/24) had port 7125 open, so a real Snapmaker U1 has not been read yet.

## 0.38.0 — 2026-11-22

First changes from a real printer on the local network (a Bambu Lab X2D, firmware 01.02.00.00, cloud connection mode). Read-only search replies only; no connection, status read, send or print was made.

- **Printer search works while Bambu Studio is open.** Studio binds the announcement port (UDP 2021) without sharing it, so 4초 동안 찾기 returned `listen_unavailable` on any computer running Studio. Discovery now also sends the search request from a private port and receives the printers' direct replies; either receiver is enough, and the result records which were available (`receivers`). Observed: with Studio holding port 2021, the real printer was found in one 4-second search.
- **All 15 Bambu model codes.** The code table follows the `model_id` of the machine definitions shipped with Bambu Studio 02.09.01.70 (adds X2D `N6`, P2S `N7`, A2L `N9`, H3C `N10`, H2D Pro `O1E`, H2S `O1S`, H2C `O1C2`). The real printer reported `N6`, previously shown as an unknown code. The send review's model check uses the same table, so a slice for one of these models is now compared with the printer instead of only warning.
- The reported connection mode is shown as LAN 전용/클라우드 next to the raw value, and the no-printer message names the shared-port case.
- **Printer field probe** (`scripts/printer_field_probe.py`): run on the printer's network with the access code typed at a hidden prompt, it sends only the app's two read requests and saves the raw report's layout (every key, value type and list length) to `qa-output/printer-probe/`. Only allow-listed non-identifying values are kept; serial, IP, access code, network, camera, storage, file and job names are never written, and the file is not saved if the serial or IP would remain. `read_status(keep_raw=True)` exists for this script only; the web API never returns raw reports.

## 0.37.3 — 2026-11-21

- **Browser tests start from empty app data.** `playwright.config.cjs` clears `qa-output/playwright/data` once per run before the test server starts (workers inherit a marker so they never clear it mid-run). Locally the folder had kept every earlier run, 3,028 jobs including interrupted ones from stopped runs, which made the connection-status check fail on one machine only. CI already started from a fresh checkout. No application behaviour changes.

## 0.37.2 — 2026-11-21

- **Model file drop zone:** the 가진 모델 점검 picker is now a labelled drop area. Dragging an STL or 3MF onto it selects the file exactly as the file dialog does (nothing is read until 불러와서 점검); dropping several files asks for one. The area shows the chosen file's name and size, the badge changes to 파일 선택됨 · 점검 전, and the hidden file input stays keyboard-focusable with a visible focus ring. The browser's default "Choose File" control no longer appears.

## 0.37.1 — 2026-11-21

- **Spool colour:** a common colour name (흰색, 빨간색, Blue, …) fills the spool's colour picker with the matching palette colour until the person picks a colour themselves. Previously every new spool was recorded as near-black unless the picker was changed.
- **Deduction feedback:** after 재고에서 빼기 the message states the recorded remaining amount, and warns below the 150 g low-stock mark (or says the spool is used up).
- **Keyboard focus:** choosing a spool for a printer slot keeps focus on that slot's select after the list is redrawn, including while it is briefly disabled during the save.

## 0.37.0 — 2026-11-21

- **Spools in printer slots** (docs/INVENTORY.md). After a printer status read, every reported AMS slot and the external spool gets a “재고 스풀” choice. Choosing a spool records the printer serial and slot on it (`POST /api/spools/{id}/slot`) and sets it to 프린터에 장착.
  - One spool per slot and printer: linking a slot that already holds another spool unlinks that spool. The same slot number on another printer is a different slot.
  - Unlinking (연결 안 함, or 연결 해제 on the inventory card) returns 프린터에 장착 to 개봉. An empty spool cannot be linked.
  - A spool material that differs from the slot's reported material (compared by base material, e.g. PLA vs PETG) is shown as a warning; neither value is changed.
- **Send review:** each chosen slot shows its linked spool and recorded remaining amount, and warns when that amount is below the filament's slicer estimate. It does not block sending.
- **Deduction:** the outcome card preselects the spool linked to the slot the print was sent to from this page.
- Links are stored on the spool record with revisions, validated on read (a damaged link makes the record unreadable and preserved), included in backup/restore and in a new last CSV column 프린터 칸. Records written before this version read as unlinked.
- **Installed-package qualification:** a spool is linked to a printer slot and the link must survive a real restart and a backup restore. Promotion requires this check.

## 0.36.0 — 2026-11-21

- **용어·안내** (docs/GLOSSARY.md). A new view with:
  - a five-step first-run guide (choose, check, settings, slice and send, record), each step opening its view;
  - a glossary of 35 words in five categories (material, model, slicing, printer, file), searchable by Korean or English names, with related words and the view where each word appears.
- **Term help:** eight headings (for example 스풀 추가, Bambu Studio로 출력 준비, 어느 면을 바닥에 둘까요) get a “○○ 뜻” button. It opens a short explanation next to the button, closes with Escape, the close button, a click outside or a larger scroll, and returns focus to the button. “용어 사전에서 보기” opens the glossary at that entry.
- **Welcome:** the model page shows a short welcome with a link to the guide. Closing it is remembered in that browser only; if browser storage is unavailable it simply shows again.
- The glossary is validated on the server (unique ids, known categories and views, related words that exist) and sent with bootstrap. It explains words and how this app uses them; it does not give temperatures or recommended settings.
- **Installed-package qualification:** bootstrap must carry at least 30 linked glossary entries and the five guide steps. Promotion requires this check.

## 0.35.0 — 2026-11-21

- **필라멘트 재고** (docs/INVENTORY.md). Spools record:
  - brand, material, colour, diameter;
  - new-spool filament weight, empty-spool weight and remaining amount;
  - status, location, optional price and notes.

  Each spool is one JSON file with a revision, written atomically, so a stale page gets 409 `inventory_conflict` with the current values instead of overwriting them.
- **Changing the remaining amount:**
  - **Weigh-ins:** subtract the empty-spool weight.
  - **Deductions:** a sliced job's outcome card offers **재고에서 빼기**, prefilled with the slicer's estimate. Each print can be deducted from a spool only once, and the job is recorded in the history.
  - **Status:** a sealed spool becomes opened when filament leaves it, and empty at 0 g.
- **Overview and export:**
  - Totals by material, an approximate remaining value and a low-stock mark below 150 g.
  - Spreadsheet-safe CSV with a BOM and formula-looking cells prefixed with `'`.
  - Unreadable records are preserved and counted, not repaired. That includes a record that is still valid JSON but has lost a required field or holds one of the wrong type.
- **Fix:** a spool edited by hand follows the same weight rules as a weigh-in: 0 g becomes empty and a sealed spool with less than a full spool becomes opened, while a status the person picked is kept. The deduction offer now appears right after the full-settings slicing workflow too, and goes away when a new slice replaces the result it belonged to. Which print was deducted is kept apart from the 200-entry display history, so an old deduction still blocks a second one; records written before that field existed derive it from their history.
- **Fix:** slice results now carry the slicer's estimated time and filament weight. The values are read from the verified output's `slice_info.config`. The slice summary always showed "no information" for both because nothing filled them.
- **Installed-package qualification:** a spool is weighed and deducted by a job on every platform, then checked after a real restart and after a backup restore. Promotion requires these checks. A local macOS run passed 406/406.

## 0.34.0 — 2026-11-21

- **Four-way slice comparison** (docs/SLICE_COMPARE.md). One click slices the current model four times from the supplied settings JSON. Only the process keys listed below change; the machine, filaments, plate and model stay as they are.
  - **지금 설정:** unchanged.
  - **곱게:** layer height = nozzle × 0.3.
  - **빠르게:** layer height = nozzle × 0.7 and 10% infill.
  - **튼튼하게:** +2 walls, +1 top and bottom shell, 40% infill.
- Each variant goes through the normal preparation (print-volume review included) and execution. Only the estimates read from the verified output are kept: minutes, grams, layers and whether supports appear.
  - Temporary slices are removed, and the current slice and its downloads are untouched.
  - The comparison stays on the job.
  - **이 설정 적용** changes only those keys in the settings JSON, so the plan is reviewed and sliced as usual.
- New `POST /api/slice/compare`. Variants are derived and refused before the slicer is reserved, and the request has the same 8 MiB budget as slicing.
- The native qualification adds a fifth stage. The original example is sliced with all four variants on Linux Studio 02.09.01.70 and checked:
  - all four variants slice;
  - layer counts run fine > current > fast;
  - the strong variant uses more filament.
- Locally on macOS Studio 02.09.01.70 with synthetic settings, a 70 × 100 mm pencil cup estimated 247, 392, 176 and 208 minutes for the four variants. These are slicer estimates, not measured prints.

## 0.33.0 — 2026-11-20

- Imported models now reach the printer. **이 방향으로 슬라이스·출력 준비** turns the chosen placement into a job and opens it on the model screen.
  - Template: `imported`. Geometry status: `imported_mesh`.
  - Files: a placed 3MF in the app's own CAD layout, an STL and a manifest.
  - Source: the file name, the original's SHA-256 and the placement with its rotation.
  - The existing steps then apply unchanged: Bambu Studio slicing (config bundle or Studio project) with the print-volume review, printer sending with its checks, outcomes, failure reasons, measurements and history.
- The dimension panel, model edits and the nozzle recheck do not apply to an imported job. The draft is left as it was, and the recheck explains why it is off.
- Two placements of an imported STL were sliced locally with Bambu Studio 02.09.01.70 on synthetic settings.
- New `POST /api/imports/{id}/jobs`. An unknown placement returns 422 and a changed original returns 409; nothing is created in either case.
- Installed-package qualification also turns the imported placement into a job and checks that its 3MF has the layout slicing accepts (local macOS run: 396/396).
- The "easiest way to print" note no longer says the app cannot send prints; it points to **프린터로 보내기**.

## 0.32.0 — 2026-11-20

- **가진 모델 점검** (docs/MODEL_IMPORT.md): open an STL or 3MF downloaded from MakerWorld, Printables or elsewhere.
  - The original is kept byte for byte and its SHA-256 is rechecked on every read. Nothing is repaired or simplified.
  - The app reports triangles, whether the mesh is closed (open and non-manifold edge counts), volume and a material ceiling.
  - Placements are ranked: the six axis directions and up to six largest flat areas are each tried as the bed face, ordered by least area steeper than 45° that is not on the bed, then more bed contact, then lower height.
  - Each placement gets the same bed-contact, stability, overhang and material checks as generated models. Wall thickness is not measured on a mesh.
  - The chosen placement downloads as a new 3MF, only rotated and moved onto the bed.
- 3MF reading follows Bambu Studio-style files: parts in `3D/Objects/*.model` via components, transforms, units and non-printable items. Limits are 32 MiB and 400,000 triangles. The preview samples at most 60,000 triangles, while checks and downloads use all of them.
- New endpoints `POST/GET /api/imports`, `/api/imports/{id}`, `/source` and `/oriented?orientation=N`. A changed original returns 409 `import_integrity`.
- Mesh-only printability checks now share one implementation for generated and imported models. The mesh viewer can run on more than one screen.
- Installed-package qualification imports an overhanging STL on every platform and checks three things: the original's bytes, the "upside down" recommendation, and a closed, overhang-free placed 3MF. Promotion requires this check. A local macOS run passed 393/393.
- Release promotion now re-reads a just-created version tag for up to about 10 seconds when GitHub reads it back as absent. This read-back lag stopped the v0.31.0 promotion until it was re-run. A tag on any other commit still fails at once.

## 0.31.0 — 2026-11-20

- Eighth template: a **round cup** (docs/CUP.md), an open-top cylinder for pen holders, utensil holders and planters.
  - `width` is the outer diameter; `depth` is not used.
  - The new `drain_hole` field cuts a centred hole in the floor: 0 for none, otherwise 3–30 mm.
  - Rules keep the inner diameter at least 10 mm, at least 5 mm of height above the floor, and at least 3 mm of floor around a drain hole.
  - `drain_hole` is a later field, so earlier jobs, recipes and review hashes keep their shape.
- Requests such as "연필꽂이", "화분 지름 12cm", "수저통" and "원형 수납함 지름 60 높이 50" now make a cup.
  - Pen holders (펜꽂이) used to become a rectangular tray; they are now cups.
  - Lids and handles are asked about, not guessed. A depth value asks for the diameter, and a coaster is not mistaken for a cup.
- Edits read "지름" as the cup's diameter and "(배수) 구멍" as the drain hole. A "weak" outcome offers a thicker side wall.
- Two starting projects: **원통 연필꽂이** (책상·서랍 정리) and **작은 화분** under the new purpose **화분·식물**, for 14 projects across 8 purposes.
- Job titles read "원통 수납컵 · 지름 90 × 높이 80 mm · 배수 구멍".
- Installed-package qualification generates a planter on every platform and checks the STEP size, the drain hole, the cavity, the wall and floor, no overhang, and the title. Promotion requires these checks.
  - The round outline is compared in the 3MF within the export's 0.05 mm chord tolerance.
  - A local run on macOS passed 389/389.
- Three cups were sliced locally with Bambu Studio 02.09.01.70 on synthetic settings, all without supports. Watertightness, food safety and physical prints are not verified.

## 0.30.0 — 2026-11-20

- Three new starting projects, so every template has one:
  - **이름 키링** ("MINSU"), under the new purpose **이름·선물**
  - **Esc 키캡** (1u), under the new purpose **키보드**
  - **엔터 키캡** (2.25u, with stabilizer stems), also under **키보드**

  The catalog now has 12 starting projects and 7 purposes. The cards have their own illustrations.
- Name tags and keycaps are not sized by width × depth × height. Their recipes therefore state the outer size (`size_mm`), and both the card and the placement comparison use it:
  - keycaps: `exact`, from the key units
  - name keychain: `upper_bound` (62 × 16 × 4 mm), because the letter width depends on the computer's font. The card says so.

  Tests generate each new recipe and check the CAD against these sizes. The nine earlier recipes and their hashes are unchanged.
- The discovery heading no longer hard-codes "nine" starts.
- CI reuses the Playwright browser and downloaded apt packages through `actions/cache` (v6.1.0, pinned). On 2026-11-20 main CI had been cancelled twice while a slow Ubuntu mirror served the 61 MB CJK font.

## 0.29.1 — 2026-11-19

- Real-browser coverage for **프린터로 보내기**, which until now was only checked as controller state. A new Chromium case, run on both desktop and mobile, generates real CAD and drives the send card through these steps:
  - a review refused for another printer model, which shows both models and gives no confirmation or start
  - a slot choice and a ready review that carries the abrasive-filament warning
  - the bed confirmation gate
  - a changed slot that drops the reviewed token until a fresh review
  - a started print, which sends exactly one start request with the latest token and never shows the access code on the page

  The slice marker and printer answers are labelled synthetic responses, because the browser CI has no Bambu Studio and no printer.
- No application behaviour changed.

## 0.29.0 — 2026-11-19

- The print-send review compares the printer model the file was sliced for (`printer_model_id` in `slice_info.config`) with the product name the printer reports through `get_version`. Each send review gets a token only when nothing blocks it. A file sliced for another known Bambu model is refused before upload, because plate size and start G-code differ and the head can crash. Refusal requires an exact match on the name after an optional "Bambu Lab" prefix (X1 Carbon, X1, X1E, P1P, P1S, A1 mini, A1 or H2D).
- When the file has no model, the code is unknown, the printer reports no name, or the name cannot be placed, the review only warns that it could not compare. The review response and summary show both sides (`printer_model`).
- Fibre-filled filaments (slice filament types ending in `-CF` or `-GF`) on a printer that reports a stainless-steel or brass nozzle get a warning recommending a hardened-steel nozzle. A missing nozzle material also gets a warning to check it. Neither blocks the send.
- The send review reads per-filament nozzle temperatures from the slice's `Metadata/project_settings.config`. It warns when a temperature falls outside the recommended range that the chosen AMS slot reports (`nozzle_temp_min`/`max`). Unknown values are not compared, and the send is never blocked. Reading was checked on two earlier local Bambu Studio 02.09.01.70 slices (200 °C and 220 °C).
- Verified against the synthetic LAN printer, which gains `--product-name`. The product-name format of real printers has not been checked on hardware.

## 0.28.0 — 2026-11-19

- Slicer-setting history in **출력 시도 이력**. Each attempt with a successful slice keeps a bounded set of the settings its verified slice plan recorded: printer, nozzle, plate, layer heights, walls/shells, infill, speeds, filament profile and type, flow ratio, max volumetric speed, and nozzle and bed temperatures. G-code, bed outlines and paths are left out. An attempt is compared with the nearest earlier attempt that has a successful slice, so an unsliced attempt in between is skipped. The comparison lists each setting that differs (`slice_changes: {compared_with, changes}`). An attempt without an earlier slice shows a short summary (material, nozzle, layer height, nozzle temperature) instead.
- Failed slices record no settings. Both Studio-project and manual-bundle slices use the same `expected_settings` keys. Earlier jobs with a recorded slice plan show their settings without migration.
- Verified with fixture and UI-state tests and a Chromium case on desktop and mobile. That case runs the real edit flow and supplies the recorded slice settings, because the browser CI has no Bambu Studio. No physical print is involved.
- The native qualification workflow uses the same apt retry and 60-second stall limit as CI. A PR run had stalled in its runtime-library download until the 15-minute job limit.

## 0.27.0 — 2026-11-19

- Print attempt history: a model made by editing an earlier one (for example through a recovery step's reviewed fix) shows **출력 시도 이력** in the outcome card. It lists the chain of earlier models, oldest first, with what each recorded. That covers the person's outcome and failure reasons, and the printer's own finish/failure report and codes. When neither exists, it says whether the model was sliced or sent. Each entry shows the reviewed parameter changes that made it from the one before. It is built from the stored `model_edit` parent links by the new read-only `GET /api/jobs/{id}/attempts`.
- The walk is newest first and holds at most 12 entries. It stops and says so when a parent record is missing or unreadable (the original file is preserved), when a link repeats, or at the limit. Notes are not repeated, nothing is inferred, and no record changes.
- The history appears only for edited models, refreshes when an outcome is saved or a printer report is linked, and is verified with fixture, UI-state and real Chromium tests (desktop and mobile). No physical print is involved.

## 0.26.0 — 2026-11-19

- A printer's own finish/failure report is linked to the job it was sent from. While a started print is followed, each status read carries the job id. When the printer reports FINISH or FAILED under this app's job name (`printer-agent` + the first 8 characters of the job id) for a job that was started on the same printer, the job keeps a `printer_report`: state, progress, layer, observed time, serial, and the reported `print_error` and HMS codes in Bambu Lab's dash search form. Only one event is recorded per distinct report. The report stays separate from the person's outcome and never selects it. Reports under another job name, or for a job never started on that printer, are not linked. An unknown job id is refused before any network use.
- Recovery for a printer-reported failure: the first step lists the codes as reported, with a link to Bambu Lab's HMS search. It appears even before the person picks reasons. The app does not interpret code meanings. The outcome card shows the kept report as a hint without touching an unsaved outcome draft.
- Verified against the synthetic LAN printer only; no real printer or firmware has been qualified for this.

## 0.25.0 — 2026-11-17

- Seventh template: a Cherry MX-compatible **keycap** (docs/KEYCAP.md). The new `key_units` field (1, 1.25, 1.5, 1.75, 2, 2.25, 2.75, 6.25 or 7u) sets the width (units × 19.05 − 1.05 mm) and the 18 mm depth. Other features: an optional engraved legend of up to six letters (blank keys allowed), a cylindrical dish, a 5.6 mm stem with a 4.0 × 1.17 mm cross plus `fit_clearance`, and stabilizer stems for 2u and wider. The keycap is printed with its open bottom on the bed. The printability review names the bridged inner ceiling and reports the cross size and stem ring as the stem fit.
- Requests such as “ESC 키캡 빨간색으로”, “엔터 키캡”, “스페이스바 키캡” or “"한" 키캡 높이 9mm” choose the keycap. Named keys start at their ANSI size and legend; an explicit “Nu” wins. Edits understand 키 크기, 십자 여유, 윗면 두께, 글자 깊이 and 옆벽. A “too tight” or “too loose” outcome offers a ±0.05 mm cross-clearance edit.
- `key_units` is a later field: earlier jobs, recipes and review hashes keep their shape. The schema minimum letter size is now 3 mm for keycap legends, while a name tag still requires 6 mm.
- Installed-package qualification generates a 2u keycap on every platform. It checks the STEP/3MF sizes, the cross holes and stem rings at the centre and stabilizer positions, and the title; promotion requires these checks.
- Locally, five generated keycaps sliced with Bambu Studio 02.09.01.70 (synthetic settings) without supports. Physical fit on a switch has not been verified.

## 0.24.0 — 2026-11-17

- Caliper measurements with an outcome: the outcome card takes up to three X/Y/Z samples (API: up to five) and a tolerance declared before printing. The stored, user-measured review compares them with the job's CAD size: per-axis mean and maximum deviation, spread between samples, and whether every sample is within the tolerance. It notes when fewer than three samples were measured and when X/Y come out systematically small (suggesting more clearance or the slicer's X-Y compensation). Measurements are refused for “not printed” outcomes and without samples; they are never treated as printer qualification.
- docs/FIELD_QUALIFICATION.md (merged from PR #2 with its 300-case placement oracle test) now reflects the LAN send and print controls and points Gate B measurements to this record.

## 0.23.0 — 2026-11-17

- Keyboard and screen-reader behaviour for the radio groups added in 0.14–0.16 (colour swatches, store material and kind filters): each group is one Tab stop (roving `tabindex`), Arrow keys move and select the choice (wrapping), Home/End jump to the ends, and the focused choice has a visible outline. Store filter chips now expose only `aria-checked` (not `aria-pressed`, which is invalid on `role="radio"`), with the same selected styling.

## 0.22.0 — 2026-11-17

- New-version check: “새 버전 확인” in the storage panel reads the public latest-release record of this repository once, only when pressed, and reports whether a newer release exists (or that the running source is ahead), with links to the release page and the update/verification guide. Nothing about the user or installation is sent; nothing is downloaded or installed; drafts, pre-releases, malformed or oversized answers and foreign links are not trusted. Documented in LOCAL_OPERATION and SECURITY.

## 0.21.0 — 2026-11-17

- Two wall-hook starting projects under a new “벽에 걸기” purpose: 현관 열쇠 후크 (20 × 35 × 50 mm) and 헤드폰 걸이 (30 × 50 × 60 mm), with what to measure and the load/anchor limits. The starter list is now nine (`NINE SMALL STARTS`), and hook cards have their own illustration (back plate with two holes and a J arm).
- The installed-package qualification now generates the wall hook on every platform: CAD, STEP and 3MF sizes (20 × 35 × 50), download receipts, and `wall_hook_prints_without_overhang` (the printability review reports no overhang). Restart, history and restored-download counts include it; promotion requires the hook checks.

## 0.20.0 — 2026-11-17

- New `wall_hook` template ([docs/WALL_HOOK.md](docs/WALL_HOOK.md)), the sixth: a back plate with two screw holes, an arm and an end lip as one solid, printed as modelled (arm on the bed, no supports). Horizontal screw holes are teardrops that close at 45°, so the printability review reports no overhang. Rules keep the lip below the plate, the arm longer than the walls, material beside the holes and room for two holes. Requests such as “헤드폰 걸이 만들어줘”, “가방 걸이 나사 구멍 5mm” and “수건 걸이” choose it with starting sizes per item; a stand for headphones now points to the hook. Edits understand 걸이 길이, 걸이 두께, 끝 턱 and 나사 구멍; the failure recovery suggests a thicker wall for a weak hook. `hole_diameter` and `lip_height` are shared later fields, so earlier templates keep their canonical shape.

## 0.19.0 — 2026-11-17

- After a failed print ([docs/RECOVERY.md](docs/RECOVERY.md)): “출력 실패” now takes up to six reasons (first layer, warping, stringing, too tight, too loose, weak, blurry letters, under-extrusion, mid-print failure), stored with the user-reported outcome. `GET /api/jobs/{id}/recovery` returns general next steps per reason and, where geometry can help, an edit sentence (for example “여유 0.2mm 늘려줘”, “글자 크기 2mm 늘려줘”) that is offered only when the existing edit parser turns it into a valid in-range edit of the current model. “모델 수정 검토” fills the contextual edit and opens its review; nothing changes until the person applies it and regenerates. Reasons are refused for success/not-tested outcomes; older records open unchanged.
- Review fixes for 0.17–0.18: print progress is re-read every five minutes instead of 30 seconds and without the version query (`include_version: false`), with a “지금 다시 읽기” button, because P1/A1 integrations warn against frequent full-state pushes; following ends on any finish/failure/idle report even when the printer does not repeat the job name; a stop no longer waits behind a pending pause/resume (they use a separate lock and the stop button stays enabled); retained unsaved outcome drafts keep their failure reasons; recovery edits always use the rule engine, never an external model; remembered printers are named by the entered host and serial, with the printer-reported product name only as a hint.

## 0.18.0 — 2026-11-17

- Pause, resume and stop a running print from the progress panel. Buttons follow the printer's reported state (pause while running, resume while paused, stop while preparing, running or paused); stop asks for a second confirmation. `POST /api/printers/print/control` builds only these three commands, requires the previously pinned certificate, the printer state in which the command applies and `stop_confirmed` for a stop, then waits up to 15 seconds for the printer to report the new state. Commands sent for the current job are recorded on it without the access code. Verified against the synthetic printer in a real browser; not on a physical printer.

## 0.17.0 — 2026-11-17

- Remember a printer: after a successful status read with “이 브라우저에 프린터 기억하기” ticked, the browser keeps the host, serial, reported product name and certificate fingerprint (never the access code). On the next visit the most recent printer is filled in and its fingerprint stays pinned, so a different device answering at that address is stopped before the code is sent. Saved printers can be chosen or deleted; clearing the pin also clears the remembered one. Storage failures leave the app working.
- Follow a started print: after a send reports `started`, the card re-reads the printer every 30 seconds and shows its reported state, progress, remaining time and layer, stopping on the printer's own finish/failure/idle report for that job, when the printer inputs change, after 12 hours or on request. A reported finish asks the person to check the print and record the outcome; it is not a measured result.

## 0.16.0 — 2026-11-17

- Where to buy ([docs/STORES.md](docs/STORES.md)): the purchase view opens with a dated directory of 28 Korean filament stores whose operation was confirmed on 2026-11-17 (own site, Naver store directory or current Naver Shopping listings), filterable by material, “Bambu 정품”, official store/importer, own brand or multi-brand reseller, and by name (Korean brand aliases such as 뱀부). It includes the official Bambu Lab Korea store and Bambu's Korean dealers found by search. 6 listed stores without current evidence are kept in a separate “운영을 확인하지 못한 곳” group, and 퓨어필라 is excluded (its domain is no longer registered). Prices and stock are never stored; links open the store in a new tab with `noopener noreferrer`; seller claims are labelled as claims. Not advertising.

## 0.15.0 — 2026-11-17

- Send to printer ([docs/PRINT_SEND.md](docs/PRINT_SEND.md)): a job's verified, single-plate sliced 3MF can be uploaded to a Bambu printer over implicit FTPS (990) and started with the MQTT `project_file` command. `POST /api/printers/print/review` reads the printer once (idle/finished state, reported nozzle vs sliced nozzle, filament-to-AMS-slot or external-spool choice) and returns a single-use, 3-minute token bound to the job, file hash, printer and certificate; `POST /api/printers/print/start` needs that token, the access code and an explicit bed-clear confirmation, re-checks the file, certificate and printer state, uploads and size-checks the file, sends the command and waits for the printer's own start report. Stages (ready, uploaded, command sent, printer reported start) are returned separately and recorded on the job without the access code. Requires LAN-only and Developer Mode on current firmware.
- New `printer_send.py` keeps the start command out of the read-only status module; `scripts/fake_bambu_printer.py --ftps-port` adds a synthetic implicit-FTPS upload and start/reject handling. `PPA_PRINTER_FTPS_PORT` exists only for that local synthetic check.
- Model view: a 프린터로 보내기 card appears once the current model has a verified slice, with slot selectors, a review summary, a bed-clear confirmation and the stage results.
- Verified locally end to end against the synthetic printer with a keychain sliced by the installed Studio 02.09.01.70 on macOS; not yet verified on a physical printer.

## 0.14.0 — 2026-11-17

- Model colours ([docs/COLORS.md](docs/COLORS.md)): every template takes an optional filament colour (`color`) and a name tag also takes a letter colour (`accent_color`), from eleven named colours. Requests and edits read Korean and whole-word English colour names (“빨간 글자로 "지우" 키링, 판은 흰색”, “글자를 파랑으로 바꿔줘”); conflicting colours ask, and letter colours on other templates are refused. The parameter panel has a colour group with swatches, copy/paste carries colours, and the preview paints the chosen colours with a legend. Unchosen colours are omitted from canonical parameters, so earlier jobs, recipes and hashes keep their shape.
- A name tag whose letters differ in colour also gets `model-colors.3mf`: the plate (filament 1) and the letters (filament 2), split at the plate top with a volume check, as parts of one object in Bambu Studio's part/filament format. Sliced locally with Studio 02.09.01.70 and two filaments, layers 1–10 used filament 1 and 11–20 filament 2 with one filament change.
- Natural-language edits now also change the name-tag text (“이름을 지우로 바꿔줘”), letter size/height, hole diameter, border and plate thickness, and combine them (“글자를 "Mia"로 바꾸고 글자 크기 15mm”).
- Fix: an edited name tag could not be regenerated (the edit check required width, depth and height, which a name tag does not use), and the browser rejected every text edit because it accepted only numeric operations.

## 0.13.0 — 2026-11-17

- Owner-friendly launch: `printer-agent` opens the app in the default browser once the server answers (only when started from a terminal; `--no-browser` or `PPA_NO_BROWSER=1` turns it off, and CI/services never get a window). Starting it again while it runs prints the running address (and opens it) instead of a bind error. A port held by another program prints a Korean message with the next port; a data folder used by another running copy fails before the server starts with the app's message instead of a traceback.
- README “시작하기” starts with installing the latest release wheel; the stale v0.8.0 numbers are removed.
- The Studio CLI check (`doctor --probe-slicer`, “설치된 슬라이서 확인” and the check before each slice) runs `--help` in a temporary folder. The macOS Studio CLI writes a `result.json` receipt into its working directory even for `--help`, so the check used to leave that file in whatever folder the app was started from. A stray copy committed at the repository root in 0.12.1 is removed (it was never in the wheel) and `/result.json` is ignored.

## 0.12.1 — 2026-11-17

- Fix Studio-project slicing on macOS: the project command now always passes `--outputdir` (the job folder). Without it the macOS Studio CLI wrote the sliced 3MF into its own app bundle (`BambuStudio.app/Contents/Resources`) and the app reported a missing output. Linux behaviour is unchanged (the job folder was already the working directory). The project path now also requires `--outputdir` in the CLI help.
- `scripts/qualify_bambu.py --studio-executable PATH` runs the same four native cases with an already installed Studio of the pinned version (for example on macOS) instead of downloading the Linux AppImage; the bootstrap run keeps Studio program settings in an isolated `--datadir`. Observed on macOS 27 (arm64) with Studio 02.09.01.70: all four cases passed.
- The name keychain card no longer shows “undefined × undefined × undefined mm”; it shows the default text and letter size. The “기본값을 쓴 치수” note uses each template's panel labels (테두리 여백·받침 두께 for the keychain, 등판·앞턱 두께·홈 여유 for the phone stand).

## 0.12.0 — 2026-11-16

- New `name_tag` template (이름 키링): raised text of 1–20 letters (Hangul, Latin, digits, spaces and a few marks) on a rounded plate with a ring-hole tab, always one solid. Width and depth follow the text; height is base plus letter height. Letters use a pinned bold sans system font per platform (Arial Bold on macOS/Windows, DejaVu Sans Bold on Linux, else the Arial-named fallback); the result names the font and says another computer may draw slightly different letters. Invalid letter outlines (some decorative fonts overlap their strokes) fail with a clear reason instead of producing an open mesh. Requests such as “이름이 민수인 키링”, “"Samantha" 키링” and “서연이라고 적힌 키링” set the text; letter size, height, plate thickness, border and hole size are editable and copy/paste as text. Contextual edits set a new text string. Printability estimates the letter stroke at about 10% of the letter height.
- `text` is the first non-numeric parameter (`schemas.TEXT_FIELDS`); like the other later fields it appears only in this template's canonical parameters, so earlier jobs and hashes keep their shape.
- Fix a mirrored model preview: the projection now places the camera on the −Y side (CAD front), so the top view shows +Y up and text reads normally. Symmetric templates hid this before.
- Installed-package qualification creates a name tag on each platform and compares STEP and 3MF sizes with the job's reported size.

## 0.11.0 — 2026-11-16

- Reconnect no longer stays “연결 확인 중” while the saved filament and Studio lists load after a successful bootstrap. A list request cut off by a server restart had kept the reconnect control disabled; this caused the intermittent CI failure in the restart-recovery browser case.
- MakerWorld-style parameter panel: the current template's dimensions are grouped into size, thickness and shape; each field has a one-line explanation, -/+ steppers with a per-field step clamped to the allowed range, and a synced slider. Existing number inputs keep their ids and behaviour.
- Copy and paste settings: “설정 복사” copies the template and dimensions as a small JSON document (falling back to a selected text box when the clipboard is refused); “붙여넣기” validates the format, template, fields, ranges and integer counts and applies through the existing replacement confirmation.

## 0.10.0 — 2026-11-16

- Production-readiness review fixes: laptop/monitor stands are declined and stands for other objects (headphones, cameras) ask instead of becoming phone stands; counts after `x` (“2x3칸”, “6mm x 5개”) are not read as sizes; template words win over everyday item names; “등판 두께” is the wall. Printability reports only thicknesses the solid actually has (no constraint-only “outer wall” for the comb and frame), skips degenerate triangles, and a review failure no longer blocks a valid model. History and the journey no longer call a blocked or failed slice “prepared”; only a prepared project or a successful slice counts. The comparison's model-cost column follows the current model, the previous-model outline compares only the same template and is cleared with storage changes, and only 3MF links mark the preparation step as downloaded. New UI colours meet WCAG AA contrast. SECURITY.md documents the printer LAN boundary.

- Material setup starts with the profile and the printer/material conditions; saving the workspace moves below them. A short guide explains exporting a preset bundle from Bambu Studio (menu names may vary by version). After a printer status read, the setup card offers to fill the printer model and nozzle diameter and to choose an AMS slot's filament identifier, filling empty fields only and asking the user to confirm against the installed hardware.

- Purchase comparison prices the current model: the printability material item carries numeric `grams` (solid-PLA upper bound), the offers view states the current model's grams, and the comparison adds a material-cost upper-bound column per product (shipping-excluded values are labelled) with a note that real usage comes from the slicer. The model card's material line links to the comparison.

- Request parsing for everyday phrases: two-number sizes (“30x20cm”, each number may carry its own unit) are no longer ignored silently; inner sizes are flagged as used for the outside; “케이블 3개” sets the slot count; a stand's bare “두께” is the device thickness; round photo sizes (“10cm 원형”, “지름 50mm”) set the pocket and grow an unspecified frame to fit. Pen holders, business-card holders, earphone trays, photo frames and tablet stands start from announced sizes; monitor and laptop stands are declined because they carry load. Default notes list Korean field names on one line.

- History items carry a display-only `summary` (template's distinguishing dimensions, printability status, slice state) so same-title jobs can be told apart; the list shows those facts, a short outcome note and filters for success, failure and unrecorded results over the loaded pages, stating how many of the loaded records match.
- A healthy connection with nothing to recover collapses to one line; problems keep the full explanation.
- When the printer status view has read a finish or failure report, the result card shows it as a hint for the user's own record and never selects a result.

- Journey bar on the model screen: four steps (dimensions, make and check, print preparation, recorded result) with each step's state and one next action that jumps to the right section. It is sticky on desktop and a 2×2 grid on mobile; it resets when inputs change. A printability warning is shown but no longer blocks the next action once the user moves on. Downloading the 3MF marks preparation as “downloaded”, never as printed.
- “가장 쉬운 출력 방법” guide in the result card: download the 3MF, open it in Bambu Studio, slice and send there, then record the result here. Studio project preparation stays optional.

- New `phone_stand` template: base, front lip and a back plate leaning 50–80° from horizontal, with a slot of device thickness plus clearance. Rule and LLM planning, Korean requests (“휴대폰 거치대”, “각도 70도”, “폰 두께”, “앞턱 높이”), degree-unit contextual edits and a desk starting project. Planning grows an unspecified depth so the back stays over the base and asks for the minimum when the user's depth is too short.
- The three new fields appear in canonical parameters only for the phone stand (`schemas.LATER_FIELDS`), so existing jobs, starting-project recipes and contextual-edit hashes keep their exact eleven-field shape.
- Preview: isometric/front/side/top view presets, orange bounding-box dimension lines (hidden for axes facing the viewer), depth-tested crease edges, camera-relative lighting and optional overhang highlighting. The preview stage no longer overflows its card, so the zoom toolbar is no longer clipped.
- Printability review on every generated model, stored with the job result: thinnest template feature against a stated 0.4 mm nozzle / 0.42 mm line, flat bed contact ratio, height-to-footprint ratio, >45° overhang area, fit clearance (cable comb and frame only) and a solid-PLA material upper bound. Warnings name the parameter to change and offer a jump-to-field action.
- Recheck a saved job for a 0.2/0.4/0.6/0.8 mm nozzle (`POST /api/jobs/{id}/printability`) without changing the stored job; offer the nozzle reported by the printer status view as an explicit one-click choice, and an explicit check for jobs saved before v0.10.
- After regenerating with new dimensions, show the previous model as an optional, labelled dashed outline in the same view.
- Advisory only: generation is never blocked and no slicer or physical result is implied. Installed-package qualification adds one printability check per template.

## 0.9.0 — 2026-11-16

- Add a read-only **printer status** view: discover Bambu printers announcing on the local network (SSDP) and read one printer's reported state over LAN-mode MQTT/TLS with its access code.
- Report connection stages separately (`unreachable`, `tls_failed`, `certificate_changed`, `access_rejected`, `subscribe_rejected`, `no_report`, `protocol_error`, `reporting`) and keep printer-reported print state, progress, layers, temperatures, nozzle, error/HMS codes, AMS slot materials and firmware distinct from measured outcomes. Missing fields stay unknown.
- Publish only two fixed requests (`pushall`, `get_version`); no print, motion, temperature or file command can be constructed. Accept private, link-local and loopback IP literals only, one reader at a time and at most one read per printer every 5 s.
- Show the device certificate fingerprint (issuer not verified) and pin it per host/serial for the page session; a different certificate stops before the access code is sent. Access codes are never stored, logged or returned, including in validation errors.
- Implement the bounded MQTT 3.1.1 subset with the standard library (no new dependency). Fixture tests use a loopback fake TLS broker with test-only certificates; installed-package qualification adds two printer-status checks. Physical printer connection remains separately qualified.

## 0.8.0 — 2026-11-15

- Review the actual generated CAD envelope against recorded printer volume before Studio composition and the application's full-config preparation. Reject height overflow and unresolved placement without staging or native execution.
- Recognize strict rectangular beds and rectangular exclusions; check 0°/90° bounding-box placements without resizing, moving or rotating the original model. Unsupported and diagonal-only possibilities remain reviewable rather than being described as impossible.
- Bind reports to model/settings hashes, rederive before execution, preserve them in history and full workspace backup, and require installed lifecycle evidence before release promotion.
- Show a Korean dimensions comparison and return-to-edit action; distinguish historical comparisons and clear stale reports/downloads when inputs change. Noninteractive toast messages no longer intercept pointer actions.
- Preserve the canonical v0.7 source inspection and revision records while enriching response-only volume summaries. Keep near-boundary dimensions distinct in the comparison table.
- Keep previous prepared downloads readable. Old execution plans need fresh preparation under the new review rules. Actual hardware, toolpath structures and physical printing remain separately qualified.


## 0.5.0 — 2026-11-15

- Edit six supported Studio project filament settings with original values, units, pinned format bounds, explicit difference review and separate application to the current CAD.
- Preserve the original project and every untouched setting; record immutable user-selected revisions with original, review and effective-setting identities. Numeric no-ops preserve the original representation and do not publish empty revisions.
- Reconstruct each effective configuration from its original and recorded proposal at read, preparation and native execution boundaries. Keep original and edited receipts distinct and compare the complete effective configuration after native slicing.
- Preserve exact invalid drafts, ignore obsolete asynchronous responses, require a choice before replacing active edits, and reopen edited history through its recorded revision without reverting silently to original settings.
- Carry original, revision, current CAD and prepared artifacts through actual restart and whole-workspace restoration; freshly prepare in the restored directory without reusing old paths.
- Extend installed-package qualification on all three desktop platforms and retain the three previous native cases with a fourth six-edit case. Actual observed qualification and release publication are recorded separately in `docs/VERIFICATION.md`.

## 0.4.0 — 2026-11-14

- Import a single supported Bambu Studio project, show its recorded printer/nozzle/material/plate/process, and explicitly apply its global settings to the current app-generated CAD.
- Bound and verify the complete source archive, preserve exact settings bytes and original-source receipts, and generate a deterministic derivative with separate source/modifier/model provenance.
- Provide a verified prepared-project download without requiring Studio. Keep preparation, actual native slicing and physical printing separate in the API, job artifacts and UI.
- Add an independently staged direct-project native path, exact runtime/version checks, source/CAD/receipt/argv revalidation and full-setting roundtrip differences alongside core readback.
- Preserve candidate/applied/manual inputs through failed imports, cancellation, stale responses, reconnects and history. Require source revalidation and fresh preparation before replaying a recorded job.
- Extend installed-wheel qualification through project import/preparation/download/history and exact source/prepared backup restoration on each desktop OS; retain the existing native smoke cases and add a separate actual project-source case.
- Route explicit material and purchase requests to the existing workflows in both template and LLM modes without a provider call.

## 0.3.0 — 2026-11-14

- Add offline `backup`, `backup-info` and `restore` commands for complete saved CAD and filament workspaces, including original records, private receipts, exact unfinished drafts and partial files.
- Stream a bounded versioned archive, verify every payload hash and actual ZIP layout, hold the data-directory lease during capture, and publish complete backups/restores without replacing existing files or folders.
- Refuse unknown SQLite schemas and corrupt canonical workspace stores before production startup mutates either store; retain the established preservation/rebuild path for a corrupt derived history index.
- Extend the installed-wheel qualification through live-owner refusal, exact backup/restore byte comparison, rejection of corrupt archives and existing destinations, and restored HTTP operation with verified downloads on all three desktop OS jobs.
- Protect unsaved purchase inputs and active comparisons on page exit. Keep existing pending-form locking and ignore superseded success/error responses using the exact captured input state.
- Add a minimal-permission release workflow that verifies all three successful current-main workflows and promotes their exact qualified wheel and evidence without rebuilding or replacing published versions. Actual publication and platform results are recorded in `docs/VERIFICATION.md`.
- Document Ubuntu system-library preparation, complete-workspace backup limits, new-folder restore and update/rollback procedures; link the guide from the UI storage details.

## 0.2.0 — 2026-11-14

- Hold an exclusive operating-system lease for each running app's data directory; reject a second writer before opening stores or attempting recovery.
- Use a stable per-user data location for new installations, retain recognizable legacy `./data` without moving it, and show the selected absolute path in the UI and diagnostics.
- Reconcile job files into the history index at startup, mark interrupted generation/slicing explicitly, preserve typed generation requests and damaged source records, and never expose partial files as validated downloads.
- Verify artifact sizes and SHA-256 receipts before downloading; serve and bundle the same verified bytes, including sliced output, while retaining a documented legacy-receipt compatibility path.
- Reconnect to a restarted local server without reloading the page or replaying a mutation. Protect unfinished model/slicer/outcome work on page exit and before history/template/reset replacement.
- Page through older history with deterministic cursors, retain the last loaded list on failure and ignore superseded responses.
- Reject occupied CAD/slicer requests before queueing or reserving another job. Clear a previous slice when a new attempt begins, including failed or interrupted preparation.
- Stream optional model-provider responses within a bounded byte budget and total deadline; do not read upstream error bodies or expose credentials.
- Make `doctor` report required dependency/assets/storage failures as structured diagnostics with a nonzero exit code, while keeping unconfigured optional integrations nonblocking.
- Add installed-wheel qualification for Linux, macOS and Windows with actual CAD/STEP/3MF read-back, HTTP/downloads, directory ownership and restart persistence. Workflow definitions are not results; observed runs are recorded separately in `docs/VERIFICATION.md`.

### Earlier additions included in 0.2.0

- Discover six original starting projects by purpose and optional placement-space dimensions, with measurement guidance and explicit horizontal-rotation results.
- Prepare a selected project's editable dimensions without generating CAD automatically; preserve unfinished drafts while browsing and require an explicit choice before replacing them.
- Record server-resolved recipe identity, original parameters and actual customizations in generated jobs, manifests and bundles; reject stale or spoofed source selections before job creation.
- Keep recommendation responses separate from current model state; discard obsolete responses and retain existing work through invalid input, failed requests and reconnects.
- Edit a selected filament profile's supplied applicability and source in a guided form, separately from the current-use setup, without hand-writing an envelope.
- Apply numeric and evidence edits together; preserve raw originals, unknown fields, value representations, inheritance and archive origins through cancel/save/reopen.
- Report selected-target scope/source/validation changes separately from effective settings; invalidate positive claims for changed scope or validation while keeping source-only corrections distinct.
- Import Studio `.bbsflmt`, `.bbscfg` and preset `.zip` archives directly into filament workspaces, reporting excluded printer/process entries and retaining original settings.
- Preserve archive/member byte identity separately from profile settings through editing, save/reopen, baseline comparison and evidence reports.
- Make collection imports atomic: retain pasted profiles and unfinished drafts, skip identical originals, reject conflicting names, and ignore stale import responses.
- Assemble native machine/process/filament JSON files with an explicit plate choice; preserve source objects, manual input, and staged-change invalidation.
- Add an authenticated, explicit installed-slicer probe and `doctor --probe-slicer`, keeping ordinary discovery free of native execution.
- Correct native export filenames, preset metadata/JSON representations and setting-ID expectations; bind plate temperatures and read-back to the selected native plate.
- Require the supported native root machine classification and an exact process compatibility entry; explain unsupported user-machine lineage before launching Studio.
- Revalidate staged configuration and expected values before execution; record the observed Studio version and verified archive SHA-256.
- Bound native project-setting JSON depth, block unreadable input metadata and report malformed output as needing review; reject unsupported zero temperatures on the selected plate while retaining unselected values.
- Save and reopen named filament workspaces with imported originals, exact unfinished drafts, selected target and setup; revision checks prevent cross-tab overwrites.
- Edit common nozzle/flow/volumetric/plate settings while retaining inheritance and value representation; remove individual documents or restore imported originals.
- Compare effective settings with the original chain and invalidate positive validation claims after inherited edits or an unavailable baseline, retaining the source evidence.
- Import related filament JSON files, select and edit a target, and add missing parents without losing the collection.
- Resolve supported explicit single-parent inheritance with exact names, preserved documents, canonical JSON hashes and per-field assignment history.
- Review the result against the supplied setup and download the evidence report; changed inputs invalidate prior results and late responses.
- Report missing parents, duplicates, cycles and unsupported include/variant/nil constructs without inventing settings or claiming a full Studio configuration.

## 0.1.0 — 2026-11-12

Initial open-source development release.

- Local Korean web UI and typed API for three parametric CAD templates.
- Actual STL, STEP, 3MF and reproduction-source exports with geometry checks and manifests.
- Exact-scope filament profile review, calibration-change review and unknown/missing evidence states.
- Bambu Studio discovery and CLI adapter with output validation; native printer integration remains unqualified.
- Optional OpenAI-compatible planner adapter and API-key-free template mode.
- User-entered delivered-price comparison, local job history and separate user-reported outcomes.
- MIT license, contribution/report templates and automated unit, packaging and browser checks.

This release does not provide free-form CAD editing, MakerWorld search/remixing, live shopping data or physical printer control. See docs/STATUS.md for observed validation and the next development priorities.
