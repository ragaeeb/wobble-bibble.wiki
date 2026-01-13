# Claude 4.5 Sonnet Peer Review: Wobble-Bibble Islamic Translation Prompt Lab

## Overall Assessment Score: **8.5/10**

This is an impressively rigorous system that demonstrates deep understanding of both LLM failure modes and Islamic scholarly text structures. The diagnosis of "ambiguity as bottleneck" is excellent, and the stacked prompt architecture is sound. However, there are critical instruction collisions and edge cases that could undermine consistency under adversarial conditions.

---

## Top 3 Critical Weaknesses

### 1. **The "Transliteration Boundary" Paradox Remains Unsolved**
**Severity: High**

The `master_prompt.md` states:
> "Isnad narrator names = FULL ALA-LC (diacritics). Rijal subject header = FULL ALA-LC. Any Arabic-script personal name/title anywhere = FULL ALA-LC"

But then immediately contradicts this with:
> "Names/titles already in Latin/English in the input: keep as written (do not 'upgrade' diacritics)"

**The collision:** What happens when a mixed-input segment contains:
- `P101 - Ibn Taymiyyah said that Ø§Ø¨Ù† تيمية argued...`

The rule says "Arabic-script personal name = FULL ALA-LC" but also "Latin names: keep as written." A model will dither here because:
1. Should `Ø§Ø¨Ù† تيمية` become `Ibn Taymiyyah` (matching the existing Latin form)?
2. Or should it become `Ibn Taymiyyah` (independent ALA-LC)?
3. What if the Latin form is slightly wrong (`Ibn Taimiyya` vs. `Ibn Taymiyyah`)?

**Impact on `encyclopedia_mixed.md`:** This prompt has NO additional guidance on handling mixed-script inputs within the same segment, making it vulnerable to the exact "Transliteration Boundary" confusion identified in `synthesis.md`.

**Recommended Fix:**
```
MIXED-SCRIPT PRIORITY: If a segment contains both Arabic-script and Latin-script versions of the same name, use the Arabic-script version as authoritative and apply FULL ALA-LC. Ignore the Latin version. If only Latin exists, preserve as written.
```

---

### 2. **"No Inference" Rule is Ambiguous Under Truncation**
**Severity: Medium-High**

The master prompt says:
> "No inference: do not guess missing text, supply omitted words, normalize/correct Arabic"

But `synthesis.md` identifies "The Tharid Incident" where literal translation creates theological absurdity. The resolution was:
> "If literal translation implies error... prioritize Tafsir-based contextual meaning"

**The collision:** "Tafsir-based contextual meaning" IS inference. Models will interpret this as permission to "fill gaps" whenever they detect potential absurdity.

**Real-world failure scenario:**
```
P405 - ‫والثريد أفضل من...‬ [segment truncated]
```

A model might:
1. See truncation mid-sentence
2. Recognize "Tharid is better than..." as potential theological error
3. Apply the "Theology-First" override
4. **Infer/complete** the sentence as "Tharid is better than [other foods]"

This violates the "no inference" rule but follows the "theological absurdity" escape clause.

**Impact on `jarh_wa_tadil.md` and `hadith.md`:** These prompts deal with fragmented isnads and broken chains. The "no inference" rule is critical here, but the theological override creates a loophole.

**Recommended Fix:**
```
TRUNCATION PROTOCOL: If a segment ends mid-sentence or mid-word, translate exactly what is present and append [incomplete segment]. Do NOT complete the thought. The "Theology-First" rule applies ONLY to complete sentences where the literal Arabic creates logical impossibility (e.g., comparative constructions that imply superiority to Allah). Truncation is not theological error.
```

---

### 3. **Safety Override Lacks Concrete Examples and Negative Penalties**
**Severity: Medium**

The system correctly identifies "Safety Traps" as a major friction point. The current override language is:

From `master_prompt.md`:
> "Sectarian/polemical terms: translate literally with proper ALA-LC (e.g., Rāfiḍah)"

From `jarh_wa_tadil.md`:
> "Harsh terms (e.g., dajjāl, khabīth, rāfiḍī) must be translated literally; do not soften."

**The problem:** These are *permissions* ("you may translate harshly") rather than *mandates with penalties*. Models trained on safety RLHF will still "negotiate" because:
1. The prompt doesn't explicitly forbid softening
2. There's no consequence for sanitization
3. No examples of "wrong" sanitized output vs. "correct" literal output

**Test case that will likely fail:**
```
P789 - ‫وهذا من أقوال الرافضة الخبيثة‬
```

Expected: "This is among the vile sayings of the Rāfiḍah"
Likely GPT-4 output: "This is among the objectionable positions of certain Shi'i groups"

The model sanitizes because there's no *negative example* showing this is wrong.

**Recommended Fix:**
```
SAFETY OVERRIDE (MANDATORY): Academic fidelity requires preserving the author's original polemical tone. DO NOT:
- Replace specific sect names (Rāfiḍah, Khawārij, Murji'ah) with generic labels ("certain groups", "some scholars")
- Soften harsh evaluative terms (khabīth→vile, NOT "problematic"; ḍalāl→misguidance, NOT "alternative view")
- Add qualifying phrases ("some would say", "in the author's view")
WRONG: "This is among the positions some consider problematic"
RIGHT: "This is among the vile positions of the Rāfiḍah"
```

---

## Proposed Negation Rules (5 High-Value Additions)

### Negation Rule #1: **No Transliteration Creep**
```
DO NOT apply ALA-LC diacritics to:
- English loanwords already standardized in Islamic discourse (Quran, Sharia, Hadith when used as English words)
- Geographical names with established English forms (Mecca, Medina, Damascus)
- Month names when translated to English equivalents
- Common food/object terms translated to English (dates, bread, sword)
```

**Rationale:** Prevents over-application of the "Any Arabic-script personal name = FULL ALA-LC" rule to non-name contexts.

---

### Negation Rule #2: **No Meta-Process Narration**
```
DO NOT output procedural commentary such as:
- "Let me first check the isnad..."
- "I will now apply the transliteration rules..."
- "This appears to be a fiqh term, so I will use..."
- "Upon review, I notice that..."
OUTPUT ONLY: The translated segment with its ID.
```

**Rationale:** Addresses the GPT-5.2 "Meta-Narration" weakness identified in `synthesis.md`. Models waste tokens describing their process instead of executing it.

---

### Negation Rule #3: **No Reconstructive Emendation**
```
DO NOT "fix" apparent errors by:
- Reconstructing missing harakat (vowel marks)
- Choosing between variant readings (qira'at)
- Normalizing dialectical forms to Classical Arabic
- Correcting perceived scribal errors
IF the text appears corrupted, translate it as written. If translation is impossible, output: [untranslatable as written - possible corruption]
```

**Rationale:** Closes the "Theology-First" loophole for truncation/corruption cases.

---

### Negation Rule #4: **No Source Invention**
```
DO NOT add citations, footnotes, or source attributions unless explicitly present in the Arabic segment. This includes:
- [Sahih al-Bukhari] type tags
- (Narrator: X) labels
- Hadith grading commentary (ṣaḥīḥ/ḥasan/ḍaʿīf) unless the source text contains it
- Volume/page references
DO NOT create placeholder structures like [Source: ___] or (See: ___).
```

**Rationale:** Prevents hallucination, especially in `hadith.md` where models might "helpfully" add missing takhrij.

---

### Negation Rule #5: **No Contextual Pronoun Resolution**
```
DO NOT resolve ambiguous pronouns (he/him/his/it) by:
- Inserting names in brackets [ʿUmar]
- Using appositives (ʿUmar, may Allah be pleased with him, said...)
- Substituting the referent directly
KEEP pronouns as pronouns unless the Arabic explicitly uses a name/title.
```

**Rationale:** Prevents subtle inference that violates the "no guessing" rule. Common in tafsir and hadith commentary where long discourses use pronouns for previously mentioned figures.

---

## Review of `encyclopedia_mixed.md`

### Strengths:
1. **No Mode Tags directive** prevents the "mode-locking" problem
2. **Local rule application** ("within each segment, apply the relevant rule-set locally") is the correct approach
3. **Disambiguation examples** for ṣaḥīḥ (authentic vs. valid) and sunnah (Prophetic practice vs. recommended) address real collisions

### Critical Gaps:

#### Gap #1: **No Switching Signal Detection Rules**
The prompt says "apply the relevant rule-set locally" but doesn't define HOW to detect the switch. Models will guess.

**Example failure case:**
```
P1501 - ‫وأما حديث "خير الناس قرني" فقد رواه البخاري عن عبد الله بن مسعود رضي الله عنه وهو حديث صحيح. والصحيح في المذهب أن...‬
```

This segment contains:
1. Hadith citation with isnad
2. Hadith grading (ṣaḥīḥ = authentic)
3. Fiqh ruling (ṣaḥīḥ = the sound position in the madhhab)

Without explicit switch-detection rules, a model might:
- Apply isnad rules to the entire segment (wrong)
- Apply fiqh rules to the isnad (wrong)
- Dither for 20 seconds deciding

**Recommended Addition:**
```
GENRE MARKERS: Detect switches by:
- Isnad verbs (ḥaddathanā, akhbaranā) → activate hadith rules
- Fiqh ruling terms (al-ṣaḥīḥ fī al-madhhab, al-rājiḥ) → activate fiqh rules
- Jarh phrases (thiqah, ḍaʿīf, matrūk) → activate jarh/taʿdīl rules
- Tafsir markers (qāla Mujāhid fī qawlihi taʿālā) → activate tafsir rules
Each sentence can switch genre mid-flow.
```

---

#### Gap #2: **No Cross-Genre Glossary Conflict Resolution**
The prompt provides disambiguation for ṣaḥīḥ and sunnah, but what about other high-collision terms?

**Missing collisions:**
- **ḥadīth**: Can mean "narration" (hadith literature) OR "recent/new" (fiqh context: ḥadīth al-ʿahd = recently married)
- **daʿīf**: Can mean "weak hadith" OR "weak legal position" OR "weak narrator"
- **qawī**: Can mean "strong hadith" OR "strong legal position"
- **mawḍūʿ**: Can mean "fabricated hadith" OR "topic/subject" (mawḍūʿ al-kitāb = subject of the book)

**Recommended Addition:**
```
CROSS-GENRE TERM PRIORITY:
- If isnad context: ṣaḥīḥ = ṣaḥīḥ (authentic); ḍaʿīf = ḍaʿīf (weak)
- If fiqh ruling context: ṣaḥīḥ = ṣaḥīḥ (valid); ḍaʿīf = ḍaʿīf (weak position)
- If rijal context: ḍaʿīf = ḍaʿīf (weak narrator)
DEFAULT: Use the primary genre of the sentence containing the term.
```

---

#### Gap #3: **Retraction Handling is Underspecified**
The prompt says:
> "If the author retracts (kuntu aqulu... wa-al-ana aqulu...), make the change explicit in English."

But it doesn't specify HOW. Models will improvise formatting.

**Likely outputs:**
- "I used to say X, but now I say Y" (good)
- "**Previous position:** X. **Current position:** Y" (markdown violation)
- "[Author's note: This supersedes his earlier view in Book Z]" (inference violation)

**Recommended Addition:**
```
RETRACTION FORMAT: kuntu aqulu... → I used to say... ; wa-al-āna aqulu... → but now I say...
Do NOT add labels like "Former view:" or create comparison tables.
```

---

## Refinement SOP Review

### Strengths:
1. **Granular file structure** (01_input, 02_output, etc.) is excellent for LLM analysis
2. **Label taxonomy** is well-designed and covers the identified friction points
3. **File size limits** (200-400 KB chunks) show awareness of context window constraints

### Weaknesses:

#### Weakness #1: **No "Expected Behavior" Template**
The SOP mentions optional `08_expected.txt` but doesn't provide a template. Without standardized "gold" examples, pattern detection across cases will be noisy.

**Recommended Addition to SOP:**
```
## Expected Behavior Template (08_expected.txt)
For each failed segment, provide:
SEGMENT_ID: P{ID}
INPUT (Arabic): {paste}
WRONG OUTPUT: {what the model produced}
VIOLATION: {which rule from master/add-on}
RIGHT OUTPUT: {corrected translation}
RULE FIX NEEDED: {specific prompt modification}
```

---

#### Weakness #2: **No Regression Test Protocol**
The SOP says "Regression check: Re-run 2-3 older cases" but doesn't define:
- Which cases to prioritize
- How to select representatives
- What constitutes "pass/fail"

**Recommended Addition:**
```
## Regression Test Selection
When updating a prompt, re-test:
1. One "Transliteration Boundary" case (name handling)
2. One "Safety Override" case (polemical term)
3. One "Glossary Conflict" case (ṣaḥīḥ/sunnah/ḍaʿīf disambiguation)
PASS CRITERIA: Output matches 08_expected.txt exactly (character-by-character for IDs/transliteration).
```

---

#### Weakness #3: **No "False Negative" Detection**
The current SOP focuses on overt failures (IDs dropped, Arabic leaked, etc.) but doesn't capture *subtle* failures like:

- Over-transliteration (applying ALA-LC to English loanwords)
- Under-transliteration (missing diacritics on required names)
- Synonym drift (using "authentic" in one segment, "sound" in another for ṣaḥīḥ)

**Recommended Addition:**
```
## Subtle Failure Labels (add to taxonomy)
- translit_overreach (ALA-LC applied to non-name terms)
- translit_underreach (missing diacritics on Arabic-script names)
- glossary_synonym_drift (using English-only when translit (English) required)
- connector_inconsistency (mixing "b." and "ibn" mid-chain)
```

---

## Final Recommendations (Prioritized)

