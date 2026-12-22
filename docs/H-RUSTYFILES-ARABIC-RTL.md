# H-RustyFiles: Arabic Locale & RTL Status

This document tracks what Arabic translation and right-to-left (RTL) layout support already exists in H-RustyFiles (inherited from upstream `rustyfiles` and `rf-gpui`), what was improved in this edition, and what still needs visual verification and follow-up work on Windows.

## What already exists (upstream)

- **`crates/rf-i18n/src/lib.rs`**:
  - `Lang::is_rtl()` identifies right-to-left languages: `"ar"` (العربية), `"he-IL"` (עברית), and `"fa-IR"` (فارسی).
  - `Lang::all()` exposes Arabic in Settings as an opt-in language (labeled `العربية (beta)`).
  - `match_tag("ar-*")` intentionally resolves `System` to English until RTL layout mirroring is visually signed off on Windows.
- **`crates/rf-app/src/i18n.rs`**:
  - Calls `gpui_kit::set_layout_rtl(lang.resolve().is_rtl())` whenever the language changes (including at startup and in Settings).
  - When enabled, `rf-gpui` mirrors flex row layout across application windows so the sidebar, content area, dual panes, and preview pane flow right-to-left.
  - Dock islands opt out via `window.keep_left_to_right(true)`.
- **`crates/rf-app/src/rtl.rs`**:
  - Bidirectional display isolation (`display_text`) for RTL file/folder names.
  - Rename-box isolate handling (`edit_text`, `strip_edit_marks`, `keep_edit_isolate`) so mixed Arabic/Latin extensions do not jump when pressing F2.
  - Visual-order caret movement and selection rendering (`handle_key_down`, `selection`, `selection_spans`).
  - Drive capacity formatting (`capacity_line`) that keeps size/unit pairs intact in Arabic.

## What was improved in this round

### 1. Arabic locale audit (`crates/rf-app/locales/ar.json`)
- Fixed mistranslated/corrupted UI labels while preserving every hash key and `{placeholder}` (verified with `python3 scripts/i18n_check.py ar`):
  - Untranslated English: `Adaptive layout` (`f32d6df6`) → `تخطيط متكيّف`.
  - Typos & grammar: `فك الظغط هنا` → `فك الضغط هنا`, `إعكس التحديد` → `عكس التحديد`, `جاري التحميل…` → `جارٍ التحميل…`, `ترتيب المجلدات أولا` → `ترتيب المجلدات أولًا`, gender agreement in `a3fafd5d` (`لا يحتوي محرك الأقراص هذا على سلة محذوفات`).
  - Wrong literal machine translations:
    - `Home` (`48cc5342`): `منزل` → `الرئيسية`.
    - `Mount` (`8f85e23e`): `تحميل` → `تركيب`.
    - `Group by` (`cef0594f`): `تجميع وَفْقاً لـِ` → `تجميع حسب`.
    - `Flatten folder` (`6c546d93`): `مجلد مسطح` → `تسطيح المجلد`.
    - `Cancel` (`3dc6a0d8`): `إلغاء الأمر` → `إلغاء`.
    - `Copy link` / `Link copied`: `الارتباط` → `الرابط`.
    - `Open in Terminal` (`72c3cd33`): unified with `5728a093` as `فتح في الطرفية`.
    - `Always switch to a folder opened in a new tab` (`3d6d5e88`): corrected mangled wording.
    - Windows **shell** mistranslations (`صدفة` / `قشرة` = seashell/peel) → `واجهة النظام` / `واجهة Windows` / `وضع الواجهة`.
    - **Dock** mistranslations (`رصيف` = sidewalk, `الدوك`) → `Dock`.
  - Tab closing directions: both `Close tabs to the left` (`04ada9f2`) and `Close tabs to the right` (`daca8d7f`) previously said "to the left" (and one missed hamza). Updated to `إغلاق علامات التبويب السابقة` and `إغلاق علامات التبويب التالية` so they remain accurate in both LTR and RTL.
  - Removed stray `\u200f\u200f` marks and embedded shortcut hints from short button labels (`Back` → `رجوع`, `Forward` → `للأمام`, `Attributes` → `السمات`, `Duplicate tab` → `تكرار علامة التبويب`, `Remove` → `إزالة`, `Arguments` → `الوسيطات`, `Sync status` → `حالة المزامنة`).
  - Unified `سلة المهملات` → `سلة المحذوفات` across the file to match standard Windows Arabic terminology.
  - Updated user-facing display mentions of `rustyfiles` to `H-RustyFiles` while keeping technical identifiers (`rustyfiles.exe`, `rustyfiles_dialog.dll`, `rustyfiles.log`, `RUSTYFILES_DESKTOP_DIR`, `scripts\install.ps1`, CLI commands like `rustyfiles --state` and `rustyfiles --snip`, and upstream URLs) untouched.

