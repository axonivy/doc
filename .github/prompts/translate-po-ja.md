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
- Run one command per call. Do not chain with `;`, `&&` or `||`, and do not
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
commented out with `#~`. No hits means you are done.

### 2. Read ~40 lines around each hit

Use the `view` tool to inspect roughly 40 lines around each candidate in
`locale/ja/LC_MESSAGES/user-guide.po`. Confirm that an empty-translation
candidate really has a blank line immediately after `msgstr ""`.

### 3. Translate it and write it back

Following the **Translation rules** below, fill in the translation to the
`msgstr`.

A fuzzy `msgstr` was copied from a similar but different string, so it is
usually wrong, roles and anchors included. Translate the `msgid` from scratch,
use the old text only as a hint for tone, and delete the `#, fuzzy` line.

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

Finally read `git diff -- locale` and compare every reStructuredText construct
in a `msgstr` against its `msgid`, including roles, references, external links,
literals, and substitutions. In particular, verify that the complete contents
of every `:code:` and `:file:` role and every external-link URL are preserved.

## Translation rules

Broken markup breaks the published page, so it outranks elegant phrasing.

**External hyperlinks** use the reStructuredText form `` `label <URL>`_ ``.
Translate only the label; preserve the opening backtick, angle brackets, URL,
closing backtick, and trailing underscore. Never drop or move any delimiter. If
you cannot preserve the markup safely, copy the whole link unchanged.

```
msgid  "Read `Setting a breakpoint <https://example.com/debug>`_."
msgstr "`ブレークポイントの設定 <https://example.com/debug>`_ をご覧ください。"
```

**`:ref:` has two forms with opposite rules.** A bare target is copied verbatim;
in the titled form only the text is translated and `<target>` stays:

```
msgid  "See :ref:`accessibility-settings` for details."
msgstr "詳細は :ref:`accessibility-settings` をご参照ください。"

msgid  "See :ref:`Admin Settings <admin-settings>`."
msgstr ":ref:`管理者設定 <admin-settings>` をご参照ください。"
```

**`:guilabel:`** — translate the on-screen label, but not when it is a config
variable, template name or other identifier shown in English:

```
:guilabel:`Save`                      -> :guilabel:`保存`
:guilabel:`Portal.Chat.EnablePrivate` -> :guilabel:`Portal.Chat.EnablePrivate`
```

**`:download:`, `:kbd:`, `:code:`, `:file:`** — copy the whole role verbatim.

**` ``literal`` `** — copy verbatim: code, paths, URLs, `.ivp` links, variable
names, and placeholders inside them like `` ``news_{uuid}`` ``. Only the
literal is copied, never the sentence around it:

```
msgid  "``y``: row index. HTML DOM Style ``top`` will be calculated by formula ``y * 20px``"
msgstr "``y``: 行インデックス。HTML DOM スタイル ``top`` は ``y * 20px`` で計算されます。"
```

**`|icon-name|`** — an image substitution, copy verbatim. Entries that are
nothing but a substitution name, piped or bare (`|edit-icon|`, `edit-icon`),
are copied unchanged.

**`**bold**`** — translate between the asterisks, keep the asterisks. It
usually marks a UI element; render it as the surrounding entries do.

Never move text into or out of a role: `` the :guilabel:`Save` button `` must
not become `` :guilabel:`」をクリックし、` ``. Keep leading and trailing spaces,
and keep `\n` only where the source has it.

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
