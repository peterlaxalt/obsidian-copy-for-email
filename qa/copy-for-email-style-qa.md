---
purpose: QA sheet for the "Copy for email" command (copy-as-html plugin). Run the command on this whole note, paste into a Gmail draft, and compare against the notes under each heading.
---

# Heading 1: email style QA

Body paragraph. Regular text, **bold**, *italic*, ***bold italic***, ~~strikethrough~~, and `inline code`. A second sentence so the line wraps and you can check line height across two or three lines of ordinary prose in the pasted email.

## Heading 2: highlights

==Plain highlight (yellow)==

==🟡 Yellow highlight==

==🔴 Red highlight==

==🟠 Orange highlight==

==🟢 Green highlight==

==🔵 Blue highlight==

==🟣 Purple highlight==

==Highlight with `code` inside it==

**==Bold highlight==** and a highlight that wraps across lines: ==this highlighted run is long enough that it should wrap onto a second line in the email, and each line should keep its rounded ends==.

## Heading 2: links

A plain link: [Weee](https://www.sayweee.com). A bold link: **[Weee](https://www.sayweee.com)**. An italic link: *[Weee](https://www.sayweee.com)*.

A Jira-style link inside a sentence: [PEP-21385](https://sayweee.atlassian.net/browse/PEP-21385) ([dWeb][Tracking] example summary).

A link inside a longer highlight (should keep the highlight, dark underlined link): ==see [the PIE doc](https://pie.sayweee.net) for details==

### Heading 3: highlighted links become buttons

**[==View on PIE ->==](https://pie.sayweee.net)**

**[==🟡 Yellow button==](https://pie.sayweee.net)**

**[==🔴 Red button==](https://pie.sayweee.net)**

**[==🟠 Orange button==](https://pie.sayweee.net)**

**[==🟢 Green button==](https://pie.sayweee.net)**

**[==🔵 Blue button ->==](https://pie.sayweee.net)**

**[==🟣 Purple button==](https://pie.sayweee.net)**

==[Highlight outside the link](https://pie.sayweee.net)==

[==Not bold, highlight inside the link==](https://pie.sayweee.net)

Inline highlighted link (small pill, not a big button): the full write-up is [==🔵on PIE==](https://pie.sayweee.net) if you want the charts, and the ticket is [==🟢PEP-21385==](https://sayweee.atlassian.net/browse/PEP-21385).

#### Heading 4: answer markers

**==🟢Yes.==** Answer sentence after a green marker, as used in replies.

**==🟢Mostly a tracking change.==** A longer marker followed by text.

## Heading 2: arrows

Text arrows become symbols: A -> B, B <- A, A <-> B, A => B, and a longer A --> B.

Arrows in code stay as typed: `a -> b` and `x => x + 1`.

## Heading 2: lists

- Bullet one
- Bullet two with **bold** and a [link](https://www.sayweee.com)
    - Nested bullet
    - Nested bullet two
- Bullet three

1. Numbered one
2. Numbered two
    1. Nested numbered
3. Numbered three

- [ ] Open task
- [x] Done task

## Heading 2: quotes

> A quoted question, the way replies quote the asker, with **one bold phrase** to check bold still works inside a quote. It runs long enough to wrap onto a second line so the left bar can be checked.
>
> Second paragraph inside the quote, with a [link](https://www.sayweee.com) and **bold**.

## Heading 2: tables

| Per day | Before | After |
|---|---|---|
| Sessions | ~10.3K | ~16.3K |
| From brand-new devices | 359 | 4,437 |
| Orders | 763 | 1,391 |

| **Ticket** | **What it is** | **People** |
| --- | --- | --- |
| **[PEP-18062](https://sayweee.atlassian.net/browse/PEP-18062) (Web render optimization)** | A long description cell that should wrap inside the column | Wendeng Zhao |
| **[GRO-5922](https://sayweee.atlassian.net/browse/GRO-5922) (Example summary)** | Cell with `code` and ==a highlight== | |

Highlighted header cells color their column:

| Metric | ==🔵Before== | ==🟢After== |
|---|---|---|
| Sessions | ~10.3K | ~16.3K |
| Orders | 763 | 1,391 |

Highlighted first cells color their row:

| Channel | Oct | Nov |
|---|---|---|
| ==🔴Weibo== | 469 | 83 |
| Other Ads | 101 | 26 |
| ==🟡Web Ads== | 210 | 205 |

## Heading 2: code block

```js
const answer = "code blocks keep their own colors";
const double = (x) => x * 2; // arrows in code are not replaced
console.log(answer, double(2));
```

## Heading 2: tags and rule

A #tag in a sentence.

---

Text after a horizontal rule.

Peter

Sources: this line should render small and gray (metrics.sessions_details, PIE, Jira).
