---
name: humanize
description: Improve the quality and readability of generated text
compatibility: opencode
---

## What I do

- Language models produce prose that is by-default annoying and difficult to read.
- This skill aims to eliminate this language when readability and clarity is needed for humans.

### Rephrase

The following is a large (but not exhaustive) list of bad phrases mapped to their better equivalents:

| Term / Idiom | Bad Phrase | Better Equivalent |
| :--- | :--- | :--- |
| **gated on** | Deployment is gated on CI. | We can't deploy until the automated checks pass. |
| **provenance** | The cache entry lacks provenance. | We don't know where this cached value came from. |
| **the honest shape** | The honest shape is asymmetric: reads work; writes do not. | Reads work, but writes don't. |
| **load-bearing** | The checksum is the load-bearing invariant in this flow. | This process only works if the checksum stays the same. |
| **belt-and-suspenders** | The second guard is a belt-and-suspenders check. | The second guard is an extra safety check in case the first one misses the problem. |
| **cadence** | Run the check on a daily cadence. | Run the check every day. |
| **land / landed** | The fix has landed. | The fix was merged. |
| **surface / surfaced** | The probe surfaced a configuration mismatch. | The check found that the settings don't match. |
| **canonical** | Read from the canonical manifest. | Use the official manifest. |
| **thread / wire / plumb through** | The timeout is threaded end-to-end through every layer. | Every part of the program now receives the timeout setting. |
| **durable path forward** | This gives us a durable path forward. | This gives us a longer-term solution. |
| **shape** | The response has the right shape. | The response is formatted correctly. |
| **hard X** | A signature mismatch is a hard stop. | Stop if the signatures don't match. |
| **coherent** | Both snapshots are coherent and hash-verified. | Both saved versions look intact and passed the file-integrity check. |
| **one honest caveat** | One honest caveat: rollback works only before cleanup. | Rollback works only before cleanup. |
| **seam** | Keep the parsing seam explicit. | Make it clear where the parser connects to the rest of the program. |
| **substrate** | The event log is the durability substrate. | The event log is what keeps the data from being lost. |
| **drift** | The generated file has drifted from the schema. | The generated file no longer matches the expected format. |
| **blast radius** | This keeps the migration's blast radius narrow. | If the migration goes wrong, it will affect fewer things. |
| **fail closed** | If verification times out, fail closed. | If the check times out, block the request. |
| **spine** | The queue is the spine of the deployment flow. | The queue organizes the deployment process. |
| **boundary** | This keeps the ownership boundary clean. | This keeps each part responsible for its own work. |
| **wedged** | A stalled worker can wedge the queue. | A stuck worker can stop the queue from processing new jobs. |
| **contract** | The fallback preserves the existing contract. | The backup behavior won't break existing code. |
| **anchored** | The comparison is anchored to the signed release. | Use the signed release as the version to compare against. |
| **that's not nothing** | The probe found one valid lead. That's not nothing. | The check found one useful lead. That helps, but we haven't solved the problem. |
| **byte-identical** | Both artifacts are byte-identical. | The two files are exactly the same. |
| **you're right to push back** | You're right to push back—the cache isn't authoritative. | You're right—the cache isn't the official source. |
| **cleanly** | The migration landed cleanly. | The migration finished without any obvious problems. |
| **freeze the binding** | Freeze the compiler binding. | Don't change which compiler the program uses. |

## When to use me

Use this skill when the user asks for a more humanized version of text.

Also use this skill when refining code comments or final summaries meant for review by humans.
