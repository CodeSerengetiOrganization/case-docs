# Temporary tech note — Reply shapes that pass the packet-evidence check

**Type:** Temporary tech note  
**Project:** CASE — Scored EOL cause list  
**Date:** 2026-12-26  
**Written by:** Kai, for discussion with Jonathan  
**Code tested:** `case` branch `feature/15-the-top-cause-must-cite-packet-evidence`, commit `5139460` plus the uncommitted oversized doc id fix  
**Delete when:** Jonathan decides each question below, and Issue 08 has the decisions and the open rows.

Issue: [07-the-top-cause-must-cite-packet-evidence.md](../issues/07-the-top-cause-must-cite-packet-evidence.md)  
Design: [07-01](../design/07-01-the-top-cause-must-cite-packet-evidence-direct-build.md)  
Rule: [07-cite-or-drop-model-reply.md](07-cite-or-drop-model-reply.md)

## The problem

`RankService.checkPacketEvidence()` is correct for the reply shape in Design 07-01. `TC-01` to `TC-07` use that shape, and they pass.

The model can write other shapes. The Task in `packet/task.txt` does not name a shape. For some of those shapes, a fake id reaches `model_text` with no warning.

We did not see a live reply with a bad shape. The live reply in Design 07-01 has the expected shape.

## How I tested

I called the compiled `checkPacketEvidence()` method directly from a scratch program. The packet evidence ids were `{1, 32}`. I did not call the model, and I did not change the repository.

## Results

"Unsafe" means that CASE ships text that it did not check. "Safe" means that CASE drops a cause or returns unknown. "Wrong" means that no fake id ships, but the reply breaks an AC or loses information.

| # | Reply shape | What CASE returned | Result |
|---|---|---|---|
| 1 | No blank line between causes. `#1` cites Doc 1. `#2` cites only Doc 999. `#3` has none. | All three causes, with Doc 999 and no warning. | **Unsafe** |
| 2 | The separator line between causes has spaces. `#2` cites only Doc 999. | Both causes, with Doc 999 and no warning. | **Unsafe** |
| 3 | Windows line endings. `#2` cites only Doc 999. | Both causes, with Doc 999 and no warning. | **Unsafe** |
| 4 | Short id list: `Doc 1, 999`. | `Doc 1, 999` and no warning. | **Unsafe** |
| 5 | Range: `Doc 1-32`. Ids 2 to 31 are not in the packet. | `Doc 1-32` and no warning. | **Unsafe** |
| 6 | No blank line between causes. `#1` has none. `#2` cites Doc 32. | Unknown. AC 2 requires CASE to promote `#2`. | **Wrong** |
| 7 | Blank line after the cause name. | Matching Docs and Reason, without the cause name. | **Wrong** |
| 8 | Causes use `1)` and `2)`. `#1` drops. | The next cause keeps the number `2)`. | **Wrong** |
| 9 | The number is inside the bold text: `**2. rust**`. `#1` drops. | The next cause keeps the number `2.` | **Wrong** |
| 10 | Plural label: `Docs 1, 32`. | Unknown. | Safe, but CASE loses a good cause |
| 11 | Ids on the lines below Matching Docs. | Unknown. | Safe, but CASE loses a good cause |
| 12 | Packet header shape: `Doc 1:, Doc 999:`. | Keeps Doc 1, strips Doc 999, adds the warning. | Correct |

Row 8 is a likely shape, because `packet/candidates.txt` numbers the causes with `1)` and `2)`.

## Why this happens

There are three causes in the code:

1. **Split on blank lines.** The code splits the reply on two or more newlines. If that separator is missing, two causes become one block. The code then checks only the first Matching Docs line in the block. Rows 1, 2, 3, 6, and 7.
2. **The regex reads only the number directly after `Doc`.** The code does not see other numbers on the line. If the code sees no fake id, it ships the original line. Rows 4, 5, 10, and 11.
3. **The renumber step knows only `1.` at the start of the line.** Rows 8 and 9.

The common fault: when CASE cannot read a part of the reply, it can ship that part. The rule in tech note 07 is "cite or drop". CASE must drop the text that it cannot read.

All 11 unexpected rows start with free text. CASE does not tell the model which shape to use, so Java must guess. Free text explains why CASE cannot read a reply. It does not explain why CASE ships the part that it did not read. That second fault is in our Java code.

## Structured reply: how it works

A structured reply is a JSON reply that follows a schema. CASE sends the schema as a setting in the API request. A rule `.md` file or the Task text cannot do this job.

| Way | What it is | Is it strict? |
|---|---|---|
| Rule `.md` file or Task text | Words that the model reads. | No. The model can ignore the words. |
| Schema in the API request | A setting that the Gemini server applies while the model writes. | Yes, for the rules that Gemini supports. The server blocks each token that breaks the schema. A token is a small piece of text. |

