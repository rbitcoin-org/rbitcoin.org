# Agent notes (rbitcoin.org)

## What this is

Static website for **rbitcoin**. Document root is `public/`. Clone-and-serve; **no build** required for deploy.

The approved design is **Essential**: a narrow reading column, plain typography, generous whitespace, quiet rules, and small useful interactions. Extend the existing design rather than inventing a new visual system for each feature. An explicit user request may change these defaults; update this guidance when a new direction is adopted.

In the standalone `rbitcoin-website` mirror, the site files are at the repository root: omit `public/` from the paths below. The upstream repository owns the reference checker and QR generation script.

## Plain technical language

Write like Brandon Black’s Bitcoin Magazine technical pieces and recent X: an observation or question first, then the mechanism. Short sentences mixed with longer ones. Third person on the site. Honest 0.x. Concrete. The one tagline is “Production Nearly.”

- **OK:** precise domain terms, honest 0.x status, approximate metrics labeled as such, that one tagline
- **Not OK:** inventing benchmarks, burying milestone script-skip, the bare phrase “production ready”, other slogans, mill metaphors, stacked marketing noun phrases
- **Tagline:** “Production Nearly.” It follows the Home opening and appears on About. It is not a claim that 1.0 has shipped. Do not use the bare phrase anywhere else, and do not put the tagline on the Security page.
- **Quote:** Andrew Poelstra, rust-bitcoin summit: “We should talk about serious things, not rbitcoin.” Once, at the end of About, after Open source and before the next-page link. It is a quotation, not a second slogan. Do not put it in the footer, on Home, or on every page. Do not invent a year or a URL, and do not add a heading. The section uses `.chapter-close` for the same 1px rule as the next-page link. Sections otherwise have no rule.
- **0.9 page changes state the new fact only:** the Linux aarch64 download row, the container image, that testnet4 exists, that opening a 0.7, 0.8, or 0.9.0 directory updates its format so a 0.9.0 binary will not reopen it, and the mainnet tone. One sentence. Do not restate the operator manual, a second checksum recipe, ports, image internals, or a link that only repeats the sentence.
- **0.10 page changes follow the same rule:** a 0.7, 0.8, or 0.9 directory updates in place and no 0.9 binary reopens it; an unknown conf key stops startup; testnet5 exists (no seeds yet, so `--connect`); the nightly image tag, which is not a release; the data-safety change on Architecture; Sparrow silent-payment restore; version 3 (TRUC) and anchor packages; the local v1 P2P listener for wallet indexers; the new Esplora dialect routes. Do not put BIP 54 detail, testnet5 ports, or the v1 bind syntax on the pages.
- **0.11 page changes follow the same rule:** a 0.10 directory opens as it is, but a `--prune-seqsigwit` node cannot go back, and the upgrade guide lists the settings that now stop startup; the measured sync of about 7 hours; Waystone on regtest, never mainnet; Lightning backends, with the guide's own caution about mainnet channel funds; Electrum notices for pending payments; Esplora history oldest first and up to 1,000 per page; private broadcast over I2P; `gettxoutsetinfo`. Do not put the activation flag, leaf versions, or key types on the pages.
- **Mainnet:** a consensus split is vanishingly unlikely. Do not tell operators to keep another node in view, and do not treat signet as a gate before mainnet. Signet and regtest remain a place to try a wallet. The most cautious may wait for 1.0 for further hardening and signed release binaries. Do not claim those signed binaries exist on 0.x. The public milestone sentence stays the short one already on the page. Do not expand it. The accurate gate (two header-path lookups; stored minimum chain work is not the gate) lives in the node repo, not in a site essay.

Do **not** inject moralizing, political framing, or hype.

## What rbitcoin is (marketing facts)

Use this for site copy accuracy. Do **not** hardcode a canonical “why it exists” narrative here — that lives on About (`#why`) and is actively edited.