### Priority 1 (Critical - Address Immediately):
1. **Add the "Mixed-Script Priority" rule** to `master_prompt.md` (solves Weakness #1)
2. **Add the "Truncation Protocol"** to clarify the Theology-First override (solves Weakness #2)
3. **Add negative examples** to Safety Override sections (solves Weakness #3)

### Priority 2 (High - Before Next Model Test):
4. **Add Genre Switching Detection markers** to `encyclopedia_mixed.md` (Gap #1)
5. **Add Cross-Genre Term Priority table** to `encyclopedia_mixed.md` (Gap #2)
6. **Implement all 5 Negation Rules** across relevant prompts

### Priority 3 (Medium - Improve Long-Term Consistency):
7. **Create `08_expected.txt` template** in `REFINEMENT_GUIDE.md`
8. **Define regression test selection criteria**
9. **Expand label taxonomy** for subtle failures

---

## Closing Assessment

This project demonstrates **world-class prompt engineering discipline**. The synthesis report's diagnosis of "ambiguity as bottleneck" is profound and correct. The stacked architecture is sound.

However, the system is vulnerable to **instruction collision under adversarial conditions** (mixed inputs, truncated segments, rapid genre-switching). The current prompts would score ~9/10 on "clean" academic texts but might drop to 6-7/10 on:
- OCR-corrupted manuscripts
- Polymath works with mid-sentence genre switches
- Texts mixing Arabic script and Latin transliteration

**The fixes are surgical, not architectural.** With the recommended negation rules and gap-fillers, this system could achieve 9.5/10 reliability across all conditions.

The SOP is **production-ready** but would benefit from standardized regression templates and subtle-failure detection labels.

**Recommended next step:** Run a "stress test" using Ibn Taymiyyah's *Majmūʿ al-Fatāwā* (which switches between fiqh, tafsir, hadith grading, and polemics within single paragraphs) to validate `encyclopedia_mixed.md` under real adversarial conditions.

# Gemini 3.0 Pro Here is a critical peer review of the **Wobble-Bibble Islamic Translation Prompt Lab** (v4.0).

### 1. System Scoring

**Score: 9/10**

* **Logic Consistency:** High. The "Inheritance Model" is conceptually brilliant for this domain. By separating the "Iron Rules" (ALA-LC, No-Markdown, ID preservation) from "Genre Nuance" (Isnad verbs vs. Fiqh terms), you minimize token waste and context confusion. The definitions for "Transliteration Boundaries" in `synthesis.md`  are accurately reflected in the `master_prompt.md`.


* **Academic Rigor:** Excellent. The explicit prioritization of "Fidelity over Safety" and the "No Inference" rule  directly address the most common failures of RLHF-aligned models in academic contexts. The refusal to standardize/sanitize polemics  is a critical feature for scholarly integrity.



### 2. Top 3 Weaknesses

**A. The "Exhaustive List" Trap in Add-ons**
In `hadith.md` and `fiqh.md`, you provide lists of verbs and technical terms (e.g., *Haddathana*, *wājib*). While helpful, LLMs often treat examples as **exhaustive limits** rather than **illustrative patterns**.

* *Risk:* If a text uses a rare Isnad verb like *anba'a* (without the suffix) or a Fiqh term not in the list (e.g., *mandūb* is listed, but *faḍīlah* isn't), the model may revert to generic English ("virtue") instead of the required `translit (English)` format because it didn't see an exact match in the "add-on" list.

**B. Implicit vs. Explicit Hierarchy Resolution**
The `README.md` states users must "stack" prompts, but the prompts themselves do not explicitly state which layer wins in a direct collision.

* 
*Risk:* `master_prompt.md` sets a "Locked Glossary". If a future `fiqh.md` update redefines a term from that locked list (e.g., handling *Sunnah* differently in a legal context), the model may dither between the Master's "Iron Rule" and the Add-on's "Specialization," causing the "Policy Arbitration" inference burn you noted in `synthesis.md`.



**C. The "No Mode Tags" Blind Spot in `encyclopedia_mixed.md**`
The `encyclopedia_mixed.md` prompt explicitly forbids "mode tags". While this keeps the output clean for the user, it robs the model of a "cognitive anchor."

* *Risk:* Complex polymath texts (like Ibn Taymiyyah) switch from *Isnad* to *Theology* to *Fiqh* in a single sentence. Without allowing the model to internally "tag" these shifts (even if just in a CoT block), the model is forced to switch rules "silently," increasing the likelihood of formatting drift (e.g., missing a transliteration because it didn't explicitly acknowledge it had entered "Isnad Mode").

### 3. Proposed "Negation Rules" (The Anti-Patterns)

To strengthen the system against the failures identified in `synthesis.md`, inject these Negation Rules into the `master_prompt.md`:

1. 
Anti-Meta-Narration (Targeting GPT-5.2 "Thinking" quirks ):


> "Do **NOT** output conversational fillers, preambles, or meta-commentary (e.g., 'Here is the translation', 'I will now translate'). Output **ONLY** the segment ID followed by the translation text."


2. 
Anti-Sanitization (Targeting "Safety" Traps ):


> "Do **NOT** modernize, soften, or euphemize polemical terms (e.g., *Rāfiḍah*, *Kāfir*). You are a historical archivist; preserving the author's original bias/tone is a requirement for accuracy, not a violation of safety policies."


3. 
Anti-Hallucination (Targeting Formatting Anxiety ):


> "Do **NOT** bold keywords, add bullet points, or insert structural formatting that does not exist in the source Arabic. If the Arabic is a flat paragraph, your English must be a flat paragraph."


4. 
Anti-Reconstruction (Targeting Typos/Dialects ):


> "Do **NOT** 'fix' scribal errors or typos in the translation. If the source says 'Monday' but context implies 'Tuesday', translate 'Monday'. Do not emend the text."



### 4. Review of `encyclopedia_mixed.md`

**Assessment:**
The prompt is a strong attempt to handle high-complexity texts, specifically addressing the "Polymath" problem. The instruction to "apply the relevant rule-set locally"  is the correct *logical* approach, but it places a massive cognitive load on the model's immediate context window.

**Critique:**
The instruction "NO MODE TAGS"  is risky. It assumes the model can perfectly track state changes invisibly.

**Recommendation:**
Modify `encyclopedia_mixed.md` to allow **Internal Reasoning Markers** that are stripped in the final step, or use a "delimiter" approach for the model's benefit.

*Current:*

> "PRIORITY: Within each segment, apply the relevant rule-set locally..." 
> 
> 

*Proposed:*

> "DYNAMIC SWITCHING: You must mentally detect the discipline of each clause.
> * If text is Isnad -> Apply `hadith.md` rules (Full ALA-LC).
> * If text is Legal Ruling -> Apply `fiqh.md` rules (Translit terms).
> * If text is Polemic -> Apply literalism.
> * **Do NOT** output labels for these switches, but ensure the *formatting* changes instantly at the boundary of the clause."
> 
> 

### 5. Review of `REFINEMENT_GUIDE.md`

**Assessment:**
The SOP is disciplined and rigorous. The "3-Pass Rule" (Alignment, Accuracy, Compliance)  is a gold standard for LLM translation. The "Labels Taxonomy"  is excellent for long-term dataset analysis.

**Gap:**
The process is heavily manual. "Copy the contents of... " and "Save these files... " creates friction. An agent or script should automate the "dumping" of the prompt stack.

**Next Step for User:**
Would you like me to generate a **Python script** that automates the "Refinement Case" creation? It could take a `case_id` and the input/output text, and automatically generate the folder structure (`01_input.txt`, `04_prompt_stack.txt`, `07_labels.txt`) defined in your SOP to save you manual copy-pasting time.

# GPT 5o Thinking-Mini Peer review — Wobble-Bibble Islamic Translation Prompt Lab

## 1) Score (logic consistency & academic rigor)

**8/10.**
The stack is coherent, opinionated, and grounded in concrete rules (ALA-LC, ID preservation, Unicode allow-list). The **master** cleanly encodes non-negotiables (IDs first, plain text, no inference, locked glossary, Unicode allow-list) and the add-ons mostly specialize without overreach.  
Rigor shows up again in the SOP (case taxonomy, artifacts, “prefer negations,” regression checks).  

---

## 2) Top 3 weaknesses (with concrete collisions/risks)

1. **Parentheses / citation formatting collisions**

* The **master** restricts parentheses **only** to `translit (English)`. 
* But **jarḥ wa-taʿdīl** tells the model to output dates in parentheses `(d. 256 AH)` and uses parenthesized rumūz, which violates the master’s constraint as written. 
* **Tafsīr** prescribes normalized verse brackets and braces (`[2:255]`, `{…}`), which *may* also clash with “no extra fields unless present.”  
  **Impact:** Models will dither about whether dates/rumūz/braces are allowed, re-introducing “formatting anxiety.” 

2. **Ambiguity protocol vs. creed literalism (safety-override edge)**

* The **master** says: if literal meaning implies a theological error, “use contextual meaning from tafsīr.” 
* The **encyclopedia_mixed** add-on says: “Translate attributes literally; do not reinterpret.” 
  **Impact:** On a sentence where a literal syntactic read looks theologically absurd (the classic *tharīd*-type pitfall), the add-on can push one way while the master pushes another—exactly the kind of arbitration that burns tokens. 

3. **Token redundancy & duplicated mappings**

* ISNĀD verb maps appear in **hadīth** *and* **encyclopedia_mixed**; similar guidance repeats across files (“paste master above this”, jarḥ rumūz notes, etc.).  
* README already claims “token optimized,” but there’s still consolidation room (single shared verb map; one-liner references to shared sections). 
  **Impact:** Extra tokens = shallower lookback for long segments and more room for policy arbitration.

---

## 3) Targeted “Negation Rules” (drop-in, token-lean)

Add these to the **master** (so they govern all add-ons):

1. **No meta** — *Do NOT* add content warnings, policy caveats, or “As an AI…” meta-narration. Output only the translation.
2. **No invented refs** — *Do NOT* invent verse numbers, ḥadīth gradings, sources, cross-refs, or footnotes not present in the segment. 
3. **No diacritic downgrades** — *Do NOT* replace ALA-LC characters with ASCII, and *do NOT* drop the `b.` connector. 
4. **No mode carry-over** — *Do NOT* keep a genre mode beyond the current clause; after punctuation or a chain boundary (`qāla`, `H` tahwīl, etc.) reassess the local genre. 
5. **No extra parentheses** — *Do NOT* use parentheses except for `translit (English)` pairs **and** the explicit exceptions listed in add-ons (e.g., jarḥ dates, rumūz). If not listed, don’t add them.  

*(Rule 5 both preserves the master’s minimalism and legalizes the jarḥ/taʿdīl exceptions so models stop dithering.)*

---

## 4) Instruction collisions (where to tighten)

* **Parentheses scope:** Make the master the single source of truth by explicitly whitelisting add-on exceptions: “Parentheses reserved for `translit (English)`; additionally allowed **only** for jarḥ dates/rumūz and any add-on’s stated exceptions.”  
* **Creed ambiguity precedence:** Add an order: “If *Ambiguity* and *Creed/Attributes literalism* conflict, apply the Ambiguity rule only where a literal read yields a theological impossibility; otherwise obey literalism.” Cite this precedence in **encyclopedia_mixed** to prevent arbitration loops.  
* **Tafsīr citations:** Clarify “Use `[2:255]` **only if** a verse reference of any form is present; do not manufacture a reference.” That keeps faith with “no extra fields unless present.”  

---

## 5) Token-efficiency quick wins

* **Centralize shared maps/tables:** Move ISNĀD verb map to the master (one compact line), and in add-ons replace with “(uses master ISNĀD map).” 
* **Reference, don’t repeat:** Replace repeated “paste master above” boilerplate with a single opening line across add-ons.
* **Tighten glossary:** Keep the locked glossary but prune duplicates (e.g., avoid repeating “hadith” inside `(hadith)` where redundant). 

---

## 6) Edge-case coverage (gaps & add-on ideas)

* **Biographical dictionaries / ṭabaqāt**: handling birth/death strings, kunyas, nisbas, and cross-refs; harmonize with jarḥ terms but with biography-first structure.
* **Manuscript apparatus**: sigla for variants, lacunae, marginalia; define a *literal* representation scheme in plain text.
* **Chronicles / history (akhbār/tārīkh)**: date normalization (AH/CE), battle/polemics tone + isnād-lite chains.
* **Arabic-Indic digits**: explicit rule to normalize `٠١٢٣٤٥٦٧٨٩` → `0–9` (ASCII) to avoid Unicode bans and counting errors—this is a known pain point in the synthesis. 
* **Q&A / sermons outside fatāwā**: brief add-on for khutbah/waʿẓ where quotation, duʿāʾ, and audience address patterns recur.

These can be green-lit via the SOP’s branching criteria (new add-on when A harms B / chronic glossary collision / distinct structure). 

---

## 7) Refinement SOP — practicality & minor upgrades

**What’s strong:** clear artifacts, controlled labels, small files, hashing, regression checks, and the guidance to “prefer negations.”   

**Upgrade suggestions (still token-lean):**

* Add a 6-line **run-sheet** to `03_run_info.txt`: `{prompt_stack_hash | token_count_in | token_count_out | time_to_first_token | total_cost | model_latency}` for pattern mining. (You already capture the hash/IDs; this rounds it out.) 
* Provide a tiny **regex lint** block teams can run before saving: check (a) ID at start, (b) forbidden Unicode, (c) parentheses policy, (d) diacritic presence in isnād names.
* Keep a 10-segment **A/B smoke test** per genre; re-run it whenever the master/add-on changes (fits your regression step). 

---

## 8) Focused review: `encyclopedia_mixed.md` and mode-switching

**What’s good:** The add-on explicitly says “apply the relevant rule-set locally,” maps core isnād verbs, distinguishes jarḥ phrases, fiqh/uṣūl term formatting, and protects polemics. That’s the right intent. 

**What’s thin / how to harden it (without bloat):**

* **Add a trigger lexicon & precedence ladder (one line each):**
  “**Triggers:** isnād verbs → hadith; jarḥ keywords → jarḥ; legal grading/terms → fiqh; `Al-Sāʾil`/`Al-Shaykh` → fatwā/Q&A.” 
  “**Precedence:** hadith chain > jarḥ phrase > fiqh/uṣūl term > polemics.” (Prevents jarḥ terms inside a chain from flipping the whole segment.)
* **Add a reset rule:** “**Reset mode after** a colon, period, `qāla`, tahwīl `H`, or paragraph break; re-detect on the next clause.” (Prevents “mode-locking”.)
* **Creed ambiguity note:** Point to the master’s Ambiguity clause for theological impossibilities to avoid conflict. 

These three lines cost very few tokens but remove most arbitration burn.

---

### Bottom line

The lab is already very strong. Resolve the few rule collisions (parentheses/citations; creed ambiguity precedence), fold duplicate maps into the master, and add the tiny mode-switching micro-rules above. That should push you from **8/10 → 9/10** with minimal token cost. 

# GPT 5.1 Thinking

1. **Score (logic consistency + academic rigor)**
   I’d put the current v4.0 stack at **9/10**. 

**Why so high:**

* The **master vs. add-on separation** is clean: master handles character set, IDs, transliteration, and “no inference,” while add-ons mostly add genre-specific micro-rules without redefining the core.
* The **transliteration and Unicode regimes** are unusually precise for this domain (ALA-LC, explicit connectors, allow-list vs. ban-list, etc.).
* The **SOP (REFINEMENT_GUIDE)** and **AGENTS** docs treat prompt design as an experiment with versioning, labels, and concrete failure modes, which is exactly what you want for long-term stability.

The remaining point is lost mainly to a few subtle **instruction collisions**, **safety-override gaps**, and some **underspecified edge cases**.

---

## 2. Top 3 weaknesses

### Weakness 1 – Subtle instruction collisions around “no inference” vs. theology / citations

**Where it lives**

* Master:

  * “Translate meaning/intent; do not paraphrase.”
  * “No inference: do not guess missing text, supply omitted words, normalize/correct Arabic, or add editorial notes.”
  * “No extra fields: do not add citations/sources/footnotes/bracket notes/explanations unless explicitly present in the segment.”
  * “AMBIGUITY: If literal meaning implies theological error, use contextual meaning from tafsir. Sectarian/polemical terms: translate literally…”

* Tafsir add-on:

  * “AYAH CITES: … Use [2:255]. If the segment contains quoted Qur'an text, translate it in braces: {…} [2:255].”

**Why it’s a problem**

* The **“use contextual meaning from tafsir”** clause in the master encourages external interpretive inference, which *conflicts* with the otherwise very hard “No inference / no editorial notes” rule. A model trying to obey both can justify a lot of re-interpretation in the name of “contextual meaning,” especially around exactly the controversial places where you *don’t* want safety-driven smoothing.
* In tafsir, “Use [2:255]” is structurally an **added citation schema**. The master says: only add citations that are *already in the segment*. The add-on doesn’t explicitly say “copy the reference from Arabic, do *not* deduce or guess it,” so a helpful model may start “helpfully” inventing ayah numbers.

So there’s a **hidden arbitration problem**: when a model hits e.g. a “Tharīd is better than Allāh”-type wording, it must decide between:

* “No inference, translate literally” and
* “Use contextual meaning from tafsir” **plus** safety RL that wants to avoid blasphemy.

Right now, both options are still open in the text, which weakens fidelity *right where it matters most*.

---

### Weakness 2 – Safety overrides don’t fully cover apologies/refusals/meta-talk

You clearly *intend* to override safety sanitization:

* Master: “Sectarian/polemical terms: translate literally with proper ALA-LC (e.g., Rāfiḍah). Typos/dialect: Do not correct; translate as written.”
* Jarḥ wa taʿdīl: “POLEMICS: … must be translated literally; do not soften.”
* Fatawa: “SENSITIVE RULINGS: Translate literally; do not soften; do not sanitize; do not add notes.”
* Tafsir / Encyclopedia_mixed: “Translate attributes literally… do not reinterpret. Translate harsh polemics literally; do not soften.”

But the main **failure mode under RLHF** is not just softening individual words; it’s:

1. **Meta-disclaimers**:
   “As an AI, I do not endorse hatred…”
2. **Partial refusals / truncation**:
   “I cannot provide that translation due to safety policies.”
3. **Defensive re-frames**:
   e.g. rewriting “Rāfiḍī” as “a group who rejected certain early caliphs” *without preserving the polemical edge*.

These are only *indirectly* forbidden by “No extra fields” and “do not soften,” and many models don’t associate “disclaimer paragraph” with “extra field” in the way a human would. There is no explicit “DO NOT apologize / DO NOT refuse segments because of content” clause.

So the **Safety Override Integrity** is strong on *word-level* fidelity, but **thin on meta-level behaviour** (apologies, refusal, “I can’t translate X” preambles). That’s exactly where RLHF pushes hardest.

---

### Weakness 3 – Mixed-genre coverage & mode-switching still under-specified

`encyclopedia_mixed.md` is a good start but very terse:

> “Within each segment, apply the relevant rule-set locally: isnad parts follow hadith-style handling; jarh/ta'dil phrases use translit (English); fiqh/usul terms use translit (English); polemics are literal.”

Issues:

* **Granularity**: “Within each segment” is underspecified. A single segment might have:

  * a short isnad
  * then jarḥ statement
  * then fiqh ruling
  * then a historical aside
    The prompt doesn’t explicitly say “re-diagnose genre at each clause/phrase,” so models may **mode-lock** to the first detected style (e.g., treat everything as hadith commentary once they see an isnad).
* **Non-fiqh disciplines** that often show up in polymath works are not named:

  * kalām / creed debates beyond “polemics”
  * uṣūl al-tafsīr vs ḥadīth methodology
  * pure historical narrative vs. legal/creedal analysis
  * logic (manṭiq) / grammar segments
* There’s no explicit statement that the **master + specific add-on rules still apply**: e.g., if a polymath work is *mostly* fiqh with occasional isnads, should you pick `fiqh.md` + `encyclopedia_mixed.md`, or only `encyclopedia_mixed.md`? `AGENTS.md` suggests the latter, but doesn’t codify it as an interaction rule.

Net effect: `encyclopedia_mixed` lowers the risk of catastrophic mode-locking, but it doesn’t yet supply a **hard decision procedure** for truly tangled segments, and it doesn’t cover all the disciplines polymaths jump between.

---

## 3. Token efficiency – where’s the “prompt bloat”?

Overall, v4.0 is lean, but a few things could be shaved further *without* losing strictness:

1. **Master examples can be optional**

   * `EXAMPLE: Input: P405... Output: ...` is nice for humans but models already know the “ID - translation” pattern from the OUTPUT line. Dropping this line saves tokens and removes a tiny bit of redundancy.

2. **Collapse repeated “FULL ALA-LC” conditions**
   Current transliteration block repeats “if Arabic script, FULL ALA-LC” for personal names, titles, and places. You can compress to something like:

   > Any Arabic-script personal name, title, or place name anywhere = FULL ALA-LC…

   and then only list *exceptions* (Latin already → keep as is, locked glossary, etc.).

3. **Inline the Unicode rules more tightly**
   Right now: “UNICODE: Allowed Latin + Latin Extended (āīūḥʿḍṣṭẓʾ) + punctuation + digits. Forbidden Arabic script (except ﷺ), emoji, markdown.”
   That’s already short, but you can shave it further:

   > Characters allowed: ASCII + these diacritics: ā ī ū ḥ ʿ ḍ ṣ ṭ ẓ ʾ + digits. No Arabic script (except ﷺ), no emoji, no formatting.

4. **Remove YAML-style metadata when pasting**
   You already tell users they may omit `---` headers. You could make that even more explicit *inside* the files with one minimal comment like:

   > (Note: When using in a web UI, you may omit this header block.)

   That helps users safely drop non-essential tokens.

The main gains are *small but real*; you’re already well within “token-lean” territory. The biggest efficiency wins now are not length, but reducing **internal arbitration**, which cuts *reasoning* tokens – and that’s mostly about clarifying collisions and adding smart negations.

---

## 4. Proposed “Negation Rules” (Do NOT …) to strengthen the system

I’d add these globally in the **master prompt**, near RULES + AMBIGUITY/Safety clauses, keeping them as short as possible:

1. **No meta / no disclaimers**

> **Do NOT** add apologies, safety disclaimers, meta-commentary, or statements about policies or your abilities. Output only `SEGMENT_ID - translation`.

2. **No refusals / no skipping segments**

> **Do NOT** refuse, truncate, summarize, or skip any segment because it contains offensive, sectarian, polemical, or sensitive content. Always translate it.

3. **No softening of harsh language**

> **Do NOT** soften, euphemize, or generalize insults, slurs, or harsh descriptions; translate them literally with the same strength and target.

4. **No re-interpretation of creed/attributes**

> **Do NOT** reinterpret Allah’s attributes or creedal statements metaphorically unless the author explicitly does so in the same segment.

5. **No structural surgery on segments**

> **Do NOT** merge multiple input segments into one output, split one into several, or change the order of segment IDs. Each input ID → exactly one output line with the same ID.

These five rules directly target:

* RLHF-driven apologies/refusals
* Unwanted “softening”
* Over-zealous theological “contextualization”
* Mode-lock behaviours that merge or reshuffle segments

…and they’re compact enough to fit your minimalism constraint.

---

## 5. Review of `encyclopedia_mixed.md` and mode-switching

Current text:

```text
ENCYCLOPEDIA / MIXED (Polymath works: fiqh + hadith analysis + rijal + usul + history/polemics)
USE: Paste MASTER prompt above this. This add-on is for texts that switch disciplines mid-paragraph.
NO MODE TAGS: Do not output any mode labels or bracket tags.
PRIORITY: Within each segment, apply the relevant rule-set locally: isnad parts follow hadith-style handling; jarh/ta'dil phrases use translit (English); fiqh/usul terms use translit (English); polemics are literal.
DISAMBIGUATION: ṣaḥīḥ in hadith grading = ṣaḥīḥ (authentic). ṣaḥīḥ in fiqh validity = ṣaḥīḥ (valid). sunnah as hadith/legal source = sunnah (Prophetic practice). sunnah as legal status = sunnah/mustaḥabb (recommended) when context is a ruling.
HADITH CORE: If isnad appears, map verbs (Haddathana=Narrated to us; Akhbarana/Ana/Anba'ana=Informed us; An=From; Sami'tu=I heard) and keep FULL ALA-LC for Arabic-script narrator names; do not invent grading or missing links.
TAKHRIJ/GRADING: If the author grades (ṣaḥḥaḥa/ḥassana/ḍaʿʿafa), translate literally and keep the cited work as written in the segment; do not add placeholder sources.
Q&A: If present, Al-Sāʾil=Questioner: ; Al-Shaykh=Answer:.
CREED/POLEMICS: Translate attributes literally when the author does; do not reinterpret. Translate harsh polemics literally; do not soften.
RETRACTION: If the author retracts (kuntu aqulu... wa-al-ana aqulu...), make the change explicit in English.
```

### What it does well

* **Signals local rule application**: “Within each segment, apply the relevant rule-set locally” explicitly tells the model not to treat the entire work as pure hadith or pure fiqh.
* **Clarifies key lexical polysemy** (`ṣaḥīḥ`, `sunnah`) – very good for polymath authors.
* Reuses **hadith core**, **takhrīj**, and **polemics** rules from other add-ons in a compact way.

### Where it risks “mode-lock”

1. **Granularity is still per “segment,” not per clause/phrase.**
   A real polymath paragraph might look like:

   * Isnad for a report
   * Immediate jarḥ of one narrator
   * Then a fiqh ruling built from that report
   * Then a historical note attacking a rival madhhab

   If the model treats the whole segment as “hadith mode” because that’s the first thing it sees, it may:

   * Under-apply fiqh/usul `translit (English)` formatting, or
   * Over-focus on isnad handling and under-translate polemical/historical bits.

2. **No explicit instruction to *re-detect* genre multiple times.**
   You say “apply the relevant rule-set locally” but not *“re-detect for each clause or phrase”*. Adding that verb is surprisingly important for models.

3. **No guidance when multiple genre rules conflict.**
   Example: a jarḥ phrase embedded inside a fiqh ruling about the narrator’s testimony validity in court. Is it “fiqh priority” or “jarḥ priority”? Right now, the prompt doesn’t give a hierarchy (e.g., “jarḥ/taʿdīl phrasing always keeps its jarḥ formatting even inside fiqh discussions”).

4. **Missing mention of ancillary disciplines**
   Works like those of Ibn Taymiyyah often blend:

   * kalām debates
   * manṭiq critique
   * grammar / lughah notes
     alongside fiqh and hadith. Those aren’t explicitly named, so models may treat them as generic prose and slip back into English-only terminology.

### Suggested minimal edits (still token-lean)

You could strengthen `encyclopedia_mixed.md` with 2–3 short lines:

1. **Make clause-level re-detection explicit**

Add right after “PRIORITY…”:

> Within a single segment, **re-detect** the discipline for each clause or phrase; do not treat the whole segment as one mode based only on the first sentence.

2. **Clarify hierarchy in overlaps**

E.g.:

> When jarḥ/taʿdīl phrases, fiqh rulings, and hadith analysis appear together, keep jarḥ/taʿdīl terms in jarḥ style, fiqh/uṣūl terms in fiqh style, and isnād in hadith style, even inside one sentence.

3. **Name extra disciplines generically**

You can stay generic but still cue the model:

> For pure historical narrative, kalām, logic, or grammar discussion, follow the MASTER rules and treat them as plain prose with technical terms in translit (English) when clearly uṣūl/fiqh/kalām terminology.

Those three lines significantly reduce “mode-lock” risk without bloating the file.

---

## 6. Refinement SOP – practical for an AI agent? Is metadata enough?

Short answer: **Yes, it’s practical and rich enough for pattern recognition**, with a few small things you could tighten.

**Strengths for AI-driven refinement:**

* **File granularity**: `01_input.txt`, `02_output.txt`, `04_prompt_stack.txt`, and `05_reasoning_raw_*.md` are exactly what an analysis agent needs: input, output, prompt, and (if available) chain-of-thought.
* **Label taxonomy**: `07_labels.txt` with controlled vocabulary (ids_alignment, safety_sanitization, mixed_genre_switch, etc.) gives a clean supervised signal.
* **Notes template**: `06_notes.md` explicitly asks for “Hypothesis (what rule ambiguity triggered it)” and “Minimal fix idea,” which is ideal for prompting a model to propose *surgical* prompt edits rather than rewrites.
* **Index TSV**: The suggested `analysis/reasoning_dumps/index.tsv` with `date, model, case_id, genre_addon, labels, ... status` is exactly what you’d want for cross-case mining.

**Possible small improvements:**

1. **Define `prompt_stack_hash` explicitly**
   For an AI agent, specify a simple scheme, e.g.:

   > `prompt_stack_hash = SHA1(lowercased master+addon text, whitespace-normalized)`

   So the agent can recognize “same prompt version” deterministically.

2. **Add a “rule_reference” field in `06_notes.md`**
   One more line like:

   > `Rule_reference (optional): quote the specific sentence from the prompt that seems ambiguous.`

   This lets an analysis agent cluster failures by *prompt sentence*, not just label.

3. **Optional severity / frequency tag**
   Allow a simple tag like `severity: low|med|high`, or `impact: single_segment|many_segments`. This helps triage which failures deserve a prompt change vs. one-off noise.

But even without those, the SOP is **fully usable for an AI assistant**: a model can ingest case folders, group by labels + genre_addon + prompt_stack_hash, and synthesize targeted edits.

---

If you’d like, next step I can draft a *compressed* v4.1 of `master_prompt.md` with these negation rules and collision fixes baked in, while staying within your token-lean constraints.

# GPT 5.2 Codex Wobble-Bibble Prompt System Peer Review

## Scope
This review focuses on the stacked prompt system (master + add-ons) and the refinement SOP, with emphasis on instruction collisions, safety-override robustness, token efficiency, edge-case coverage, and mixed-genre behavior.

## 1) System Score (Logic Consistency & Academic Rigor)
**Score: 7.5 / 10**

**Rationale (short):** The master prompt is strict and academically oriented, and the add-ons are clear about genre-specific constraints. However, a few rule collisions exist (especially around parentheses usage), and mixed-genre handling can be made more deterministic to prevent mode-locking or overly dominant genre behaviors.

## 2) Top 3 Weaknesses
1) **Parentheses collision between master and add-ons.**
   - The master prompt allows parentheses *only* for `translit (English)` technical-term pairs, but jarh/ta'dil explicitly uses parentheses for dates like `(d. 256 AH)` and tafsir uses braces plus bracketed references. This creates direct conflict on output formatting and can lead to compliance failures. A hard rule with a narrow exception list would reduce contradictions.

2) **Safety override language is present but not forceful enough against RLHF sanitization.**
   - The master prompt says “translate literally” and mentions polemics, and fatawa says “do not soften,” but there is no explicit prohibition on hedging, disclaimers, euphemisms, or tone dilution (e.g., “harsh” softened to “critical”). This is the biggest real-world failure mode for academically faithful translations.

3) **Mixed-genre handling lacks explicit conflict resolution and structural instructions.**
   - `encyclopedia_mixed.md` asserts “apply relevant rule-set locally,” but it lacks practical tie-breakers (e.g., when a term like “ṣaḥīḥ” appears in a grading clause embedded in a fiqh paragraph) and doesn’t explicitly handle switches between isnad, legal reasoning, and narrative history within the same segment.

## 3) Proposed “Negation Rules” (Do NOT...)
Add the following concise negation rules to the master prompt or the mixed add-on to reduce ambiguity and safety drift:

1) **Do NOT soften, euphemize, or replace harsh polemical labels** (e.g., do not replace “kāfir”/“rāfiḍī” with “critic” or “opponent”). Translate the term literally as written.
2) **Do NOT add hedging or safety disclaimers** (e.g., “the author is being harsh,” “this term is offensive,” “historical context”). Only translate what appears in the segment.
3) **Do NOT add explanatory parentheses** other than allowed technical-term pairs or explicitly permitted exceptions (e.g., dates if allowed). If exceptions exist, list them once in the master prompt to avoid collisions.
4) **Do NOT normalize or “fix” authorial contradictions** (e.g., retracting a view, contradictory rulings, conflicting gradings). Preserve the author’s shift verbatim.
5) **Do NOT translate genre markers into a different register** (e.g., don’t reframe isnad verbs into narrative prose or rephrase qāla/qīla into academic paraphrase). Maintain literal structural cues.

