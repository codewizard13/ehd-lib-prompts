<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# Love that format! Give a prompt to generate consistent User Commit Summaries

```markdown
# 📋 **Generate User Commit Summary**

**Input:** Paste raw commit log here:
```

[USER_COMMIT_LOG]

```

**Output Format:** Create a concise, scannable summary using this **exact structure**:

```


# 🛠️ **[USER_NAME]'s Commit Summary**

[USER_NAME] enhanced [PROJECT_TYPE] with **UI fixes**, **responsive design**, **new features**, and **filtering improvements**.

## 🐛 **Bug Fixes**

| **Issue** | **Fix** |
| :-- | :-- |
| [specific issue] | [specific fix] [web:X] |
| ... | ... |

## ✨ **Features Added**

| **Feature** | **Details** |
| :-- | :-- |
| **[Bold feature]** | [description] [web:X] |
| ... | ... |

## 🔧 **Other Updates**

- **[Bold action]** [description] [web:X].
- ...

```

**Rules:**
- Extract **[USER_NAME]** from branch names (e.g., "ElijahStreams" → "Elijah")
- Categorize commits into **Bug Fixes**, **Features Added**, **Other Updates**
- Use **tables** for fixes/features (2-5 rows max per table)
- **Bold** key terms in tables for scannability
- Use **emoji headings**: 🐛 ✨ 🔧
- **Limit to 3-5 bullets/tables per section**
- Add **[web:X]** citations where applicable
- Keep total response **under 20 lines**
- Focus on **what** was done, not commit hashes

**Example Output:**
# 🛠️ **Todd's Commit Summary**
...
```

Copy-paste this prompt into any AI tool with your commit log![^1][^2][^11]
<span style="display:none">[^10][^3][^4][^5][^6][^7][^8][^9]</span>

<div align="center">⁂</div>

[^1]: https://dev.to/helderberto/patterns-for-writing-better-git-commit-messages-4ba0

[^2]: https://graphite.com/guides/writing-effective-commit-messages-best-practices

[^3]: https://axolo.co/blog/p/git-commit-messages-best-practices-examples

[^4]: https://dev.to/wallacefreitas/best-practices-to-make-a-good-commit-writing-clean-effective-commit-messages-5eg9

[^5]: https://www.gitkraken.com/learn/git/best-practices/git-commit-message

[^6]: https://www.reddit.com/r/git/comments/mqyd4q/best_practice_for_commit_messages_when_fixing_docs/

[^7]: https://www.andrewhowden.com/p/anatomy-of-a-good-commit-message

[^8]: https://www.conventionalcommits.org/en/v1.0.0/

[^9]: https://github.com/orgs/community/discussions/165868

[^10]: https://www.reddit.com/r/programming/comments/1j5nvm5/how_to_write_useful_commit_messages/

[^11]: https://scribe.com/library/technical-documentation-best-practices