- **bitcoin full node** (full archival; Linux-first)
- **Compact archive**, **no UTXO set** — custom on-disk store, not bitcoin core-style chainstate + blk files
- **Structural transaction index** — written during IBD; sync requires it (do not describe as optional txindex)
- **Rust-native consensus:** rust-bitcoin types; libsecp256k1 for ECDSA/Schnorr; no `libbitcoinconsensus`
- **Custom indexing** matched to bitcoin query patterns — operator-facing only; no store internals (fuse8, `create_fk`, mmap/L0, denserel, allocate-then-publish) on rbitcoin.org
- In-process **Electrum** (including silent payment tweaks) and optional **Esplora**; optional **bitcoin core-class JSON-RPC subset**
- **About `#why`:** third person; motivation and history live on the site — do not invent or hardcode a canonical “why” in this file

## Facts and claims

- Product numbers and CLI examples must track the **node** repo README / OPERATOR (`github.com/rbitcoin-org/rbitcoin` / workspace `rearden-bitcoin`). Label ballpark figures as approximate. The Security page loads the latest green `master` production line coverage, including per-crate counts, from the node repo `badges` branch (`coverage.json`). Do not hardcode a percentage, and do not add a coverage badge image. Other pages describe tests without counters. Verify any new quantitative claim against the node repository first.
- Name the current published tag on **install/download**. Keep the homepage free of a version label or chip. The site fills the **highest GitHub Release semver** (non-draft, non-prerelease, `vMAJOR.MINOR.PATCH`) in the client from the Releases API — do not hardcode a patch, and do not list older tags. Everywhere else prefer “rbitcoin” / **0.x**, not a patch. GitHub Release: Linux musl x86_64 (operator binary), Windows CRT-static, Darwin aarch64 (ad-hoc signed, not notarized). From **0.9**, the Release also ships Linux musl **aarch64** (`rbitcoin-node-aarch64-linux`, `rbitcoin-cli-aarch64-linux`, `SHA256SUMS.linux-musl-aarch64`) and the container image `ghcr.io/rbitcoin-org/rbitcoin` for `linux/amd64` and `linux/arm64`. Image tags are `X.Y.Z` (no leading `v`), `X.Y`, and `latest`. The published **0.8** release is binaries only and has no aarch64 Linux asset and no image. The get-started aarch64 row stays in the HTML; `release.js` hides a `[data-release-platform]` row when that asset is absent. Do not add a second verify recipe for that row. Do not put a `v` prefix on a container tag, and do not mention Docker Hub as an install path. **Nix** (`nix build .#rbitcoin-musl`) is the **reproducible** Linux path. Linux first; Darwin/Windows are snapshots (no IoRing on Windows; Darwin needs `xattr -d com.apple.quarantine` if Gatekeeper kills it).
- Do not invent “faster than bitcoin core” or storage SLAs. Published GiB / IBD hours are **one measured mainnet store / laptop IBD**, labeled as such — not a warranty. The tip moves. State that the default mainnet milestone skips historical scripts only on the anchored header path.
- The default store is a full archive. Optional **`--prune-seqsigwit`** keeps scriptSig and witness for the last **288** blocks and drops the older witness history. It is not Bitcoin Core block-file pruning. **`--sp-tweaks`** can run with that window when the index is enabled before taproot, or later once every height from that origin through the dropped range is sealed or still in the window. A scan that cannot read a height returns an error. Do not say silent payments require the full witness. Linux-first. **Full Electrum wallet serving** (including **silent payment tweaks** and Frigate scan-key subscribe) and optional **Esplora** are wallet-client backends. Esplora HTTP can replace mempool or Blockstream electrs behind a proxy (exact address, scripthash, tx, or block id). Electrum **1.6** package broadcast is in. Optional **BIP158** compact filters (`--block-filter-index`). The address-history index can lag the chain tip; Electrum and Esplora wait on it. Electrum and Esplora are not published over Tor or I2P unless `--electrum-onion`, `--esplora-onion`, `--electrum-i2p`, or `--esplora-i2p` is set. `estimatesmartfee` target 1 and Electrum’s one-block quote follow the two-block price until the mempool is busy. Esplora key `1` stays on the one-block quote. State each of those as one sentence on the page that already owns the topic.
- Do **not** name `--sh-index` or `--sp-tweaks` on Home / Architecture / About. Talk about the capability. Wallet-page and get-started copy-paste may include `--sh-index` because address history needs it. Electrum and Esplora **start without it**; those methods then answer `scripthash index disabled`. Point operators to the operator guide (`OPERATOR.md`, then `docs/operator/`) for the rest of the CLI. Flags are kebab-only (`--signet-challenge`, not `--signetchallenge`).
- **Reproducible builds:** pinned Nix flake + `Cargo.lock` produce **byte-identical** static musl `rbitcoin-node` / `rbitcoin-cli` for a given revision. That is the Linux verification path, not the only way to get a binary. The flake also exports a NixOS `services.rbitcoin` module.
- **Storage (node README, one reference mainnet store):** about **200 GiB** hot (outputs, spends, transaction index) on the 2026-08-13 component split; **762 GiB** with the cold append-only files, counted 2026-11-29 at height 978,065 (inputs and witness about **486 GiB** on that older split, plus fee statistics). The 32 GiB above that August total matches chain growth to height 978,065 (about 72 million more creates, about 34 GiB of transaction data at the August size). Do not attribute that gap to a missing index or to spend deltas; the 2026-11-09 and 2026-11-29 laptop runs both had the scripthash index and silent-payment tweaks, and neither logged block filters or seqsigwit prune. Do not tell operators to reserve extra disk while the wallet history index builds. Still plan a **1 TB-class** disk. **`--datadir-cold`** puts inputs, witness, and fee statistics on a second volume. Enabled block filters and the silent-payment index use that volume too. Do not name on-disk stems on the public pages.
- **IBD:** laptop-class IBD in **under about 30 hours** with **`--milestone 0`** — one measured run, not a warranty. The node repo's `docs/operator/mainnet.md` records one 0.9.99 run on a ThinkPad X1 Carbon Gen 13 (32 GiB RAM) with the default milestone and the scripthash index on: block catch-up to height 978,065 in 7 h 44 min, out of IBD in 8 h 11 min. The 0.11.0 Highlights in the node `CHANGELOG.md` record a later run on the same laptop, with the address index: 7 h 2 min in all, with 4,300 more blocks. The Mainnet section names that one with the hardware, milestone, and index, as one run. Default mainnet `--milestone 966143` skips script and signature checks only when the header path contains block `00000000000000000000748969ec33043c0e52a763c6dd5193861f559f2c72e3` at that height and the block being checked at its own height (Bitcoin Core 32.1 `defaultAssumeValid`). Stored minimum chain work is not that gate. An explicit `--milestone HEIGHT` is height-only. `--milestone 0` checks every script. Signet and testnet4 default to milestone **0**. `--network testnet4` is Bitcoin Core’s testnet4. That is agent context. The public signet note is one sentence that the flag exists from 0.9. Do not put BIP94 or the testnet4 ports on the site. The public pages name **966,143** and the two header-path lookups. Do not paste the hash onto the page.
- **Schema 31** is what **0.10** and **0.11** write on open. Schema **22–30** open and rewrite to **31** with no reindex, including a **0.7** directory (schema **24**), a published **0.8** directory (schema **26**), and **0.9.x** (schema **26** or **27**). No **0.9.x** binary opens **31**. 0.10 and 0.11 share the schema, but 0.10 cannot run a pruned directory 0.11 has opened, or one with an address-index file 0.11 wrote. Below **22**, including occupied **0.6.x** (schema 20), the store **refuses** — wipe the datadir and redo IBD. Do not open a directory this release has updated with an older binary. Do not name `store/meta`, `spent.delta`, or schema numbers on the public pages.
- **0.10 data safety (operator-facing):** each spend is recorded on its own and folded in the background, and the node syncs a block's archive writes before it records the new tip. After a power cut it keeps what a durable record names and downloads the rest again. A torn directory below a committed block still asks for a reindex, and `kill -9` can still drop unflushed pages, so do not claim crash-proof storage. An unknown conf key is a startup error from 0.10.
- **Container:** the public page names `ghcr.io/rbitcoin-org/rbitcoin` for linux/amd64 and linux/arm64, the tag without a leading `v`, and the run command (`--stop-timeout 300`, `-p 8333:8333`, `--listen 0.0.0.0:8333`). One annotation: without `--listen`, the published port accepts nothing. Do not copy uid, `FROM scratch`, or the datadir path onto the page, and do not link the operator container section. Those stay in the node repo. The image begins with 0.9. The master tip is also pushed nightly as `nightly` and `nightly-YYYYMMDD`; the page names `nightly` once and says it is not a release. Do not mention Docker Hub.
- Consensus stack: **rust-bitcoin** + **libsecp256k1**. No `libbitcoinconsensus`.
- **JSON-RPC** is an optional bitcoin core-class **subset** (`--rpc-listen` TCP Bearer `{datadir}/rpc.token`, `--rpc` unix socket, or opt-in `--rpc-cookie-file` for a Core cookie the node does not create). No `--rpcuser`. Includes a **block template selector** (`getblocktemplate` / `getmininginfo`) and an optional **Stratum v2** template provider (`--sv2-tp-listen`) — not a stratum/pool stack, no wallet. `gettxoutsetinfo` counts the unspent coins from the archive; `scantxoutset` is not implemented.
- **Tests (operator-facing):** production LCOV **≥92%** PR gate (`LH*100 >= LF*92`). Hornet rules + continuous differential fuzz remain. Do not hardcode a coverage percentage on the pages. Esplora `?asof=` matches a trailing Electrum `asof:<blockhash>` on any negotiated protocol. Do not say the client must negotiate `1.4.2-asof`.
- Packed **mempool persist** (restart does not rewrite the whole mempool body) is operator-facing; do not put store internals on the site.
- Marketing pages stay **operator-facing**. Do not put store internals on rbitcoin.org; those belong in the node repo.
- Preserve the approved navigation: Home leads with **Get started** and **Architecture**. **Donate** stays in the footer and points to the local About section. Do not add donation banners, header CTAs, or change donation placement as an incidental design cleanup.

