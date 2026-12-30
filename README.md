# Draft Source Checker

Your AI wrote the draft. Did it get the price right?

This Claude Code plugin adds one agent, `source-checker`. It opens your draft and your source files, then lists each number, date, price, name and claim as **OK**, **WRONG** or **NO SOURCE**. It ends with PASS or FAIL.

The agent can read and search files. It has no editing tools, so it reports problems and leaves the fixing to you.

## Try it

The `examples` folder has made-up notes and a draft with four planted mistakes. From this folder, ask Claude one of these:

> Check examples/draft.md against examples/notes.txt with source-checker

> With source-checker, check only the times, seats and prices in examples/draft.md against examples/notes.txt

> With source-checker, list the claims in examples/draft.md that have no source in examples/notes.txt

The first one should find a wrong end time, a wrong seat count, a lunch nobody offered and parking that isn't in the notes.

## Good for

- FAQs, product pages, emails and reports written from your own files
- Checking totals and percentages against the source

## Limits

- It only reads local files. It does not open websites or run code.
- Our tests are small. It can miss things, so read the result yourself.
- You need Claude Code and your own account. Each check uses your normal usage.

## Privacy

The plugin has no server, hooks or scripts, and it collects nothing. Claude Code reads your files the same way it does in any session.

## More from the maker

I also sell the [AI Team Kit](https://geniuschun.gumroad.com/l/gfrgj), which plans, makes and checks work in one command. This plugin works on its own.

## Questions and problems

Open an issue at https://github.com/geniuschun-tools/draft-source-checker/issues. Please leave out private text from your files.

MIT license.
