<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# Nice. Give a final full prompt

Here is the final full prompt based on your requirements and the refined clarifications:

***

Scan the list of file match results, including file paths and line content snippets. Group results into one or more Markdown tables based on inherent patterns in directory name, file type, file purpose, or recurrent structure visible in path or snippet text. Prefer minimal tables, prioritizing sensible, content-driven groupings (e.g., by major project, template type, directory, or function).

The results come from a search that matched the following string pattern (using rg in gitbash):

**elijah|todd|michael|steve|elsm**

Each table should have four columns:

- **File Path** – the relative file path from the project root
- **Line** – the line number of the match
- **Snippet** – a concise excerpt of the code or text around the matched term
- **Matched Strings** – a comma-separated list of which of the above search string(s) were found in that snippet

Do not require explicit categories; deduce organization from filename, directory structure, and content context automatically.

***

This prompt definition clearly states the search strings, the result context, and the desired output table format including the new "Matched Strings" column for easier sorting or filtering. It is ready to use for organizing and presenting search results efficiently.
<span style="display:none">[^1][^10][^2][^3][^4][^5][^6][^7][^8][^9]</span>

<div align="center">⁂</div>

[^1]: https://docs.rs/crate/ripgrep/0.2.3

[^2]: https://stackoverflow.com/questions/60736570/format-data-to-table-format

[^3]: https://www.reddit.com/r/bash/comments/vnhsc7/grep_to_search_for_table_name_from_list_and/

[^4]: https://graphite.dev/guides/git-grep

[^5]: https://git-scm.com/book/en/v2/Git-Tools-Searching

[^6]: https://github.com/BurntSushi/ripgrep

[^7]: https://carpentry.library.ucsb.edu/2022-01-12-ucsb-gitbash/07-find/

[^8]: https://git-scm.com/docs/git-grep

[^9]: https://www.geeksforgeeks.org/git/working-on-git-bash/

[^10]: https://docs.github.com/en/issues/planning-and-tracking-with-projects/customizing-views-in-your-project/customizing-the-table-layout