The version-specific figures and flags above are reference context, not a promise that they remain current. Recheck the published release and its documentation before changing installation instructions or product claims.

## Design rules

### Layout and typography

- `public/assets/site.css` owns shared styles and tokens. Reuse existing classes and edit the owning rule; avoid page-specific overrides and accumulating duplicate declarations at the end of the file.
- Keep a single centered reading column. Home uses `.essential` (566px maximum outer width with 24px desktop side padding). Reading pages use `.chapter-grid` (614px outer width with 48px side padding), giving both a 518px desktop text measure. The Esplora API page (`body.api-page`) is the exception: 1040px, so route tables fit.
- Keep the existing responsive rules: 700px for Home adjustments, 650px for reading layouts and 27px gutters, and 420px for stacked download rows and diagrams. A new breakpoint needs a content-driven reason, not a screenshot's exact viewport size.
- Use Arial/Helvetica/system sans-serif for prose and the existing system monospace stack for code and small utility text. Keep body typography unchanged. The brand name alone uses the self-hosted Host Grotesk Medium (500) font; retain its OFL license.
- Preserve the hierarchy: a compact wordmark, modest page title, short introduction, then clearly separated sections. Reading-page titles are 30px on desktop and 28px on narrow screens; body copy is 17px/16px. Match neighboring components instead of increasing weight or size to create emphasis.
- Maintain whitespace and thin horizontal rules. Avoid cards around prose, gradients, shadows, decorative backgrounds, badges, oversized headings, and animated entrances unless explicitly requested.
- Keep related controls aligned, allow labels to wrap naturally, and prevent page-wide horizontal scrolling. Long commands scroll within their code block; addresses wrap without changing their characters.

