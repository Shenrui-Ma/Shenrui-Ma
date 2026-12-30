# Maintaining the profile

The profile shows accepted contributions from the configured upstream repositories.
Merged contributions count original PRs, including documentation contributions.
At the owner's request, Hermes adoption counts unique verified landing commits:
the initial snapshot has **3 adopted commits from 2 source PRs**. Other repositories
default to counting original adopted PRs. It does not claim that
every merged PR targets the default branch or that accepted code remains unchanged.

## Local refresh

Python 3.13 and its standard library are sufficient; there are no package dependencies.

```sh
python -m unittest discover -s tests -v
python scripts/update_contributions.py --dry-run
python scripts/update_contributions.py --write
```

The dry run queries GitHub and prints a diff without modifying files. The write mode
updates the marked blocks in `README.md`, `CONTRIBUTIONS.md`, and the two own-star SVGs, after all upstream
checks succeed. Neither mode runs Git commands. Identical generated content leaves
files unchanged. API/search failures preserve the last successful files and exit
with an error. No cached or example counts replace a failed live query.

Before the profile repository exists, explicitly pass `--profile-branch main` for a
local preview. This is a proposed publication branch, not a verified remote default.
After publication, omit this flag so GitHub supplies the actual default branch.
Do not use the override to hide a repository access error.

Public API requests work without authentication within GitHub's rate limits. The
hosted workflow uses only its supplied `GITHUB_TOKEN`; no personal token is required.
The script never discovers credentials from Git, the CLI, or a keychain.

## Add an upstream repository

Add a repository object to `contributions.json`: upstream `repository`, official
`display_name`, stable lowercase `anchor`, and local `logo` path. Optional `logo_dark`
provides an official dark appearance asset. Optional `adopted_unit: "commits"` counts
unique verified landing commits instead of original adopted PRs.
Homepage rows show only project names, logos and stars, without contribution totals
or status labels. The Contributions heading links to the details page.
The details file begins with the same project list including verified counts,
logos and stars, followed by counting rules and per-contribution evidence. Only Hermes currently uses this explicit owner choice.
Verify and record the logo's provenance
in `assets/logos/SOURCES.md` before adding it. Counts are discovered from GitHub;
do not add a count field. Actual star integers determine order. With `show_stars: true`, each row also shows
a small star annotation immediately after its logo such as `(~391k ⭐)`, rounded half up to whole
thousands. Non-breaking spacing keeps the count and star together.
Counts below 1,000 are shown exactly. Every refresh reads `stargazers_count` from
GitHub; no manual star totals or timestamps are stored in the profile. A raw count
change within the same displayed thousand does not itself cause a commit.
Only configured upstream repositories are queried. A user's fork is not an upstream.

## Record an adopted PR

First manually inspect the original PR, upstream integration PR, and landing commits.
Require explicit source and author credit, and confirm adoption into the upstream
default branch. A mention or closed source PR alone is insufficient. Add the reviewed
mapping to `confirmed_adoptions`, including its reviewed evidence records. Each record
identifies a pull body, issue comment, or commit message and stores its SHA-256 plus
the exact source/attribution excerpts checked by the updater. Hash the API text exactly
with `hashlib.sha256(body.encode("utf-8")).hexdigest()`; do not normalize whitespace,
line endings, or Markdown. The evidence set must establish both the source
relationship and credit to the configured author; the script does not infer adoption.

The updater rechecks the source author, merged integration target, evidence text, and
landing-commit ancestry against a fixed default-branch head. With the default PR unit,
two landing commits from one source PR count once. With Hermes' commit unit, both count,
and a commit appearing in more than one mapping still counts once. A source PR later
merged directly is counted only as merged; its mapping is excluded from adopted counts.
If previously reviewed evidence changes, inspect the new text and update the reviewed
mapping only after confirming that it still proves the relationship. Do not bypass a
failed check by deleting a valid historic adoption or entering a manual count.

## Record maintainer credit

For a maintainer implementation, set `credit_comment` to the ID of the maintainer's
comment on the source PR. Review the integration PR's source reference and that
comment's attribution, and record both hashes in `reviewed_evidence`. Use the
integration PR's merge SHA as the sole landing commit. Each verified source PR
adds one credited contribution, separate from picked commits. A later direct
merge supersedes the credit.

## Enable or restore updates — only after owner approval