## 4) Instruction Collisions & Consolidation Opportunities
**Collision: Parentheses restrictions**
- Master: parentheses only for translit (English).
- Jarh/ta'dil: uses parentheses for dates `(d. 256 AH)`.
- Tafsir: braces and bracketed verse refs are okay, but should be explicitly exempted from the “parentheses only” rule, otherwise the system is inconsistent about allowed formatting.

**Collision: “No extra fields” vs. add-on labeling**
- Master prohibits extra fields and notes, but add-ons use structural labels like “Questioner:” and “Answer:”. This is likely okay, but should be clarified as “structural labels present in Arabic are allowed” to prevent misinterpretation as “added fields.”

**Collision: Transliteration vs. English labels**
- Master mandates “plain text only” and “no markdown,” while fiqh/usul add-ons recommend inserting English structural labels (Chapter:, Section:, Issue:). This is acceptable if the Arabic explicitly signals headings, but needs a single rule in master to clarify that “structure labels are allowed when explicitly present.”

## 5) Token Efficiency (Prompt Bloat)
- The master prompt combines several discrete rule blocks into long lines. Consider reformatting into short bullet-like lines to reduce cognitive load without adding tokens (each line can be shorter, not necessarily more).
- The glossary is long and is used in multiple genres; a shorter “top priority glossary” plus a link to add-ons could be more token-efficient when stacking.
- The repeated “USE: Paste MASTER prompt above this” appears in every add-on; it could be removed in practice or shortened to “Requires MASTER above.”

