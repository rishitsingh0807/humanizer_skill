# humanize-writing

A skill for Claude that keeps the common signs of AI writing out of new text, and finds and fixes them in text you already have.

It checks for 35 signs, such as "it's not X, it's Y", constant lists of three, inflated importance and missing details. Most come from Wikipedia's guide to spotting AI writing.

## Install

### Claude on the web or desktop

1. Download [`humanize-writing.zip`](humanize-writing.zip): open it on this page and click the download button. Don't unzip it.
2. In Claude, open **Settings > Capabilities** and check that code execution and file creation is on. It may be called "Create and edit files".
3. Go to [claude.ai/plugins](https://claude.ai/plugins), click **Add**, then **Upload plugin**, and choose the zip.

If your sidebar says "Customize" where others have "Plugins", go to **Customize > Skills**, click **+**, then **Create skill** and **Upload a skill**.

If you used GitHub's green **Code > Download ZIP** button, you have the whole repo. Unzip it and upload the `humanize-writing.zip` inside.

On a Team or Enterprise plan, an owner may have turned off uploads. Anthropic's [help page](https://support.claude.com/en/articles/12512180-use-skills-in-claude) has the current steps if the menus have moved.

### Claude Code

Copy the `humanize-writing` folder into your personal skills folder. On macOS or Linux, from inside this repo:

```bash
mkdir -p ~/.claude/skills
cp -r humanize-writing ~/.claude/skills/
```

To use it in one project only, copy it to `.claude/skills/` inside that project.

## Use

Claude can pick the skill up by itself when you ask for writing help. To call it directly, type `/humanize-writing`.

| Ask for | What you get |
|---|---|
| "Write a sponsorship email to..." | New text without the usual signs |
| "Check this report for signs of AI writing" | A report with quotes and suggested rewrites. Nothing is changed. |
| "Humanize this document" | An edited copy, plus a short list of what changed |

## What it won't do

- **Make things up.** When your text needs a real detail, it leaves a gap like `[how many students?]` for you to fill.
- **Beat AI detectors.** It doesn't try to, and it never gives an "AI score". Detectors make mistakes: in a [2023 Stanford study](https://arxiv.org/abs/2304.02819), seven of them wrongly flagged about 61% of essays by non-native English writers.
- **Prove who wrote something.** People use every one of these patterns too, so please don't use a report from this skill to accuse anyone.

If you're a student, your course's rules on AI help still apply.

## Change it

Everything is in [`humanize-writing/SKILL.md`](humanize-writing/SKILL.md), including a small Python script that counts repeated patterns. Edit that file to add a sign or remove one that is just how you write. Then rebuild the zip:

```bash
zip -r humanize-writing.zip humanize-writing
```

Keep the folder name the same as the `name` at the top of `SKILL.md`, or the upload can fail.

AI habits change with each new model, so the word lists will go out of date. Pull requests are welcome.

## Sources

- [Wikipedia: Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing), by the editors of WikiProject AI Cleanup
- Reinhart et al., [Do LLMs write like humans?](https://arxiv.org/abs/2410.16107)
- Kobak et al., [Delving into ChatGPT usage in academic writing through excess vocabulary](https://arxiv.org/abs/2406.07016)
- Articles from [Grammarly](https://www.grammarly.com/blog/ai-writing/common-ai-words/), [WordStream](https://www.wordstream.com/blog/content-sounds-like-ai), [TechRadar](https://www.techradar.com/ai-platforms-assistants/heres-how-i-write-to-make-sure-nobody-thinks-im-an-ai), [Tom's Guide](https://www.tomsguide.com/ai/how-to-spot-ai-writing-5-telltale-signs-to-look-for), [Decrypt](https://decrypt.co/348923/5-biggest-tells-something-written-ai), [Tech & Learning](https://www.techlearning.com/news/7-ways-to-detect-ai-writing-without-technology) and [IEEE Spectrum](https://spectrum.ieee.org/wikipedia-wikiproject-ai-writing-cleanup)

This is an independent project. It isn't made or endorsed by Anthropic or Wikipedia.

## License

[MIT](LICENSE)
