---
name: "humanize-writing"
description: "Use when writing, drafting, editing or checking any prose the user will send, submit or publish, or when they ask to humanize text or find signs of AI writing in a document."
---

# Humanize writing

Keep the common signs of AI writing out of new text, and find and fix them in existing text. The signs come from Wikipedia's "Signs of AI writing" guide, two academic studies and several articles.

The signs are symptoms. The underlying problem is usually text that says little, commits to nothing and could have come from anyone. Swapping "delve" for "explore" leaves that problem in place, so work on substance first, sentences second, single words last.

## Pick the mode

| The user wants | Mode |
|---|---|
| Something new written | **Write** |
| To know what sounds like AI ("check", "review", "does this sound like AI") | **Check**: report only, change nothing |
| Existing text fixed ("humanize", "edit", "clean up") | **Edit** |

If it is unclear whether they want a check or an edit, do the check and offer the edit.

## Rules for every mode

1. **Never invent substance.** Human writing has real details, so it is tempting to make some up. Don't add anecdotes, numbers, names, feelings or opinions the user didn't supply. Use what is in the conversation or document. Where a detail is missing, put a visible gap such as `[how many students?]` and list the gaps in the reply, or ask one short question.
2. **Keep the meaning.** Facts, figures, names, conditions and level of certainty stay as they were. A hedge that reflects real uncertainty ("the sample was small, so this may not hold") is content, so it stays.
3. **Keep the user's voice.** Match their spelling variety, formality and habits. If they have shared other writing or have a writing-style skill, follow that over the defaults here. If a sign is plainly their own habit, mention it and leave it.
4. **Don't fake humanity.** No planted typos, forced slang or random fragments. Correct grammar is not a sign of AI.
5. **Don't trade one habit for another.** Replacing every em dash with a semicolon, or every long sentence with three short ones, makes a new pattern. Recast the sentence.
6. **Leave alone** direct quotations, code, equations, references, legal wording, official names and required template headings.
7. **Fit the genre.** Slides need bullets, lab reports use passive voice, a cover letter is positive. Flag a pattern only when it is overused for that kind of text.

## The signs

### A. Substance (fix first)
1. **No specifics.** No numbers, dates, names or real cases. *Add the real one, or mark the gap.*
2. **No personal angle.** Nothing shows who wrote it. *Use the user's actual experience or reasoning.*
3. **Fence-sitting.** Balanced clauses that avoid a position. *State the view the user holds. If unknown, ask.*
4. **Relentless positivity.** No cost, limit or difficulty. *Include the real drawback if it is known.*
5. **No practical mess.** Advice without the pitfalls someone experienced would mention.
6. **Inflated importance.** "Plays a vital role", "key turning point", "indelible mark", "evolving landscape", "setting the stage for". *Say what it did, or cut.*
7. **Brochure language.** "Nestled", "in the heart of", "vibrant", "renowned", "diverse array", "rich heritage", "commitment to".
8. **Unnamed authorities.** "Experts argue", "studies show", "industry reports". *Name the source or drop the claim.*
9. **Name-dropping coverage.** Listing media outlets or followings only to prove importance.
10. **Hedge stacking.** "Generally speaking", "arguably", "to some extent", "broadly speaking". *Keep one hedge where doubt is real.*
11. **Restating.** The same idea reworded over several sentences. *Keep the best one.*

### B. Sentences
12. **Negative parallelism.** "It's not X, it's Y", "not just X but Y", "no X, no Y, just Z", and the split form "This isn't X. It's Y." *State Y.* Keep it only when a reader really does believe X.
13. **Rule of three.** Constant triplets of adjectives, nouns or clauses. *Use as many items as there are.* A true list of three is fine.
14. **Trailing -ing clause.** ", highlighting its importance", ", ensuring success". *Cut it, or make it a sentence with a real claim.*
15. **Avoiding "is" and "has".** "Serves as", "stands as", "represents", "boasts", "features". *Use "is" or "has".*
16. **Synonym cycling.** A new name for the same thing each time. *Repeat the plain word.*
17. **Noun-heavy phrasing.** "The implementation of the system led to a reduction in". *"The system cut".*
18. **False range.** "From X to Y" with no real scale between them.
19. **Uniform rhythm.** Sentences of the same length and shape. *Let length follow content.*
20. **Choppy drama.** Runs of short fragments for effect. *Join them.*
21. **Suspense questions.** "The best part?", "The kicker?" *Say the thing.*