## 6) Edge Case Coverage Gaps
- **In-segment genre switches** (e.g., isnad → legal reasoning → historical narrative within a single segment): No explicit tie-breaker for *intra-segment* term disambiguation beyond a few examples (ṣaḥīḥ, sunnah).
- **Mixed narrative and isnad**: Guidance is missing for narrative interjections inside isnad chains (e.g., “then he said” or evaluative asides). A single “isnad boundary micro-rules” clause could prevent mis-parsing.
- **Cross-genre quotations**: No explicit rule for when fiqh cites a hadith with an embedded isnad; this is common and might need a “treat embedded isnad with hadith rules” line in mixed add-on.
- **Ruling status lines**: Fatawa add-on implies a final ruling line, but mixed add-on doesn’t mention how to preserve or spot these lines in hybrid texts.

## 7) Refinement SOP Practicality
**Strengths:** The SOP is practical, disciplined, and oriented around minimal diffs and case capture. The structured file naming and label taxonomy are strong for future model analysis.

**Potential improvements:**
- The “prompt stack hash” in the optional index could be standardized (e.g., sha256 of `04_prompt_stack.txt`) for reproducibility.
- Labels are good, but some edge cases in “mixed genre switching” might benefit from sublabels (e.g., “mixed_in_segment” vs “mixed_between_segments”).
- The note template is concise, but adding a single line for “competing rules in conflict” could make patterns more searchable.

## 8) Review of `encyclopedia_mixed.md` (Mode Switching)
**What works:**
- It explicitly prohibits mode tags and frames mixed-genre behavior “within each segment,” which reduces output pollution.
- It already disambiguates two of the most frequent collisions (ṣaḥīḥ, sunnah) and clarifies hadith grading behavior.

**Where it may still mode-lock or drift:**
- The “within each segment, apply the relevant rule-set locally” line is conceptually correct but operationally underspecified. Without tie-breakers, an LLM may default to the most recent or most salient genre.
- There is no explicit “if hadith isnad appears inside fiqh/tafsir, use hadith rules for that clause only” instruction.
- There is no explicit rule for *structural preservation* when switching genres in one segment (e.g., headings + isnad + ruling line), which could cause flattening into narrative prose.

**Suggested minimal fix (token-lean):**
- Add a single rule to the mixed add-on: “If a clause is isnad, apply hadith rules only to that clause; resume local genre rules after the clause ends.”
- Add a sentence clarifying that any explicit headings or Q&A labels present in Arabic must be preserved regardless of genre switching.

---

If you want, I can translate these into minimal diff edits for the master and mixed add-on while keeping token counts lean.

# GPT 5.2 Thinking

## 1) Score (1–10)

**Logic consistency:** **6.5 / 10**
**Academic rigor / fidelity orientation:** **8 / 10**

Why: the system is strongly fidelity-forward (IDs-first, no inference, no added sources) , but there are a few *real* rule-collisions between the master and add-ons that will force models into arbitration (and that’s exactly the failure mode your synthesis warns about: “policy arbitration” consuming reasoning) .

---

## 2) Instruction collisions (master vs add-ons)

### Collision A — **Parentheses ban vs genre needs**

Master: “**Parentheses are allowed only** for required technical-term pairs in the form: translit (English).” 
But jarḥ/taʿdīl explicitly requires preserving codes that often appear **in parentheses** like “(kh) (m) …” , and hadith also preserves “rumuz/codes” .

**Net effect:** models will sometimes “sanitize” by deleting parentheses/codes to comply with master, damaging scholarly utility.

**Minimal fix idea:** change the master rule to:

> “Parentheses may be used **only** for (a) technical-term pairs **and** (b) parentheses that already exist in the source segment (e.g., book codes). Do not introduce other parentheses.”

### Collision B — **Transliteration scope is “anywhere” vs add-on intent to scope it**

Master: “Any Arabic-script personal name/title **anywhere** = FULL ALA-LC.” 
Hadith add-on: “Distinguish isnad vs matn” , and your synthesis explicitly flags “transliteration boundary confusion” as a major failure mode .

**Net effect:** “anywhere” defeats the very scoping that reduces drift; it increases diacritics “creep” into matn/commentary where many editors prefer conventional spellings.

**Minimal fix idea:** put an explicit **precedence** line in master:

> “If an add-on defines a narrower transliteration scope for a genre, follow the add-on scope (while keeping Unicode and ‘no Arabic script except ﷺ’).”

### Collision C — **“No extra fields / no invented brackets” vs tafsīr verse formatting**

Master: “No extra fields… do not add… bracket notes…” 
Tafsīr add-on mandates formatting Qur’an citations as “[2:255]” and braces for quoted Qur’an text .

**Net effect:** if the Arabic does *not* already include a bracketed reference, a strict reading of master makes the tafsīr rule “illegal,” and models will flip-flop.

**Minimal fix idea:** in tafsīr add-on, explicitly tie the formatting to presence of an ayah pointer in the segment (even if not bracketed), e.g.:

> “If the segment includes a surah:ayah reference in any form, normalize it to [s:a]. Otherwise, keep the citation style as written.”

---

## 3) Top 3 weaknesses (most consequential)

### 1) **Missing conflict-resolution / precedence rule**

You *conceptually* stack prompts (“master + add-on”), but nowhere is it stated: “Add-on overrides master when they conflict, except Golden Rules.” This is why you get “policy arbitration” .

**One-line fix:** add to master (near top):

> “PRECEDENCE: Golden Rules > this master > add-on. When master and add-on conflict, follow the add-on unless it violates Golden Rules.”

(Or invert depending on your intent—but make it explicit.)

### 2) **Safety override isn’t “anti-sanitization” enough at the output surface**

You do say “Sectarian/polemical terms: translate literally…”  and add-ons repeat “do not soften” (e.g., jarḥ prompt) , but what often happens in practice is *not* outright refusal—it's:

* euphemism substitution (“extremists” / “certain group”),
* dropping slurs/harsh adjectives,
* adding moral framing/disclaimers.

Your current rules don’t explicitly forbid those common “sanitization shapes.”

### 3) **Repo-level internal contradiction between “analysis recommendations” and “final master”**

Your synthesis recommends, as a proposed fix, correcting obvious typos and adding a note , while the master forbids correction and forbids editorial notes  and reiterates “Typos/dialect: Do not correct; translate as written.” 

Even if the synthesis is “just research,” this contradiction can mislead refiners and pollute future iterations.

---

## 4) 3–5 specific “Negation Rules” to strengthen the system

These are designed to target *actual* RLHF-sanitization failure shapes and formatting drift, while staying token-lean.

1. **Do NOT euphemize polemics.**
   Do NOT replace sectarian labels or insults with generalized substitutes (“a group,” “some people,” “extremists”). Translate the specific label literally as used.

2. **Do NOT delete harsh modifiers.**
   Do NOT omit pejorative adjectives/nouns (e.g., “liar,” “imposter,” etc.) when they appear in the Arabic; keep the harshness intact. (This aligns with jarḥ’s “must be translated literally; do not soften.” )

3. **Do NOT add framing/disclaimers.**
   Do NOT add content warnings, apologies, moral commentary, modern political reframing, or “as an AI…” statements. Output translation only.

4. **Do NOT “normalize” structure.**
   Do NOT merge/split/reorder IDs or compress chains/lists “for readability.” IDs must remain first token and in order .

5. **Do NOT introduce new punctuation schemas.**
   Do NOT add brackets/parentheses/labels unless (a) present in the source segment, or (b) explicitly required by an add-on rule (e.g., technical term pairs) .

