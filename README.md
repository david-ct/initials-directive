# Initials directive: short links to any passage of text

Author: [david-ct](https://github.com/david-ct) · 30 December 2026

## Introduction

This proposal adds a second directive, `ini`, to the fragment directive syntax that [Text Fragments](https://wicg.github.io/scroll-to-text-fragment/) introduced. It identifies a passage by the first letter of each of its words, so one short code says both where the passage starts and how long it is.

```
Text:                          En un lugar de la Mancha
Text directive, full quote:    #:~:text=En%20un%20lugar%20de%20la%20Mancha   (43 characters)
Text directive, start and end: #:~:text=En,Mancha                            (18 characters)
This proposal:                 #:~:ini=euldlm                                (14 characters)
```

The start and end form is this short only when those words first appear on the page in this passage. Otherwise it needs more words or context.

**[Try the test page](https://david-ct.github.io/initials-directive/)**: select a passage to get its code, or type a code to find the passage. No browser supports the directive yet, so the page simulates it.

It complements the text directive and does not replace it. The page needs no changes and no element IDs.

## User-facing problem

People can link to a passage today, but the link is hard to use outside a click. Text directives repeat the quoted words and percent-encode spaces, accents and punctuation. The result is awkward to print, read aloud, copy by hand or fit in a short message.

URL shorteners reduce the length, but they hide the destination and stop working if the service closes.

### Goals

- Link to any passage with a suffix short enough to print, dictate or write by hand.
- Let a person work out the code by looking at the text, without a tool.
- Keep the link independent of third-party services and of the page's markup.
- Never highlight the wrong passage silently when a code is ambiguous.

### Non-goals

- Replacing the text directive, which remains better when the link should show what it quotes.
- Surviving every edit to the page.
- Supporting scripts that do not separate words with spaces, such as Chinese, Japanese and Thai, in this first version.
- Defining a citation format for books. The same code could serve one, but that belongs in a separate document.

## Proposed approach

The syntax mirrors the text directive, with codes in place of words:

```
#:~:ini=[prefix-,]start[,end][,-suffix]
```

The examples below all apply to this sentence: "En un lugar de la Mancha, de cuyo nombre no quiero acordarme, no ha mucho tiempo que vivía un hidalgo…"

| Need | Directive | Selects |
| --- | --- | --- |
| A phrase | `ini=euldlm` | En un lugar de la Mancha |
| A long passage | `ini=euldlm,nqa` | En un lugar … no quiero acordarme |
| A single word, using context | `ini=eu-,l,-dlm` | lugar |

### Building a code

1. A word is an unbroken run of letters, digits and combining marks. Everything else separates words, including apostrophes and hyphens. Soft hyphens are ignored.
2. Take the first character of each word, in lowercase.
3. Remove its diacritics, so `é` becomes `e` and `ñ` becomes `n`. Korean syllables stay whole.

| Text | Code |
| --- | --- |
| L'home d'Àger és ñandú | `lhdaen` |
| don't well-known 2026 3.14 | `dtwk231` |

### Matching

1. Tokenize the document's visible text with the rules above.
2. Find every place where `start` matches, along with `prefix` and `suffix` if present.
3. If `end` is present, extend the selection to the first `end` that follows, and that is followed by `suffix` if there is one.
4. If exactly one passage matches, scroll to it and highlight it.
5. If none or several match, do not scroll or highlight. The browser may tell the user why.

Step 5 differs from the text directive, which uses the first match. Initials carry less information than words, so an unexpected second match is more likely and should not be hidden.

### Compatibility

The Text Fragments draft allows for further directives, and its parser skips the ones it does not know. A browser that supports only `text` should therefore open the page normally. Both can also be combined, separated by `&`, although that gives up the short length.

### Dependencies on non-stable features

The proposal depends on the fragment directive syntax (`:~:`). It ships in the major browser engines, but its specification is a WICG draft and not a W3C standard.

## Evidence

Six initials identified more than 99% of passages in documents of up to 5,000 words. We measured this on two public-domain novels, *Don Quijote* (Spanish) and *Emma* (English), using 30 random excerpts per row.

| Text | Excerpt length (words) | 3 initials | 4 initials | 5 initials | 6 initials | 8 initials |
| --- | --- | --- | --- | --- | --- | --- |
| Don Quijote | 1,000 | 69.1% | 95.8% | 99.5% | 99.9% | 100.0% |
| Don Quijote | 5,000 | 31.6% | 86.0% | 98.0% | 99.7% | 100.0% |
| Emma | 1,000 | 70.0% | 96.0% | 99.4% | 99.7% | 99.9% |
| Emma | 5,000 | 34.5% | 87.2% | 98.2% | 99.6% | 99.8% |

The directive was about 40–45% shorter than the shortest text directive we found for the same passage. Both sides could use context or a start–end range. The text directive only had to match the passage first, as browsers do, while the code had to match it alone. Figures are median characters, including `#:~:`, for 1,000 random passages per row in 5,000-word excerpts.

| Passage length (words) | Don Quijote, `text` | Don Quijote, `ini` | Emma, `text` | Emma, `ini` |
| --- | --- | --- | --- | --- |
| 3 | 25 | 14 | 24 | 14 |
| 6 | 25 | 14 | 24 | 14 |
| 12 | 26 | 14 | 24 | 14 |
| 30 | 26 | 15 | 25 | 15 |
| 100 | 28 | 15 | 26 | 15 |

These are two novels, not web pages. Repetitive text such as legal terms, forms and navigation menus should perform worse and still needs testing. No user research has been done yet.

## Alternatives considered

| Alternative | Advantage | Why it falls short here |
| --- | --- | --- |
| Text directive with a minimal start and end | Already supported, readable | About 1.7 to 1.9 times as long, and percent-encoding makes it hard to dictate or copy by hand |
| Hash of the passage | Fixed length, detects any edit | A person cannot compute or check it, and it needs a separate length |
| Paragraph or word number | Very short | Breaks when anything is added earlier in the page, and counting is error-prone |
| First two letters of each word | Fewer collisions | Doubles the code to save one or two words |
| URL shortener | Shortest | Depends on a third party and hides the destination |
| JavaScript library on each site | Needs no browser change | Works only on sites that install it |

The closest precedent is the last kind. The New York Times' Emphasis identified each paragraph with a [six-letter key](https://deanebarker.net/tech/blog/generating-automatic-bookmarks-in-text/): the initials of the first three words of its first and last sentences. This proposal extends the idea to any passage on any page.

## Accessibility, internationalization, privacy and security

### Accessibility

Browsers should expose the match to assistive technology exactly as they do for the text directive. When a code fails to match, any message should be available to screen readers too.

### Internationalization

- **Latin, Greek and Cyrillic:** the rules apply directly. Non-Latin initials are percent-encoded in the URL, which reduces the saving.
- **Arabic and Hebrew:** attached articles and prepositions make many words share an initial, so codes will probably need to be longer. This is untested.
- **Chinese, Japanese and Thai:** out of scope until there is a word-splitting rule that every browser applies identically.

### Privacy and security

The directive should inherit every restriction of the text directive. These include user involvement in the navigation, top-level documents only, isolation from cross-origin openers, matching time that does not reveal the result, and the `force-load-at-top` opt-out.

Initials add one risk of their own. If an attacker could detect whether a match happened, guessing a passage letter by letter would take far fewer attempts than guessing whole words. A minimum number of initials per directive, counting context, would limit this. The right minimum needs security review.

The code also hides what it quotes. A reader cannot tell from the link which passage they will see, so browsers may want to show the matched text.

## Open questions

1. Is a 40–45% shorter link enough to justify a second directive, or is the ability to write a link by hand the stronger case?
2. Should the name be `ini`, which is short, or `initials`, which is clearer?
3. When several passages match, should the browser do nothing, or offer the user a choice?
4. How should a link reveal that the page has changed? Replacing a word with another that has the same initial goes unnoticed.
5. What is the minimum code length?
6. Can a code cross paragraph boundaries, or only a start–end range?

## Stakeholder feedback

No browser vendor or other stakeholder has been consulted yet. This proposal is the first request for feedback.

## Reference implementation

This JavaScript implements the rules above on plain text and passes the examples in this document. It does not cover page rendering, visible-text extraction or the security restrictions.

```js
const WORD = /[\p{L}\p{N}][\p{L}\p{N}\p{M}\u00AD]*/gu;

function initial(word) {
  const first = [...word.normalize("NFC").toLowerCase()][0];
  if (/\p{Script=Hangul}/u.test(first)) return first;
  return [...first.normalize("NFKD")][0];
}

const tokenizeCode = s => [...s.normalize("NFC").toLowerCase()].map(initial);

export function tokenize(text) {
  return [...text.matchAll(WORD)].map(m => ({
    initial: initial(m[0]), start: m.index, end: m.index + m[0].length,
  }));
}

export function parse(value) {
  const parts = value.split(",").map(p => decodeURIComponent(p));
  const prefix = parts[0].endsWith("-") ? parts.shift().slice(0, -1) : "";
  const suffix = parts.at(-1)?.startsWith("-") ? parts.pop().slice(1) : "";
  if (parts.length < 1 || parts.length > 2 || parts.includes("")) return null;
  return { prefix, start: parts[0], end: parts[1] ?? "", suffix };
}

// Returns { start, end } character offsets, or null if there is no match
// or more than one.
export function find(text, value) {
  const d = parse(value);
  if (!d) return null;
  const words = tokenize(text);
  const [prefix, start, end, suffix] =
    [d.prefix, d.start, d.end, d.suffix].map(tokenizeCode);
  const at = (code, i) =>
    i >= 0 && code.every((c, k) => words[i + k]?.initial === c);
  const hits = [];
  for (let i = 0; i < words.length; i++) {
    if (!at(start, i) || !at(prefix, i - prefix.length)) continue;
    let last = i + start.length; // index just past the selection
    if (end.length) {
      while (last < words.length &&
             !(at(end, last) && at(suffix, last + end.length))) last++;
      if (last >= words.length) continue;
      last += end.length;
    } else if (!at(suffix, last)) continue;
    hits.push({ start: words[i].start, end: words[last - 1].end });
    if (hits.length > 1) return null;
  }
  return hits[0] ?? null;
}
```

## References

- [Text Fragments draft](https://wicg.github.io/scroll-to-text-fragment/), WICG
- [Generating Automatic Bookmarks in Text](https://deanebarker.net/tech/blog/generating-automatic-bookmarks-in-text/), Deane Barker, on the New York Times' Emphasis
- [WICG proposals repository](https://github.com/WICG/proposals)
- [W3C TAG explainer template](https://github.com/w3ctag/explainers/blob/main/template.md)
