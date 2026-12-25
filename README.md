# RowLeafBerth

[配布ZIPをダウンロード](./RowLeafBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


A local exact pagination planner and editable Calc worksheet generator for short production checklists, asset reviews and storyboard tables. It keeps a fixed paper scale, repeated header rows, protected contiguous row blocks, and required page boundaries while minimizing page count and revision churn.

## Difference and scope

Calc already supports repeat rows, manual row breaks, page break preview and print scaling. RowLeafBerth does not replace those tools or claim that manual page breaking is new. It preflights a bounded manifest of explicit physical row heights, forbidden and required boundaries, prior breaks and editing costs, finds the exact best permitted partition, writes row styles and manual breaks to an ODS, and checks what installed LibreOffice actually prints. Unlike Sheet Patch (duplex PDF page-pair reprinting), PageTreeBerth (inherited PDF page attributes), and MasterBackdropBerth (presentation master consolidation), this work plans editable spreadsheet row pagination before PDF output.

The tool creates a new one-sheet ODS from a declared three-column manifest, rather than editing arbitrary workbooks. It does not interpret or execute spreadsheet formulas. It does not infer protected rows; declare the boundary contract yourself.

## Quick start

Python 3.10+ is enough for planning and generating the ODS. Native verification uses installed LibreOffice Calc headless, DejaVu Sans, and PyMuPDF. The tested version is Linux LibreOfficeDev 26.8.0.0.alpha0. No service, credentials, network or paid dependency.

    python3 rowleaf.py examples/models/Storyboard.json my-plan.json
    python3 native.py run examples/models/Storyboard.json my-review

Both output paths must be new. Open my-review/Storyboard/receipt.json. If status is NATIVE_APPROVED, the folder includes prior.ods and target.ods (with their PDFs), native resaved.ods and its PDF. Open target.ods in local Calc. View the page break preview and PDF before physical printing. prior.ods includes the old manual break set and may violate your new constraints; it is comparison material, not the recommended output. Open examples/results/Storyboard for the included ready-to-use synthetic example.

The Storyboard model starts with old cuts after body rows 4, 8, 12, 16. The exact result uses cuts 5, 9, 12, yielding four instead of five printed pages in actual Calc, with no forbidden split and the required row-9 break honored. Repeated headers remain 100% physical scale. The original old cuts 4, 8, 16 each split protected blocks and missed required cut 9. The strict native PDF gate rejects this deliberately wrong prior pagination as a candidate.

HOLD_NO_PARTITION means the guarded page body cannot contain a legal contiguous partition. HOLD_BUDGET means a feasible exact minimum exceeds the requested page limit. HOLD_NATIVE means native app evidence did not match. Never use unapproved candidate outputs. Temporary generated materials sit in a hidden .native-work directory of the review, not the approved case folders; only a verified NATIVE_APPROVED receipt indicates a usable candidate.

## Input fields (strict JSON, tenths of millimetres)

- title: safe ASCII identifier. paper_tenths: [width,height], each 900–4000 (90–400 mm). margins_tenths: [left,top,right,bottom], each 60–500. guard_tenths: 10–80, deducted from body height and required as extra horizontal margin. Extra slack is intentional to avoid rounding-triggered overflow.
- columns_tenths: three widths, each 200–1800, with total + guard inside the declared usable width. Fixed 10pt DejaVu Sans, single-line text, one header font in bold.
- header: 1–3 repeated rows. rows: 1–40 body rows. Each row has cells: three nonempty printable ASCII strings; first is a unique safe row ID. Strings are conservatively limited to 40 tenths-mm per character + 35 tenths-mm allowance inside the column; no leading/trailing spaces. height: 65–500 tenths-mm; fill: lowercase #rrggbb. Text is plain string, no formulas or mixed formatting. Select light fills with readable contrast.
- required_after, forbidden_after, prior_after: lists of unique interior body boundary indices (1 through n-1, counting body rows only). A boundary after row i may be required, forbidden, or unconstrained. Required and forbidden cannot overlap. Prior boundaries record the existing manual-break set (which need not be valid under the new contract).
- add_cost, drop_cost: one nonnegative integer 0–1000 per interior boundary, in row order. Adding a new cut charges add_cost; deleting an old cut charges drop_cost. max_pages: 1–40.

The body capacity is page height minus top/bottom margins, the SUM of all repeat-header heights on every page, and guard. A page is a nonempty sequence of adjacent body rows whose summed heights fit. It can end at a boundary unless forbidden, and must not jump over a required boundary. The exact objective is lexicographic: (1) minimum pages, (2) minimum weighted symmetric difference from prior cuts, (3) minimum sum of squared unused guarded body height (a balance preference), (4) lexicographically earliest end indices. A suffix dynamic program exhausts legal contiguous intervals; no greedy optimality claim. The guard is a conservative model restriction, so a layout that might just fit natively inside the unguarded frame may be held. Optimization does not shrink text, change row heights, remove rows or rearrange them.

## Verification

Independent mask enumeration without using production feasibility/partition predicates: 672 cases (32 fixtures, 640 random), 647,880 cut subsets, 11,452 feasible subsets, 45 no-partition and 118 budget holds; 12 malformed manifests rejected. See examples/oracle.json.

Native proofs check actual old and optimized printed page membership, repeat-header text, all body cell strings, DejaVu Sans regular/bold 10pt, text color, cell positions and interior fills in actual Calc-exported PDFs. Source and Calc-resaved ODF packages are inspected for declared print range, repeated header count, fixed row heights, column dimensions, paper/margins, manual break indices, 100% scale, disabled page header/footer. The target PDF is exported again after native resave, and the full rendered RGB pixel digest and verified page/row/text receipts are compared. Exact vector fill-band rectangles are also checked against the declared physical row spans. No exact binary equality is claimed for regenerated native ODS/PDF metadata; all archived bytes have pinned hashes and are reopened independently.

The archived suite selects 12 representative native cases in examples/native-suite.txt; other feasible fixture plans are explicitly PLAN_ONLY, not native approvals. Every manifest is exercised by the independent oracle. Native results: 12 approvals, 12 PLAN_ONLY, 3 no-partition HOLDs and 5 budget HOLDs, zero native HOLDs. Over the 12 tested cases the old page total was 33, optimized constrained total 34 (required breaks sometimes increase the number of pages; no universal reduction claimed). All target 34 pages / 549 cell text and background probes / 151 vector fill bands were verified. 11,011,250 RGB positions matched after native resave/reopen. Maximum text position error 0.178551 pt, vector band boundary error 0.170784 pt, re-saved row height drift 0.0112 mm. Seven old PDFs violating hard constraints were rejected as target candidates. Detailed totals and conservative HOLD reasons: examples/results/summary.json. The PDF position witness allows up to 0.7 pt (about 0.25 mm) after native rounding; native ODF dimensions permit at most 0.03 mm serialization error. The guard is at least 1 mm. These are software verification tolerances, not a physical printer guarantee.

    python3 tests/oracle.py examples/models
    python3 native.py batch examples/models my-batch --suite examples/native-suite.txt
    python3 native.py verify-archive examples/models examples/results
    bash tests/verify_release.sh /absolute/new/output/folder

The native batch runs multiple local isolated profiles to accelerate the synthetic tests; it may take minutes on slower machines. The archive/replay verifies all deterministic plans and original ODS bytes, checks every archived native PDF receipt and ODS structure, reopens each archived resaved target in actual Calc, and repeats the single-input entry point. If interrupted before completion, resume only the same tool-generated working output: python3 native.py resume my-batch.

## Limits

Linux offscreen Calc/PDF proof only; no GUI or physical printer, Windows/macOS, different fonts/LO versions or actual customer spreadsheets tested. Three text columns, fixed declared row heights, repeated leading headers, one print range, no horizontal pagination, no formulas, merged cells, comments, images, hidden rows, other data types, scaling, styles, conditional formatting, automatic row-height calculations or arbitrary existing workbook conversion. Actual row positions can change if the edited sheet diverges from the manifest; rerun after edits. No claims of general document equivalence, market demand, or patentability. Original code and synthetic content are MIT; LibreOffice and PyMuPDF are separately installed external software.

See README.ja.md, SOURCES.md, LICENSE and overview.pdf.
