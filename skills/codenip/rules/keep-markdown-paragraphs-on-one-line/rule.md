---
id: DOC001
---

# Keep Markdown paragraphs on one source line

**Markdown only.** Report a paragraph when a newline in the source splits ordinary prose and joining the lines preserves the rendered words, inline markup, and block structure. This includes a break between two complete sentences in the same paragraph, or a continuation within a single list item or block quote. Inspect the source since an editor can visually wrap a single line at any width.

Give one finding per affected paragraph. Point to the first unnecessary break and show the paragraph on one line, preserving word spacing and any list or quote marker needed at the start. A blank line separates paragraphs. Keep line breaks that delimit headings, list items, table rows, front matter, or code. Also keep a break when the document uses a trailing backslash, two trailing spaces, or a renderer that gives the newline a visible meaning. [CommonMark line breaks](https://spec.commonmark.org/0.31.2/#hard-line-breaks)

## Report

```text
Download the archive and verify its checksum
before extracting the files.
```

## Suggested change

```text
Download the archive and verify its checksum before extracting the files.
```

## Keep

```text
Send the signed copy to the records office.\
Keep the original for your files.
```

The trailing backslash requests a visible line break between the two instructions. Joining them onto one line would change their presentation.

[SGLang-Omni guidance on Markdown paragraphs](https://github.com/sgl-project/sglang-omni/blob/777c17fb25fca032a6003b0c85b5a3deb30181eb/.claude/skills/code-review/coding-style.md#L44-L47)
