# Maijunxian (Mark) Wang — Personal Website

Academic homepage for Maijunxian (Mark) Wang, undergraduate researcher in Cognitive
Science at UC Berkeley. The English and Chinese pages are built by GitHub Pages from
a shared Jekyll layout.

**Live:** https://mjxwang.github.io/Maijunxian-Wang-s-Personal-Website-1-/

## Contents

| File | Purpose |
|------|---------|
| `index.html` | English route and preserved legacy single-page source |
| `zh/index.html` | Chinese route |
| `_layouts/home.html` | Shared page structure and publication content |
| `assets/site.css` | Responsive layout, themes, publication cards, and accessibility styles |
| `assets/site.js` | Theme preference, email copy, lazy video loading, author expansion, and image lightbox |
| `Maijunxian_Wang.jpg` | Profile photo |
| `Maijunxian_Wang_CV.pdf` | Two-page English research CV, content version 2026-11-30, synchronized unchanged on 2026-12-06; Omni-Reason Preprint with paper link, VBVR-Pro Core contributor marker, and Berkeley start Fall 2025 |
| `figs/vbvr_pro.mp4` | Lightweight VBVR-Pro publication video used on the homepage |
| `figs/vbvr_pro_poster.jpg` | Poster frame shown before the VBVR-Pro video loads |
| `figs/object_permanence.mp4` | Public TOP demonstration video, aligned with Hokin Deng's homepage |
| `figs/object_permanence_poster.jpg` | TOP poster frame extracted from the demonstration video |
| `figs/omni_reason.mp4` | Previous model-tour mirror, retained but no longer used by the homepage |
| `figs/omni_reason_poster.png` | Previous model-tour poster, retained but no longer used by the homepage |
| `archive/` | Retired assets (dated subfolders) |

## Structure

`index.html` and `zh/index.html` supply language-specific front matter to the shared
`_layouts/home.html` layout. GitHub Pages/Jekyll renders `/` in English and `/zh/`
in Chinese. Update both branches of localized copy in the layout when wording changes.
The main URL always opens in English, regardless of browser locale or a previously
saved language preference. Chinese is available through the explicit `/zh/` route
and the language switch. Language links work without JavaScript; theme preference
is still remembered.

Omni-Reason is the first publication card, under Latest Research immediately above
VBVR and the Conference Papers section. It retains its Preprint label and uses
the same card layout as the other projects, without a separate release notice or
results paragraph. Its 43-author list matches Hokin Deng's homepage as checked
on 2026-12-05: Mark is first, Hokin is last, and no contribution symbols are
added. Mark's name is emphasized; the first 12 authors appear before the
expand/collapse control. The introductory paragraph retains Mark's project-lead
description and names Hokin Deng as his research mentor, linking to Hokin's
homepage in both languages. Publications are grouped
into Conference Papers, Preprints, and Workshop Papers. All publication cards use
the same left-media/right-text layout on desktop and stack media above text on
phones. Thumbnails use a 16:9 frame without cropping the source. Videos load near
the viewport, and none loads automatically when reduced motion is requested.

Every publication title links directly to its paper destination:
eight arXiv abstract pages, the Omni-Reason official
paper redirect, and the CogSci/eScholarship record for Assessing Perceptual
Metacognition (`https://escholarship.org/uc/item/6xk941fr`). Duplicate arXiv links
below the articles are omitted, including those previously labeled Paper.
The Metacognition and Omni-Reason cards also omit duplicate Paper links.
Omni-Reason instead includes an X brand-icon link to Hokin Deng's release
announcement. The inline SVG follows the adjacent resource links' size and color
and retains a bilingual accessible name.
VBVR-Pro uses the dated `Preprint · 2026` / `预印本 · 2026` label.
All paper titles have
a thin persistent underline, with the accent color on hover or keyboard focus,
so the links remain apparent on touchscreens as well. Project websites remain
available through the separate Website/Homepage resources and media thumbnails.
The shared stylesheet URL includes an explicit version (`20261205-x-icon`)
so revisiting the updated page requests the current styles instead of reusing a
cached stylesheet. Bump this version whenever the stylesheet changes.

Every author list shows at most the first **12 authors** in original order, matching
the established VBVR preview length. Longer lists expand in place; Mark's position
does not change this cutoff. Preserve all equal-contribution/advising/corresponding
markers when editing author lists. Research Interests is intentionally limited to
Visual Reasoning, Video Generation & World Models, and Cognitively Grounded AI.

### TOP media and resource provenance

