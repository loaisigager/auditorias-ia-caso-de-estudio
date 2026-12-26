# Retail store audits with vision AI: case study

[Versión en español](README.md)

A Python system (≈6,400 lines) that prepares point-of-sale audits from each store's photos. **Vision models draft the audit, Python rules validate it, a person confirms anything doubtful, and a script fills in the survey on the phone app with adb + uiautomator, supervised with scrcpy.**

> **A real project for a confidential client** (a market research firm). By contract, the client's name, app, brands and store photos don't appear here. The phone in the video is an illustration, not the real app. The code is private.

![The script filling in the survey and stopping at a new question](media/llenado_celular.gif)

## Video: how it works, from the photos to the filled-in survey · 44 s

https://github.com/user-attachments/assets/98e0814c-acfd-4e84-a802-ab58803224c5

[Video file](https://loaisigager.github.io/auditorias-ia-caso-de-estudio/media/videos/automatizacion_en.mp4) · [Versión en español](https://loaisigager.github.io/auditorias-ia-caso-de-estudio/media/videos/automatizacion_es.mp4)

## The problem

Each audit means reviewing many photos of a store (storefront, fridges, shelves, prices) and answering a long survey on a phone app, by hand. It's slow, repetitive and easy to get wrong, and one wrong answer can invalidate the whole audit.

## How it works

```mermaid
flowchart LR
    A["1 · Download<br/>photos and data from the cloud<br/>verified with MD5"] --> B["2 · Filter<br/>right channel and GPS<br/>within 100 m"]
    B --> C["3 · AI draft<br/>vision models<br/>several reads + consensus"]
    C --> D["4 · Validator<br/>Python rules<br/>no AI"]
    D --> E["5 · Human review<br/>only what's doubtful"]
    E --> F["6 · Phone filling<br/>adb + uiautomator<br/>supervised with scrcpy"]
```

1. **Download.** Fetches the photos and the auditor's answers from cloud storage and verifies every file with MD5. Identical files are not downloaded again.
2. **Filter.** Confirms the sales channel and measures the distance between the photo's GPS and the store.
3. **AI draft.** A vision model checks whether the visit is valid (storefront, selfie, panoramic shots) and answers each display point. Product counts are read more than once: if the reads agree (±1) they're accepted; if not, they're marked **REVIEW**.
4. **Validator.** A script without AI checks that the result is consistent: doors vs. fridge type, counts vs. share of shelf, duplicated products, prices for products that aren't there, empty comments and coordinates outside the country.
5. **Human review.** A person confirms what was flagged and decides the doubtful cases.
6. **Phone filling.** A script reads each app screen with `uiautomator dump`, answers from the reviewed file, taps and types with `adb shell input`, and **checks every answer after marking it**.

## The phone script: stop instead of guessing

- **It stops on anything it doesn't know:** a question or option that isn't in the plan, an app warning, a product that doesn't show up. It saves its state and resumes from there once the person decides.
- **A person takes the last step:** the script never submits the survey; it stops at the final screen.
- **`plan` mode:** shows everything it's going to enter before touching the phone.
- **Hard-won lessons:**
  - `adb` can't type accented characters;
  - uiautomator adds punctuation and zero-width spaces that have to be normalized before comparing text;
  - some photos require the phone to stand upright;
  - the phone's IP changes and it has to be reconnected.

## Model evaluation

I compared vision models on the same audits, by quality and by the cost of a full audit:

| Model | Cost per audit | What it does well | Where it fails |
|---|---|---|---|
| claude-haiku-5-5 | ≈$0.06–0.13 | Best of the cheap ones: validates the visit and spots cancellations | Facing counts, sizes and some brands; repeats display points |
| kimi-k3 | ≈$1.20 | Best on judgment questions | Too expensive for the volume |
| qwen3.8-flash | ≈$0.05 | Cheap | Access, first position and fridge classification |
| glm-5.3-flash | ≈$0.27 | Sees the photos | Invents prices (7 of 10 wrong), contradicts itself, out-of-range coordinates |
| glm-5.3-flash-free | Free (for a limited time) | Some general questions | Confuses similar brands; doors and share of shelf |

I also ruled out seven models that don't accept images (including deepseek-v4-pro, glm-5.3 and minimax-m2.7).

**Bottom line:** no model counts facings reliably in dark photos or behind grilles. That always goes to human review, and the system is designed for it.

### Typical failures the system catches

- **Made-up prices** that look reasonable.
- **Out-of-range coordinates** when marking areas on a photo: they're fixed or dropped, never passed along silently.
- **Contradictory answers** between the comment and the questions.
- **Reasoning that burns the whole `max_tokens` budget:** with a 900-token limit, a model spent everything reasoning and returned no answer. Give it headroom and lower the reasoning effort.

## Cost control

- **One direct call vs. a team of agents:** for the same audit, 5 tool-using agents used ≈4.8 million input tokens (85% cached), about **20x** more than one direct call per question, for a similar result. I kept the direct calls.
- **Per-call limit:** with every photo, each call reached ~97,000 tokens, close to the threshold where the price goes up. Shrinking the images keeps it under.
- **Answer reuse:** if a query hasn't changed, the stored answer is reused; if it changed, the old one is set aside so stale data never mixes in.
- **No paid calls without approval:** every test of a new model starts with 3 or 4 photos (≈$0.01) before running a full audit.

## Stack

Python 3 (openpyxl, Pillow, NumPy, OpenCV) · vision model APIs (Anthropic format and chat completions) · adb + uiautomator · scrcpy · Excel as the exchange format · reproducible environment with Nix (devenv).

---

**German Ernesto Loáisiga Medina** · Web development, databases, AI and automation · Managua, Nicaragua · [github.com/loaisigager](https://github.com/loaisigager)