The workflow has UTC schedule `17 */6 * * *` and a **Run workflow** entry. Its update
job remains disabled until the repository variable `ENABLE_PROFILE_UPDATES` equals
`true`. Publication and automatic writes require separate owner approval. Leave the
variable unset during review. Setting it is a repository setting change.

After approval, publish to the actual default branch, set the variable, and use
Actions → Update contributions → Run workflow. Check the run and the real GitHub
profile in light/dark appearances; the local HTML preview is only layout evidence.
To suspend writes, remove the variable or set it to `false`.

The job tests offline before fetching live data, has a ten-minute timeout, and
serializes manual/scheduled runs. It stages only `README.md`, `CONTRIBUTIONS.md`, and the two generated own-star SVGs,
uses the GitHub Actions bot, and commits only changed content. It never force-pushes,
rebases, changes other repositories, or modifies your biography, configuration or logos.
Official action commits were resolved from the v6.1.0 checkout and v6.3.0 setup-python
tags and checked against their `action.yml` files during local preparation.

GitHub schedules can be delayed, and public-repository schedules can be disabled after
60 days without repository activity. Restore a disabled workflow in Actions after
checking its status and settings; do not create empty keep-alive commits. Updates run
on GitHub's runners and do not require your computer to stay on.

For a failed run, inspect its logs first. Rate limits, timeouts, incomplete searches,
missing repositories, changed evidence, or failed ancestry checks must not become zero
counts. Search results above GitHub's 1,000-result cap fail explicitly until a reviewed
query-partitioning implementation is added. Search indexing may delay a new merge.
For rejected writes, check token permissions and branch rules with the owner; do not
expand permissions or disable rules automatically. A non-fast-forward push fails safely;
the next run starts from the latest default-branch head.

## Edit text or logos

The `models` section links to the owner's Civitai profile and displays
`1k followers 👤 · 52K downloads ⬇️`, with an emoji after each text label. Civitai and Bilibili metrics use the same `<sub>` styling as project
star counts, separated from the platform logo by a space (no em dash). Non-breaking
spaces keep each count beside its text label. These figures are maintained manually
outside the GitHub contribution markers. The original 998 followers round to `1k`.
The owner supplied the current download count as `52K`. For future manual refreshes
use `floor(count / 1000 + 0.5)`. The current workflow does
not fetch or update Civitai statistics.

The `social` section links to Bilibili account `12595237` (四倍体果蝇-Ray). Its initial
verified follower total was 14,270, read from the profile's visible follower-count
tooltip. The owner supplied the current rounded figure of `15k followers 👤`.
This manual snapshot sits outside the contribution updater's managed region. Civitai
and Bilibili logos follow their linked platform names at 20px; their provenance is
recorded in `assets/logos/SOURCES.md`.

The Rednote link is the owner-supplied daily-life account
`6871d21d000000001b02205c`. Only this account is displayed, without a `daily`
suffix or follower count. The fan-works account is intentionally omitted.

Edit the biography outside the two contribution markers. Keep exactly one start and
one end marker, in order. Logo refreshes are a separate, manually reviewed operation;
the count workflow does not redownload or recolor assets. Keep original brand notices
and recheck both themes at 20px. Repository code licenses do not automatically grant
trademark rights.

## Official platform references