- Source page: https://hokindeng.com/
- Video: https://hokindeng.com/images/object-permanence.mp4
- The local video is an unchanged 2,528,138-byte copy (5 seconds, H.264, 1920×1080).
  SHA-256: `5da90f91a9e558b7fed8d8fb384abf3d6096d7a7dba57191d889b665a873087e`.
- The poster is a 640px-wide frame at 1 second; publication media uses the same
  local asset naming convention as the existing VBVR videos.
- Paper, Website, Code, Data, Model, Benchmark, and Leaderboard destinations match
  the source homepage's TOP card as checked on 2026-10-12.

### Omni-Reason release and media provenance

- X icon: the unmodified path and viewBox from `logo.svg` in the official
  [X brand toolkit](https://about.x.com/en/who-we-are/brand-toolkit) logo archive,
  checked 2026-12-05:
  https://cdn.sanity.io/files/kjy2lb0k/production/3bb3c110d1f6fc7c759ea7fafa18c4d7e21f380c.zip?dl=x-logo.zip
  (175,546-byte archive). The fill inherits the site's link color via
  `currentColor`; no font or remote image is needed to display the icon.
- Release post: https://x.com/DengHokin/status/2127767777704632418.
  Verified on Hokin Deng's public profile and the post page on 2026-12-05;
  this is the pinned December 1 Omni-Reason announcement shown in Mark's
  original screenshot. The card's X resource opens this post directly.
- Public release: https://huggingface.co/Omni-Reason and
  https://github.com/hokindeng/omni-reason, checked 2026-12-02.
- Paper: https://omni-reason.com/paper redirects to
  https://hokindeng.com/preprint.pdf. The release manuscript checked on 2026-12-02
  used a team byline on page 1 and a preliminary list of individuals on page 142.
- Current homepage author source: https://hokindeng.com/, checked 2026-12-05.
  Its Omni-Reason card lists 43 individuals, from Maijunxian Wang to Hokin Deng,
  without contribution superscripts. The homepage follows that exact order at
  Mark's request; no equal-contribution or corresponding-author role is inferred.
- Results: 101/170 Main task types passed and 16 held-out Transfer task types
  passed. The dataset's 340 task types are a separate coverage count.
- Current homepage video is the official release film from the
  [Omni-Reason organization card](https://huggingface.co/Omni-Reason), delivered
  directly from its public Hugging Face source without editing:
  https://huggingface.co/spaces/Omni-Reason/README/resolve/main/media/showcase/2026-12-01_omni-reason-official-film.mp4
  (66,421,544 bytes).
- Current poster is the same source directory's
  `2026-12-01_omni-reason-official-film-poster.jpg`
  (329,938 bytes; 1920×1080). Both official URLs returned HTTP 200 on 2026-12-02.
- Previous model-tour mirror, retained but unused:
  https://huggingface.co/Omni-Reason/Omni-Reason-1/resolve/main/media/showcase/model-tour.mp4
  (4,463,683 bytes; SHA-256
  `33b04986f63212b28e2d09e0df77b2210161514f6a4b056ca6bd71a093cc34bd`).
- Previous poster: the same public model directory's `model-tour-light-poster.png`
  (780,980 bytes; SHA-256
  `baf31e5a37bb15aaeaf305efa4a975dd71fe27b6ba6425e139666d7a93a441a7`).
- The two retained model-tour assets are unchanged source mirrors. Their original
  [media credits and licenses](https://github.com/hokindeng/omni-reason/blob/main/assets/CREDITS.md),
  including DROID (Alexander Khazatsky et al. and contributors) and SANPO
  (Google Research, Parallel Domain and contributors), CC BY 4.0, and the
  project-owned procedural examples, are retained here for provenance. The source
  describes its model processing, frame extraction, labels and comparison layouts.
  The homepage does not display a Media credits link, per Mark's instruction.
- Data and Bench use the official Platform access-request pages; the homepage
  does not imply unrestricted access or a blanket license for every component.

## Activity log

- 2026-12-07: Added the approved research-mentor introduction and link to
  `https://hokindeng.com/` in English and Chinese, retaining Mark's Omni-Reason
  project-lead statement. Only the shared introduction and this README changed;
  publication cards, styling, and the downloadable CV are unchanged. The prior
  introduction is recoverable from commit
  `a8dc90eef68009b801a6a6150d9b51d5de88f1a9` at `_layouts/home.html`.

- 2026-12-06: Synchronized the approved 2026-11-30 two-page CV to the existing
  Resume download, copying the verified source PDF byte for byte without editing
  or rebuilding it. Source copies match exactly: 221,740 bytes, SHA-256
  `b8f964d31872e3d3b95a8de2abc9804db9835a88451a97e751e4ae3dd30cdfb8`.
  Only this README and the PDF are included in the publication; homepage content,
  layout, assets, and the normal Resume URL are unchanged. The previous 220,804-byte
  PDF (SHA-256 `c365cc39001bad7e13de77d63f76f5b9439486953eb716a0aeee8517cd7d32b9`)
  was verified against the live download and is recoverable from commit
  `0817a3ef8e6044e92ede564def9d12e94000e08c` at `Maijunxian_Wang_CV.pdf`.

- 2026-12-05: Replaced the plain X letter with the official vector logo for
  Omni-Reason's release-post link. Matched the neighboring resource text size,
  baseline and color, retained the accessible label and link destination, and
  bumped the stylesheet version so returning visitors receive the icon styling.

- 2026-12-05: Moved Demystifying Video Reasoning immediately before FlipSet
  within Conference Papers in both languages. The section now starts with VBVR,
  Demystifying Video Reasoning, and FlipSet; individual card contents are intact.

- 2026-12-05: Replaced Omni-Reason's duplicate Paper resource with an X link to
  Hokin Deng's verified release post, retaining paper access through the title.
  Added the 2026 year to VBVR-Pro's preprint badge in both languages.

- 2026-12-05: Replaced Omni-Reason's team/role byline with Hokin Deng's current
  43-author list in the same order, emphasizing Mark's name and using the shared
  first-12 preview with bilingual expand/collapse controls. Retained the
  project-lead statement in the introduction and the existing title, media,
  resource links, and publication order.

- 2026-12-02: Added a version to the shared stylesheet URL after Mark reported
  missing title underlines. The existing open browser page still displayed an
  earlier homepage; reloading the live site showed all ten underlined title links.
  The versioned CSS URL also prevents reuse of the previous cached stylesheet.

- 2026-12-02: Removed the Metacognition card's redundant Paper button and added
  thin underlines to all publication titles, with accent-color hover and keyboard
  focus states. Both language routes share the styling and retain their paper
  destinations.

- 2026-12-02: Removed all eight duplicate arXiv links below publication cards
  in both languages, including the Paper-labeled arXiv links for VBVR-Pro and
  Object Permanence. Kept every publication title linked to its paper and
  preserved the other resource links; removed empty rows and extra separators.

- 2026-12-02: Made all ten publication titles clickable to their corresponding
  paper destinations in both languages. Replaced project-homepage title targets
  with the existing arXiv links, linked previously plain-text titles, and added
  the verified CogSci/eScholarship paper record for Perceptual Metacognition.

- 2026-12-02: At Mark's request, changed the Omni-Reason role label to
  `Project lead` in English and `项目负责人` in Chinese.

- 2026-12-02: Replaced the model-tour thumbnail video with the official release
  film and matching poster used on the Omni-Reason Hugging Face organization card.
  The homepage streams the original official media directly. Removed the visible
  Media credits link in both languages at Mark's request; the card remains above
  VBVR with its existing shared styling.

- 2026-12-02: At Mark's follow-up instruction and publication approval, moved
  Omni-Reason to the first publication position, immediately above VBVR. Matched
  the existing project-card structure, kept the Preprint badge, and consolidated
  media credits into the resource links. The standalone announcement and result
  paragraph were removed for consistency. Prepared the four-file website update
  for the existing GitHub Pages publication workflow.

- 2026-12-02: Prepared the bilingual Omni-Reason public-release update locally.
  Replaced the ongoing-only entry with a release notice and a leading Preprints
  card, official team byline, verified project-lead attribution, Main/Transfer
  result summary, seven public resource links and the official model-tour media.
  Existing publication groups, other author lists, theme, language routes and
  downloadable CV are preserved. Strict bilingual rendering, browser display,
  release-anchor/language navigation, video playback, local assets and all eight
  new external destinations passed checks. No commit, push or deployment yet.

- 2026-11-22: Strengthened the CV's three publication group headings with larger
  bold uppercase text and light-gray rules: Conference Papers, Preprints &
  Manuscripts, and Workshop Papers. Retained two pages and all research content.
  The prior PDF is recoverable from commit
  `59cfa058b933c9c67f867e45ed4758b5683dfe4f`.

- 2026-11-22: Updated the downloadable CV at Mark's explicit request. Added
  Omni-Reason under Preprints and Manuscripts, labeled "Manuscript in preparation,
  2026" without a public paper link. Preserved author order and distinguished
  project-lead daggers from equal-contribution asterisks. Slightly tightened spacing
  to retain two pages and existing font sizes. The original download URL and
  homepage content are unchanged; the previous PDF is recoverable from commit
  `036d2f45ae34e679ed52cf7c8bb34747572e838c`.

- 2026-11-14: Updated the downloadable CV at Mark's explicit request. Omni-Reason
  now records his leadership of post-training and scaling experiments, with one
  checkpoint solving 117 CV tasks, including 16 tasks excluded from our training.
  The data-platform bullet reports approximately 30M video pairs across 340 tasks
  supporting training, evaluation, and scaling studies. The project remains
  research in progress. The existing two-page layout and download URL are retained;
  homepage copy and other assets are unchanged. The previous website PDF remains
  recoverable from commit `2ee563f3de5088ab25f891fbf67037fc87cfae8c`.

- 2026-10-21: Published Mark's approved balanced-header CV. Removed the PDF
  header's vertical divider and grouped the three link icons more closely while
  keeping separate padded click areas. The two-page body and all 13 URLs remain
  unchanged. Copied the checked PDF exactly: 216,376 bytes, SHA-256
  `ed664dbc64767fe18357d4115263406cbda845b16491a9cf1a149ad56ccf25a3`.
  This update includes only the CV PDF and README. The original download URL,
  homepage and sidebar are unchanged. The previous published PDF remains
  recoverable from commit `e0022056110ee249bfdaa2216749e9fc47a89e15`.
- 2026-10-21: Published the approved CV header-logo revision at Mark's explicit
  request. Website, Google Scholar and GitHub links now use clickable icons in
  the PDF; the email remains readable. Copied the checked two-page PDF unchanged:
  216,500 bytes, SHA-256
  `4bf40f9924487674716150637728cbbbb077a181d782cd1a665d4d5da4648296`.
  All body text and 13 link destinations are preserved. Only the PDF and this
  README are included; the homepage and sidebar retain their existing design.
  The prior PDF remains recoverable from commit
  `f1f1080a56e936172faff8e8239a60e93c769692`.
- 2026-10-21: Synchronized only the downloadable CV from the existing, checked
  two-page PDF at Mark's explicit request. The 2026-10-20 correction sets Davis
  GPA to 3.973/4.0 and attendance to Fall 2023–Summer 2025. Copied the source
  byte for byte without regenerating it or changing its layout. SHA-256:
  `390c58573db5d56346820ea228892aeaf5d82e2ea96118d2f99c230889e46475`.
  Homepage content, layout, publications and the existing download URL are
  unchanged. Publication uses the existing GitHub Pages build from `main` at `/`.
  The previous PDF remains recoverable from commit
  `5bf09854accd8ad3bb9b1c143db08cc53f7c618b`.
- 2026-10-14: Underlined only "Sayan Gul Award" in the CV's Egocentric Bias
  publication entry, at Mark's request. Re-exported the PDF; no content or
  homepage change. Kept this small update to compilation and publication,
  without repeated live-download verification.
- 2026-10-14: Updated only the downloadable CV and this README at Mark's explicit
  request. Omni-Reason now reports approximately 30M input-target video pairs
  across 350 data tasks, separately from the single-model 100-CV-task result.
  Strengthened the VBVR task-design and full-suite generation/rendering bullets;
  aligned the interest statement with general visual reasoning. The two-page
  layout, all nine publications and all 13 PDF links are preserved. Built-in
  compilation, exported text bounds and visual inspection of both pages passed.
  PDF SHA-256: `cb69dc6deb00629dca5fbb8861800e8083c2ddcfe102d00c14cad446857a5e59`.
  Homepage copy/layout and the existing download URL are unchanged. The previous
  PDF remains recoverable from commit `eb2a430407d3c93bad4023cd0bc65cfaa8c634e7`.
- 2026-10-12: Refined the downloadable two-page CV after Mark approved the
  title-first text and explicitly requested website publication. Page one now
  contains education, interests, the award and publications; page two keeps all
  project-level research experience together. Paper titles are clickable, long
  author lists preserve order and equal-contribution markers, and body emphasis
  is limited to the two main Omni-Reason results. TOP now specifies parameterizing
  100 team-authored, single-scene Blender scripts. Both pages passed visual
  inspection; compilation, text bounds and all 13 link annotations passed.
  PDF SHA-256: `b50d1b0b9dd8b6109728dba0bfd92347a8dcd7807de5fc82cb2a466b6d55619e`.
  Homepage content, layout and CV URL are unchanged. The prior downloadable PDF
  remains recoverable from commit `1df0bf5da62bd0617f3dc01d3c3e92bdfbe4ce13`.
- 2026-10-12: Updated the downloadable CV after Mark explicitly requested both
  the new English document and publication on his website. The two-page PDF
  separates the user-confirmed Omni-Reason corpus (24M input-target video pairs
  across 300 tasks) from single-model capability across 100 CV tasks, retains
  the research-in-progress label, and updates project-level contributions,
  education, award wording, and conference/preprint/workshop groupings. Both
  pages were visually inspected; compilation, text bounds and 13 PDF link
  annotations passed validation. SHA-256:
  `50d36614c52a52cb50fe633b9fbfdad17503d00ce7c1be8ec54091b89621955a`.
  No homepage copy, layout or private applicant material was changed. The
  previous PDF remains recoverable from commit
  `9ae31e5faef32bd0ddcf102a77e2c9e606340bcf`.
- 2026-10-12: Prepared an English-default refinement locally at Mark's request.
  Removed saved-language redirects and persistence so visiting the main URL never
  switches to Chinese automatically. Explicit Chinese URLs and manual switching
  remain supported; theme persistence is unchanged. Verified with a Chinese
  browser locale and missing/Chinese/English/invalid saved preferences, manual
  switching in both directions, and JavaScript disabled. Mark explicitly
  authorized publication of this refinement on 2026-10-12.
- 2026-10-12: At Mark's request, retained the formal Sayan Gul Award name and
  restored its explanatory descriptor: "Best Undergraduate Student Paper" in
  English and "最佳本科生论文" in Chinese. Dezhi Luo's July 2026 update at
  https://ihzedoul.com/ explicitly describes the FlipSet award this way; checked
  on 2026-10-12. This is an undergraduate-paper distinction, not the separate
  Marr Prize or an unrestricted conference-wide Best Paper claim.
- 2026-10-12: Prepared the approved second layout/content revision locally:
  changed the opening to vision as a reasoning medium distinct from language,
  reduced interests to three, grouped nine papers into five conference papers,
  two preprints and two workshop papers, standardized publication media cards,
  added TOP's public video/resources, and applied a fixed 12-author preview to
  every list. Removed TOP's one-off contribution paragraph for consistency and
  removed AGI as Second Being from the rendered homepage at Mark's request;
  its previous entry remains recoverable in commit
  `a73450f57dc4ff5cb5605c436287b5fbd682946d`. No source paper or file was deleted.
  The downloadable CV and the existing visual theme remain unchanged.
  Mark explicitly authorized publication. Strict bilingual rendering and 14
  desktop/mobile viewport checks passed, as did author expansion, theme/language
  navigation, lazy video playback and image lightbox checks.
- 2026-10-12: Updated both languages around visual reasoning, cognitively grounded
  task design, scalable data construction, and video-model post-training. Identified
  Hippocampal as the current research team and Grow AI Like a Child as a prior
  affiliation. Added Omni-Reason as an explicitly ongoing project, without
  unpublished results or private links. Added the public Object Permanence
  preprint using arXiv:2609.28654v1 author order and Mark's confirmed generator
  contribution. Standardized the CogSci recognition to "Sayan Gul Award".
  Existing publication markers, page design, URLs, and downloadable CV are retained.
  Validated Liquid rendering and English/Chinese desktop/mobile layouts, author
  expansion, theme switching, and language navigation before publication.
- 2026-09-02: Made light mode the default for first-time visitors while preserving
  a returning visitor's explicit theme selection.
- 2026-09-02: Split English and Chinese into crawlable routes with canonical,
  hreflang, Open Graph, and Twitter metadata; added persistent theme/language
  preferences, keyboard-visible focus states, an accessible image lightbox, safe
  external links, and explicit media dimensions. Promoted VBVR-Pro and VBVR to
  featured cards, compacted the remaining publications, and changed secondary
  videos to viewport-based loading without adding a pause control. Marked the first
  six VBVR-Pro authors as equal contributors and Hokin Deng and Zhongang Cai as
  corresponding authors, following the paper source.
- 2026-09-02: Made the visible sidebar email copy to the clipboard on click,
  added bilingual success feedback, and retained `mailto:` as the no-copy
  fallback.
- 2026-09-02: Replaced the generic sidebar Email/邮箱 label with the visible
  `mjxwang@berkeley.edu` address while retaining the `mailto:` link.
- 2026-09-02: Added VBVR-Pro as the leading publication, using the same public
  project video and publication metadata as Hokin Deng's homepage, with the
  complete 52-author list and official Paper, Website, Code, Data, Models,
  Bench, Leaderboard, and Scorers links.