### Color, identity, and theme

- Use CSS variables for page colors: `--paper`, `--ink`, `--muted`, `--line`, and `--rule`. The existing stylesheet is the source of truth.
- Light mode uses white paper, `#202020` text, and `#686868` secondary text. Dark mode uses `#171818` paper, `#e9e8e4` text, and `#aaa9a4` secondary text. Keep orange restrained to the supplied identity and meaningful diagram accents.
- Use the original upstream light/dark marks (`assets/img/logo.svg` and `logo-on-dark.svg`) to the right of live “rbitcoin” text in Host Grotesk Medium. Keep the original favicon. The brand text is 44px on Home and 31px on reading pages, with 52px/38px marks. Preserve the source SVG proportions and colors; do not restore the orange-square wordmark without an explicit request.
- `theme.js` follows system appearance until an explicit choice, remembers that choice, and keeps it consistent across pages. The footer control stays a native button styled like the Source link, with the existing `Dark ☾` / `Light ☀` labels. Do not restore a three-way theme selector or a header switch.
- Keep both themes readable, including focus states, diagrams, and code. QR images remain black on white with their quiet zones intact in both themes. Printing uses the light palette.

### Writing and page structure

- Prefer short, direct headings such as “Run rbitcoin.” and “Security and validation.” Explain mechanisms in simple language. Home and About carry the one tagline. The Poelstra quotation at the end of About is not a slogan; leave it there and do not repeat it. Do not add other slogans, clever metaphors, promotional claims, or repeated cautionary introductions.
- Preserve the approved Home opening unless asked to revise it: “Bitcoin full node in Rust.” followed by “Compact archive instead of UTXO set. Validate the chain and serve wallets from the same process.” The next line is the tagline, “Production Nearly.”
- Keep each page focused: Home explains the difference and points onward; Get started takes an operator through download, verification, the container image, an optional signet check, and mainnet; Architecture explains the store; Wallet backends covers client connections; Security covers reporting, tests, and validation defaults; About starts with “Why another node?” and covers people, contact, and support. Esplora API is the rendered OpenAPI reference for the HTTP routes (`scripts/render-esplora-openapi.py` refreshes it from the node repo `docs/esplora-openapi.yaml`). Do not stamp a fake `v0.9.0` on that page; the generator names the node tree’s version.
- Link to operator documentation when the visitor still has a task to finish. A fact that is new in 0.9 is one sentence on the page. Do not attach the manual, a second recipe, or a link that only restates that sentence. Do not copy all of the old site's material into the new page or repeat technical explanations across pages.
- Do not reintroduce “Sources & revision”, reviewed-date banners, “not an independent audit” copy, or standalone “Source:” paragraphs. Keep research evidence in the PR description. Useful documentation links and real operating limitations still belong in the relevant prose.
- Every page footer credit is exactly **“by rbitcoin contributors”**, without a link. About’s “How it was built” still names Brandon Black. Contact addresses and donation destinations stay as published.