- [Search limits and incomplete results](https://docs.github.com/en/rest/search/search#search-issues-and-pull-requests)
- [Comparing commits](https://docs.github.com/en/rest/commits/commits#compare-two-commits)
- [Scheduled and manual events](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows)
- [GITHUB_TOKEN permissions](https://docs.github.com/en/actions/concepts/security/github_token)

The owner-supplied `assets/closure.png` is embedded unchanged in
`assets/closure-feathered.svg`, which applies the owner-requested elliptical opacity
mask. Wide screens use `closure-profile-wide.svg`: a 460px canvas containing the
same approximately 280px portrait with transparent space to its right, moving it
closer to the text. Compact screens use the original feathered SVG at 128px for
481–600px viewports and 104px below that. It sits beside the biography using
HTML image alignment without a clearing line break, so contributions follow the
biography without waiting for the image height. It is outside the updater region.
Keep the source aspect ratio and transparency; provenance is in `assets/SOURCES.md`.
The biography reads `📍 CASIA (UCAS) | 🚀 Video Gen | 🤖 Agent Self-Evolution`.

The opening heading reads `Hi! 👋I'm Shenrui`. The biography and content rows use
native `<h3>` groups for larger text. Items under contributions, models, and social
use Markdown `-` unordered lists, following the referenced profile’s bullet style.
Keep blank lines inside the heading wrappers so Markdown lists are parsed.
Contribution generation must retain Markdown escaping and the wrappers so refreshes
preserve the bullets, typography, and the final ellipsis item.

The current displayed composites are `closure-affiliations-spaced.svg` (compact) and
`closure-affiliations-wide-spaced.svg` (wide). They add CASIA above UCAS within existing
transparent space on the character’s left. Keep the original canvas dimensions,
character image coordinates and text layout unchanged when editing this stack.
Use the preserved originals in `assets/logos/` and consult their official source
statements. The logos are not regenerated or recolored.

The current ASu-skills avatar is the owner-supplied `asu-skills.webp`, embedded
unchanged in `asu-skills.svg` and clipped to a circle. It replaces the earlier
generated transparency variant; do not restore the old avatar during refreshes.

Contribution-project logos are displayed at 20px via `logo_size`; platform-account
logos stay at 20px. Star annotations are refreshed together with accepted contributions.

## Personal repository star total

The top-right `☆` total is managed between `own-stars:start` and `own-stars:end`.
It sums `stargazers_count` across every page of the public repositories owned by
`username`; archived repositories still count. The owner selected
`own_stars.include_forks: true`: stars received by their own forks count, but stars
on the upstream source repositories do not. Set this option to `false` to exclude forks. Private repositories and upstream projects owned by other users
are never included. The link opens the owner’s repository list. The exact total is
shown with thousands separators; no filled star emoji is used for this indicator.

The existing refresh command updates this total together with contribution records.
Missing markers, invalid counts, duplicate repositories, or API errors prevent all
file writes, preserving the last successful snapshot. This configuration does not
enable the separately gated scheduled workflow.

The owned-star indicator floats on the right inside the biography heading below
the greeting. `assets/own-stars.svg` and `assets/own-stars-dark.svg` render the same
verified count in light and dark themes; their updates are atomic with the Markdown.
The readme alt text retains the literal outlined-star count.

## Project-name badges

The approved homepage uses Shields.io `flat` static badges for the four project
names. Each repository's optional `badge_color` is a six-digit hex color. Project
links, original 20px logos and small star annotations remain beside the badges.
The details-page summary retains plain linked names and verified counts.

Badge names are URL-encoded with Shields.io escaping for hyphens and underscores.
The badges load from `img.shields.io`; alternative text retains the project name
if the external image is unavailable. No package dependency or scheduler change
is needed for this styling.

## Star display preference

Keep `show_stars: true`: upstream project star annotations remain visible in the
homepage and the detail summary. Only the personal total next to the biography
is hidden with `own_stars.show: false`. These are independent display settings.
Retain counting, fork inclusion for the personal total, badge assets, and
star-based project ordering. Scheduled updates remain disabled until the owner
explicitly requests enabling them.

The contribution details omit merge and adoption dates by owner preference.
The verifier still checks structured merge state, including the API merge timestamp;
only the rendered presentation suppresses dates.

Keep the counted overview and per-PR evidence, but omit the extra per-project
"adopted commits from source PRs" explanatory sentence. The counting policy and
verified landing commit links remain available.

## Contribution pixel blocks

With `show_contribution_blocks: true`, the homepage adds a clickable green pixel
bar after each project's star count. Each filled square is one counted accepted
unit: merged PRs plus the configured adoption unit. Hermes retains its explicit
commit-based adoption count. There are no empty or decorative extra squares.

The bar links to that project's contribution details. Hover text and image alt
text state the precise units. The SVGs are generated atomically with the Markdown
at `assets/contribution-blocks-<anchor>.svg`; the update workflow stages them
together. Twelve squares fit per row before wrapping to preserve legibility as
counts grow. Project ordering, star display and the separate automatic-update
gate are unchanged.

Separate pixel bars from the preceding star annotation with exactly two
non-breaking spaces. Cells progress from light to deeper green across the bar,
and each cell has a small diagonal highlight gradient. Colors are decorative
and do not indicate different contribution values; each square still counts once.

Pixel cells use opaque solid-green outlines. Fill opacity increases from 12%
to 60% across the bar, making the light-to-deep progression visible on both
light and dark backgrounds while preserving each cell’s diagonal gradient.