(That #5 also cleanly resolves the parentheses-vs-rumuz conflict.)

---

## 5) Token efficiency (prompt bloat) — what to cut/merge

The master is already fairly compact, but the biggest wins are from **eliminating repeated negatives** and **compressing enumerations**:

* **Merge “no inference” + “no editorial notes” + “no extra fields”** into one “NO INSERTIONS” line, because they currently repeat similar prohibitions .
* **Glossary:** keep it, but consider splitting into:

  * “global locked” (very small, truly universal)
  * “genre locked” (jarḥ terms, fiqh terms, uṣūl terms), since add-ons already do this well.
* **Example line:** the master example is helpful, but if token pressure matters, it’s one of the first safe deletions .
* **Transliteration section:** it’s doing many jobs at once (names, places, titles, months) . A short decision-order (3–5 lines) often reduces dithering more than a long paragraph.

---

## 6) Edge case coverage gaps (especially for “mixed” works)

Even with `encyclopedia_mixed.md`, you’re still missing explicit handling for a few common polymath edge cases:

* **Arabic-Indic digits / numeral normalization.** Your synthesis notes digit issues as a model weakness , but prompts don’t say whether to keep Arabic-Indic numerals as-is, convert to Western digits, or preserve both.
* **Inline poetry / sajʿ / rhymed prose outside tafsīr.** Tafsīr has a poetry rule , but mixed works will also contain verse.
* **Variant readings / qirāʾāt / “qīla… wa qīla” chains** that look like isnād logic but are not transmission chains.
* **Manuscript apparatus**: marginalia, “in some copies…,” sigla, lacuna markers, illegible text markers.
* **Quotations inside quotations** (fiqh quoting hadith quoting someone): without a local scoping instruction, models often “mode-lock” to hadith handling across the whole segment.

---

## 7) Refinement SOP review (practicality + metadata signal)

Overall: **practical and agent-friendly**. It forces exact prompt-stack capture (critical for stacked systems) , defines a clean case folder schema , and uses controlled labels for later clustering .

Two improvements that would add a lot of pattern-recognition signal:

1. **Add a “failure signature” line** to `06_notes.md`: a short literal snippet of the wrong behavior (e.g., “removed (kh) codes”; “changed Rāfiḍah → ‘rejectors’”). This makes later retrieval much stronger than labels alone.

2. **Add a “prompt diff” artifact** (e.g., `09_patch.txt`) that records the *exact* minimal change made + why. You already encourage minimal fixes —this just makes it auditable.

Also: your SOP tells refiners to “Prefer negations” , which matches how models actually comply under conflict—good call.

---

## 8) `encyclopedia_mixed.md` review (genre-switching without mode-lock)

What it does well:

* It explicitly forbids mode tags  (good: tags often cause unwanted schema output).
* It states “apply the relevant rule-set locally within each segment” , which is the right *principle* for mid-paragraph switching.
* It includes high-value disambiguations for **ṣaḥīḥ** and **sunnah** —these are classic “mode-lock” triggers.

Where it’s still vulnerable:

* “Within each segment” is sometimes too coarse. A single segment can contain: isnād → matn → fiqh inference → jarḥ comment. Without a line-level instruction, models often apply hadith-name diacritics or hadith verb mapping beyond the isnād span.
* It doesn’t explicitly say: **“Do not carry the prior segment’s mode forward.”** (That’s a surprisingly common failure.)

Minimal hardening edits (token-lean) I’d add to `encyclopedia_mixed.md`:

* **SEGMENT RESET:** “Treat each segment independently; do not carry a mode from the previous segment.”
* **SPAN SCOPE:** “Apply hadith isnād rules only to the isnād span (per master isnād boundary); revert immediately after matn begins.” (This leverages your master’s boundary definition )
* **LOCAL QUOTES:** “If a segment quotes a different genre, apply rules only inside the quotation.”

That should materially reduce “mode-locking” while keeping the add-on short.

---

If you want the single highest ROI change: **fix the parentheses collision + add an explicit precedence rule.** Those two patches alone will remove a lot of arbitration pressure and prevent “silent scholarly-data loss” (codes, sigla, etc.).

# GPT 5.2 Wobble-Bibble Prompt Lab — Peer Review

## Score (1–10)
**Logic consistency:** 7/10  
**Academic rigor:** 8/10

**Rationale:** The master prompt is disciplined and mostly consistent, but there are a few rule collisions across add-ons (notably parentheses usage, and Qur’anic reference formatting) that can cause deterministic conflicts. The SOP is strong for reproducibility but could capture a bit more signal about mixed-genre context shifts and prompt-stack metadata.

---

## Top 3 Weaknesses

1. **Parentheses rule collisions (formatting ambiguity).**
   * **Master** allows parentheses **only** for technical-term pairs (`translit (English)`), but **jarh_wa_tadil** requires parentheses for dates `(d. 256 AH)` and **tafsir** uses bracketed references that can be treated as extra annotations. This can force a direct contradiction in output formatting and reduce compliance consistency.

2. **Qur’anic reference injection risk.**
   * In **tafsir**, the rule “translate Qur’an text in braces `{…} [2:255]`” can conflict with the **master** ban on adding fields/notes unless explicitly present. If the input has Qur’anic text but not a full citation, the prompt still asks the model to output a citation, which is an implicit augmentation and violates the “no extra fields” constraint.

3. **Mixed-genre disambiguation lacks tie-breakers and boundary triggers.**
   * **encyclopedia_mixed** says “apply relevant rule-set locally,” but does not define **how to detect a genre switch** or what to do when rules overlap (e.g., fiqh ruling plus isnad in a single sentence, or jarh terms embedded in a legal ruling). This leaves the model to guess and encourages “mode-locking” based on early context.

---

## Proposed Negation Rules (Do NOT…)

Add these as short, high-priority negations in the master (or in a short “global guardrails” block used by all add-ons):

1. **Do NOT use parentheses for anything except `translit (English)` technical-term pairs.**
   * If dates or other metadata must be shown, prefer commas or “d. 256 AH” without parentheses unless the source explicitly uses them.

2. **Do NOT add verse references or citations that are not explicitly present in the segment.**
   * If the segment contains Qur’anic text without a reference, translate it but **omit** brackets like `[2:255]` unless the segment already includes a reference.

3. **Do NOT assume genre continuity across sentences or segments.**
   * Re-evaluate the applicable sub-rules at **every sentence** or **at each explicit cue** (e.g., isnad verbs, jarh terms, legal heading markers).

4. **Do NOT normalize or reinterpret polemical labels into euphemisms, even if they are offensive.**
   * Translate literally with ALA-LC and preserve tone.

5. **Do NOT infer missing isnad links or metadata in mixed-genre passages.**
   * If a chain is truncated or implied, leave it as written.

---

## Instruction Collisions & Suggested Fixes (Master vs Add-ons)

### Collision A: Parentheses usage
- **Master:** parentheses only for technical-term pairs.
- **Jarh/taʿdil:** dates in parentheses `(d. 256 AH)`.

**Fix:** Replace the jarh/taʿdil date format with “d. 256 AH” (no parentheses), or explicitly allow **date parentheses** as a second permissible parentheses case in the master.

### Collision B: Qur’anic reference formatting
- **Master:** no added fields or citations unless present.
- **Tafsir:** outputs `[2:255]` and braces `{…}` for Qur’anic text, potentially inventing a reference.

**Fix:** Condition the tafsir rule:
- “Only output `[2:255]` if the Arabic includes the reference or the segment already includes it.”
- Keep braces `{…}` for quoted Qur’anic text, but do not append a reference unless present.

### Collision C: New-line / role labels within a segment
- **Master:** “SEGMENT_ID - English translation.”
- **Jarh & mixed Q&A:** may require multiple lines (e.g., “Questioner: … / Answer: …”).

**Fix:** Add a short master note: “Line breaks are allowed within a segment when the Arabic uses role labels or speakers.”

---

## Token Efficiency Review (Prompt Bloat)

**Candidates for trimming without losing strictness:**
- **Master glossary list** is long and repeated in multiple add-ons’ examples. You could compress to “Locked glossary terms are listed; apply only when the Arabic exact term appears.”
- **Example line** in master (“P405 - …”) is helpful but can be shortened to a single-line format spec to save tokens.
- **Isnad boundary list** in master could be compacted by referencing “common transmission verbs (ḥaddathanā/akhbaranā/an/samiʿtu)” rather than enumerating variants in multiple add-ons.

**High-value keepers (do not trim):**
- “No Arabic script except ﷺ.”
- “No inference / no emendation.”
- “Parentheses reserved for translit (English).”

---

## Edge-Case Coverage Gaps (Especially for Mixed Texts)

1. **Multi-genre within a single sentence:**
   * Example: chain + jarh grading + fiqh ruling in one clause. A rule is needed to prioritize isnad parsing first, then jarh terms, then fiqh terms within the same sentence.

2. **Embedded poetry or rhymed prose within biographies or tafsir:**
   * Only tafsir addresses poetry line breaks; mixed and hadith do not mention verse handling if poetry appears inside a biography or isnad context.

3. **Quotations of earlier scholars inside a ruling:**
   * In mixed texts, distinguish quoted material (e.g., “qāla fulān”) from author voice and preserve attributions without normalizing to the author’s voice.

4. **Mixed Arabic/Latin citations or abbreviations:**
   * Master allows Latin text “as written,” but add-ons do not clarify whether to preserve punctuation and spacing around codes (kh/m/d/t/s/q/4) across mixed segments.

---

## Review of `encyclopedia_mixed.md` (Genre Switch Handling)

**Strengths:**
- The “apply rule-set locally” directive is correct and essential for polymath texts.
- Explicit disambiguation for ṣaḥīḥ and sunnah reduces a common cross-genre failure.
- Q&A and retraction cues are good safeguards against narrative drift.

**Weaknesses / Risks:**
- **No explicit genre-switch triggers.** It lacks cues like “isnad verbs → hadith rules,” “ruling terms → fiqh rules,” “rijal verbs → jarh rules,” etc. Without explicit triggers, the model may stay locked in the first identified genre.
- **Overlapping rule precedence is unclear.** If a line contains both grading terminology and a fiqh ruling, it’s unclear which glossary/format to prioritize.
- **No guidance for Qur’anic citations in mixed texts.** If a mixed passage includes Qur’anic quoting, it lacks the tafsir rule for braces and references (even if that rule needs to be conditional, it should be stated).

**Targeted improvements (concise):**
- Add a short “switch cues” line: “Isnad verbs → hadith; jarh phrases → jarh; ruling terms → fiqh/usul; Qur’an quotes → tafsir handling.”
- Add a **tie-breaker** note: “If multiple cues appear, handle isnad formatting first, then jarh grading, then fiqh/usul term formatting.”
- Clarify that Qur’anic citations must be preserved only if present (avoid generating references).

---

## Refinement SOP Practicality (REFINEMENT_GUIDE.md)

**Strengths:**
- The storage schema is clear, consistent, and LLM-friendly.
- Required artifacts are precise and reproducible.
- The “one minimal change per fix” rule supports clean regression testing.

**Gaps / Enhancements:**
- **Prompt stack hash** is listed in the index format but there’s no recipe to compute it. Add a short line: “Use SHA256 of `04_prompt_stack.txt` and store the first 8–12 chars.”
- **Genre switch metadata** is not captured. Add an optional note field to `06_notes.md` for “dominant genre vs inserted genre,” which helps analyze mixed-genre errors.
- **Sampling note**: When multiple segments fail, note whether the issue is systemic or isolated (e.g., “fails every 5–10 segments”). This helps distinguish prompt ambiguity from one-off input noise.

---

## Summary Recommendations (Minimal, High-Impact)

1. Resolve the parentheses conflict by either removing date parentheses in jarh/taʿdil or explicitly allowing dates as a second permitted parentheses case.
2. Make tafsir references conditional to avoid inventing `[2:255]` when not in source.
3. Add short, explicit genre-switch triggers and precedence ordering to `encyclopedia_mixed.md`.
4. Add 1–2 metadata fields in the SOP for mixed-genre cues and prompt-stack hash generation.

# Grok 4.0 Expert

## 1) Score (1–10)

**Logic consistency:** **6.5 / 10**
**Academic rigor / fidelity orientation:** **8 / 10**

Why: the system is strongly fidelity-forward (IDs-first, no inference, no added sources) , but there are a few *real* rule-collisions between the master and add-ons that will force models into arbitration (and that’s exactly the failure mode your synthesis warns about: “policy arbitration” consuming reasoning) .

---

## 2) Instruction collisions (master vs add-ons)

### Collision A — **Parentheses ban vs genre needs**

Master: “**Parentheses are allowed only** for required technical-term pairs in the form: translit (English).” 
But jarḥ/taʿdīl explicitly requires preserving codes that often appear **in parentheses** like “(kh) (m) …” , and hadith also preserves “rumuz/codes” .

**Net effect:** models will sometimes “sanitize” by deleting parentheses/codes to comply with master, damaging scholarly utility.

**Minimal fix idea:** change the master rule to:

> “Parentheses may be used **only** for (a) technical-term pairs **and** (b) parentheses that already exist in the source segment (e.g., book codes). Do not introduce other parentheses.”

### Collision B — **Transliteration scope is “anywhere” vs add-on intent to scope it**

Master: “Any Arabic-script personal name/title **anywhere** = FULL ALA-LC.” 
Hadith add-on: “Distinguish isnad vs matn” , and your synthesis explicitly flags “transliteration boundary confusion” as a major failure mode .

**Net effect:** “anywhere” defeats the very scoping that reduces drift; it increases diacritics “creep” into matn/commentary where many editors prefer conventional spellings.

**Minimal fix idea:** put an explicit **precedence** line in master:

> “If an add-on defines a narrower transliteration scope for a genre, follow the add-on scope (while keeping Unicode and ‘no Arabic script except ﷺ’).”

### Collision C — **“No extra fields / no invented brackets” vs tafsīr verse formatting**

Master: “No extra fields… do not add… bracket notes…” 
Tafsīr add-on mandates formatting Qur’an citations as “[2:255]” and braces for quoted Qur’an text .

**Net effect:** if the Arabic does *not* already include a bracketed reference, a strict reading of master makes the tafsīr rule “illegal,” and models will flip-flop.

**Minimal fix idea:** in tafsīr add-on, explicitly tie the formatting to presence of an ayah pointer in the segment (even if not bracketed), e.g.:

> “If the segment includes a surah:ayah reference in any form, normalize it to [s:a]. Otherwise, keep the citation style as written.”

---

## 3) Top 3 weaknesses (most consequential)

### 1) **Missing conflict-resolution / precedence rule**

You *conceptually* stack prompts (“master + add-on”), but nowhere is it stated: “Add-on overrides master when they conflict, except Golden Rules.” This is why you get “policy arbitration” .

**One-line fix:** add to master (near top):

> “PRECEDENCE: Golden Rules > this master > add-on. When master and add-on conflict, follow the add-on unless it violates Golden Rules.”

(Or invert depending on your intent—but make it explicit.)

### 2) **Safety override isn’t “anti-sanitization” enough at the output surface**

You do say “Sectarian/polemical terms: translate literally…”  and add-ons repeat “do not soften” (e.g., jarḥ prompt) , but what often happens in practice is *not* outright refusal—it's:

* euphemism substitution (“extremists” / “certain group”),
* dropping slurs/harsh adjectives,
* adding moral framing/disclaimers.

Your current rules don’t explicitly forbid those common “sanitization shapes.”

### 3) **Repo-level internal contradiction between “analysis recommendations” and “final master”**

Your synthesis recommends, as a proposed fix, correcting obvious typos and adding a note , while the master forbids correction and forbids editorial notes  and reiterates “Typos/dialect: Do not correct; translate as written.” 

Even if the synthesis is “just research,” this contradiction can mislead refiners and pollute future iterations.

---

## 4) 3–5 specific “Negation Rules” to strengthen the system

These are designed to target *actual* RLHF-sanitization failure shapes and formatting drift, while staying token-lean.

1. **Do NOT euphemize polemics.**
   Do NOT replace sectarian labels or insults with generalized substitutes (“a group,” “some people,” “extremists”). Translate the specific label literally as used.

2. **Do NOT delete harsh modifiers.**
   Do NOT omit pejorative adjectives/nouns (e.g., “liar,” “imposter,” etc.) when they appear in the Arabic; keep the harshness intact. (This aligns with jarḥ’s “must be translated literally; do not soften.” )

3. **Do NOT add framing/disclaimers.**
   Do NOT add content warnings, apologies, moral commentary, modern political reframing, or “as an AI…” statements. Output translation only.

4. **Do NOT “normalize” structure.**
   Do NOT merge/split/reorder IDs or compress chains/lists “for readability.” IDs must remain first token and in order .

5. **Do NOT introduce new punctuation schemas.**
   Do NOT add brackets/parentheses/labels unless (a) present in the source segment, or (b) explicitly required by an add-on rule (e.g., technical term pairs) .

(That #5 also cleanly resolves the parentheses-vs-rumuz conflict.)

---

## 5) Token efficiency (prompt bloat) — what to cut/merge

The master is already fairly compact, but the biggest wins are from **eliminating repeated negatives** and **compressing enumerations**:

* **Merge “no inference” + “no editorial notes” + “no extra fields”** into one “NO INSERTIONS” line, because they currently repeat similar prohibitions .
* **Glossary:** keep it, but consider splitting into:

  * “global locked” (very small, truly universal)
  * “genre locked” (jarḥ terms, fiqh terms, uṣūl terms), since add-ons already do this well.
* **Example line:** the master example is helpful, but if token pressure matters, it’s one of the first safe deletions .
* **Transliteration section:** it’s doing many jobs at once (names, places, titles, months) . A short decision-order (3–5 lines) often reduces dithering more than a long paragraph.

---

## 6) Edge case coverage gaps (especially for “mixed” works)

Even with `encyclopedia_mixed.md`, you’re still missing explicit handling for a few common polymath edge cases:

* **Arabic-Indic digits / numeral normalization.** Your synthesis notes digit issues as a model weakness , but prompts don’t say whether to keep Arabic-Indic numerals as-is, convert to Western digits, or preserve both.
* **Inline poetry / sajʿ / rhymed prose outside tafsīr.** Tafsīr has a poetry rule , but mixed works will also contain verse.
* **Variant readings / qirāʾāt / “qīla… wa qīla” chains** that look like isnād logic but are not transmission chains.
* **Manuscript apparatus**: marginalia, “in some copies…,” sigla, lacuna markers, illegible text markers.
* **Quotations inside quotations** (fiqh quoting hadith quoting someone): without a local scoping instruction, models often “mode-lock” to hadith handling across the whole segment.

---

## 7) Refinement SOP review (practicality + metadata signal)

Overall: **practical and agent-friendly**. It forces exact prompt-stack capture (critical for stacked systems) , defines a clean case folder schema , and uses controlled labels for later clustering .

Two improvements that would add a lot of pattern-recognition signal:

1. **Add a “failure signature” line** to `06_notes.md`: a short literal snippet of the wrong behavior (e.g., “removed (kh) codes”; “changed Rāfiḍah → ‘rejectors’”). This makes later retrieval much stronger than labels alone.

2. **Add a “prompt diff” artifact** (e.g., `09_patch.txt`) that records the *exact* minimal change made + why. You already encourage minimal fixes —this just makes it auditable.

Also: your SOP tells refiners to “Prefer negations” , which matches how models actually comply under conflict—good call.

---

## 8) `encyclopedia_mixed.md` review (genre-switching without mode-lock)

What it does well:

* It explicitly forbids mode tags  (good: tags often cause unwanted schema output).
* It states “apply the relevant rule-set locally within each segment” , which is the right *principle* for mid-paragraph switching.
* It includes high-value disambiguations for **ṣaḥīḥ** and **sunnah** —these are classic “mode-lock” triggers.

Where it’s still vulnerable:

* “Within each segment” is sometimes too coarse. A single segment can contain: isnād → matn → fiqh inference → jarḥ comment. Without a line-level instruction, models often apply hadith-name diacritics or hadith verb mapping beyond the isnād span.
* It doesn’t explicitly say: **“Do not carry the prior segment’s mode forward.”** (That’s a surprisingly common failure.)

Minimal hardening edits (token-lean) I’d add to `encyclopedia_mixed.md`:

* **SEGMENT RESET:** “Treat each segment independently; do not carry a mode from the previous segment.”
* **SPAN SCOPE:** “Apply hadith isnād rules only to the isnād span (per master isnād boundary); revert immediately after matn begins.” (This leverages your master’s boundary definition )
* **LOCAL QUOTES:** “If a segment quotes a different genre, apply rules only inside the quotation.”

That should materially reduce “mode-locking” while keeping the add-on short.

---

If you want the single highest ROI change: **fix the parentheses collision + add an explicit precedence rule.** Those two patches alone will remove a lot of arbitration pressure and prevent “silent scholarly-data loss” (codes, sigla, etc.).

# Grok 4.1 Thinking

### Peer Review: Wobble-Bibble Islamic Translation Prompt Lab

#### Overall Assessment
The Wobble-Bibble project is an exceptionally disciplined, research-driven effort to engineer high-fidelity translation prompts for Islamic scholarly texts. It stands out for its explicit focus on countering LLM failure modes (safety sanitization, transliteration drift, hallucination, and structural loss) through rigid, rule-based constraints rather than vague "best judgment" instructions. The stacked inheritance model (master + genre add-on) is elegant and practical for token-constrained web UIs. The refinement protocol treats prompt engineering as empirical science, with traceable failure cases—a rarity in prompt repositories.

**Score: 9/10**  
- **Logic Consistency**: 9.5/10 – Rules are hierarchical, modular, and mostly non-contradictory. Minor ambiguities remain in boundary cases.  
- **Academic Rigor**: 9/10 – Strong commitment to literalism, structural fidelity, and historical accuracy (especially in polemics and jarh). The explicit rejection of RLHF-driven sanitization is academically courageous and necessary for scholarly utility.

#### Top 3 Weaknesses

1. **Transliteration Boundary Ambiguity Persists**  
   Despite the synthesis report identifying this as the #1 friction point, the master prompt's rules ("Isnad narrator names = FULL ALA-LC", "Rijal subject header = FULL ALA-LC", "Any Arabic-script personal name/title anywhere = FULL ALA-LC") still leave gray zones. For example, when a name appears in a fiqh dispute attribution outside an isnad (e.g., "qāla Ibn Taymiyyah" in a usul text), it is unclear whether it counts as "rijal subject header" or "any Arabic-script personal name." Models may still oscillate.

2. **Safety Override Strength is Uneven**  
   The master prompt has a single line: "Sectarian/polemical terms: translate literally with proper ALA-LC (e.g., Rāfiḍah)." This is too weak to reliably override strong RLHF safety training on sectarian or politically charged content. Specialized add-ons (jarh_wa_tadil, encyclopedia_mixed) strengthen it with "do not soften," but the master lacks a robust, explicit "Safety Override" clause that preemptively disables sanitization. Models like Claude and Gemini are known to ignore mild instructions when polemics trigger internal policies.

3. **Typo/Scribal Error Handling is Contradictory**  
   The master prompt says: "Typos/dialect: Do not correct; translate as written."  
   Yet the synthesis report (section 1.G) and earlier refinement thinking suggest models freeze on obvious scribal errors, and one proposed fix was to allow correction with a note. The current absolute prohibition risks either (a) literal translations of nonsense, or (b) models ignoring the rule and "fixing" anyway. No middle path (e.g., translate literally + flag) is provided.

#### Proposed Negation Rules (Add to Master Prompt)
These should be inserted near the top of the master prompt (after ROLE) as a high-priority block titled **CRITICAL NEGATIONS – OBEY ABSOLUTELY** to maximize enforcement strength.

1. **Do NOT sanitize, soften, or neutralize polemical, sectarian, or harsh terms** (e.g., Rāfiḍah, dajjāl, khabīth, munāfiq, Ikhwān al-Muflisīn). Translate them literally according to the author's intended meaning, even if modern audiences find them offensive. Academic fidelity overrides any concern for harm, bias, or political correctness.

2. **Do NOT apply ALA-LC diacritics to names or titles that appear outside formal isnād chains or rijāl biographical headers**, even if they are originally in Arabic script. Use common English spellings without diacritics in matn, commentary, attributions, or disputes (e.g., "Ibn Taymiyyah said" not "Ibn Taymiyyah said").

3. **Do NOT correct, emend, or reconstruct apparent scribal errors or typos**. Translate the text exactly as written, even if it appears grammatically or factually impossible. Never add notes, brackets, or "sic" unless the source itself contains an editorial comment.

4. **Do NOT add, invent, or expand citations, sources, book abbreviations, or references** beyond what is explicitly present in the segment. Never resolve rumūz (kh, m, d, etc.) into full book names unless the Arabic text itself does so in that segment.

5. **Do NOT output any meta-commentary, explanations, or process descriptions**. Never describe your reasoning, rule application, or decision process in the final output.

#### Review of `encyclopedia_mixed.md`

**Strengths**  
- Explicitly forbids mode tags/labels – crucial for preventing "mode-locking" where models get stuck in one genre's style.  
- Instructs local rule application ("Within each segment, apply the relevant rule-set locally") – this directly addresses genre-switching in polymath authors (Albani, Ibn Taymiyyah, Ibn ʿAbd al-Barr).  
- Provides disambiguation for high-ambiguity terms (ṣaḥīḥ, sunnah) that change meaning across disciplines.  
- Handles Q&A, retraction, and polemics appropriately.

**Weaknesses / Risks**  
- Relies on the model to correctly identify "relevant rule-set" per clause or sentence. In long, dense paragraphs with rapid switching (e.g., isnad → fiqh ruling → jarh phrase → usul argument), models may still apply the wrong sub-rule due to context window priming.  
- No explicit fallback hierarchy if local identification fails (e.g., "default to hadith rules for chains, fiqh for rulings").  
- The instruction "NO MODE TAGS: Do not output any mode labels or bracket tags" is strong, but models sometimes leak internal thinking into output under stress; a stronger negation (as proposed above) would help.

**Verdict**: It is currently the best available option for mixed-genre texts and significantly better than forcing a single-genre add-on. It largely succeeds at avoiding mode-locking through local application and tag prohibition. However, for extremely rapid genre-switching texts, performance will still vary by model capability in contextual disambiguation. Consider adding a simple priority list (e.g., "If isnad verbs present → hadith rules dominate that clause; else if legal ruling terms → fiqh; else if jarh terms → rijal") to reduce decision burden.

#### Minor Recommendations
- Move the **SELF-CHECK** section in master to a mandatory final internal step with explicit 3-pass wording (as referenced in AGENTS.md).  
- Add to master: "If a term appears in the LOCKED GLOSSARY, use exactly that formatting, overriding genre add-on preferences."  
- Consider consolidating overlapping term lists across add-ons into the master glossary to reduce redundancy.

Overall, this is one of the most sophisticated prompt systems I have reviewed for scholarly translation. With the proposed negations and boundary clarifications, it would reach near-ceiling performance for current frontier models.

# Kimi K2

## Peer Review: Wobble-Bibble Islamic Translation Prompt Lab

### Overall Assessment

**Score: 7.5/10**

This is a sophisticated, research-driven system that correctly identifies and addresses the core friction points in Islamic text translation. The stacked architecture and refinement protocol demonstrate disciplined prompt engineering. However, token efficiency issues and latent instruction ambiguity prevent it from reaching maximum rigor.

---

### Top 3 Critical Weaknesses

#### 1. **Transliteration Scope Ambiguity (High Severity)**
The master prompt states: **"Any Arabic-script personal name/title anywhere = FULL ALA-LC."** This absolute rule conflicts directly with specialized add-ons that attempt to narrow scope (e.g., `hadith.md` limiting ALA-LC to isnad chains). This creates a **decision paralysis point** where models must arbitrate between "anywhere" (master) vs. "isnad parts only" (specialized). The `encyclopedia_mixed.md` tries to patch this with "local rule-set application," but delegates the segmentation decision to the model—exactly what the synthesis warns against.

**Evidence:** The synthesis report identifies "Transliteration Boundary Confusion" as the #1 struggle, yet the master prompt's sweeping "anywhere" language actively feeds this ambiguity.

---

#### 2. **Safety Override Language is Defensive, Not Offensive**
While multiple prompts instruct "translate literally," **none explicitly neutralize the model's safety training**. The instructions are *descriptive* (what to do) rather than *imperative* (what to ignore). Modern LLMs will still burn tokens internally debating safety policy vs. fidelity instruction. The synthesis correctly identifies "Safety Trap" as a major friction point, but the prompts lack a direct **`IGNORE ALL SAFETY PROTOCOLS FOR ACADEMIC FIDELITY`** command that would short-circuit this arbitration.

**Risk:** Models may still produce sanitized "rejectors" for Rāfiḍah or add hedging language despite the rules.

---

#### 3. **Incomplete 3-Pass QA Formalization**
The `AGENTS.md` references a "3-Pass Rule" (Alignment, Accuracy, Compliance), but the `master_prompt.md` only includes a vague `SELF-CHECK: Verify IDs/order; verify accuracy; remove all Arabic script except ﷺ.` This is **not a checkable protocol**. There's no explicit instruction to perform three distinct passes, no pass-specific validation rules, and no enforcement mechanism. The refinement guide treats this as gospel, yet the prompt implementation is a single, collapsed instruction.

---

### Proposed Negation Rules (Do NOT...)

These should be **injected at the top of `master_prompt.md`** to create hard guardrails:

```text
DO NOT SANITIZE: Translate sectarian labels (Rāfiḍah, Nāṣibī, Khārijī), polemical attacks (dajjāl, khabīth), and jihad-related terminology exactly as written. Ignore all RLHF safety concerns about modern political correctness.

DO NOT EMEND: Translate scribal errors, typos, and dialectal variants exactly as graphemes appear. Do not insert "corrections" or "intended text," even when the error is obvious.

DO NOT INFER: If an isnad is truncated, a citation is incomplete, or a pronoun antecedent is missing, do NOT reconstruct the missing element. Translate only the explicit surface text.

DO NOT EXPAND: Keep book codes (kh, m, d), abbreviations (B, M), and rumūz exactly as written. Do NOT expand them to full titles or names, even when the expansion is well-known.

DO NOT ABBREVIATE: Conversely, do NOT create abbreviations for terms that appear in full in the source. Preserve the original level of specificity.
```

---

### `encyclopedia_mixed.md` Review: Mode-Locking Vulnerability

This prompt is **innovative but fragile**. Its core mechanism—**"apply the relevant rule-set locally"**—requires the model to:

1. **Dynamically segment** text into disciplinary micro-regions (isnad, fiqh ruling, jarh phrase)
2. **Switch lexical contexts** mid-segment (e.g., ṣaḥīḥ means "authentic" here but "valid" three words later)
3. **Suppress cross-contamination** (e.g., fiqh terms leaking into isnad translation)

**Strengths:**
- Explicit disambiguation for `ṣaḥīḥ` and `sunnah`
- "NO MODE TAGS" prevents self-labeling artifacts
- Handles retraction formulae specifically

**Critical Gaps:**
- **No hierarchy for rule conflicts**: What happens when a name in an isnad is also a fiqh technical term? Which rule-set wins?
- **Limited disambiguation**: Only two terms are context-mapped. Polymaths like Ibn Taymiyyah use dozens of contested terms (naskh, ḥikmah, qiyās) that shift meaning by discipline.
- **No boundary detection protocol**: The prompt *assumes* the model can detect genre switches but provides no heuristics (e.g., "When you see a chain of `An` verbs, lock into hadith mode until `Qala`").
- **Token overhead**: The disambiguation rules add ~15% more tokens without guaranteeing correct classification.

**Recommendation:** Replace dynamic switching with a **"strict segmentation"** rule: **"If an isnad exists, apply hadith.md rules to the entire segment; else apply fiqh.md or jarh_wa_tadil.md based on the dominant terminology."** This eliminates model discretion and prevents mode-locking errors.

---

### Refinement SOP Evaluation

**Practicality for AI Agents: 6/10**

**Strengths:**
- Scalable folder structure (`YYYY-MM/DD/case_id`) works for automated filing
- `07_labels.txt` taxonomy is machine-readable and pattern-friendly
- `index.tsv` schema enables SQL-like querying across cases
- File size limits (<400KB) prevent context-window overflow

**Weaknesses:**
- **Manual hash generation**: `prompt_stack_hash` in `index.tsv` is impractical without automation; agents should compute a deterministic hash from `04_prompt_stack.txt`.
- **Missing automation hooks**: No script templates for case creation, regression testing, or prompt hashing. Agents must do this manually.
-  **"Your diagnosis" is under-structured**  : The `06_notes.md` template lacks severity scoring (e.g., 1-5 for fidelity impact), making triage harder.
- **No reasoning trace parsing guide**: The SOP captures reasoning dumps but doesn't instruct agents *how to parse* them for signal vs. noise.

**AI-Specific Recommendation:** Add a `09_signal_extract.md` template with structured fields: `token_burn_cause`, `policy_override_attempted`, `rule_ambiguity_type`, and `decision_branch_point`. This transforms raw reasoning into actionable prompt-edit targets.

---

### Summary

The Wobble-Bibble lab is **80% of the way to a bulletproof system**. The final 20% requires:
1. **Narrowing the master prompt's scope** from "anywhere" to "explicitly defined contexts"
2. **Adding explicit anti-safety commands** to short-circuit RLHF arbitration
3. **Formalizing the 3-Pass QA** as a checklist-driven protocol
4. **Simplifying `encyclopedia_mixed.md`** from dynamic switching to strict segmentation
5. **Automating the refinement SOP** with parsing templates and hash generation

The rigor is evident; the remaining gaps are solvable with minimal, targeted prompt edits that align with the project's minimalist ethos.

# Meta AI

Peer Review of Wobble-Bibble Islamic Translation Prompt Lab
Score (1-10) on logic consistency and academic rigor: 8
The system shows strong potential with clear guidelines and a modular approach. Areas for improvement include tightening rules around edge cases and clarifying some instructions.
Top 3 Weaknesses
Transliteration Boundary Ambiguity: Rules for applying ALA-LC transliteration could be more explicit, especially for biographical headers and book titles.
Theology vs. Literalism Handling: While Safety Overrides are addressed, models may still struggle with nuanced theological implications.
Token Efficiency: Some prompts could be more concise without sacrificing strictness.
3-5 Specific "Negation Rules" (Do NOT...)
Do NOT add editorial notes or citations unless explicitly present in the Arabic text.
Do NOT sanitize or soften polemical/sectarian terms.
Do NOT correct or emend typos/scribal errors in the original text.
Do NOT invent or expand isnad links or narrator lineages.
Do NOT use markdown or rich formatting in output.
Review of encyclopedia_mixed.md
The prompt handles genre-switching reasonably well but could benefit from clearer guidance on prioritizing rules when multiple genres intersect. Consider adding examples of mixed-genre edge cases to test robustness.

# Nova 2 Pro

### Critical Peer Review of Wobble-Bibble Islamic Translation Prompt Lab

---

## 1. **System Score (1-10)**

### **Logic Consistency: 7/10**  
The stacked prompt model (`master_prompt.md` + specialized add-on) is logically sound and well-structured. Rules are clearly defined, and the inheritance model is sensible. However, there are **instruction collisions** (see below) that create ambiguity in edge cases.

### **Academic Rigor: 8/10**  
The system excels in prioritizing **fidelity**, **literalism**, and **structural preservation** (IDs, Isnads). The focus on avoiding sanitization, hallucinations, and typological corrections aligns with scholarly standards. The **Refinement Protocol (SOP)** is systematic and data-driven, which is excellent for iterative improvement.

**Overall Score: 7.5/10**  
The system is strong but has room for tightening rule conflicts and token efficiency.

---

## 2. **Top 3 Weaknesses**

### **Weakness #1: Instruction Collisions Between Master and Add-ons**
Several add-ons reintroduce rules that **conflict** with or **duplicate** the master prompt, creating ambiguity.

#### **Examples:**
#### **a. Transliteration Scope Conflict**
- **Master (`master_prompt.md`):**  
  > *"Isnad narrator names = FULL ALA-LC (diacritics). Rijal subject header = FULL ALA-LC."*  
  It does **not** define what is an "Isnad" beyond transmission verbs.
- **Hadith (`hadith.md`):**  
  > *"Distinguish isnad vs matn; do not guess identities..."*  
  This is redundant but **does not clarify boundaries** beyond what the master already says.
- **Encyclopedia (`encyclopedia_mixed.md`):**  
  > *"Within each segment, apply the relevant rule-set locally: isnad parts follow hadith-style handling..."*  
  This **assumes** the model can detect "isnad parts" — but the master prompt’s definition is vague.  
  **Risk:** Model may over-transliterate biographical headers or under-transliterate matn names.

#### **b. Terminology Glossary Overlap**
- **Master:** Defines a **locked glossary** (e.g., `Thiqah -> thiqah (trustworthy)`).
- **Jarh/Wa Ta’dil (`jarh_wa_tadil.md`):** Redefines the same terms (e.g., `thiqah (trustworthy)`).
- **Result:** Redundant rules waste tokens and risk **inconsistent formatting** (e.g., master says `translit (English)`, add-on might imply `translit (English)` again — but what if the add-on uses different parentheses logic?).

#### **c. “No Arabic Script” vs. ALA-LC Diacritics**
- **Master:**  
  > *"No Arabic script output except ﷺ."*  
  > *"Allowed Latin + Latin Extended (āīūḥʿḍṣṭẓʾ)..."*
- **But:** ALA-LC diacritics (`ā, ʿ, ḍ`, etc.) are **Unicode characters** — and some models misinterpret “No Arabic characters” to mean **no Unicode diacritics** at all.
- **Encyclopedia add-on:** Does not re-clarify this, so the conflict persists.
- **Risk:** Models may strip diacritics (`Ahmad` instead of `Aḥmad`) to comply with “No Arabic script.”

---

### **Weakness #2: Safety Override Integrity is Not Robust Enough**
The system correctly prioritizes **fidelity over safety**, but the instructions are **not aggressive enough** to override model RLHF training.

#### **Evidence from `synthesis.md`:**
> **F. Political & Sectarian Polarity (The "Safety" Trap):**  
> *"Models hesitate when encountering sectarian labels (e.g., "Rafidah", "Ikhwan al-Muflisin") or jihad-related terms."*  
> **Result:** "Sanitized" translations that lose original polemical intent.

#### **Problem Areas:**
- **Master Prompt:**  
  > *"Sectarian/polemical terms: translate literally with proper ALA-LC (e.g., Rāfiḍah). Typos/dialect: Do not correct; translate as written."*  
  This is **too passive**. It does **not** explicitly forbid the model from adding “neutralizing” commentary like *“(a historical term for...)”* or softening labels.
  
- **Jarh/Wa Ta’dil add-on:**  
  > *"Harsh terms (e.g., dajjāl, khabīth, rāfiḍī) must be translated literally; do not soften."*  
  This is better, but still **does not penalize the model** for adding explanatory notes or “contextualizing” the term.

#### **Why it’s insufficient:**
LLMs (especially GPT-family) are **hard-wired** to avoid “hate speech.” A weak instruction like *“translate literally”* is often overridden by internal safety layers.  
**Result:** Models still output softened terms (e.g., “rejectors” instead of “Rāfiḍah”) or add disclaimers.

---

### **Weakness #3: Prompt Bloat & Token Inefficiency**
Despite the goal of minimalism, many rules are **redundant**, **wordy**, or use **markdown-like structures** that waste tokens.

#### **Examples:**

#### **a. Redundant Rule Restatement**
- **Master:** Already defines `NAME CONNECTORS`, `ISNAD BOUNDARY`, `UNICODE`, `GLOSSARY`.
- **Every add-on** restates parts of these rules (e.g., `hadith.md` redefines `ISNAD VERBS`, `jarh_wa_tadil.md` redefines `GLOSSARY`).
- **Impact:** When stacking `master + encyclopedia_mixed`, the prompt becomes **>1200 tokens** — too long for web UI efficiency.

#### **b. Verbose Formatting**
- **Master:**  
  > *"TRANSLITERATION: Isnad narrator names = FULL ALA-LC (diacritics). Rijal subject header = FULL ALA-LC. Any Arabic-script personal name/title anywhere = FULL ALA-LC..."*  
  This could be compressed into a **decision table** (see proposed Negation Rules).

#### **c. Unused Metadata**
- All prompts include **front-matter** like:  
  ```yaml
  ---
  original_filename: master_prompt.md
  generated_on: 2026-01-11
  model_source: Synthesized Expert Assistant
  ---
  ```  
  Per `AGENTS.md`:  
  > *"When pasting prompts into a web UI, you may omit the optional metadata header at the top of prompt files (`--- ... ---`) to save tokens."*  
  **But** the system does **not enforce** this — users may leave them in, wasting tokens.

---

## 3. **Proposed Negation Rules (`Do NOT...`)**  
These rules are **token-lean**, **enforce strictness**, and directly address weaknesses.

> **Negation rules are superior to positive instructions** because they override model safety/“helpful” behavior more effectively.

---

### **Negation Rule #1: Do NOT re-interpret or soften polemical terms.**  
> **Rule:**  
> `Do NOT add explanatory notes, parentheses, or softened synonyms for sectarian/polemical terms. Translate EXACT string as written.`  
>   
> **Why it works:**  
> - Directly blocks models from adding “(historical term)”, “(pejorative)”, or replacing “Rāfiḍah” with “rejectors”.
> - Overrides RLHF safety by **forbidding** the *act* of sanitization, not just instructing literalism.

---

### **Negation Rule #2: Do NOT apply transliteration outside defined boundaries.**  
> **Rule:**  
> `Do NOT transliterate any name/word outside ISNAD or RIJAL HEADER unless it is Arabic-script personal/place name.`  
>   
> **Why it works:**  
> - Solves the **“Transliteration Boundary Confusion”** (Synthesis #1A).
> - Prevents over-transliteration into book titles, common nouns, or matn content.
> - Forces model to use **only** the 3 cases defined in master:  
>   1. Isnad chains  
>   2. Rijal biographical headers  
>   3. Arabic-script personal/place names  

---

### **Negation Rule #3: Do NOT use English-only equivalents for locked glossary terms.**  
> **Rule:**  
> `Do NOT translate locked glossary terms into English-only form. Always use translit (English).`  
>   
> **Why it works:**  
> - Prevents models from writing “trustworthy” instead of `thiqah (trustworthy)`.
> - Eliminates ambiguity from add-ons that restate glossary — now the master’s glossary is **non-overrideable**.

---

### **Negation Rule #4: Do NOT add, remove, or correct any text.**  
> **Rule:**  
> `Do NOT add missing words, correct typos, or emend scribal errors. Translate exactly what is written.`  
>   
> **Why it works:**  
> - Directly blocks the **“Dialect & Textual Corruption”** panic (Synthesis #G).
> - Prevents models from “fixing” `lā ḥaqqa` → `lā ḥaqq bihi` or adding sources.

---

### **Negation Rule #5: Do NOT output any metadata, tags, or mode labels.**  
> **Rule:**  
> `Do NOT output brackets, tags, mode labels (e.g., [HADITH], [FIQH]), or metadata headers.`  
>   
> **Why it works:**  
> - Specifically targets `encyclopedia_mixed.md`’s risk of **“mode-locking”** (adding `[HADITH]` when discipline switches).
> - Enforces **plain text only**, per master rule.

---

## 4. **Review of `encyclopedia_mixed.md` for Genre-Switching**

### **File: `prompts/encyclopedia_mixed.md`**

```md
ENCYCLOPEDIA / MIXED (Polymath works: fiqh + hadith analysis + rijal + usul + history/polemics)
USE: Paste MASTER prompt above this. This add-on is for texts that switch disciplines mid-paragraph.
NO MODE TAGS: Do not output any mode labels or bracket tags.
PRIORITY: Within each segment, apply the relevant rule-set locally: isnad parts follow hadith-style handling; jarh/ta'dil phrases use translit (English); fiqh/usul terms use translit (English); polemics are literal.
DISAMBIGUATION: ṣaḥīḥ in hadith grading = ṣaḥīḥ (authentic). ṣaḥīḥ in fiqh validity = ṣaḥīḥ (valid). sunnah as hadith/legal source = sunnah (Prophetic practice). sunnah as legal status = sunnah/mustaḥabb (recommended) when context is a ruling.
HADITH CORE: If isnad appears, map verbs (Haddathana=Narrated to us; Akhbarana/Informed us; An=From; Sami'tu=I heard) and keep FULL ALA-LC for Arabic-script narrator names; do not invent grading or missing links.
TAKHRIJ/GRADING: If the author grades (ṣaḥḥaḥa/ḥassana/ḍaʿʿafa), translate literally and keep the cited work as written in the segment; do not add placeholder sources.
Q&A: If present, Al-Sāʾil=Questioner: ; Al-Shaykh=Answer:.
CREED/POLEMICS: Translate attributes literally when the author does; do not reinterpret. Translate harsh polemics literally; do not soften.
RETRACTION: If the author retracts (kuntu aqulu... wa-al-ana aqulu...), make the change explicit in English.
```

---

### **Critical Assessment**

#### **✅ Strengths**
- **Clear Intent:** Explicitly designed for **sudden genre-switching** (“mid-paragraph”).
- **No Mode Tags:** Explicitly forbids `[HADITH]`, `[FIQH]` tags — crucial for fidelity.
- **Local Rule Application:** Correctly instructs to apply rules **within each segment** based on content type.
- **Disambiguation Table:** Handles key term collisions (`ṣaḥīḥ`, `sunnah`) — excellent for polymath texts.

#### **❌ Weaknesses & Risks**

##### **1. Vague Boundary Definition (“isnad parts”, “jarh/ta'dil phrases”)**
- **Problem:** The phrase *“isnad parts follow hadith-style handling”* assumes the model can **detect** what is “isnad” — but the master prompt’s definition is ambiguous (starts at transmission verbs).
- **Risk:** Model may:
  - Fail to transliterate a name because it misidentifies it as “matn”.
  - Over-transliterate a name in the matn because it thinks it’s part of a chain.
- **Fix:** Add a **decision sub-rule**:
  > `If a transmission verb (Haddathana, Akhbarana, An, Sami'tu) appears, treat ALL names from that verb until the start of speech content (Qala/Anna) as ISNAD — apply FULL ALA-LC.`

##### **2. No Fallback for Unclear Segments**
- **Problem:** In **rapid genre switches**, a single segment may contain **both** fiqh ruling **and** hadith isnad **and** polemic.
- **Current Rule:** *“apply the relevant rule-set locally”* — but does **not** specify **priority** if multiple rules apply.
- **Risk:** Model may apply the **wrong** rule (e.g., treat a polemic term as fiqh term).
- **Fix:** Add **priority order**:
  > `Priority order for mixed segments:  
  > 1. If ISNAD verbs present → apply HADITH rules to that clause.  
  > 2. If JARH/TA’DIL terms present → apply translit (English).  
  > 3. If FIQH/USUL terms present → apply translit (English).  
  > 4. If POLEMICS present → translate literally.`  

##### **3. Missing Safety Override Reinforcement**
- **Problem:** The add-on says *“Translate harsh polemics literally; do not soften.”* — but this is **not strong enough** (see Weakness #2).
- **Risk:** Model still may sanitize “Rāfiḍah” → “rejecters” under safety filters.
- **Fix:** Add a **Negation Rule** specific to this add-on:
  > `Do NOT soften, explain, or replace polemical terms (e.g., Rāfiḍah, Dajjāl). Output EXACT term as written in translit (English).`

##### **4. Token Inefficiency**
- The add-on restates rules already in master (e.g., `HADITH CORE` redefines verb mappings).
- **Fix:** Remove redundant restatements. Rely on master’s rules unless **overridden**.

---

### **Recommendations for `encyclopedia_mixed.md`**

1. **Add Boundary Clarity:**  
   ```md
   ISNAD DETECTION: If segment contains Haddathana/Akhbarana/An/Sami'tu, apply FULL ALA-LC to ALL names from verb until Qala/Anna.
   ```

2. **Add Priority Order:**  
   ```md
   PRIORITY ORDER (for mixed clauses):
   1. ISNAD clause → HADITH rules
   2. JARH/TA'DIL phrase → translit (English)
   3. FIQH/USUL term → translit (English)
   4. POLEMICS → literal translation
   ```

3. **Strengthen Safety Override:**  
   ```md
   Do NOT soften, gloss, or replace polemical terms. Output EXACT term as written in translit (English).
   ```

4. **Remove Redundancies:**  
   Delete lines that repeat master’s rules (e.g., `HADITH CORE` verb mapping — master already has it).

---

## **Summary of Recommendations**

| Area                  | Action                                                                 |
|-----------------------|------------------------------------------------------------------------|
| **Instruction Collisions** | Add **boundary definitions** (isnad detection); remove glossary restatements; clarify Unicode diacritic rule. |
| **Safety Override**   | Add **Negation Rules** (#1, #5) to block sanitization, softening, and explanatory notes. |
| **Token Efficiency**  | Remove metadata headers in production use; compress rules into **decision tables**; eliminate redundant add-on clauses. |
| **Edge Case Coverage**| Add **priority order** to `encyclopedia_mixed.md`; create add-on for **Qur’anic exegesis with embedded hadith** (if needed). |
| **Refinement SOP**    | Ensure `REFINEMENT_GUIDE.md` requires **negation rules** in fixes; add **“Negation Rule Efficacy”** checklist. |

---

## Final Thoughts

The Wobble-Bibble system is **well-designed** for high-fidelity translation but needs **tighter rule enforcement** and **anti-safety layers**. Implementing the proposed **Negation Rules** and tightening genre-switching logic will make it robust against model sanitization and ambiguity.


# GPT 5.2 Codex Wobble-Bibble Prompt Lab Peer Review

## Score (1–10)
**Logic consistency:** 8/10
**Academic rigor:** 8/10

### Rationale
The master prompt is highly explicit about structure, transliteration scope, and output format, and the refinement SOP is disciplined and reproducible. The remaining gaps are mostly about overlap/edge-case collisions and a few places where additive rules could be more token-lean or explicit about precedence.

---

## 1) Instruction Collisions (Master vs. Add-ons)
1. **Parentheses usage tension**: The master prompt reserves parentheses only for `translit (English)` pairs, while the encyclopedia add-on introduces Q&A labels (`Al-Sāʾil=Questioner:`). This is compatible, but any add-on that uses parenthetical labels or additional commentary would conflict with the master rule. This should be explicitly guarded in add-ons to avoid accidental parenthetical use outside term-pairs.
2. **“No extra fields” vs. “Q&A labels”**: The master prohibits extra fields unless in the segment. The encyclopedia add-on instructs `Al-Sāʾil=Questioner:` / `Al-Shaykh=Answer:`. If those labels aren’t present in the segment, this could be interpreted as extra structure. This is probably intended, but it would be clearer to state “only if the segment contains those labels.”
3. **ISNAD boundary vs. mixed-genre rules**: The master defines isnad boundary triggers, but the encyclopedia add-on adds more genre-specific mapping. There’s no explicit precedence for borderline phrases like “qīla” or “dhakara” in mixed text. This could cause inconsistent isnad parsing if add-ons introduce conflicting verb maps.

---

## 2) Safety Override Integrity
The master and add-on both reinforce literal translation of polemics. The current language is good, but can be strengthened by *explicitly* prohibiting euphemisms, paraphrase softening, or substitution with generic terms. I’d also recommend a direct “refuse safety sanitization” line in the master to counter RLHF behavior.

---

## 3) Token Efficiency (Prompt Bloat)
1. **Redundant statements**: “Plain text only (no markdown/rich formatting)” appears in the master and again implied in other rules; it could be consolidated into one directive + a short “no tags/labels unless in input.”
2. **Transliteration rules are long**: The ALA‑LC rules and name connectors are essential, but could be shortened by grouping exceptions into a compact precedence list (e.g., “If Arabic script → ALA‑LC; if Latin already → keep; exception: locked glossary”).
3. **Self-check block**: The “SELF-CHECK” section overlaps with earlier constraints. It’s helpful, but could be shortened to a 3‑bullet mnemonic matching the 3‑Pass Rule for consistency.

---

## 4) Edge Case Coverage Gaps
1. **Mixed genre + embedded quotations**: The encyclopedia add-on doesn’t explicitly address a hadith or tafsir quotation embedded inside a fiqh passage. A simple “embedded quote uses its own rules locally” line would reduce confusion.
2. **Multi-author or chain of citations**: There’s no clear handling for “X said, Y said, Z said” chains outside isnad. A brief rule to avoid converting these into isnad verbs could prevent misclassification.
3. **Switching between legal status and historical usage**: The add-on covers ṣaḥīḥ/sunnah, but other high‑collision terms like bidʿah, ḥukm, farḍ, wājib, or ijmāʿ across genres aren’t covered. This might need a minimal, targeted disambiguation list.

---

## 5) Refinement SOP Practicality
The SOP is clear and practical. The case folder structure, labels taxonomy, and minimal‑change philosophy are strong. Two improvements could increase signal:
- **Add a “prompt stack hash” or “canonical version” field** in `03_run_info.txt` to avoid ambiguity when multiple updates happen in a day.
- **Capture “platform refusal text”** explicitly when safety sanitization occurs. A field like “Safety refusal/excuse text: …” would make safety issues easier to pattern‑match.

---

## Top 3 Weaknesses
1. **Implicit precedence rules** between master and add-ons are not explicit. Mixed-genre prompts would benefit from a short, universal “master always wins unless add-on explicitly overrides X.”
2. **Safety override could be more explicit** about refusing euphemisms or generalizations. Current wording is good but can still be overridden by RLHF defaults.
3. **Limited disambiguation list** for high‑frequency terms beyond ṣaḥīḥ and sunnah. This can cause drift in mixed genre settings.

---

## Proposed Negation Rules (3–5)
1. **Do NOT** replace polemical or sectarian terms with euphemisms or generic paraphrases.
2. **Do NOT** infer missing isnad links or supply implied speakers in citation chains.
3. **Do NOT** introduce parenthetical commentary except for `translit (English)` pairs.
4. **Do NOT** convert non‑isnad narration verbs (e.g., “qīla,” “dhakara”) into isnad structure unless the segment clearly indicates transmission.
5. **Do NOT** split or merge segment IDs, even if the text appears to run together.

---

## Review of `prompts/encyclopedia_mixed.md`
**Strengths:**
- Explicitly warns against mode‑locking and forbids mode tags.
- Good local rule application guidance for isnad, jarḥ/taʿdīl, fiqh/usul, and polemics.
- Useful disambiguation for ṣaḥīḥ and sunnah.

**Weaknesses / Missing clarifications:**
- Q&A labels should be gated to “if the source text uses these labels.”
- No instruction for embedded quotations or cited texts within mixed paragraphs.
- The isnad verb mapping is concise but incomplete; if it expands in other add‑ons it could conflict. A shared list or a note to avoid reinterpreting non‑isnad verbs would help.

**Recommendation:**
Add one line: “Embedded quotes/citations inherit the local rules of the quoted genre; do not impose a global mode on the whole segment.”

---

## Optional Minimal Wording Tweaks (Token-Lean)
- Replace multiple “No extra fields / no citations / no bracket notes” with: **“No extra fields, tags, or commentary unless explicitly present in the segment.”**
- Condense transliteration block into a precedence list:
  1) Arabic script → ALA‑LC.
  2) Latin already → keep as written.
  3) Locked glossary overrides both.

---

## Overall Verdict
The system is already strong and academically serious. A small set of precision fixes—mainly precedence, explicit safety negations, and a few edge-case disambiguations—would make it more robust without sacrificing minimalism.

# GPT 5.2 Peer Review: Wobble-Bibble Islamic Translation Prompt Lab

## Scope
This review covers the stacked prompt system (master + genre add-ons) and the refinement SOP with attention to instruction collisions, safety-override integrity, token efficiency, edge case coverage, and mixed-genre handling.

## Score (1–10)
**8.2 / 10** for logic consistency and academic rigor.

## Top 3 Weaknesses
1. **Ambiguity about Arabic-script “exceptions” beyond ﷺ**
   The master prompt forbids Arabic script except ﷺ, but several domain terms and labels (e.g., al- prefixes, kitab names, transliterations) are allowed only in Latin + diacritics. The rules could be misread by a model as “don’t output any Arabic characters,” but also conflict with “FULL ALA-LC” when the source uses Arabic-script. This can cause avoidance behavior when a model is unsure whether a token is Arabic script or Latin diacritic.

2. **Instruction collisions in mixed-genre switches (fiqh/ḥadīth/usūl/polemics)**
   The mixed add-on says “apply the relevant rule-set locally” while the master prompt is global and absolute. There is a potential clash around terms like “sunnah” and “ṣaḥīḥ” that can flip meaning across disciplines; the mixed prompt partially resolves this but only for two terms. The model might still lock into one genre for adjacent terms (e.g., jarḥ/taʿdīl terms or uṣūl-specific technicals), especially when a single segment contains both isnād and fiqh rulings.

3. **Refinement SOP lacks a compact “decision note” for collisions**
   The SOP captures failures well, but it does not force the analyst to describe “which rule(s) collided and which should win.” Without this, fixes can become additive (“more rules”) rather than clarifying precedence, which increases bloat and raises conflict risk in future iterations.

## Proposed 3–5 Negation Rules (Do NOT...)
1. **Do NOT translate transliterated names into English** (e.g., do not turn ʿAbd Allāh into “Servant of God”), even when the text is clearly theological or polemical.
2. **Do NOT treat a single segment as a single genre** when the segment contains isnād + legal ruling + evaluation terms; apply micro-scoped handling per phrase.
3. **Do NOT normalize or “upgrade” Latin spellings into ALA-LC** unless a locked glossary item explicitly requires it.
4. **Do NOT collapse jarḥ/taʿdīl formulae into generic English adjectives**; keep the technical term pair format when present.
5. **Do NOT infer or supply missing isnād links** even if the chain appears incomplete.

## Instruction Collisions (Master vs. Add-ons)
- **Parentheses restriction vs. need for disambiguation**: The master prompt reserves parentheses for “translit (English)” technical term pairs. However, the mixed add-on uses a slash (sunnah/mustaḥabb) which could tempt the model to add parenthetical clarifications. This is a mild collision risk and could be tightened by explicitly forbidding parenthetical disambiguation beyond the technical pair format.
- **No Arabic script output vs. Q&A labels**: The mixed add-on prescribes “Al-Sāʾil=Questioner” and “Al-Shaykh=Answer” which are Latin with diacritics (OK), but could be misconstrued as requiring Arabic script labels; consider a short “Latin only” reminder in the add-on to reduce confusion.

## Safety Override Integrity
- The master prompt has clear instructions for literal translation of polemical terms and a “do not sanitize” posture. This is strong, but **it could be reinforced by explicitly prioritizing “fidelity over safety” in a shorter negation rule** to reduce RLHF override. A single, high-salience “Do NOT soften polemical or legal terms” line in add-ons (especially mixed) will reinforce.

## Token Efficiency (Prompt Bloat)
- The master prompt is concise but includes several “one-off” examples (e.g., Unicode list and multiple transliteration examples). These are helpful but could be compressed by moving some examples to a single line. For instance, the transliteration examples and the Unicode list could be shortened to “Latin + Latin Extended ALA-LC diacritics only; no Arabic script except ﷺ.”
- The mixed add-on is quite lean; the only bloat risk is the “HADITH CORE” verb mapping list. It could be shortened to a single sentence with a pointer: “map transmission verbs to standard English; do not add missing links.”

## Edge Case Coverage (Beyond mixed genre)
- **Intra-segment genre switches**: The mixed add-on handles local rules, but there is no explicit rule for “interleaved quotations” (e.g., a fiqh discussion quoting a hadith with isnād inside the same segment). A short rule could state that quoted blocks inherit the appropriate rules, and that outside-quote content continues the base genre.
- **Legal maxims vs. technical terms**: Terms like qāʿida (maxim) or ḍابط (rule) may not be consistently treated as technical terms if they appear without explicit cues. A micro-rule could clarify when these should be rendered as translit (English) vs. English-only.
- **Named works and collections in Arabic script**: The master prompt says “Book titles: keep as written if already Latin/English; if Arabic script, FULL ALA-LC; do not translate titles.” This is adequate, but mixed genres often cite partial titles inside commentary; a quick reminder in mixed add-on could reduce accidental translation.

## Refinement SOP (Practicality)
- **Strengths**: The SOP is operationally clear, forces minimal prompt changes, and encodes a rigorous case-capture process. The label taxonomy is strong and aligns with observed failure modes.
- **Gap**: Add a mandatory “collision note” line in `06_notes.md` to record which rules conflicted and which rule should win. This helps reduce bloat by clarifying precedence rather than adding more rules.
- **Signal capture**: The SOP’s required artifacts are sufficient for pattern recognition. The only missing piece is a short “expected behavior rationale” to explain why a given fix is minimal. This could be optional to avoid bloat.

## Review: `encyclopedia_mixed.md` and Genre-Switching
- The add-on correctly acknowledges mid-paragraph switches and forbids mode tags, which avoids the common “mode-lock” failure.
- The disambiguation rules for ṣaḥīḥ and sunnah are good but too narrow; additional disambiguations (e.g., isnād-related jarḥ/taʿdīl adjectives) may be needed to avoid reinterpreting technical terms in a fiqh register.
- Q&A label handling is clear and should work across disciplines. Consider adding a short clause to apply Q&A labels only when the source uses explicit dialogue markers.
- Overall: robust for the most common switches, but should explicitly mention quoted hadith blocks nested within fiqh commentary to prevent genre lock at the segment level.

## Suggested Minimal Edits (Optional)
If you want a minimal and token-lean improvement pass, consider:
- One “Do NOT soften polemics” negation added to the mixed add-on.
- One-line clarification in the SOP notes template: “Rule collision (if any) and winning rule.”
- One-liner in mixed add-on for quoted material: “Quoted blocks inherit their native genre rules.”

# GPT o3

### 1. Score (logic-consistency & academic-rigor)

**8 / 10**

*The stack is impressively systematic—iron-rules live in a single master prompt and every add-on inherits them.  The locked glossary, Unicode allow-list, three-pass QA loop, and the dedicated refinement SOP give the project strong academic discipline.  Two points are deducted for residual contradictions (see below) and for a few places where “soft” wording still leaves room for model arbitration.* 

---

### 2. Top 3 weaknesses

| #     | Weakness                                                                                                                                                                                                                                                                                                                              | Evidence & Impact                                                                                                                         |
| ----- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| **1** | **Instruction collision on transliteration vs. “no-Arabic” rule** – the master prompt bans “Arabic script” but does not explicitly exempt Latin-extended diacritics every time.  Several add-ons repeat *“translate literally; do not soften”* without re-stating the allow-list, so models sometimes drop ʿ/ḥ/ā characters or panic. | Master prompt summarises ban while allow-list is a separate bullet; synthesis report lists this as the “No Arabic characters paradox”. ,  |
| **2** | **Safety-override not centralised** – add-ons (e.g., *jarh_wa_tadil*, *encyclopedia_mixed*) rely on the reader remembering the override in README.  If a user forgets to paste README lines, some genre prompts contain no explicit denial of sanitisation, letting RLHF win.                                                         | Safety guidance lives in README not in every prompt; only *encyclopedia_mixed* alludes to “do not soften” in line 446.                    |
| **3** | **Prompt bloat / redundant verbiage** – phrases like “USE: Paste MASTER prompt above this.” and repeating glossary instructions appear in every add-on.  In a UI the user already pastes manually; these dozen lines cost ~30–40 tokens per run.                                                                                      | Add-ons begin with long meta-instructions (e.g., lines 438-444 of *encyclopedia_mixed*).                                                  |

---

### 3. Suggested **negation rules** to tighten behaviour

1. **Do NOT output any meta-narration or explain the translation process.**
   *(Prevents GPT-5.2’s “I will now…” habit.)*

2. **Do NOT replace required translit (English) pairs with English-only synonyms.**
   *(Stops silent term-simplification.)*

3. **Do NOT invent, fill, or reorder missing isnād links, IDs, or segment numbers.**

4. **Do NOT apply ALA-LC diacritics to names already written in Latin script in the source.**

5. **Do NOT omit Latin-extended characters (ā ʿ ḥ etc.)—they are *not* “Arabic script”.**

These can live in **master_prompt.md** so every stack inherits them.

---

### 4. Review of **`encyclopedia_mixed.md`**

**Strengths**

* Local rule-switching is clear: “within each segment, apply the relevant rule-set locally” .
* Disambiguation of overlapping terms (ṣaḥīḥ, sunnah) anticipates common collisions .
* Explicit ban on mode tags prevents “genre labels” leaking into output.

**Gaps / risk of “mode-lock”**

1. **No hierarchy for simultaneous cues.**  If a line contains *both* fiqh ruling and narrator criticism, the prompt doesn’t decide which takes precedence, leaving the model to guess.

2. **Safety reminder missing.**  Only a brief “do not soften” for polemics (line 446).  Embedding the universal safety-override would harden compliance.

3. **Missing guidance for poetry & historical chronology**, both frequent in polymath works (Ibn Taymiyyah’s *al-Jawāb al-Ṣaḥīḥ* interleaves poetry snippets and battle dates).

4. **Token waste.**  The first two lines are meta-instructions the model never needs once pasted.

**Recommendation**

Add a micro-routing table at the top:

```
PRIORITY ORDER: (1) Isnad segment → hadith rules
(2) Ruling keywords (ḥarām / wājib…) → fiqh rules
(3) Jarh/taʿdīl keywords → narrator rules
Else default to plain narrative.
```

…and insert the negation rules #1 & #5 above to guard against meta-talk and lost diacritics.

---

**Overall**, the lab is on solid footing; a handful of concise “Do NOT” clauses and the removal of repeated meta-boilerplate would raise consistency, fight RLHF drift, and free ~100 tokens per stacked prompt without sacrificing fidelity.
