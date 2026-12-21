# Translate the user guide PO catalog into Japanese

You are in the repository root. Fill in the missing Japanese translations in
the Sphinx PO catalog `locale/ja/LC_MESSAGES/user-guide.po`.

It runs about 2 MB — **never read it in full**. Use the commands below.

## Tool rules

You run non-interactively. A denied command cannot be approved, so stick to
these rules:

- Edit the catalog only with the edit or apply_patch tool. You may translate
  several nearby entries (for example 10 to 20) in one edit. Never use shell
  scripts, Python, `sed -i` or `git apply` to write it.
- Shell commands are limited to `grep` and read-only `git diff`/`git show`.
- Run one command per call. A single pipeline joined with `|` is fine (the
  commands below use one). Do not chain with `;`, `&&` or `||`, and do not
  add checks such as `command -v` or `msgfmt`.
- Do not run `git commit`, `git checkout`, `git push` or `rm`.
- If a command is denied, do not retry it another way. Continue with the next
  entry.

## Procedure

### 1. Find the entries needing work

Empty translations:

```
grep -n -A1 '^msgstr ""$' locale/ja/LC_MESSAGES/user-guide.po | grep -B1 -E '^[0-9]+-$'
```

The pipeline keeps only matches whose following line is blank, and shows the
`msgstr` line with that blank context line. Finished multi-line translations
are excluded.

Fuzzy matches:

```
grep -n '^#, fuzzy' locale/ja/LC_MESSAGES/user-guide.po
```

Skip the header entry at the top of the file (its `msgid` is `""`) and anything
commented out with `#~`. A `#, fuzzy` on the header is not your work; ignore
it. No other hits means you are done.

### 2. Read ~40 lines around each hit

Use the `view` tool to inspect roughly 40 lines around each candidate in
`locale/ja/LC_MESSAGES/user-guide.po`. Confirm that an empty-translation
candidate really has a blank line immediately after `msgstr ""`.

### 3. Translate it and write it back

Following the **Translation rules** below, fill in the translation to the
`msgstr`.

A fuzzy `msgstr` was copied from a similar but different string, so it is
usually wrong, roles and anchors included. Translate the `msgid` from scratch,
use the old text only as a hint for tone, and remove `fuzzy` from the `#,` flag
line (delete the line only if `fuzzy` was the only flag; keep others such as
`python-format`).

Never touch a `msgid`, never reorder, add or delete entries, never edit the
header, and do not add comments of your own.

### 4. Self-check

Re-run both searches from step 1; both must print nothing. The
empty-translation pipeline filters out `msgstr ""` lines followed by
translated text.

HEAD holds the catalog after source updates were generated and committed, so
the diff is exactly your work. Do not change any `msgid`, `msgid_plural`, or
their quoted continuation lines. The workflow compares the PO entries against
this generated baseline and rejects source-entry changes, including multiline
changes.

Run these two checks. The first must print nothing: it prints added lines that
are not a valid quoted PO string (unescaped `"`, a stray `\ `, or a line you
added by mistake). The second prints *candidates* to review: lines with
full-width look-alikes of markup characters, or a role written with a
full-width colon. Normal full-width punctuation in prose (for example `［ ］`
or `＜ ＞` used as Japanese brackets) is fine; fix a hit only when the
character is acting as markup.

```
git diff -U0 -- locale | grep -nP '^\+(?!\+\+)(?!(msgstr(\[[0-9]+\])? )?"(?:[^"\\]|\\[\\"nt])*"$)'
git diff -U0 -- locale | grep -nP '^\+.*(?:｀|＊|＿|｜|＜|＞|［|］|＼|：[a-z]+[:：]|[:：][a-z]+：)'
```

Review the diff to find entries where the `msgstr` was left identical to its
`msgid`. The wider context includes unchanged source lines, and the pattern
includes continuation lines for long entries:

```
git diff -U6 -- locale | grep -E '^[ +](msgid|msgstr|")'
```

Compare each `msgstr` with its corresponding `msgid`. List the entries where
they are identical. Every identical line must be something that belongs in
English — an identifier, a colour value, a file name, or a piece of code. Any
sentence left unchanged is one you failed to translate; go back and translate
it.

Finally read `git diff -- locale` and check each changed translation against
its `msgid` using the syntax principles below. Review both PO quoting and
reStructuredText structure; fluent Japanese alone is not sufficient.

## Translation rules

### Syntax principles

Syntax correctness takes priority over natural phrasing. Treat each `msgid`
as structured reStructuredText inside a PO string, not as plain text.

