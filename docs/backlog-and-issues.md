# Backlog & Known Issues

Running list of ideas, planned work, and known limitations for the
GroupDocs.Viewer MCP server. Grouped by topic. Terse on purpose — each line is
a ticket, not an essay. `[ ]` = open, `[x]` = shipped (kept for context).

**Current surface (26.12.1):** `get_view_info`, `render_page`.

---

## Confirmed defects — external audit, 2026-08-16

Source: black-box test round against `ghcr.io/groupdocs-viewer/viewer-net-mcp:latest`
(26.7.2, licensed), 46 family-wide defects reported and all 46 independently reproduced with
control calls. A later validation round found **zero false positives**.

`S#` = shared core (`GroupDocs.Mcp.Core`) · `M#` = this repo · `P#` = GroupDocs.Viewer library

**Verdict: small, clean surface that does its job** — plus one fake success and the family-wide
`isError` problem, which this server is the clearest place to observe. Viewer is also the **only
product passing all three OS legs** in integration CI.

### Shared core — fixed once in `GroupDocs.Mcp.Core`, lands here on the next bump

- [ ] **S1** Passing `fileName` crashes any tool — **High**. *Proof:*
      `get_view_info {"file":{"fileName":"03_pages_text.pdf"}}` → opaque error; unhandled
      `ArgumentException` at `FileResolver.ResolveAsync` → `GetViewInfoTool.cs:32`. Control with
      `filePath` succeeds (pageCount 3).
- [ ] **S2** Missing files return an opaque error — **High**. Directly contradicts this tool's own
      description: *"returns an error with available files if a name is not found"*. The listing
      (20 files, with sizes) sits in stderr.
- [ ] **S3** `isError` is set on crashes but not on real failures — **Med**. *Measured most clearly
      here:* a password-protected file without a password returns a **success-shaped** result
      carrying `View-info lookup failed for '…': PasswordRequiredException…` with `isError` unset,
      while resolver crashes below **do** set `isError: true`. The flag's semantics are inverted;
      clients must string-match on error prose to detect failure.

Nothing to do in this repo for S1–S3 beyond re-testing after the Core bump.

### MCP wrapper — this repo

- [ ] **M1** Rendering a nonexistent page reports success and writes a 0-byte PNG — **Med**.
      *Proof:* `render_page {"file":{"filePath":"03_pages_text.pdf"},"page":99}` on a **3-page**
      document returned `Page 99 of '03_pages_text.pdf' Saved to: …_page99.png` with an empty image
      block `{"data":"","mimeType":"image/png"}`. Stderr: `Writing file … (0 bytes) … "render_page"
      completed. IsError = False.` The 0-byte file is on disk; the page-1 control is 170,051 bytes.
      *Impact:* an agent tells the user the page was rendered. Nothing anywhere says otherwise.
      *Fix:* validate `page` against `pageCount` — **this server already knows it**, `get_view_info`
      returns it — and return errors-as-text. **P1**
- [ ] **M5** PNG output only — no `format` option — **Low (feature gap)**. `render_page` has no
      `format` parameter, so **HTML rendering — a headline Viewer capability — has no MCP surface
      at all**. *Fix:* add `format: png|jpg|html`, and consider a multi-page variant. **P1** — the
      main reason people reach for Viewer.

### Product library — upstream

None found.

---

## Known issues & limitations

- Password handling works both ways: without a password a structured `PasswordRequiredException`
  message and no crash; with the correct password both info and render succeed.
- `render_page` returns **both** an inline PNG block and a saved artifact with a predictable name
  (`<stem>_page<N>.png`).
- Tool descriptions here are among the strongest in the family — they document exact return
  shapes, failure-text prefixes, and tell clients not to pre-check file existence. Keep that bar
  when adding `format`.

---

## Tools & functionality

- [ ] **M1** validate `page` against `pageCount`. **P1**
- [ ] **M5** `format: png|jpg|html` on `render_page`. **P1**
- [ ] `render_pages` — multi-page render in one call, so an agent can show a whole document
      without N round-trips. **P2**
- [ ] Expose an output `fileName` parameter. **P2**

## Testing & CI

- [ ] Add the two mandatory probes: the **`fileName`-only form**, and a **missing file** asserting
      the promised `Available files:` text. Today's oracle passes on the exact defect. **P1**
- [ ] Regression test for M1: render an out-of-range page, assert an error **and** that no 0-byte
      artifact is written. **P1**
- [ ] Add a `channel: [dnx, docker]` axis — the current matrix is dnx-only. **P1**
- [ ] Per-tool Linux smoke test in image CI. **P1**
- [ ] Not covered today: non-PDF rendering (DOCX/XLSX/PPTX), base64 input. **P2**
- [x] 3-OS matrix fully green — the only product in the family passing Ubuntu, Windows and macOS.

## Documentation & discoverability

- [ ] Document the `page` validation behaviour once M1 lands. **P1**
- [ ] Licensing section covering the metered option once it ships. **P1**
- [ ] Refresh the MCP Registry description when `format` is added. **P1**

## Platform & infra (longer-term)

- [ ] Metered licensing (`GROUPDOCS_METERED_PUBLIC_KEY` / `_PRIVATE_KEY`) via
      `GroupDocs.Mcp.Core`, plus the `get_license_status` tool. **P1**
- [ ] HTTP/SSE transport for shared/team deploys (stdio stays default). **P2**
- [ ] Remote storage (URL / S3) via `GroupDocs.Mcp.Core`. **P2**

---

*Evidence: `TEMP_ThirdPartyAnalysis/viewer.md` (per-product findings),
`ALL-PRODUCTS-REPORT.md` (10-product sweep), `VALIDATION-REPORT.md` (why the green suites miss
these). Conventions: any behaviour change ships with a `changelog/NNN-*.md` entry and a CalVer
bump. Integration tests target the published NuGet via `dnx`, so new-tool tests only pass once the
matching version is live.*