### C. Words
22. **Stock AI vocabulary.** Current models: emphasizing, enhance, highlighting, showcasing. Earlier ones: delve, tapestry, testament, intricate, meticulous, pivotal, crucial, landscape, realm, interplay, garner, foster, underscore, bolster, enduring, vibrant, align with, resonate, harness, illuminate, shed light on. One hit means nothing. Several in a paragraph is a sign.
23. **Buzzwords.** Game-changing, transformative, cutting-edge, innovative, seamless, robust, scalable, streamline, revolutionize, leverage, facilitate. *Say what it does.*
24. **Mechanical connectors.** Moreover, Furthermore, Additionally at the start of paragraph after paragraph. *Usually delete.* Occasional use is normal.

### D. Structure
25. **Generic opening.** A question, "what if" or "In today's fast-paced world" that would suit any topic. *Start with the point.*
26. **Announced honesty.** "Full transparency", "genuine question", "unpopular opinion", "nobody talks about this".
27. **"Challenges" ending.** "Despite its strengths, X faces challenges", then an upbeat close.
28. **Summary ending and disclaimers.** "In conclusion", "Overall", "It's important to note". *Stop when finished.* A conclusion section is fine where the format requires one.
29. **Interchangeable list.** Items could be shuffled with nothing lost. *Order them by importance or write prose.*

### E. Formatting
30. **Em dashes everywhere.** *Use a comma, brackets or a new sentence.* In new text for the user, avoid them unless they use them.
31. **Heavy bold, and bullets that each open with a bold label and colon.**
32. **Title Case Headings, emoji bullets, tiny tables, a heading for every paragraph.**
33. **Curly quotes.** Weak evidence, since word processors make them. Fix only if mixed with straight ones.

### F. Leftovers (always remove)
34. **Chat residue and placeholders.** "I hope this helps", "Certainly!", "Would you like me to", "as of my last training update", "as an AI language model", and unfilled `[Name]` or `2025-XX-XX` left in the original. Gaps you mark yourself under rule 1 are different: keep them visible and tell the user.
35. **Bad references.** Dead or mismatched DOIs, `oaicite`, `contentReference`, `turn0search0`, `utm_source=chatgpt.com`. Check that a source exists and supports the claim. If it can't be checked, say so and never supply a substitute from memory.

## Mode: Write

1. Before drafting, settle who reads it, what it must achieve, and which real details are available. If the piece depends on a detail only the user has, ask for it, or draft with a marked gap.
2. Draft from those details. Open with the point and stop when it is made.
3. Reread against sections A, B and D, then run the scan below if a shell is available and the piece is longer than about 200 words. Fix, then reread once more for new habits (rule 5).
4. Deliver the text. Mention gaps to fill. Don't add a list of the signs avoided.

## Mode: Check

1. Read the whole document for its purpose and genre before marking anything.
2. Run the scan for counts, then read for section A and D signs, which no scan can see.
3. Report in this shape:

   - **Overall:** one or two sentences on how strongly it reads as AI-written and why. Judge by clusters, because single signs also appear in good human writing. Don't give a percentage or claim to know who wrote it.
   - **Fix first:** the three to five problems that matter most. Quote the text, name the sign, give a rewrite.
   - **Smaller things:** the rest, grouped by sign with counts.
   - **Leave as is:** anything a checker might flag that is fine here, with the reason.

4. Offer to make the edits.

## Mode: Edit

1. Do the check silently, then edit in order: leftovers, substance, structure, sentences, words, formatting.
2. Change what needs it and leave good sentences untouched. A light edit that keeps the user's phrasing beats a full rewrite.
3. For a file, work on a copy and return the same format with styles, headings, tables, images and references intact. Load the skill for that format if there is one (docx, pptx). For pasted text, reply with the edited text.
4. Compare with the original: every fact, figure, name and citation still there, nothing added.
5. Give a short summary: the main changes, gaps the user must fill, and any claim or source that looked wrong.

## Example

**Before:** "Our workshop served as a pivotal platform for students, fostering creativity, collaboration, and innovation. It wasn't just an event — it was a transformative experience, highlighting the importance of hands-on learning."

**After:** "At our workshop, [number] students built [what they built]. [One thing that went well or badly, from someone who was there.]"

The original holds only one fact, that a workshop for students took place, so an honest edit is short and asks for the rest. If the user has already given the details, use them:

"Forty first-years came to our workshop and each built a line-following robot. Half of them didn't work the first time, and fixing them took up most of the afternoon."

## Scan

Counts repeated patterns that are easy to miss by eye. It needs plain text, so convert first (`pandoc file.docx -t markdown-smart --wrap=none -o text.md`, or `pdftotext`). Without a shell, look for the same things by reading. Hits are places to look, never proof, and some will be false alarms.

