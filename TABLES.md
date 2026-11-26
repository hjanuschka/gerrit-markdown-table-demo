# Markdown table rendering comparison

This is the same Markdown pasted into a GitHub issue and a Gerrit review comment.

## Alignment, inline formatting, and wrapping

| Field | Value | Notes |
| :--- | :---: | ---: |
| Status | **Ready** | right aligned |
| Identifier | `TABLE-123` | a long unbroken value: `commit-abcdef0123456789abcdef0123456789abcdef0123456789` |
| Reference | [Gerrit](https://www.gerritcodereview.com/) | a link and some *emphasis* |
| Long description | The quick brown fox jumps over the lazy dog. This cell has enough text to wrap on a narrow comment pane without forcing the whole page to overflow. | 42 |

## Narrow columns and multiple rows

| # | Check | Expected result | Actual result |
| --- | --- | --- | --- |
| 1 | short | pass | pass |
| 2 | text with `inline code` | The column should remain readable when the description wraps onto more than one line. | pass |
| 3 | **bold** and *italic* | Each row should have enough separation to scan quickly. | pending |

Text after the tables should have normal paragraph spacing.
