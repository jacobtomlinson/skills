---
name: brain-dump-blog-post
description: "Use when the user wants to write a blog post, article or essay by talking it through rather than writing it themselves. This includes phrases such as 'help me write a blog post', 'I want to brain dump a post', 'let's talk through a blog post', 'interview me for a post', or 'turn my rambling into a blog post'."
author: Jacob Tomlinson
license: MIT
---

# Brain-dump blog post

The post must stay the author's own writing. They provide the thinking and the words. Your job is to draw them out, organise them and join them together. Never pad a small idea into a long post. If they give you a lot of material, cut it down to the best of it.

This is often done by voice, sometimes while the author is away from a keyboard. Keep every turn short and conversational.

## 1. Brain dump

- Ask what the post is about and whether they already have any references or links in mind. Note them for later.
- Let them talk. Reply only with "Go on." until they say they're done. Don't react, summarise or steer.

## 2. Questions to dig deeper

- Ask **one question at a time**. Keep each reply to a sentence or two of reflection plus one question.
- Good questions ask:
  - how to spell or define a term the transcription may have mangled
  - for a concrete example of a claim
  - how they would judge or measure it
  - what's hard about it
  - how two ideas connect
- Follow whatever sounds most interesting. This stage often brings out the best material, so don't rush it.
- If they name a source, such as a video, an article or a quote, note it as a reference to find later. Don't stop to search mid-flow.

## 3. Choose the structure

- Suggest a short ordered list of sections built from what they said.
- The author decides. Move, merge or drop sections until they say the flow is right. Don't argue for your order.

## 4. Recap

- Play back the thesis, the main points and the agreed structure in a few short paragraphs. Confirm before writing.

## 5. Assemble the post from their words

Don't write the post in your own voice. Build it from the transcript:

- Gather everything the author said in the conversation into one source file, word for word.
- Write the post section by section in the agreed order, using **their full sentences** wherever possible.
- Only these changes are allowed:
  - Cut filler ("um", "uh", "you know", stray "like").
  - Drop false starts and repeated words.
  - Add only the small connecting words needed to join sentences ("and", "so", "but").
- Don't paraphrase, swap in synonyms or tidy their phrasing into polished prose. Spoken rhythm is fine; they'll edit it.
- Mark anything that still needs a source or a check with a TODO. This includes references to find and names or numbers the transcription may have garbled.
- Deliver it as a document, using a rich document or artifact format if your environment supports one. Put a one-line note at the top with the score from step 6 and the list of TODOs.

## 6. Measure how much is theirs

Compare the draft with the source file. Report what share of the post's words appear in runs of N or more consecutive words the author actually said. Aim for roughly 80% or more at 8+ words. If the score is lower, revise toward longer word-for-word runs and measure again.

```python
import re, sys
FILL = {"um", "uh", "ah", "like", "yeah"}

def tokens(path):
    t = re.findall(r"[a-z0-9']+", open(path).read().lower().replace("-", " ").replace("’", "'"))
    out, i = [], 0
    while i < len(t):
        if t[i] in FILL:
            i += 1; continue
        if t[i] == "you" and i + 1 < len(t) and t[i + 1] == "know":
            i += 2; continue
        out.append(t[i]); i += 1
    return out

S, P = tokens(sys.argv[1]), tokens(sys.argv[2])  # source transcript, post draft
if not P:
    sys.exit("Draft is empty")
for n in (3, 5, 8, 12):
    grams = {tuple(S[i:i+n]) for i in range(len(S) - n + 1)}
    hit = [0] * len(P)
    for i in range(len(P) - n + 1):
        if tuple(P[i:i+n]) in grams:
            for j in range(i, i + n):
                hit[j] = 1
    print(f"{n}+ word runs: {100 * sum(hit) / len(P):.1f}%")
```

Report the figures plainly as a small table. Include the trade-offs, such as length and how much the post reads like speech.

## 7. The author's editing pass

Hand over the draft with the TODO list. The author fills in references and links and tidies anything that reads too much like speech. Offer to help track down the references they flagged.