- **Translate prose, not machine-readable content.** Translate visible labels
  and emphasis text; preserve URLs, reference targets, identifiers, code,
  paths, placeholders, and substitution names exactly. In a reference with
  an explicit title, translate only the title; a bare target stays unchanged.
- **Preserve markup structure.** Keep role names, delimiters, nesting, link
  suffixes, and escapes intact. Do not move prose into or out of a markup
  span. Copy inline literals and `:code:`, `:file:`, `:kbd:`, and `:download:`
  roles verbatim; translate human-readable `:guilabel:` labels, not identifiers.
  Markup characters (backtick, `*`, `_`, `|`, `<`, `>`, the colons of a role)
  must be ASCII when they act as markup; never use full-width look-alikes for
  them. Keep every link, footnote reference, `:term:` reference and placeholder
  of the `msgid`, with the same identity and the same number of occurrences.
  Reordering is allowed when Japanese word order needs it, except for items
  matched by position: auto-numbered footnote references (`[#]_`), anonymous
  links (`__`) and unnamed placeholders (`%s`, `{}`) keep their source order.
  Some differences produce Sphinx warnings.
- **Preserve valid boundaries.** When Japanese text touches the outside of an
  inline markup span, put one half-width space between them, on each side where
  they touch (no space is needed next to `、` `。` `，` `：` `・`). Never put
  padding spaces inside delimiters. Do not use backslash-escaped spaces
  (`\ `). This applies to emphasis, literals, links, and roles, not just bold
  text.
- **Keep the PO valid.** Escape quotes and backslashes correctly in `msgstr`;
  the only valid escapes are `\\`, `\"`, `\n` and `\t`. Preserve source
  newlines and meaningful whitespace, except for boundary spaces needed for
  valid markup; a leading or trailing `\n` in the `msgid` must be in the
  `msgstr` too. Never change source entries or the header.
- **Do not guess unfamiliar syntax.** Copy the uncertain construct unchanged,
  translate the surrounding prose, and report the uncertainty in your final
  summary. Do not claim syntax validation unless it was actually run.

### Examples

These show the required output for common cases. Copy the pattern, not the
text.

- Bare reference: the target stays unchanged.

  msgid:  ... to the :ref:`market`.
  msgstr: ... :ref:`market`。          (correct)
  msgstr: ... :ref:`マーケット`。      (wrong: target translated)

- Reference with a title: translate only the title, keep the target.

  msgid:  :ref:`Axon Ivy Market <market>`
  msgstr: :ref:`Axon Ivy マーケット <market>`

- Boundary space next to an inline role: one half-width space, outside the
  markup.

  msgid:  Click :guilabel:`Next` to continue.
  msgstr: :guilabel:`次へ` をクリックして続行します。

- Fuzzy entry: remove only `fuzzy`, keep other flags.

  #, fuzzy, python-format  becomes  #, python-format

- Multi-line `msgstr`: an empty first line followed by quoted lines is a
  valid translation. Do not treat it as empty.

### Leave in English

Copy an entry through unchanged only when the whole `msgid` is one of these. A
sentence that merely mentions one is still translated.

- Product names: Axon Ivy, Axon Ivy Portal, Portal, Engine, Designer, Cockpit.
- Config variables: `Portal.Chat.Enabled`, `Portal.Document.EnablePreview`,
  and anything of that shape.
- File names, paths, URLs, class and method names, `.ivp` links.
- Keyboard shortcuts: `Alt + 1`, `Enter`.
- Names that ship in English: `Default Template`, `Full Task List dashboard`.
- Identifier slugs: `multi-app-structure`, `portal-ajax-error-handler`.

### Glossary

Axon Ivy platform terms (developer.axonivy.com/doc/14.0/en/glossary). These win
over a nearby entry that renders them differently. For UI labels not listed
here, follow the neighbours instead.

| English | Japanese |
| --- | --- |
| Application | アプリケーション |
| Application Version | アプリケーションバージョン |
| Case | ケース |
| Connector | コネクター |
| HTML Dialog | HTML ダイアログ |
| Layout | レイアウト |
| Process | プロセス |
| Process Data | プロセスデータ |
| Process Element | プロセス要素 |
| Project | プロジェクト |
| Role | ロール |
| Signature | シグネチャ |
| Step | ステップ |
| Task | タスク |
| User | ユーザー |
| User Dialog | ユーザーダイアログ |
| View Type | ビューのタイプ |

Translate one of these normally when it is plainly the ordinary English word
rather than the Axon Ivy concept.

### Style

Neutral and instructional, matching the surrounding entries. Keep table
headers, single words and short UI labels short.