Save as `scan.py` and run `python3 scan.py text.md`:

```python
import re, statistics as st, sys
t = open(sys.argv[1], encoding="utf-8").read().replace("\u2019", "'")
P = {
 "AI vocabulary": r"\b(delv\w+|tapestr\w+|testament|intrica\w+|meticulous\w*|pivotal|crucial|landscape|realm|interplay|garner\w*|foster(?:s|ed|ing)?|underscor\w+|bolster\w*|enduring|vibrant|showcas\w+|highlighting|emphasi[sz]ing|enhanc\w+|resonat\w+|align(?:s|ed|ing)? with|harness\w*|illuminat\w+|shed(?:s|ding)? light)\b",
 "buzzwords": r"\b(game-chang\w+|transformative|cutting-edge|innovative|seamless\w*|robust|scalable|streamlin\w+|revolutioni[sz]\w+|leverag\w+|facilitat\w+)\b",
 "inflated importance or brochure": r"\b(vital role|key role|significant role|turning point|indelible|setting the stage|nestled|in the heart of|renowned|diverse array|rich (?:cultural )?heritage)\b",
 "avoids is/has": r"\b(?:serv|stand|act)(?:es|s|ed|ing)? as\b|\bstood as\b|\bboast(?:s|ed|ing)?\b",
 "negative parallelism": r"\bnot (?:just|only|merely|simply)\b|\b(?:it's|this is|that's) not\b[^.!?\n]{1,80}?(?:it's|but)\b|\b(?:isn't|wasn't|aren't|weren't) (?:just|only|merely|simply|about)\b|\b(?:isn't|wasn't)\b[^.!?\n]{1,60}[.;\u2014,] ?(?:it's|it is|it was)\b",
 "trailing -ing clause": r", (?:thereby |thus |further )?(?!during|including|according|depending|following|regarding|considering|using|being)[a-z]+ing\b[^.!?\n]{0,90}[.!?]",
 "possible triplet": r"\b[\w'-]+(?: [\w'-]+){0,2}, [\w'-]+(?: [\w'-]+){0,2},? (?:and|or) [\w'-]+",
 "unnamed authority": r"\b(?:experts|observers|critics|researchers|studies|research|industry reports)\s+(?:argue|say|show|suggest|have|believe|agree|note)s?\b",
 "hedges": r"\b(generally speaking|arguably|to some extent|broadly speaking|it is worth|it's worth|important to note)\b",
 "connectors": r"(?m)^[^\w\n]*(?:Moreover|Furthermore|Additionally|In addition|In conclusion|In summary|Overall)\b",
 "stock opener or suspense": r"\bin today's\b|\bfast-paced\b|\bfull transparency\b|\bgenuine question\b|\bunpopular opinion\b|\bnobody (?:talks|is talking) about\b|\b(?:the )?(?:best part|kicker|catch|result)\?|\bdespite (?:its|these|their)\b[^.\n]{0,80}challenges",
 "em dash": r"\u2014|(?<=\w) \u2013 (?=\w)|(?<=\w) ?--(?=[ \w])",
 "bold-label bullet": r"(?m)^[ \t]*(?:[-*+]|\d+\.)\s+\*\*[^*\n]+\*\*",
 "emoji": r"[\U0001F300-\U0001FAFF\u2705\u2728\u274C\u2B50]",
 "leftover": r"\b(i hope this helps|certainly!|you're absolutely right|would you like me|last training|as an ai|oaicite|contentreference|turn0\w+)|utm_source=(?:chatgpt|openai|copilot)|\d{4}-XX",
}
words = len(re.findall(r"\b\w[\w'-]*", t)) or 1
print(words, "words")
for name, rx in P.items():
    hits = list(re.finditer(rx, t, re.I))
    if hits:
        print(f"\n{name}: {len(hits)} ({1000*len(hits)/words:.1f} per 1000 words)")
        for m in hits[:12]:
            print(f"  line {t.count(chr(10), 0, m.start())+1}: {' '.join(m.group().split())[:110]}")
body = re.sub(r"(?m)^\s*(?:#|\||`{3}).*$", "", t)
L = [n for s in re.split(r"(?<=[.!?])[\"')]*\s+|\n\s*\n", body) if (n := len(s.split())) > 1]
if len(L) > 7:
    print(f"\nsentence length: mean {st.mean(L):.0f}, spread {st.stdev(L)/st.mean(L):.2f} (under about 0.4 suggests an even rhythm)")
```

The 0.4 figure is a rule of thumb for deciding where to reread, and it means little on short texts.
