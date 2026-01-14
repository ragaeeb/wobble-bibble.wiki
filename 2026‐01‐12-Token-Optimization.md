# Synthesis of AI Agent reviews for Token Optimization

After reviewing the feedback from Claude 4.5, Grok 4.1, and Kimi k2, a clear consensus has emerged: **The "Matrix" structure is superior, but the Draft implementation was dangerously underspecified.**

## Consensus: The "Missing Rules" Regression Risk
All agents flagged that I accidentally dropped critical "fine-print" rules during compression. Specifically:
1.  **Month Names** (Claude, Grok): The rule "Translate contextually, otherwise ALA-LC" was missing.
2.  **Book Titles** (Claude, Grok): The rule "Do not translate titles" was missing, inviting hallucinations like "The Authentic Collection of Bukhari".
3.  **Triggers** (Kimi, Grok): The `STATE LOGIC` for encyclopedia mixed dropped the explicit quote triggers (`qāla al-muṣannif`), creating a major mode-switching regression risk.
4.  **Override Ambiguity** (Claude): "Add-ons override this" is too vague for non-thinking models.

## Implementation Plan (Amended)

I will implement the **Matrix Structure**, but with the **Hardening Amendments** suggested by the Peer Reviewers.

### 1. Hardened Master Prompt (`TRANSLITERATION MATRIX`)
Instead of the generic draft, I will use this explicit version:

```markdown
TRANSLITERATION MATRIX:
1. SCOPE: Transliterate explicit Arabic-script Person/Place/Book-Titles to FULL ALA-LC (Add-ons define scope).
   - BOOK TITLES: Do NOT translate meanings; transliterate only.
   - MONTH NAMES: Translate to English only if explicitly a time marker; otherwise FULL ALA-LC.
2. LATIN INPUT: Preserve existing English/Latin spellings (do not "upgrade" diacritics) UNLESS matching GLOSSARY.
3. FORMAT:
   - al-Casing: Lowercase `al-` mid-sentence; Capitalize name after (`al-Salafīyyah`).
   - Tā Marbūṭah: `-ah` (pause/default); `-at` (construct state/iḍāfah).
   - Connectors: `b.` (mid-chain); `Ibn` (start/fixed-name element).
4. COUPLING: DO NOT output multi-word transliterations without immediate English: `translit (English)`.
```

### 2. Hardened Encyclopedia Prompt (`STATE LOGIC`)
I will restore the explicit triggers Kimi flagged as missing:

```markdown
STATE LOGIC (Priority: Isnad > Rijal > Fiqh > Narrative):
- ISNAD (Triggers: `ḥaddathanā`, `akhbaranā`, `ʿan`): Use FULL ALA-LC for names.
- RIJAL (Triggers: jarḥ/taʿdīl terms like `thiqah`, `ḍaʿīf`): Use `translit (English)` for ratings.
- QUOTE/WEAK (Triggers: `qāla al-muṣannif`, `yuqālu`, `zuiʿma`): Apply Quote Rules; do not Restructure.
- RESET: When chain ends (at `qāla`/`matn`), STOP Isnad/Rijal rules. Return to Narrative.
```

### 3. Glossary Optimization (Bonus)
I will also apply Claude's suggestion to densify the `LOCKED GLOSSARY` into a list format to save further tokens.

## Action Items
1.  Update `prompts/master_prompt.md` with the new **Hardened Matrix**.
2.  Update `prompts/encyclopedia_mixed.md` with the **Hardened State Logic**.
3.  Update `prompts/master_prompt.md` `LOCKED GLOSSARY` section.


# Token Optimization Plan (Round 6)

## Objective
Reduce token usage in `master_prompt.md` and `encyclopedia_mixed.md` without compromising logical strictness. By converting "prose instructions" into "logic/decision-matrices", we can save context window and potentially improve instruction following for "Thinking" models (which prefer structured data).

## Proposed Changes

### 1. Master Prompt (`master_prompt.md`)

**Current State (Line 5):**
> TRANSLITERATION: Isnad narrator names = FULL ALA-LC (diacritics). Rijal subject header = FULL ALA-LC. Any Arabic-script personal name/title/place anywhere = FULL ALA-LC (e.g., al-ʿUthaymīn), UNLESS the specific Add-on defines a narrower scope (Add-on overrides Master scope). Names/titles already in Latin/English in the input: keep as written (do not “upgrade” diacritics), except locked glossary terms may be normalized to ALA-LC. Book titles: keep as written if already Latin/English; if Arabic script, FULL ALA-LC; do not translate titles. Month names: translate to English only when explicitly a month name; otherwise keep as written (if Arabic script, FULL ALA-LC). DEFINITE ARTICLE: "al-" is always LOWERCASE unless it is the first token of a new sentence/line. PROPER NAME CASING: When a proper name follows "al-", CAPITALIZE the name (e.g., "al-Salafīyyah", "al-Shāfiʿī", "al-Bukhārī"). TA MARBUTA: Use -ah in pause/end form; use -at in iḍāfah/construct state when directly followed by a noun. Also: Taymiyyah (not Taymiyya). TRANSLATION COUPLING: Duʿāʾ is allowed to be fully transliterated for pronunciation, but MUST be immediately translated once. If you output any multi-word transliterated phrase (duʿāʾ / proverb / quote), immediately append its English meaning on the SAME LINE using "translit — English" or "translit: English" (no intervening text).