### Components and interactions

- Reuse `.chapter-nav`, `.chapter-contents`, `.chapter-next`, and `.site-colophon`. Keep the current page marked with `aria-current="page"`. Shared navigation and footer edits must be consistent across every reading page. The unnumbered **Esplora API** item follows About.
- Links look like links. Keep underlines and the small existing SVG arrows. For Source, underline its text span only, not the whitespace or external-link icon.
- Use `.download-files` for platform downloads: platform/architecture on the left, Node / CLI / Checksums on the right, separated by quiet rules. Stack the row on narrow screens instead of reverting to a heavy bulleted list.
- Use `.command-block` for shell examples: caption, Copy control, and selectable `<pre><code>` content with a thin left rule. Copy the original command text without prompts, visual line numbers, or injected labels. Preserve the accessible status and manual-copy error fallback.
- Use the existing archive comparison for the storage explanation. Keep its two states, two aligned rows, restrained accent, and one short caption. Avoid extra legends, microcopy, autoplay, or a text-heavy flowchart.
- Donation methods keep their current names, addresses, order, copy, and location unless specifically requested otherwise. Place the plain **Copy** and **Show QR** buttons together in `.donation-actions`; no disclosure triangle. Show the QR below the address and change the toggle to **Hide QR** while expanded.
- Each QR toggle controls only its own image, with `aria-controls` and `aria-expanded`. QR payloads must exactly match the displayed address. When an address is explicitly changed, regenerate the image with `scripts/generate-donation-qr.py` and decode it to verify the result; do not substitute payment destinations or use a hosted QR service.
- Prefer native links, buttons, and semantic HTML. Keep visible keyboard focus, meaningful accessible names, adequate hit areas, the skip link, and reduced-motion/print behavior. Do not make ordinary content depend on JavaScript. Without JavaScript, addresses and QR images remain available and nonfunctional controls stay hidden.

