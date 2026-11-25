<h1><code dir="ltr">vim-notes</code><span> fork network audit</span></h1><p><strong><span>November 25, 2026</span></strong></p><p><span>Of the 106 forks examined, </span><strong><span>42 contain commits absent from </span><code dir="ltr">xolox/vim-notes</code></strong><span>. </span><a href="https://github.com/glenux/vim-better-notes"><span><span><code dir="ltr">glenux/vim-better-notes</code></span></span></a><span> is the most recently updated fork that retains the original plugin’s full scope. It consolidates work from three forks and adds fixes for note creation and title highlighting. Other forks contain distinct work on nested note folders, Python 3 search, code-block folding, and task management.</span></p><h2><span>Scope and method</span></h2><p><span>The comparison uses </span><a href="https://github.com/xolox/vim-notes/commit/e465a0a987dbacdf7291688215b8545f8584d409"><span><span><code dir="ltr">xolox/master</code><span> at </span><code dir="ltr">e465a0a</code></span></span></a><span>, dated November 4, 2015. GitHub’s network graph displays the 50 most recently pushed forks, so the audit used the full fork inventory and compared the available branch histories and diffs. It covers changes visible in Git. Plugin behavior was not tested at runtime. </span><a href="https://github.com/xolox/vim-notes/network"><span><span><span>Network graph</span></span></span></a><span> · </span><a href="https://github.com/xolox/vim-notes/network/members"><span><span><span>Fork tree</span></span></span></a></p><div><div><div>
Measure | Count
-- | --
Forks listed | 107, including 106 direct forks and one fork of a fork
Forks accessible and compared | 106
Branches compared | 126
Forks with commits absent from upstream | 42
Forks with such commits only on a non-default branch | 5 of the 42
Branches with commits absent from upstream | 55, pointing to 52 distinct tip commits
Forks with no such commits on any public branch | 64, of which 52 match the upstream tip and 12 have an older default branch

</div></div></div><h2><span>4. Pull requests as a historical record</span></h2><p><span>Upstream has </span><strong><span>30 pull requests</span></strong><span> in the examined record. Twelve were merged, six remain open, and twelve were closed without merging. The open requests cover README links, TeX math, autocommands when creating notes, configurable indentation, task-state colors, and combined bold and italic highlighting. The Python 3 search fix and code-block folding were closed without merging and remain available in their respective forks. </span><a href="https://github.com/xolox/vim-notes/pulls?q=is%3Apr"><span><span><span>Upstream pull requests</span></span></span></a></p><p><span>Pull requests also preserve diffs from source repositories no longer accessible in the public fork inventory. These include </span><code dir="ltr">peplin</code><span>’s configurable filename suffix, </span><code dir="ltr">shelhamer</code><span>’s macOS filename compatibility changes, and the proposal to add a standalone MIT </span><code dir="ltr">LICENSE</code><span> file. </span><a href="https://github.com/xolox/vim-notes/pull/5"><span><span><span>PR #5</span></span></span></a><span> · </span><a href="https://github.com/xolox/vim-notes/pull/28"><span><span><span>PR #28</span></span></span></a><span> · </span><a href="https://github.com/xolox/vim-notes/pull/169"><span><span><span>PR #169</span></span></span></a></p># `vim-notes` fork network audit

**November 25, 2026**