**Proposed (Logic Block):**
> TRANSLITERATION MATRIX:
> 1. SCOPE: Transliterate explicit Arabic-script Person/Place/Book-Titles to FULL ALA-LC (Add-ons override this).
> 2. LATIN INPUT: Preserve existing English/Latin spelling (do not "upgrade" diacritics) UNLESS it matches GLOSSARY.
> 3. FORMAT:
>    - al-Casing: Lowercase `al-` mid-sentence; Capitalize name after (`al-Salafīyyah`).
>    - Tā Marbūṭah: `-ah` (pause/default); `-at` (construct state/iḍāfah).
>    - Connectors: `b.` (mid-chain); `Ibn` (start).
> 4. COUPLING: Any transliterated phrase (duʿāʾ/quote) MUST be immediately translated: `translit (English)`.

**Savings**: ~50% reduction in characters for this section. Better readability.

### 2. Encyclopedia Mixed Prompt (`encyclopedia_mixed.md`)

**Current State**: Separate `PRIORITY MATRIX`, `GENRE TRIGGERS`, and `RULE RESET`.

**Proposed (Merged State Logic):**
> STATE LOGIC (Priority: Isnad > Rijal > Fiqh > Narrative):
> - ISNAD (Trigger: `ḥaddathanā`, `akhbaranā`, `ʿan`): Use FULL ALA-LC for names.
> - RIJAL (Trigger: Evaluation terms): Use `translit (English)` for ratings.
> - FIQH/CREED (Trigger: Ruling terms): Use `translit (English)`.
> - NARRATIVE (Default): Reset to Base state after chain ends (at `qāla`). Do NOT carry Isnad rules into Matn.

**Savings**: Removing redundant explanations of definitions.

## Regression Validation (Why it's safe)

1.  **Logic Preservation**: We are not removing rules, only de-duplicating the prose. "Isnad narrator names = FULL ALA-LC" matches "SCOPE: Transliterate... Person... FULL ALA-LC".
2.  **Explicit Casing**: The dangerous "al-Casing" rule is preserved as a bullet point, which is clearer than buried prose.
3.  **Ambiguity Reduction**: The "Decision Tree" format reduces the chance of the model missing a clause buried in a long paragraph.

## Next Steps
1.  Apply Master Prompt compression.
2.  Apply Encyclopedia compression.
3.  Verify no rule was accidentally dropped (e.g., "Month names" - rare but kept in general Scope).


# Hypothesis: Why IDs Are Repeated in Internal Q&A (e.g., P44, P50)

## 1. Observation
In segments that contain multiple speaker turns inside one Segment ID (e.g., Questioner/Shaykh/attendees), the model often outputs one line per turn and repeats the Segment ID on each line, e.g.:
```text
P44 - Questioner: ...
P44 - The Shaykh: ...
P44 - A man from the attendees: ...
```

## 2. Primary Hypothesis (Prompt-Driven; Not a Model Failure)
This behavior can be directly induced by the add-on rule in `prompts/encyclopedia_mixed.md`:
> INTERNAL Q&A: If segment has multiple turns, output one line per turn and REPEAT the Segment ID on each line.

The raw reasoning you provided matches that interpretation (the model explicitly states it should repeat the ID per line).

## 3. Secondary Hypothesis (Rule Collision Even When You Ask for “ID Only Once”)
Even if the add-on says “output Segment ID only once,” many models will still repeat IDs because of a local “satisfy constraints” strategy under conflict:

### A. Master prompt strongly implies “ID per output line”
The master contains:
- “Preserve Segment ID. … Preserve Segment ID as the first token.”
- “OUTPUT: SEGMENT_ID - English translation.”

When the add-on also demands “Start NEW LINE for speaker,” the model can reinterpret each speaker line as a separate “output line,” and then tries to satisfy the master rule by prefixing each line with the ID.

### B. Avoidance of “orphan lines”
Models (especially thinking models) are biased toward avoiding unlabeled lines because unlabeled lines can be mis-parsed or “lost” by downstream processing. So even when told “ID once,” they may choose the safer convention: repeat ID every line.

### C. “No restructuring” makes it worse
When told “do not restructure” plus “preserve Q&A turns,” the model may treat each turn as a required, atomic unit that must each independently satisfy the output schema.

## 4. Implication
If your requirement is strictly “one Segment ID per segment (once), with multiple speaker lines beneath it,” that formatting is inherently less robust with current constraints because it creates lines that do not match the explicit master schema (“SEGMENT_ID - …”).

## 5. What To Check Next (No Prompt Changes; Diagnostic Only)
- Confirm whether you are using the current `encyclopedia_mixed.md` text that explicitly requests ID repetition.
- If you are using an “ID only once” variant, check whether your master still says “SEGMENT_ID - …” as a per-line output schema; that alone will cause repeated IDs when the model emits multiple lines.