### Releases and production metadata

- `assets/release.js` resolves the highest stable release and uses one tag for download assets, documentation links, and the Nix example. A `[data-release-platform]` row is hidden when its named asset is missing, so the Linux aarch64 links do not 404 against a release that lacks them. Without JavaScript those links stay visible and can 404 until 0.9 is the highest release. Preserve working fallbacks when the API fails. Updating a release label is not a substitute for reviewing the commands and claims against that release.
- Keep the favicon, manifest, canonical URL, and Open Graph metadata consistent. Add new public pages to the sitemap and shared navigation where appropriate. Production pages must not inherit preview-only `noindex` settings.
- Internal routes and donation links stay local to this site. Do not send visitors to the previous website for functionality now provided here. Canonical URLs and external node documentation links are intentional exceptions.

## Editing workflow and checks

1. Read the relevant HTML, shared styles, and behavior script before editing. Inspect a neighboring component and reuse its pattern. Keep experiments out of production pages until selected.
2. Change only what the task requires. Preserve unrelated working changes and current routes/anchors unless their removal is explicitly requested. Do not add dependencies, frameworks, analytics, or a build pipeline for a small static interaction.
3. Format edited HTML, CSS, and JavaScript with the root `.prettierrc`. Do not copy browser annotation attributes into source.
4. For site changes in the upstream checkout, run `python3 scripts/check-site.py`, `node --check` on changed JavaScript, and `git diff --check`. There is no TypeScript or build step to invent. For documentation-only changes, check the diff and referenced paths/commands; UI tests are unnecessary.
5. For visual or interactive changes, inspect the affected page at a desktop and narrow mobile width, in both themes. Exercise the changed control with keyboard and pointer, check its fallback, and check for overflow. Recheck print or no-JavaScript behavior when the change touches it. Scale verification to the change and honor explicit testing exclusions.
6. Record what changed, what was verified, and any remaining limits in the commit/PR. Do not claim a browser, wallet scan, node install, deployment, or live-site check that was not performed. Keep optional authoring tools optional: the committed site must still serve without them.

## Contact (fixed)

| Purpose | Channel |
|---------|---------|
| General | freedom@reardencode.com |
| X | https://x.com/reardencode |
| Security | security@reardencode.com |
| Source | https://github.com/rbitcoin-org/rbitcoin |

Do not invent Discord/Telegram or other socials.

## Deploy invariant

`public/` must remain servable as committed. Do not introduce a required build, Node runtime on the server, or server-side templates.

## Site structure

Duplicate shared chrome (header/footer) across pages carefully. When changing nav/footer, update **every** page under `public/`.

Internal `href`/`src` must be **relative** (and name `index.html` for pages) so the tree works from `file://` and from a non-root URL. Do not use site-root paths like `/architecture/`. Canonical and Open Graph URLs stay `https://rbitcoin.org/...`.

## Commits

Small, logical commits with complete-sentence messages. This tree is public.