The Task text stays. The Task tells the model what to decide. The schema controls how the model writes the answer.

### Example

I wrote these examples by hand. They are not output from a real model call. The packet ids are 1, 2, 32, and 33.

`GeminiLlmClient.generate()` adds the format next to the token limit:

```json
"generationConfig": {
  "maxOutputTokens": 2048,
  "responseFormat": {
    "text": {
      "mimeType": "APPLICATION_JSON",
      "schema": {
        "type": "array",
        "items": {
          "type": "object",
          "properties": {
            "cause": { "type": "string" },
            "matching_doc_ids": {
              "type": "array",
              "items": { "type": "integer", "enum": [1, 2, 32, 33] }
            },
            "reason": { "type": "string" }
          },
          "required": ["cause", "matching_doc_ids", "reason"]
        }
      }
    }
  }
}
```

The model returns the causes in rank order:

```json
[
  { "cause": "probe / pin icing", "matching_doc_ids": [], "reason": "High humidity on the day of the spike." },
  { "cause": "pin head rusting", "matching_doc_ids": [32, 33], "reason": "Past cases link rust to switch failures." }
]
```

CASE drops icing, because icing has no id. CASE writes the rank numbers, so rust becomes `#1`. The drop, strip, promote, and unknown rules do not change.

### Rules for the doc ids

| Rule | What it does | Gemini support |
|---|---|---|
| `type: integer` | Allows whole numbers only. | Supported |
| `minimum`, `maximum` | Allows a number range only. A fake id inside the range still passes. | Supported |
| `pattern` | Checks the text shape. `Doc 999` still matches `^Doc \d+$`. | Unclear. The API reference lists it for strings. The guide does not list it. |
| `enum` | Allows only the ids in the list. CASE builds the list from `packetEvidenceIds` for each packet. | Supported for integers |

`enum` is the best choice, because the schema then does not allow a fake id. The same rule can limit `cause` to the names in `packet/candidates.txt`. [Issue 08](../issues/08-the-model-returns-a-structured-rank-reply.md) owns that check too.

### Limits

- **Java still checks each id.** The Gemini guide tells the application to validate the values. A different vendor can have different rules.
- **The schema controls the form, not the truth.** The model can choose a real id that does not support the cause.
- **Gemini can reject a complex schema with HTTP 400.** The guide names a long `enum` list as one reason. Our list grows with each solved case for the product.
- **CASE needs a rule for JSON that it cannot read.** I propose the unknown reply.
- **We did not test this.** The facts come from the Gemini documentation. We must first make one real call with `gemini-3.5-flash-lite` and a full packet.

Sources, read on 2026-12-26: [Gemini structured output guide](https://ai.google.dev/gemini-api/docs/structured-output) · [Gemini generateContent reference](https://ai.google.dev/api/generate-content)

## Options

| Option | What we do | For | Against |
|---|---|---|---|
| A | Fix the Java check in E4. | E4 keeps its promise: no fake id in Matching Docs. The change stays in one method. | The parser still reads free text. A new shape can still lose a good cause. |
| B | Ship E4 now. Move the problem to Issue 13. | E4 merges sooner. | Issue 13 changes the prompt, and the prompt is not the wall. Rows 1 to 5 stay unsafe until someone fixes Java. |
| C | Use the structured reply above. | It removes the text parser. With `enum`, the schema does not allow a fake id. The operator screen (E6) gets data, not one block of text. | It changes the model call and the reply contract. That is a new cut. Java must still check each id. |

## Decision

Jonathan decided on 2026-12-26: the structured reply (option C) is the next ticket. It is not in E4. See [Issue 08](../issues/08-the-model-returns-a-structured-rank-reply.md).

Jonathan also decided on 2026-12-26: E4 does not fix rows 1 to 11. For now, we treat the shape of the model reply as stable. Issue 08 owns these rows.

**The accepted risk:** If the model changes the reply shape before Issue 08 lands, CASE can ship a fake id with no warning. No screen calls the rankings API today. Finish Issue 08 before the operator screen (Issue 10).

## Questions for Jonathan

These questions are for Issue 08. The E4 questions are closed.

1. **Test call:** Do we make one real call with a full packet before we write the design?
2. **Reply contract:** Does the spike path return a `causes` list in place of `model_text`, or does CASE build `model_text` from the checked data? I prefer `causes`, because no screen uses `model_text` yet.
3. **Reason text:** CASE does not check ids in the Reason line. Issue 07 defines a fake id only in Matching Docs. Is that still correct for Issue 08?