Of the 106 forks examined, **42 contain commits absent from `xolox/vim-notes`**. [`[glenux/vim-better-notes](https://github.com/glenux/vim-better-notes)`](https://github.com/glenux/vim-better-notes) is the most recently updated fork that retains the original plugin’s full scope. It consolidates work from three forks and adds fixes for note creation and title highlighting. Other forks contain distinct work on nested note folders, Python 3 search, code-block folding, and task management.

## Scope and method

The comparison uses [`xolox/master` at `e465a0a`](https://github.com/xolox/vim-notes/commit/e465a0a987dbacdf7291688215b8545f8584d409), dated November 4, 2015. GitHub’s network graph displays the 50 most recently pushed forks, so the audit used the full fork inventory and compared the available branch histories and diffs. It covers changes visible in Git. Plugin behavior was not tested at runtime. [[Network graph](https://github.com/xolox/vim-notes/network)](https://github.com/xolox/vim-notes/network) · [[Fork tree](https://github.com/xolox/vim-notes/network/members)](https://github.com/xolox/vim-notes/network/members)

| Measure | Count |
|---|---:|
| Forks listed | 107, including 106 direct forks and one fork of a fork |
| Forks accessible and compared | 106 |
| Branches compared | 126 |
| Forks with commits absent from upstream | 42 |
| Forks with such commits only on a non-default branch | 5 of the 42 |
| Branches with commits absent from upstream | 55, pointing to 52 distinct tip commits |
| Forks with no such commits on any public branch | 64, of which 52 match the upstream tip and 12 have an older default branch |

The listed fork `grubern/vim-notes` returned HTTP 404. Commit counts include merges. When multiple branches point to the same commit, their changes are described together.

## 1. The consolidation fork

[`[glenux/vim-better-notes/master](https://github.com/xolox/vim-notes/compare/master...glenux:vim-better-notes:master)`](https://github.com/xolox/vim-notes/compare/master...glenux:vim-better-notes:master) is **19 commits ahead and zero behind** upstream. Its changes come from four sources.

| Source | Contribution on `glenux/master` |
|---|---|
| [`[AlexanderZeitler](https://github.com/AlexanderZeitler/vim-notes/commits/master/)`](https://github.com/AlexanderZeitler/vim-notes/commits/master/) | Adds `DELETED`, `DEL`, and `REMOVED` markers, adjusts highlighting for `DONE` items and their children, and prevents `~~` from being highlighted as a Unix path. |
| [`[jamesl33](https://github.com/jamesl33/vim-notes/commits/master/)`](https://github.com/jamesl33/vim-notes/commits/master/) | Introduces the ability to disable the new-note template and makes code fences visible. The original fork removes the `--` and `***` mappings. `glenux` makes each mapping independently configurable and adds an option for code-fence highlighting. |
| [`[bronzehedwick/patch-1](https://github.com/xolox/vim-notes/pull/159)`](https://github.com/xolox/vim-notes/pull/159) | Fixes Markdown reference links in the README. |
| [`[glenux](https://github.com/glenux/vim-better-notes/commits/master/)`](https://github.com/glenux/vim-better-notes/commits/master/) | Factors shared prefixes out of the title-matching expression, fixes highlighting for multibyte titles, and adds a regression test. Refines new-note behavior with and without a template. |

The branch `feature/jamesl33--remove-ruler-and-em-dash` points to the same commit as `master` (`a5aef32`). The branch `docs/new-note-template` ends at `2bcb4e3`, five commits earlier, and its changes are already in `master`. [[Branch list](https://github.com/glenux/vim-better-notes/branches)](https://github.com/glenux/vim-better-notes/branches) · [[Five-commit diff](https://github.com/glenux/vim-better-notes/compare/docs/new-note-template...master)](https://github.com/glenux/vim-better-notes/compare/docs/new-note-template...master)

## 2. Feature branches and substantial variants

| Fork and branch | Ahead / behind | Contribution |
|---|---:|---|
| [`[gzbd/master](https://github.com/gzbd/vim-notes/commits/master/)`](https://github.com/gzbd/vim-notes/commits/master/) | 11 / 0 | Folds code blocks alongside headings, adds fold markers, cycles task states with Shift + arrow keys, and opens notes with Enter from `:RecentNotes`. Its code-block branch was merged into the fork. [[Upstream PR #175](https://github.com/xolox/vim-notes/pull/175)](https://github.com/xolox/vim-notes/pull/175) |
| [`[tejbindu](https://github.com/tejbindu/vim-notes/branches)`](https://github.com/tejbindu/vim-notes/branches) | 10 / 0 on `master` | Prompts for a destination when several note directories are configured, gives personal notes priority in title lookup, adds `:Fold`, and excludes `.git` files from detection. `user-pattern-test` isolates the title-lookup change. [[Upstream PR #146](https://github.com/xolox/vim-notes/pull/146)](https://github.com/xolox/vim-notes/pull/146) |
| [`[f1code](https://github.com/f1code/vim-notes/branches)`](https://github.com/f1code/vim-notes/branches) and [`[fpytloun](https://github.com/fpytloun/vim-notes/branches)`](https://github.com/fpytloun/vim-notes/branches) | 2 / 0 and 5 / 0 on `master` | `f1code` supports storing notes in subfolders and fixes destination directory selection. `fpytloun` inherits those commits and adds Markdown-style link display, combined bold and italic highlighting, and distinct task-state colors. Both `notes-in-folders` branches point to the same initial commit. |
| [`[nicholas-zww/master](https://github.com/nicholas-zww/vim-notes/commits/master/)`](https://github.com/nicholas-zww/vim-notes/commits/master/) | 4 / 0 | Fixes indexed search under Python 3. The directory check previously consumed the `filter()` iterator before the search could reuse it. The fork converts the result to a list and also revises the error message and default note template. [[Python 3 fix](https://github.com/nicholas-zww/vim-notes/commit/e2b5628)](https://github.com/nicholas-zww/vim-notes/commit/e2b5628) · [[Upstream PR #184](https://github.com/xolox/vim-notes/pull/184)](https://github.com/xolox/vim-notes/pull/184) |
| [`[DarwinSenior](https://github.com/DarwinSenior/vim-notes/branches)`](https://github.com/DarwinSenior/vim-notes/branches) | 1 / 0 on `master`, 13 / 0 on `development` | `master` adds TeX math highlighting. `development` also incorporates task-state styling and combined bold and italic highlighting, changes how heading markers are displayed, and supports configurable substitutions between titles and filenames. [[Upstream PR #154](https://github.com/xolox/vim-notes/pull/154)](https://github.com/xolox/vim-notes/pull/154) |
| [`[njaczko](https://github.com/njaczko/vim-notes/branches)`](https://github.com/njaczko/vim-notes/branches) | 23 / 0 on `master`, 21 / 0 on `slim` | Reduces the plugin to syntax highlighting and automatic list formatting for `.note` and `.notes` files. Removes the `vim-misc` dependency, indexed search, and exports. Adds a `BLOCKED` task marker. The [README](https://github.com/njaczko/vim-notes/blob/master/README.md) says the fork is no longer maintained. [README](https://github.com/njaczko/vim-notes/blob/master/README.md) |
| [`[huawenyu/master](https://github.com/huawenyu/vim-notes/commits/master/)`](https://github.com/huawenyu/vim-notes/commits/master/) | 7 / 0 | Focuses on navigating between notes in a Markdown workflow. Removes the original syntax, filetype plugin, and exporters, and adjusts Markdown file writing. |
| [`[zhaocai](https://github.com/zhaocai/vim-notes/branches)`](https://github.com/zhaocai/vim-notes/branches) | 2 / 131 on `taskpaper`, 14 / 131 on `tasknotes` | Adds TaskPaper-style notes. `tasknotes` builds on the prototype with nested projects, task-state changes, tags, and list indentation. Both branches use an early upstream base. |

## 3. Smaller patches by subsystem

### Search, cache, and editor integration

| Fork or branch | Contribution |
|---|---|
| [`[blueyed/fix-cache_add-with-empty-caches](https://github.com/xolox/vim-notes/pull/56)`](https://github.com/xolox/vim-notes/pull/56) | Inserts new entries into the title caches even when those caches are empty. |
| [`[glortho/search-fix](https://github.com/glortho/vim-notes/tree/search-fix)`](https://github.com/glortho/vim-notes/tree/search-fix) | Works around a search failure in an old revision by commenting out the surrounding `try` block. |
| [`[purefun](https://github.com/purefun/vim-notes/commit/97e0a57)`](https://github.com/purefun/vim-notes/commit/97e0a57) | Shortens the header shown by `:ShowTaggedNotes`. |
| [`[aeruder](https://github.com/aeruder/vim-notes/commit/9af243d)`](https://github.com/aeruder/vim-notes/commit/9af243d) | Limits syntax refreshes and cache cleanup to note buffers. |
| [`[shubhamshuklaer](https://github.com/xolox/vim-notes/pull/151)`](https://github.com/xolox/vim-notes/pull/151) | Allows autocommands to run when a new note opens and adjusts filetype detection. |
| [`[cvincent](https://github.com/cvincent/vim-notes/commit/38ca05f)`](https://github.com/cvincent/vim-notes/commit/38ca05f), [`[atomdmac](https://github.com/atomdmac/vim-notes/commit/0012119)`](https://github.com/atomdmac/vim-notes/commit/0012119) | Independently disable the addition of `longest` to `completeopt`. `cvincent` cites compatibility with ncm2. |

### Task states, lists, and input

| Fork or branch | Contribution |
|---|---|
| [`[gvalkov/checkbox](https://github.com/xolox/vim-notes/pull/24)`](https://github.com/xolox/vim-notes/pull/24) | Adds optional assistance for typing checkboxes. |
| [`[bpierce1](https://github.com/bpierce1/vim-notes/commit/5989b34)`](https://github.com/bpierce1/vim-notes/commit/5989b34), [`[smweber](https://github.com/smweber/vim-notes/commits/master/)`](https://github.com/smweber/vim-notes/commits/master/) | `bpierce1` uses `[ ]` and `[x]` for tasks, including in MediaWiki exports. `smweber` adds syntax highlighting for checkbox variants. |
| [`[JonathanReeve](https://github.com/JonathanReeve/vim-notes/commits/master/)`](https://github.com/JonathanReeve/vim-notes/commits/master/) | Highlights checkboxes, the `[n]` state, and paths that contain shell variables. `master` and `upstream-merge` point to the same commit. |
| [`[sencer](https://github.com/xolox/vim-notes/pull/97)`](https://github.com/xolox/vim-notes/pull/97), [`[duncanparkinson](https://github.com/duncanparkinson/vim-notes/commit/447accc)`](https://github.com/duncanparkinson/vim-notes/commit/447accc) | `sencer` gives `TODO`, `XXX`, and `FIXME` distinct styles and incorporates `kshenoy`’s combined bold and italic highlighting. `duncanparkinson` adds support for `@done`. |
| [`[naddeoa](https://github.com/naddeoa/vim-notes/commit/d776cb4)`](https://github.com/naddeoa/vim-notes/commit/d776cb4), [`[making3](https://github.com/making3/vim-notes/commit/5f6f805)`](https://github.com/making3/vim-notes/commit/5f6f805) | `naddeoa` adds `GOOD` and `BAD` aliases. `making3` adds task-marker variants and theme-specific highlighting. |
| [`[m42e](https://github.com/m42e/vim-notes/branches)`](https://github.com/m42e/vim-notes/branches), [`[jcrussell](https://github.com/jcrussell/vim-notes/commit/87e8e3f)`](https://github.com/jcrussell/vim-notes/commit/87e8e3f) | `jcrussell` makes indentation keys configurable. `m42e` incorporates that change alongside checkbox and path-highlighting changes. Its `ConfigurableShiftwidth` and `FixCodeHighlight` branches isolate additional changes. Its `AddInlineCodeMarkers` branch is already in upstream. [[Upstream PR #98](https://github.com/xolox/vim-notes/pull/98)](https://github.com/xolox/vim-notes/pull/98) |
| [`[wilkox](https://github.com/wilkox/vim-notes/commit/0d4bf18)`](https://github.com/wilkox/vim-notes/commit/0d4bf18), [`[xuyangy](https://github.com/xolox/vim-notes/pull/158)`](https://github.com/xolox/vim-notes/pull/158) | `wilkox` uses `-` as the default bullet. `xuyangy` changes the Unicode arrow glyphs and adds the `<<-` and `->>` mappings. |

### Templates, syntax, and documentation

| Fork or branch | Contribution |
|---|---|
| [`[ledux](https://github.com/ledux/vim-notes/branches)`](https://github.com/ledux/vim-notes/branches) | Rotates through a list of templates configured in the `vimrc` and persists the current index. `master` adds a follow-up fix to `feature/iterative-template`. |
| [`[agajews](https://github.com/agajews/vim-notes/commit/9d198a2)`](https://github.com/agajews/vim-notes/commit/9d198a2), [`[zugzwang](https://github.com/zugzwang/vim-notes/commit/2ff70f2)`](https://github.com/zugzwang/vim-notes/commit/2ff70f2) | `agajews` customizes the bundled template. `zugzwang` changes internal names for bundled notes to use hyphens in place of spaces. |
| [`[LightAndLight](https://github.com/LightAndLight/vim-notes/commit/beef357)`](https://github.com/LightAndLight/vim-notes/commit/beef357), [`[kgrz](https://github.com/kgrz/vim-notes/commit/3bbce24)`](https://github.com/kgrz/vim-notes/commit/3bbce24), [`[thraizz](https://github.com/thraizz/vim-notes/commits/master/)`](https://github.com/thraizz/vim-notes/commits/master/) | `LightAndLight` handles LaTeX comments on the title line. `kgrz` removes language-specific highlighting inside code blocks. `thraizz` exposes inline-code markers and changes the HTML template and preview command. |
| [`[alienth](https://github.com/xolox/vim-notes/pull/67)`](https://github.com/xolox/vim-notes/pull/67), [`[chrismetcalf](https://github.com/chrismetcalf/vim-notes/commit/452edb6)`](https://github.com/chrismetcalf/vim-notes/commit/452edb6) | `alienth` adds word-boundary matching for note titles. `chrismetcalf` adds a Unicode toggle. Upstream provides both controls through `g:notes_word_boundaries` and `g:notes_unicode_enabled`. |
| [`[emilien-jegou](https://github.com/emilien-jegou/vim-notes/commit/30f3e72)`](https://github.com/emilien-jegou/vim-notes/commit/30f3e72), [`[sisrfeng/notes_vim](https://github.com/sisrfeng/notes_vim/commit/6063f37)`](https://github.com/sisrfeng/notes_vim/commit/6063f37) | `emilien-jegou` renames the Vimscript namespaces to `vnotes` and `vmisc`. `sisrfeng` revises the help text and reformats the Vimscript. |

## 4. Pull requests as a historical record

Upstream has **30 pull requests** in the examined record. Twelve were merged, six remain open, and twelve were closed without merging. The open requests cover README links, TeX math, autocommands when creating notes, configurable indentation, task-state colors, and combined bold and italic highlighting. The Python 3 search fix and code-block folding were closed without merging and remain available in their respective forks. [[Upstream pull requests](https://github.com/xolox/vim-notes/pulls?q=is%3Apr)](https://github.com/xolox/vim-notes/pulls?q=is%3Apr)

Pull requests also preserve diffs from source repositories no longer accessible in the public fork inventory. These include `peplin`’s configurable filename suffix, `shelhamer`’s macOS filename compatibility changes, and the proposal to add a standalone MIT `LICENSE` file. [[PR #5](https://github.com/xolox/vim-notes/pull/5)](https://github.com/xolox/vim-notes/pull/5) · [[PR #28](https://github.com/xolox/vim-notes/pull/28)](https://github.com/xolox/vim-notes/pull/28) · [[PR #169](https://github.com/xolox/vim-notes/pull/169)](https://github.com/xolox/vim-notes/pull/169)