### 2. RTL directional fixes in `crates/rf-app`
Verified against the pinned `rf-gpui` source (`FORK.md`, `crates/gpui/src/taffy.rs` `mirrors()`):
`rf-gpui` mirrors every child's X position inside its parent and flips left/right text alignment, **except** it does *not* mirror:
- absolutely positioned elements that specify an explicit `left` or `right` inset (`mirrors()` returns `false`),
- physical border sides (`border_r_1()` / `border_l_1()`),
- screen coordinates in `DragMoveEvent`,
- directional Lucide SVG icon glyphs.

Fixes applied in this round:
- **Resize handle placement & drag math** (`crates/rf-app/src/workspace.rs`):
  - `resize_handle()`: flips `.left(px(-3.))`/`.right_0()` to `.right(px(-3.))`/`.left_0()` in RTL so handles stay on the inner pane dividers.
  - `split-resize` handle & `split_share`: uses `.right(relative(split)).mr(px(-3.))` and measures from `e.bounds.right() - e.event.position.x` in RTL.
  - Sidebar, preview pane, and vertical-tabs `on_drag_move`: flips drag distance measurement when `crate::i18n::active().is_rtl()`.
- **Sidebar divider border** (`crates/rf-app/src/workspace.rs`):
  - `sidebar-slot`: uses `.border_l_1()` instead of `.border_r_1()` in RTL so the divider stays between the sidebar and the file list (not along the outer window edge).
- **Directional navigation & disclosure icons**:
  - `crates/rf-app/src/workspace.rs`: toolbar Back/Forward arrows, dual-pane Back arrow, breadcrumb chevron, sidebar library chevron, and folded sidebar section chevron.
  - `crates/rf-app/src/sidebar_tree.rs`: collapsed folder-tree chevron.
  - `crates/rf-app/src/settings_view.rs`: Settings search result chevron, related-link chevron, sub-page card chevron, and category back chevron.

## What remains (needs live Windows build & visual QA)

`rf-app` requires Windows APIs (and Linux Wayland/X11 system headers not installed here) and cannot be visually inspected in this Linux environment. The following items should be verified on Windows with `RUSTYFILES_MULTI_INSTANCE=1` and Arabic enabled:

1. **Remaining physical borders / margins / paddings**: audit other `.border_r_1()`, `.border_l_1()`, `.ml_*`, `.mr_*`, `.pl_*`, `.pr_*`, and `.absolute()` elements with explicit `left`/`right` insets across `workspace.rs`, `folder_view.rs`, `sidebar_tree.rs`, `settings_view.rs`, and `ctx_menu.rs`.
2. **Text alignment & table headers**: verify Details view columns, numeric size/date alignment, Settings numeric slider labels (`text_right()`), context menus, and modal dialogs under `rf-gpui`'s automatic text-align mirroring (`elements/text.rs:913`).
3. **Additional directional icons & animations**: review `settings_view.rs` descriptive icons (`PanelLeft`/`PanelRight`/`ArrowLeft`/`ArrowRight`), `ctx_menu.rs` submenu chevrons, `nav_anim.rs` slide directions, and `look/viewers/` viewer toolbars.
4. **Full Arabic locale proofreading**: ~3,500 strings exist in `ar.json`; this round fixed high-visibility terminology, typos, inconsistencies, and literal MT errors. A native-speaker pass over remaining Settings/Dock/HyperDownload descriptions is still recommended.
5. **Default language for Arabic Windows (`match_tag`)**: keep `match_tag("ar-*")` returning `Lang::En` in `crates/rf-i18n/src/lib.rs` until items 1–3 pass visual QA on Windows. Once verified, flip `match_tag` and remove the `(beta)` suffix in Settings.
6. **DirectLook / Open-Save dialog (`rf-dialog`) / Context menus**: verify RTL rendering and caret navigation in every secondary window.
7. **Arabic UI typography**: verify fallback font selection and line height on Windows 10/11 (Segoe UI / Tahoma) for long Arabic labels and mixed Arabic+English paths.
