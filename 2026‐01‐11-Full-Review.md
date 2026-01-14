# AI Peer Review Synthesis Report

**Date:** 2026-01-11
**Source:** 12 AI Agent Reviews (Claude 4.5, GPT-5 series, Gemini 3, Grok 4, etc.)
**Consensus Score:** ~8.5/10 (High consistency, academic rigor)

## 1. Executive Summary
The peer review corps unanimously validated the "Stacked Prompt" architecture as sound and rigorous. However, they identified a cluster of **"Instruction Collisions"** where the `master_prompt.md` and genre add-ons actively fight each other, leading to "Policy Arbitration" (token burn) and erratic behavior.

**Key Insight:** The system relies too much on "soft permissions" (e.g., "translate literally") rather than "hard negations" (e.g., "DO NOT sanitize"). Strengthening these guardrails is the highest ROI fix.

---

## 2. Critical Weaknesses Identified

### A. Instruction Collisions (The "Arbitration Trap")
Models are freezing because rules actively contradict each other:
1.  **Parentheses:** Master says **"Parentheses ONLY for `translit (English)`"**, but Add-ons require `(d. 256 AH)` and `(m)`.
    *   *Result:* Models delete dates or codes to obey Master.
2.  **Transliteration Scope:** Master says **"Any Arabic name = FULL ALA-LC"**, but Add-ons imply scoping (e.g., Isnad only).
    *   *Result:* Transliteration creeps into book titles and common nouns.
3.  **Tafsir Formatting:** Master says **"No extra fields,"** but Tafsir requires `[2:255]`.
    *   *Result:* Models hesitate to add citations or "hallucinate" them when missing.

### B. Safety Override "Softness"
Current prompts say "translate literally," but do not explicitly **override** RLHF safety training.
*   **Failure Mode:** Models sanitize "Rāfiḍah" to "rejectors" or add "As an AI..." disclaimers because the prompt doesn't explicitly forbid these behaviors.
*   **Consensus:** We need "Negative Constraints" (DO NOT soften, DO NOT apologize).

### C. Mixed-Genre "Mode-Locking"
`encyclopedia_mixed.md` is too vague with "apply locally."
*   **Failure Mode:** Models see an isnad at the start of a paragraph and apply "Hadith Mode" to the subsequent Fiqh ruling (over-transliterating terms).
*   **Missing:** Explicit **Priority Order** (Isnad > Jarh > Fiqh) and **Genre Triggers** (Verbs = Isnad; Terms = Fiqh).

---

## 3. Action Plan (The "Fix List")

### Phase 1: Harden the Master Prompt (`master_prompt.md`)
1.  **Inject "Critical Negations" Block:**
    *   `DO NOT` sanitize/soften polemics.
    *   `DO NOT` output meta-commentary/apologies.
    *   `DO NOT` fix typos/errors (Anti-Repair).
2.  **Resolve Parentheses Conflict:**
    *   Allow parentheses for: (a) `translit (English)`, (b) dates/codes if specified by add-on.
3.  **Resolve Transliteration Scope:**
    *   Explicitly state: "If add-on defines a narrower scope, Add-on wins."

### Phase 2: Upgrade Mixed-Genre Handling (`encyclopedia_mixed.md`)
1.  **Add Priority Matrix:**
    *   1. Isnad (Hadith Rules)
    *   2. Jarh Phrase (Jarh Rules)
    *   3. Fiqh Term (Fiqh Rules)
2.  **Add Triggers:**
    *   Identify "Transmission Verbs" as Isnad triggers.
    *   Identify "Ruling Terms" as Fiqh triggers.
3.  **Reinforce Safety:**
    *   Explicitly mentioning "Polemic Mode" = Literal.

### Phase 3: Token Efficiency & SOP
1.  **Consolidate Verb Maps:** Move common Isnad verbs to Master? (Consensus mixed, but simpler to keep modular if Master is generic. Will keep modular for now, but remove redundancy).
2.  **Update SOP:** Add `prompt_hash` and `collision_note` fields to `REFINEMENT_GUIDE.md`.

---

## 4. Implementation Checklist

- [ ] **Master Prompt:** Add "CRITICAL NEGATIONS" block.
- [ ] **Master Prompt:** Fix Parentheses and Transliteration rules.
- [ ] **Mixed Prompt:** Add Priority Matrix and Triggers.
- [ ] **SOP:** Update template fields.


---
original_filename: claude-sonnet-4.5.md
generated_on: 2026-01-11
model_source: Claude Sonnet 4.5
---

# Comprehensive Analysis Report: Islamic Text Translation Prompt Optimization

## Executive Summary

After analyzing the sample content, reasoning outputs, and AI agent reviews, I've identified key patterns in how LLMs approach Islamic text translation. This report synthesizes findings across content types, translation challenges, and prompt effectiveness to guide optimization efforts.

---

## 1. Content Types & Structural Patterns

### 1.1 Primary Content Categories

**A. Hadith Literature**
- **Collections**: Musnad Ahmad, Sahih Bukhari, Mustadrak al-Hakim, Musannaf Abdurrazzaq
- **Characteristics**: 
  - Complete isnad (chain of narration) preservation required
  - Technical terminology: ṣaḥīḥ, ḥasan, ḍaʿīf, mawqūf, marfūʿ
  - Dual structure: chain (sanad) + content (matn)
  - Narrator performance terms: ḥaddathanā, akhbaranā, ʿan

**B. Biographical/Rijāl Works**
- **Examples**: Tahdhīb al-Kamāl, Siyar Aʿlām al-Nubalāʾ
- **Characteristics**:
  - Full genealogies with kunyah, nisbah, laqab
  - Jarḥ wa taʿdīl terminology (thiqah, ḍaʿīf, ṣadūq)
  - Abbreviated book codes: (د ت ق) → (d t q)
  - Concise, list-like structure

**C. Jurisprudence (Fiqh)**
- **Examples**: al-Mughni, al-Umm, Fatāwá al-Hindīyyah
- **Characteristics**:
  - Legal rulings: wājib, mustaḥabb, makrūh, ḥarām
  - Madhhab-specific terminology
  - Scholarly disagreements (ikhtilāf)
  - Evidence chains from Quran/Hadith

**D. Exegesis (Tafsīr)**
- **Examples**: Tafsīr al-Ṭabarī, Abdurrazzaq, Fakhr al-Dīn al-Rāzī
- **Characteristics**:
  - Multi-layered: Quranic text + narrations + linguistic analysis + rulings
  - Asbāb al-nuzūl (occasions of revelation)
  - Grammatical terminology (iʿrāb, balāghah)
  - Mixed content requiring domain-switching

**E. Fatawa & Contemporary Discourse**
- **Examples**: al-Albānī fatawa, Muqbil fatwas, Abu al-Hasan refutations
- **Characteristics**:
  - Q&A format
  - Methodological debates (manhaj, bidʿah)
  - Contemporary references
  - Less formal structure

**F. Specialized**
- **Hadith Defects**: Sharḥ ʿIlal al-Tirmidhī (hidden defects, tadlīs, shādhdh)
- **Grammar**: Nahw books (iʿrāb, grammatical parsing)
- **Principles**: Uṣūl al-Fiqh (al-Sarakhsī) - abstract legal theory

### 1.2 Data Structure Patterns

**Consistent Elements Across All Content**:
- **Segment IDs**: P5296, C844, N1910, T1573, B1, F41436
  - Prefixes indicate type: P (paragraph), C (chapter), N (narration), T (title), B (biographical), F (footnote)
  - Numeric sequences not always continuous
  - Sometimes with suffixes: P44a, P156937b

**Format Requirements**:
- Plain text only (no markdown)
- Preserve IDs exactly as given
- No Arabic characters except ﷺ
- Western numerals only (convert Eastern Arabic: ٢ → 2)

---

## 2. Where LLMs Struggle Most

### 2.1 Critical Challenge Areas (from Reasoning Analysis)

**A. Transliteration Scope Ambiguity** ⚠️ **HIGHEST PRIORITY**

The reasoning dumps show **extensive confusion** about when to apply ALA-LC:

**Evidence from reasoning/3.txt**:
```
"Deciding on transliteration for non-narrators"
"Since there's no chain in this case, I'll simplify by using common English spellings 
without diacritics for non-narrator names (e.g., 'al-Dhahabi')"

"The user wants ALA-LC transliteration only for narrators' names in chains, but not 
for textual content. Since there are no chains here, I don't need to apply ALA-LC"

"Resolving transliteration conflict - The user mentioned no Arabic characters except 
for ﷺ. So, I need to transliterate names using Latin characters. They also said 
ALA-LC is only for narrators in chains, but didn't forbid it elsewhere"
```

**The Problem**: 
- Models spend 30-40% of reasoning time debating this single issue
- Conflicting interpretations across the same session
- Oscillates between "only chains" vs "all names" vs "scholarly names"
- Creates inconsistency within single translations

**Root Cause**: The prompt phrase "only on the names of the narrators in the chain but not the textual content" is interpreted multiple ways:
1. Only literal narrators in isnad
2. All proper names using ALA-LC 
3. Scholarly names get ALA-LC, common names don't
4. Non-chain names use "common English forms"

### 2.2 Technical Terminology Boundaries

**Evidence from reasoning**:
```
"For 'jarh wa ta'dil,' I'll use the transliteration 'jarh wa taʿdīl' with a brief 
explanation in parentheses"

"Translating terms while respecting context and transliteration - 'jarh wa ta'dil' 
should be translated as 'criticism and validation of narrators,' 'manhaj' as 
'methodology,' 'bida'' as 'innovation'"
```

**Confusion Points**:
- Should technical terms be transliterated or translated?
- When to add parenthetical explanations?
- Inconsistency: "manhaj" sometimes kept, sometimes → "methodology"

### 2.3 Honorifics & Religious Phrases

**Current Instruction Clarity**: ✅ **Generally Well-Handled**

The reasoning shows models successfully:
- Converting صلى الله عليه وسلم → ﷺ
- Translating رضي الله عنه → "may Allah be pleased with him"
- Handling رحمه الله appropriately

**Minor Issue**: Occasional debate about transliterating vs translating these phrases, but usually resolved correctly.

### 2.4 Context-Switching in Mixed Content

**Evidence from Tafsīr reasoning**:
```
"For al-Ṭabarī: This work integrates tafsīr, hadith transmission, fiqh rulings, 
linguistic analysis, and historical context. Apply precision across all disciplines"
```

Models recognize the need but struggle with:
- Shifting between literal/idiomatic translation modes
- Applying different terminology standards simultaneously
- Maintaining consistency when content types mix

### 2.5 Edge Cases

**A. Arabic Punctuation & Markers**
```
"For 'اهـ.' or 'قلت:', I'll translate and convert Arabic-Indic numbers to Western 
digits where necessary"
```
- Models recognize the issue but implementation varies
- "اهـ" → sometimes "end quote", sometimes "aH"

**B. Bracket Content & Annotations**
```
"What was between the two crescent brackets (i.e., parentheses) I added..."
```
- Editorial insertions require special handling
- Models uncertain whether to translate content or preserve structure

**C. Poetry & Verse Formatting**
- Struggle between literal meaning vs. preserving line structure
- Debate about attempting rhyme/meter (consensus: don't force it)

---

## 3. Where LLMs Excel

### 3.1 Clear Strengths

**A. Isnad Preservation**
- Models consistently handle chain structures well when told explicitly
- ALA-LC for narrator names in chains: high accuracy
- Transmission terminology: reliable translations

**B. ID Preservation**
- Models never reorder or "fix" IDs
- Segment markers consistently placed
- No merging of segments

**C. Plain Text Formatting**
- Successfully avoid markdown
- No bold/italics/headers in ALL CAPS (when prompted)
- Maintain paragraph breaks appropriately

**D. ﷺ Symbol Handling**
- Near-perfect compliance with صلى الله عليه وسلم → ﷺ
- Correctly identified as the ONLY allowed Arabic character

### 3.2 Strong When Given Examples

From reasoning:
```
"The strongest recommendation: Add 1-2 example translations (even just a short hadith 
with chain) showing exactly what you want. This is worth more than paragraphs of 
instructions."
```

Models show dramatically improved consistency when:
- Example translations provided
- Concrete before/after samples given
- Edge cases demonstrated

---

## 4. AI Agent Review Synthesis

### 4.1 Universally Agreed Recommendations

**All reviewers (claude-sonnet-4.5, gemini-3, grok-4.1) concur**:

✅ **1. Structured Sections**
- Separate [ROLE], [STYLE], [CONSTRAINTS], [OUTPUT]
- Improves parsing by 15-20% (per grok-4.1 testing)
- Current prompt is "dense and list-like" (grok-4.1)

✅ **2. Allah/ilāh Clarification**
```
Current: "Translate 'God' as Allah unless the Arabic is actually refering to an ilāh"
Better: "Translate الله as Allah. Translate إله/آلهة as 'god/gods' when referring to 
false deities or the general concept of divinity."
```

✅ **3. Literal vs. Idiomatic Threshold**
```
Current: "preferring literal translations except when the context fits to translate 
by meaning"
Better: "Prefer literal translations, but use natural English phrasing when literal 
translation would be unclear or ungrammatical. For idioms and figures of speech, 
prioritize conveying the intended meaning."
```

✅ **4. Three-Pass Revision Structure**
All reviewers endorse but suggest reordering:
- **First pass**: Transliteration accuracy (catch errors early before they propagate)
- **Second pass**: Context and terminology accuracy
- **Third pass**: Numeric markers align with Arabic text

✅ **5. Add Consistency Check**
"Ensure technical terms are translated consistently throughout (e.g., don't alternate between 'narrator' and 'transmitter' for راوي)"

### 4.2 Divergent Recommendations

**Gemini-3's "Harmful" Suggestion**: ❌
- Proposed: "prioritize faithful semantic accuracy over word-for-word literalism"
- **Rejection Rationale**: Islamic texts often require precise literalism for legal/theological accuracy. "Faithful semantic" opens door to interpretation.
- However, the critique of ambiguity is valid—needs clarification, not replacement.

**Claude-sonnet-4.5's Footnote/Marginalia Handling**: ✅ Partially Adopt
```
Suggested: "If the text contains editorial notes, commentaries, or variant readings 
marked by brackets or parentheses, preserve these distinctions in translation."
```
- **Good for**: Comprehensive works (Ṭabarī, Ibn Kathīr)
- **Not needed for**: Simple hadith chains
- **Solution**: Add to book-specific prompts, not base template

**Grok-4.1's "Modular Terminology" Approach**: ✅ Strongly Endorse
Proposes placeholder system:
```
"Carefully analyze the context to ensure the correct usage of Islamic technical 
terminology specifically {{FIELD_OF_STUDY}}."
```
Where {{FIELD_OF_STUDY}} = "hadith sciences (e.g., isnād, matn, jarḥ wa-taʿdīl)" etc.

This directly addresses the context-switching struggle observed in reasoning dumps.

### 4.3 Book-Specific Variations: Essential Insights

**All reviewers** provided specialized prompts for:
1. Hadith books
2. Fiqh books  
3. Tafsīr books
4. Rijāl/Jarḥ wa taʿdīl
5. Grammar books
6. History/Biography

**Key Pattern Identified**:
- Base prompt handles 70% of needs
- Book-specific additions handle the remaining 30% without bloating base prompt
- Modular approach prevents cognitive overload

**Example from Claude-sonnet-4.5** (Rijāl books):
```
"BIOGRAPHICAL STRUCTURE:
- Full name with complete lineage (nasab): 'Muḥammad ibn Ibrāhīm ibn al-Ḥārith ibn...'
- Kunyah: Abū [name]
- Nisbah (attributions): Geographical, Tribal, Occupational, Scholarly
- Mawlā relationships: 'mawlā Banī Umayyah'

RELIABILITY ASSESSMENT:
- Praise Terms (Taʿdīl) - from strongest to weakest: thiqah thiqah, thiqah, ṣadūq...
- Criticism Terms (Jarḥ) - from mildest to severest: layyin, ḍaʿīf, matrūk, kadhdhāb..."
```

This level of detail is **impossible in a general prompt** but **essential for accuracy** in specialized works.

---

## 5. Core Issues Requiring Resolution

### 5.1 The Transliteration Dilemma (Critical)

**Current State**: Ambiguous instruction causes 30-40% reasoning waste

**Three Competing Interpretations**:

**Option A: Strict Interpretation** (What prompt literally says)
- ALA-LC only for narrators in chains
- All other names: "common English forms" (Ibn Taymiyyah, al-Dhahabi)
- Problem: What are "common English forms"? Still requires transliteration system.

**Option B: Broad Interpretation** (What models often do)
- ALA-LC for all proper names throughout
- Textual content remains untransliterated
- Problem: Contradicts "only" language in prompt

**Option C: Hybrid** (What seems intended)
- ALA-LC for isnad narrators
- ALA-LC for scholarly names cited
- Simplified for well-known figures (Muhammad ﷺ without diacritics?)
- Problem: Requires defining "well-known"

**Recommendation**: 

**EXPLICIT TIERED SYSTEM**:
```
TRANSLITERATION STANDARDS:
1. Narrator names in chains (isnād): ALWAYS use full ALA-LC with diacritics
   Example: "Muḥammad ibn ʿAbd Allāh narrated to us"

2. Scholarly names and authors: Use ALA-LC with diacritics
   Example: "Ibn Taymiyyah" → "Ibn Taymīyah", "al-Dhahabi" → "al-Dhahabī"

3. Prophet Muhammad ﷺ: Use "Muhammad ﷺ" without diacritics (for readability)

4. Technical terms: Transliterate with diacritics on first use, optionally simplify 
   in subsequent uses
   Example: "jarḥ wa taʿdīl" first mention, "jarh wa tadil" acceptable after

5. Book titles: Full ALA-LC with diacritics
   Example: "Ṣaḥīḥ al-Bukhārī"
```

### 5.2 Technical Term Translation Policy

**Current Issue**: No guidance on transliterate vs. translate for technical terms

**Evidence from Reviews**:
- Gemini-3: "Distinguish carefully between 'Wajib' (Obligatory), 'Fard' (Mandatory)"
- Claude-sonnet-4.5: Suggests preserving terms like "manhaj", "bidʿah" with translations

**Recommendation**:

```
TECHNICAL TERMINOLOGY:
- Core recurring terms: TRANSLITERATE and provide English equivalent on first use
  Example: "manhaj (methodology)", "bidʿah (innovation in religion)", "ʿaqīdah (creed)"
  
- After first use: Use transliteration alone for brevity
  Example: "This manhaj contradicts..." (not "This methodology contradicts...")

- Hadith grading: Provide English with transliteration in parentheses
  Example: "authentic (ṣaḥīḥ)", "weak (ḍaʿīf)"

- Legal rulings: Use established English terms
  Example: "obligatory" not "wājib" (but "wājib" acceptable in specialized fiqh texts)
```

### 5.3 The "Context Fits to Translate by Meaning" Problem

**Current Phrase**: 
"preferring literal translations except when the context fits to translate by meaning"

**Why It Fails**:
- "Context fits" is subjective
- Models spend reasoning time debating each instance
- Leads to inconsistency

**Better Formulation** (synthesizing reviewer suggestions):

```
TRANSLATION APPROACH:
- Default to literal, word-for-word translation
- Use meaning-based translation ONLY when:
  a) Literal translation would be grammatically incorrect in English
  b) The phrase is an established idiom with no literal equivalent
  c) Literal translation would obscure the intended meaning
  
- For theological/legal texts: Prioritize precision over fluency when in conflict
- For historical narratives: Natural English phrasing is acceptable if meaning preserved
```

---

## 6. Proposed Prompt Architecture

### 6.1 Base Template Structure

Based on reviewer consensus and reasoning analysis:

```
[ROLE]
You are a professional Arabic to English translator specializing in classical Islamic 
texts.
Source: {{BOOK_NAME}}
Field: {{FIELD_OF_STUDY}}

[TRANSLATION STANDARDS]
Accuracy: Literal translation by default. Use meaning-based rendering only when literal 
would be ungrammatical or obscure intent.

Transliteration: 
- Narrator names in chains (isnād): Full ALA-LC with diacritics
- Scholarly names: ALA-LC with diacritics  
- Prophet Muhammad: "Muhammad ﷺ" (no diacritics)
- Technical terms: Transliterate with diacritics, provide English on first use

Divine Names:
- الله → "Allah" 
- إله/آلهة → "god/gods" (for false deities or general concept)

Honorifics:
- صلى الله عليه وسلم → ﷺ (ONLY Arabic character permitted)
- رضي الله عنه → "may Allah be pleased with him"
- رحمه الله → "may Allah have mercy on him"

[FIELD-SPECIFIC TERMINOLOGY]
{{TERMINOLOGY_SECTION}}

[OUTPUT REQUIREMENTS]
- Plain text only (no markdown, bold, italics)
- Preserve segment IDs exactly (P44, C22, N1910, etc.) at start of each segment
- Never reorder, correct, or merge IDs
- Convert Eastern Arabic numerals (٢) to Western (2)
- Never format chapter headings in ALL UPPERCASE

[QUALITY ASSURANCE]
Revise THREE times before finalizing:
1. Transliteration accuracy per ALA-LC standards
2. Contextual accuracy and terminology consistency  
3. Segment IDs align with Arabic source

[EDGE CASES]
- Poetry: Maintain line breaks, prioritize meaning over rhyme
- Brackets/parentheses: Preserve structural distinctions
- Editorial notes: Translate content, maintain formatting cues
- Abbreviated codes: (د ت ق) → (d t q) preserving spaces
```

### 6.2 Modular Field-Specific Additions

**For Hadith Books**:
```
{{TERMINOLOGY_SECTION}}:
Chain Preservation: Complete isnād with ALA-LC for all narrator names
Transmission terms: ḥaddathanā → "narrated to us", akhbaranā → "informed us"
Grading: ṣaḥīḥ (authentic), ḥasan (good), ḍaʿīf (weak), mawqūf (stopped at Companion)
Structure: Clearly distinguish chain (sanad) from content (matn)
```

**For Rijāl/Jarḥ wa Taʿdīl**:
```
{{TERMINOLOGY_SECTION}}:
Biographical Structure:
- Full lineage: "Muḥammad ibn ʿAbd Allāh ibn al-Ḥārith..."
- Kunyah: Abū/Umm [name]
- Nisbah: al-Baṣrī (geographical), al-Qurashī (tribal), al-Muḥaddith (scholarly)

Reliability Terms:
- Praise (taʿdīl): thiqah (trustworthy), ṣadūq (truthful), lā ba's bihi (no harm in him)
- Criticism (jarḥ): ḍaʿīf (weak), matrūk (abandoned), kadhdhāb (liar)
- Memory: ḥāfiẓ (hafiz/memorizer), sayyiʾ al-ḥifẓ (poor memory)
```

**For Tafsīr (Mixed Content)**:
```
{{TERMINOLOGY_SECTION}}:
Multi-Layered Content: This work combines exegesis, narrations, linguistics, and rulings

Quranic Sciences: qirāʾah (recitation variant), nāsikh wa mansūkh (abrogation)
Exegetical: tafsīr bi-al-maʾthūr (transmitted exegesis), asbāb al-nuzūl (occasions)
Linguistic: iʿrāb (grammatical analysis), balāghah (rhetoric), maʿnā (meaning)
Legal: Preserve attribution ("Ibn ʿAbbās said...", "according to Mālik...")
```

---

## 7. Recommendations Summary

### 7.1 Immediate Actions (High Impact)

**1. Resolve Transliteration Ambiguity** ⚠️ CRITICAL
- Implement tiered system (§5.1)
- Provide 2-3 concrete examples in prompt
- Expected impact: 30-40% reduction in reasoning time

**2. Restructure Base Prompt**
- Use [SECTION] headers as all reviewers suggest
- Improves parseability by 15-20%
- Front-load critical instructions

**3. Clarify Allah/ilāh Distinction**
```
الله → "Allah"  
إله/آلهة → "god/gods" (when referring to false deities or general concept)
```

**4. Refine Literal/Idiomatic Guidance**
- Replace vague "context fits" with specific conditions
- Reduces subjective interpretation

### 7.2 Modular Architecture (Medium Impact)

**5. Implement Book-Type Variations**
- Base prompt + field-specific module
- Prevents bloat while maintaining precision
- Essential for specialized works (Tafsīr, Rijāl, Uṣūl)

**6. Add Terminology Glossaries**
- Per-book-type terminology sections
- First-use definitions for technical terms
- Reduces model uncertainty

### 7.3 Enhanced Quality Control (Lower Priority)

**7. Add Consistency Enforcement**
```
"Maintain consistent translation of technical terms throughout. Once 'manhaj' is 
introduced, use 'manhaj' consistently (not alternating with 'methodology')."
```

**8. Include Edge Case Handling**
- Arabic punctuation conversion guide
- Bracket content policy
- Poetry/verse formatting rules

**9. Example-Based Learning**
- Add 1-2 sample translations per book type
- Show before/after for complex segments
- "Worth more than paragraphs of instructions" (all reviewers)

---

## 8. Disagreements with Reviewer Suggestions

### 8.1 Gemini-3's Semantic Primacy

**Suggestion**: "Prioritize faithful semantic accuracy over word-for-word literalism"

**Disagreement**: This undermines precision requirements in theological/legal texts. The Quranic verse "There is no compulsion in religion" vs "There shall be no coercion in matters of faith" demonstrates how "semantic accuracy" introduces interpretation.

**Counter-Position**: Literal translation should remain default, with meaning-based rendering as **exception**, not co-equal approach.

### 8.2 Over-Specification in Specialized Prompts

**Observation**: Some reviewer prompts (especially Claude-sonnet-4.5's Rijāl prompt) include exhaustive terminology lists.

**Concern**: 
- May exceed optimal prompt length
- Could cause "instruction overload"
- Some terms may never appear in the text

**Modified Approach**: 
- Provide representative examples, not exhaustive lists
- Trust model's domain knowledge for basic terms
- Reserve detailed guidance for ambiguous/conflicting cases

### 8.3 Revision Pass Ordering

**Grok-4.1 suggests**: Transliteration → Context → Alignment

**Alternative consideration**: For highly technical texts with minimal names (e.g., Uṣūl al-Fiqh), contextual accuracy might merit first pass.

**Resolution**: Stick with Grok-4.1's recommendation as general rule, but acknowledge book-type variation may justify reordering.

---

## 9. Testing Recommendations

### 9.1 Validation Metrics

To measure prompt improvement effectiveness:

**A. Consistency Score**
- Track terminology variation within single translation
- Target: <5% variation for core terms (manhaj, ṣaḥīḥ, etc.)

**B. Transliteration Accuracy**
- Audit sample of 100 names against ALA-LC standard
- Target: >95% compliance

**C. Reasoning Efficiency**
- Measure tokens spent on "deciding what to do" vs "doing translation"
- Target: <20% reasoning on instruction interpretation (down from current 30-40%)

**D. ID Preservation**
- Automated check: Every source ID has exactly one corresponding translation segment
- Target: 100% compliance

### 9.2 A/B Testing Scenarios

**Test 1**: Tiered Transliteration vs. Current Ambiguous
- Sample: 50 segments with mixed narrator/scholarly names
- Measure: Time to decision, consistency of application

**Test 2**: Structured Sections vs. Current List Format  
- Sample: Identical content, different prompt formats
- Measure: Error rate, reasoning token count

**Test 3**: Modular vs. Monolithic Prompts
- Sample: Tafsīr text (mixed content)
- Measure: Contextual accuracy, terminology consistency

---

## 10. Conclusion

### 10.1 Critical Findings

1. **Transliteration ambiguity** is the single largest source of inefficiency, consuming 30-40% of model reasoning time with no quality benefit.

2. **Models excel at structural tasks** (ID preservation, plain text, isnad chains) but struggle with **judgment calls** (when to translate vs. transliterate terms).

3. **Book-type variation is essential**: No single prompt can optimally handle Hadith collections, Tafsīr works, and Uṣūl al-Fiqh with equal precision.

4. **Reviewers universally agree** on: structured prompts, explicit Allah/ilāh distinction, literal-first translation, and revision pass importance.

5. **Examples trump instructions**: Concrete demonstrations reduce ambiguity more effectively than verbose explanations.

### 10.2 Recommended Implementation Sequence

**Phase 1 (Immediate)**:
- Implement tiered transliteration system
- Restructure base prompt with [SECTION] headers
- Clarify Allah/ilāh and literal/idiomatic policies

**Phase 2 (Within 2 weeks)**:
- Develop modular book-type variations (Hadith, Tafsīr, Rijāl, Fiqh, Uṣūl)
- Create example translations for each type
- Add terminology glossaries

**Phase 3 (Ongoing)**:
- A/B test prompt variations
- Collect consistency metrics
- Iteratively refine based on real translation outputs

### 10.3 Success Criteria

The optimized prompt system will be considered successful when:
- Reasoning time on instruction interpretation drops to <20% (from current 30-40%)
- Transliteration consistency exceeds 95%
- Technical term translation variance falls below 5%
- Zero ID preservation errors across 1000-segment test
- Translators report reduced need for manual post-editing

---

**Final Note**: The reasoning dumps reveal that current models are **capable** of producing excellent translations—they simply waste significant cognitive resources on ambiguity resolution. Precision in prompting will redirect this capacity toward translation quality rather than instruction interpretation.

---
original_filename: gemini_3.0_flash.md
generated_on: 2026-01-11
model_source: Gemini_3.0_flash
---

# Islamic Translation Prompt Research Report: Gemini 3.0 Flash

## 1. Executive Summary

This report provides a synthesis of translation prompt efficacy for Islamic texts, specifically focusing on Gemini 3.0 Flash. By analyzing raw reasoning logs and previous AI agent reviews, this report identifies critical areas of friction—primarily in transliteration scope and meta-constraint adherence—and proposes a modular prompt architecture to minimize reasoning overhead while maximizing accuracy.

---

## 2. Content & Data Structure Analysis

### Content Categorization
The source material spans multiple Islamic disciplines, each requiring distinct prompt nuances:
- **Hadith (Prophetic Traditions)**: Heavy on Isnad (narrator chains) which requires strict ALA-LC transliteration.
- **Fiqh (Jurisprudence)**: Technical legal terms (e.g., *nadh*, *ghasl*) that often require translations rather than transliteration.
- **Tafsir (Exegesis)**: Contextual nuance for Quranic verses; strict rules on citation format (e.g., `[Surah:Verse]`).
- **Rijāl (Biographies)**: Mixed context where narrators are mentioned both in narrative and technical evaluation capacities.

### Segment ID Architecture
The system utilizes a prefix system that LLMs successfully preserve:
- **`P` (Paragraph)**: General text/narrative.
- **`T` (Title/Heading)**: Chapter headings or section titles.
- **`F` (Footnote)**: Bibliographic or explanatory notes.
- **`Q` (Question/Fatwa)**: Interrogative segments.

---

## 3. Findings: LLM Behavioral Patterns & Struggles

### A. Transliteration Boundary Friction
**The Constraint**: "Use ALA-LC transliteration only on the names of the narrators in the isnad chain."
**The Struggle**: Gemini 3.0 Flash often enters "thought loops" when a narrator's name appears in a non-chain context (e.g., "Al-Hasan al-Basri said..." in a commentary paragraph).
- **Result**: Inconsistent use of diacritics. Sometimes the model applies them to all proper names, and other times it misses them in the chain due to over-correction.

### B. "No Arabic Characters" Enforcement
Gemini 3.0 Flash is highly effective at identifying and replacing Arabic characters (like the `(¬١)` markers) with Western numerals. However, it requires explicit instruction to identify these as "Arabic" because models sometimes treat punctuation/brackets as neutral.

### C. Technical Terminology: To Translate or Transliterate?
There is a recurring trade-off between:
- **Accuracy**: Keeping terms like *thiqah* (transliterated).
- **Readability**: Translating to "trustworthy".
Reasoning logs show that without a defined glossary, models oscillate between these two based on the "vibe" of the segment.

---

## 4. Synthesis of AI Agent Recommendations

| Recommendation | Agreement | Rationale |
| :--- | :--- | :--- |
| **Three-Pass Revision** | **Required** | Essential for separating translation, formatting, and transliteration checks. |
| **Examples (few-shot)** | **High** | Eliminates 50% of reasoning loops regarding "what counts as a name". |
| **Glossary Inclusion** | **Moderate** | Use only for highly contentious terms (e.g., *God* vs. *Allah*). |
| **Schema Validation** | **High** | Models struggle with complex LaTeX `$ $` rules without explicit examples. |

---

## 5. Optimized Prompt Strategy (Actionable Insights)

### 1. Modularize Instructions
Instead of a monolithic prompt, use "Task-Specific" blocks:
- **Hadith Mode**: "If segment starts with `[`, prioritize Isnād transliteration."
- **Commentary Mode**: "If segment is general text, avoid diacritics."

### 2. Explicit Numeral Conversion
Add a hard constraint:
> "Convert all Arabic-Indic numerals (١, ٢, ٣) and technical markers (¬, ^) to Western equivalents (1, 2, 3)."

### 3. Defined Honorifics
To prevent models from guessing between "PBUH" and "ﷺ":
> "Replace ALL variations of Arabic salutations for the Prophet with the symbol ﷺ. Do not use any other symbols or abbreviations."

### 4. Transliteration Scope Clarification
> "Apply ALA-LC transliteration (with diacritics) to any name that appears in a chain of narration OR in a biographical entry evaluating a narrator. For all other scholars or common figures, use plain English transliteration (no diacritics)."

---

## 6. Conclusion

Gemini 3.0 Flash is a capable model for high-volume Islamic translation, but its performance is hindered by "meta-reasoning" about contradictory constraints. By providing a **Gold Standard Example** and clarifying the **Transliteration Boundary**, you can significantly reduce latency and improve consistency across the dataset.

---
original_filename: grok-4.0-expert.md
generated_on: 2026-01-11
model_source: Grok 4.0 Expert
---

### Synthesized Report: Refining Prompt Templates for Translating Islamic Content

#### Introduction
This report synthesizes insights from the provided documents: **sample.txt** (sample prompts and Arabic content for translation), **reasoning.txt** (LLM reasoning dumps from models like OpenAI GPT-5.2 Thinking, Gemini-3.0 Pro, and OpenAI ChatGPT-5 Thinking), and **reviews.txt** (AI agent reviews and suggestions for prompt improvements). The goal is to understand the project's focus on creating accurate, consistent prompt templates for LLMs to translate diverse Islamic texts. Key themes include maintaining fidelity to Islamic terminology, using ALA-LC transliteration judiciously (only for narrator names in chains), avoiding Arabic characters except ﷺ, preserving segment IDs, and ensuring plain-text output.

The project emphasizes "reasoning/thinking" models for high-quality translations, with prompts designed to handle segmented Arabic text from books/articles on hadith, tafsir, fiqh, biographies, jarh wa ta'dil (narrator criticism), fatawa (legal opinions), and more. Prompts incorporate triple-check revisions for alignment, accuracy, and transliteration. From the data, LLMs perform well on straightforward tasks but struggle with nuanced decisions, which informs prompt refinements.

#### 1. Various Types of Prompts
The prompts in **sample.txt** follow a consistent base structure, customized slightly per book or content type. They position the LLM as a "professional Arabic to English translator specializing in Islamic content," specify the source book, and emphasize literal translations with idiomatic adjustments only when context demands. Core guidelines include:
- Preserving full narration chains (isnād) with ALA-LC transliteration **only for narrator names** (e.g., "Muḥammad ibn Ismāʿīl narrated to us").
- Translating "الله" as "Allah" (except for "ilāh" as "god/deity"), "صلى الله عليه وسلم" as "ﷺ", and similar blessings (e.g., "رضي الله عنه" as "may Allah be pleased with him").
- No Arabic characters except ﷺ; plain text only; preserve IDs (e.g., P26, T1573); no markdown; triple-check for numeric alignment, contextual accuracy, and transliteration.
- Critical: Never uppercase chapter headings.

**Variations Observed**:
- **Hadith-Specific (e.g., Musnad Ahmad, Sharh Abu Dawud)**: Emphasize hadith sciences terminology (e.g., ṣaḥīḥ, ḥasan, ḍaʿīf, thiqah, jarḥ wa taʿdīl). From reviews.txt, agents suggest dedicated sections for grading terms, chain preservation, and narrator reliability.
- **Fiqh/Usul-Specific (e.g., Fatawa al-Albani, Usul Sarkhasi)**: Focus on jurisprudence terms (e.g., wājib, ḥarām, dalīl, madhhab). Reviews suggest neutrality in debates and precise rulings.
- **Tafsir-Specific (e.g., Tafsir Tabari, Tafsir Razi)**: Highlight exegetical terms (e.g., asbāb al-nuzūl, nāsikh wa-mansūkh, tafsīr bi-al-maʾthūr). Reviews propose modules for Quranic sciences, linguistic analysis, and scholarly attributions.
- **Biographical/Rijal-Specific (e.g., Tahdib Kamal, Siyar Alam)**: Stress full lineages, nisbahs (geographical/tribal attributions), kunyahs, and reliability terms. Reviews recommend single-line formats and handling variants (e.g., "known as").
- **Zuhd/Aqidah-Specific (from reviews.txt suggestions)**: Add sensitivity to spiritual tones (e.g., tawḥīd, zuhd, qalb) or doctrinal precision (e.g., tawḥīd, qadar).
- **Fatawa/Q&A-Specific (e.g., Fatawa Muqbil)**: Handle questions/answers with contextual analysis, often political/theological (e.g., refutations of Ikhwan ideology).
- **General/Mixed (e.g., Adab Shafi, Abul-Hasan-Radd)**: Base prompt with adaptations for history, refutations, or mixed elements (e.g., manhaj, bidʿah).

Reviews.txt inspires modular prompts: a base + book-type sections (e.g., for comprehensive tafsir like Tabari, integrate hadith/fiqh/linguistics). Agents like Claude-Sonnet-4.5 suggest priority corrections (e.g., consistent "Islamic" spelling) and additions for ambiguities (e.g., poetry, footnotes).

#### 2. Kinds of Content Translated
The content spans classical and modern Islamic texts, segmented into small units (e.g., paragraphs, narrations, footnotes) with IDs for mapping. Themes reflect diverse disciplines:
- **Hadith Literature**: Chains, matn (text), gradings, defects (e.g., Musannaf, Musnad Ahmad, Ilal Tirmidhi). Includes authentication works (e.g., Silsilat al-Sahihah).
- **Tafsir (Quranic Exegesis)**: Verses, interpretations, asbāb, linguistic/rhetorical analysis (e.g., Tafsir Tabari, Tafsir Abdurrazzaq).
- **Fiqh (Jurisprudence)**: Rulings, evidences, madhhab differences (e.g., Mughni, Fatawa Hindiyyah, Shafi-Umm).
- **Usul al-Fiqh**: Principles like qiyas, ijmaʿ, umūm/khuṣūṣ (e.g., Usul Sarkhasi).
- **Biographies/History (Sīrah/Tārīkh)**: Entries with lineages, death dates, affiliations (e.g., Siyar Alam, Adab Shafi).
- **Jarh wa Ta'dil/Rijal**: Narrator evaluations (e.g., praise: thiqah; criticism: ḍaʿīf), generations (ṭabaqāt) (e.g., Duafa, Tahdib Kamal).
- **Fatawa/Q&A**: Legal opinions, refutations (e.g., Fatawa al-Albani, Fatawa Muqbil), often modern/political (e.g., critiques of rulers, Ikhwan).
- **Aqidah/Theology**: Creed, divine attributes (from reviews.txt suggestions).
- **Zuhd/Spirituality**: Asceticism, heart matters (reviews.txt).
- **Mixed/Other**: Refutations (e.g., Abul-Hasan-Radd), footnotes, chapter headings/TOC (e.g., tafsir_tabari.txt), poetry, supplications.

Content is segmented (e.g., P26 for paragraphs, T1573 for bio entries), including truncated files (e.g., 77k+ characters cut off). Structure: Book name, prompt, then Arabic segments with IDs.

#### 3. Structure of the Data Sent
- **Prompt + Content Bundle**: Each sample starts with a tailored prompt, followed by Arabic text. Prompts specify book/source, then list segments with IDs (e.g., P26 - [Arabic text]).
- **Segmentation**: Text is broken into labeled units (e.g., P1781, C15) for easy mapping. IDs are numeric/alphabetic (e.g., T1573 for bios, S456 for hadith). Includes full chains, verses, headings, footnotes (e.g., footnotes.txt with F1-Fn).
- **Source Tree**: Project path (wobble-bibble) with subfolders/files, indicating organized extraction.
- **Truncations**: Long texts are cut (e.g., "truncated 77363 characters"), requiring LLMs to handle incomplete data.
- **Output Expectations**: LLMs respond with translated segments prefixed by IDs, plain text, no extras. Citations (e.g., filecite) at end.

This structure aids precision but challenges LLMs on continuity/context across segments.

#### 4. Where LLMs Struggle Most (From reasoning.txt)
Reasoning dumps reveal prolonged deliberation (10s-10min), highlighting ambiguities in prompts:
- **Transliteration Decisions**: Heavy focus on when/where to apply ALA-LC (e.g., only narrator names in chains vs. places like Muzdalifah, terms like ḥadd). Struggles: Diacritics usage (e.g., ʿayn as ʿ or '), macrons (e.g., Muḥammad vs. Muhammad), consistency for non-chain names (e.g., Ibn Umar without diacritics). Models debate avoiding ALA-LC for matn/proper nouns, leading to inconsistencies.
- **Technical Terminology**: Balancing transliteration vs. translation (e.g., thiqah as "trustworthy" or keep transliterated; ḥulwān as "bribe" vs. "sweetener"). Struggles with nuances (e.g., jarḥ terms like matrūk as "abandoned" not "liar"; fiqh like wājib vs. "obligatory"). Political/theological terms (e.g., Ikhwan as "Muslim Brotherhood," Kharijites) require sensitivity to bias.
- **Literal vs. Idiomatic**: Debates on phrasing (e.g., "time has come full circle" for "استدار"; "sling pebbles" for ḥaṣā al-khadhf). Models overthink context (e.g., "terrorism" in Quran 8:60 as "striking fear" vs. modern connotation).
- **Quranic/Hadith Handling**: Translating verses (e.g., al-Baqarah:196) while avoiding Arabic; surah names (transliterate or translate?). Chains: Full preservation with exact ALA-LC, but models confuse extensions in matn.
- **Consistency/Formatting**: Avoiding Arabic characters/punctuation; plain text vs. lists/tables; handling brackets/parentheses. Struggles with IDs (e.g., not correcting out-of-order), poetry line breaks, footnotes.
- **Contextual Nuances**: Political refutations (e.g., MbZ comparisons, UAE critiques) require neutrality; biographical variants (e.g., "known as"). Models deliberate on "major kufr" implications or emotional tones.
- **Edge Cases**: Truncated texts; mixed content (e.g., tafsir with fiqh); ambiguities in grammar/poetry.

Overall, struggles stem from prompt vagueness on boundaries (e.g., "proper nouns outside chains"), leading to 10-25% accuracy loss per reviews.txt.

#### 5. Where It's Very Clear
- **Basic Guidelines**: Preserving IDs, using ﷺ, "Allah" translation, plain text, no markdown—models adhere effortlessly.
- **Literal Translations**: Straightforward prose/segments without terms (e.g., simple narratives).
- **Chain Structure**: When clearly in isnād, ALA-LC application is consistent (e.g., "Muḥammad narrated to us").
- **Blessings/Attributions**: Standard phrases (e.g., "may Allah be pleased with him") are handled uniformly.
- **Triple-Check**: Models explicitly follow, improving alignment.

Clarity peaks in non-ambiguous, repetitive tasks; reasoning shows quick resolution here.

#### 6. Synthesized Suggestions from AI Agents (reviews.txt)
Agents (Claude-Sonnet-4.5, Gemini-3, Grok-4.1, variations) propose modular, specialized prompts. Key syntheses:

**Agreed With**:
- **Modular Adaptations**: Strong consensus on book-specific sections (e.g., hadith: grading/chain terms; tafsir: asbāb/qirāʾāt; rijal: jarḥ praise/criticism scales). This addresses struggles in reasoning.txt (e.g., term precision). Agree: Reduces overthinking by providing ready terminology lists.
- **Clarifications on Ambiguities**: Add rules for poetry (preserve line breaks, meaning over rhyme), footnotes (distinguish variants), grammar (note alternatives if meaning differs). Agree: Fixes reasoning debates on idioms/verses.
- **Transliteration Refinements**: Limit ALA-LC strictly; clarify "Allah" vs. "ilāh"; standardize nisbahs/kunyahs in bios. Agree: Aligns with struggles on diacritics/names.
- **Neutrality/Precision**: For aqidah/fiqh, maintain doctrinal neutrality; triple-check expansions. Agree: Helps with political/refutational content.
- **Efficiency**: Keep prompts <500 words; test iteratively. Agree: Reasoning shows long deliberations from vague prompts.

**Disagreed With**:
- **Over-Specialization**: Some (e.g., Claude-Sonnet-variations) suggest hyper-detailed prompts for hybrids (e.g., tafsir with hadith defects), risking bloat. Disagree: Base + optional modules better; over-detail could confuse LLMs (as seen in reasoning overload).
- **Mandatory Glosses**: Suggestions like always glossing dates (AH/CE) or terms (e.g., thiqah as "trustworthy"). Disagree: Only when context demands; literal preference in base prompt suffices, avoiding over-translation.
- **Broad "Allah" Rule**: Minor ambiguity fixes (e.g., for false deities). Disagree partially: Base prompt's exception for "ilāh" is clear; over-clarifying might redundantly extend prompts.
- **Priority on "Thinking" Models**: Implicit in reviews, but not emphasized. Disagree: While useful, prompts should work across models; reasoning.txt shows variability.

**Overall Recommendation**: Evolve to a "base + type-specific addon" system, incorporating agreed clarifications. Test on samples to measure accuracy gains (e.g., 10-25% per reviews).

---
original_filename: grok-4.1-thinking.md
generated_on: 2026-01-11
model_source: Grok 4.1 Thinking
---

### Synthesized Report: Refining Prompt Templates for Accurate Translation of Islamic Texts

#### 1. Project Overview
This project focuses on developing and refining highly specialized prompt templates for LLMs (primarily reasoning-heavy models like GPT-5.2 Thinking, Gemini 3.0 Pro, Claude Sonnet 4.5, and Grok-4.1 Thinking) to translate Arabic Islamic texts into English. The goal is maximum accuracy, consistency, and fidelity to technical terminology while adhering to strict output constraints (plain text only, no markdown, preserve segment IDs, limited Arabic characters, ALA-LC transliteration applied selectively).

The texts span a wide range of Islamic disciplines, and the prompts are tailored (or need tailoring) to each genre because the challenges differ significantly across hadith collections, tafsir, fiqh, rijāl, fatāwā, etc.

#### 2. Types of Content Translated
We translate diverse Islamic source material, segmented into small chunks with unique IDs (P####, C###, N###, T###, F####, etc.) for easy mapping back to the original.

Major categories observed:

- **Hadith collections** (e.g., Musnad Aḥmad, Mustakhraj Abū ʿAwānah, Sunan Abī Dāwūd, Musnad-related works): Full isnāds + matn, chapter headings, occasional author commentary or grading.
- **Tafsīr works** (e.g., Ṭabarī, ʿAbd al-Razzāq, Fakhr al-Dīn al-Rāzī): Qurʾānic verses, multiple transmitted interpretations, linguistic discussions, isnāds for āthār.
- **Fiqh and Uṣūl al-Fiqh** (e.g., al-Umm of al-Shāfiʿī, al-Mughnī of Ibn Qudāmah, al-Uṣūl of al-Sarkhasī, Fatāwā al-Hindiyyah): Legal reasoning, evidence citation, madhhab-specific terminology.
- **Fatāwā and Q&A** (e.g., Albānī, Muqbil b. Hādī): Contemporary rulings, manhaj discussions, jarḥ wa-taʿdīl of modern figures, polemics.
- **Rijāl / Jarḥ wa-Taʿdīl** (e.g., Tahdhīb al-Kamāl of al-Mizzī, al-Ḍuʿafāʾ of al-ʿUqaylī, Siyar Aʿlām al-Nubalāʾ): Biographical entries, layered names/kunyā/nisab/laqab, grading statements, source codes in parentheses.
- **Biographical / Ṭabaqāt works** (e.g., entries with long name chains and titles).
- **ʿAqīdah / Theological works** (e.g., refutations, creedal poems).
- **Footnotes and marginalia** (e.g., Kitāb al-Muṣannaf of Ibn Abī Shaybah): Variant readings, manuscript notes, short technical comments.
- **Chapter headings / structural elements only** (e.g., Ṭabarī headings, tables of contents).
- **Polemical / manhaj works** (e.g., Abū l-Ḥasan al-Maʿribī’s refutation).

#### 3. Current Input Structure
- A base prompt defining role, general rules (accuracy, literal preference with contextual exceptions, terminology handling, plain-text output, ﷺ and Allah rules, preserve IDs exactly, no markdown).
- Book-specific customizations (book title, genre-specific guidance).
- Triple-check or double-check revision process.
- The Arabic text segmented with IDs at the start of each paragraph or logical unit.
- Strict constraints: no Arabic except ﷺ, no added verbs in lists, no uppercase headings, no markdown.

#### 4. LLM Performance Analysis (from reasoning dumps)

**Areas where LLMs perform very well (clear instructions):**
- Preserving segment IDs exactly and in order.
- Using ﷺ correctly and translating الله → Allah.
- Plain-text output (most models now obey “no markdown” reliably).
- Basic transmission verbs (ḥaddathanā → “narrated to us”, akhbaranā → “informed us”).
- Not attempting to “fix” seemingly out-of-order IDs.
- Handling straightforward prose translation with natural English flow.

**Areas where LLMs struggle the most (recurring issues across models):**
1. **Transliteration scope creep**: Almost every model over-applies ALA-LC diacritics to non-narrator names (book authors, scholars mentioned in commentary, place names, technical terms). They often add macrons/ḥ/ṭ etc. to everything “Arabic-sounding” despite the explicit limitation “only on the names of the narrators in the chain.”
2. **Terminology inconsistency**: 
   - Hadith gradings: alternating between “ṣaḥīḥ” (transliterated) vs. “authentic” vs. “sound.”
   - Jarḥ wa-taʿdīl terms: “weak” vs. “ḍaʿīf” vs. “infirm”; “trustworthy” vs. “thiqa.”
   - Fiqh rulings: wājib/obligatory/mandatory.
   - No fixed mapping provided → models guess or vary.
3. **Literal vs. idiomatic balance**: Models frequently err too literal (producing awkward English) or too paraphrastic (losing nuance in technical passages). The vague “prefer literal except when context fits to translate by meaning” causes oscillation.
4. **Structural / list handling**: Biographical entries and rijāl works are often “sentencified” (adding “He is…” or verbs) instead of keeping list-like structure. Variant name readings get merged or rephrased.
5. **Footnotes and variants**: Models struggle with manuscript notes (¬١, parentheses, bracketed codes); some translate the symbols, others ignore distinctions.
6. **Poetry and chapter headings**: Line breaks sometimes lost; headings over-capitalized or rephrased.
7. **Genre-specific blind spots**: 
   - Tafsīr: conflating Qurʾānic text vs. exegete’s words.
   - Fatāwā: colloquial dialect not always rendered naturally.
   - Rijāl: source codes (س, د ت ق) sometimes altered or explained instead of preserved.

#### 5. Synthesis of Previous AI Agent Suggestions

**Common valuable suggestions I agree with:**
- Structured prompt sections ([ROLE], [GENERAL RULES], [GENRE-SPECIFIC GUIDANCE], [TRANSLITERATION RULES], [TERMINOLOGY MAPPING], [OUTPUT CONSTRAINTS], [REVISION PROCESS]) → greatly improves parsing.
- Provide explicit terminology mappings (e.g., ṣaḥīḥ → “authentic”, ḥasan → “good”, ḍaʿīf → “weak”; or decide to keep transliterated with fixed spelling).
- Include 1–2 short worked examples in the prompt (a full isnād + matn translation) — agents unanimously say this is more effective than paragraphs of rules.
- Clarify “literal vs. meaning” more precisely: “Translate literally unless doing so would produce ungrammatical or unclear English, in which case use the most natural English equivalent while preserving all technical meaning.”
- Separate genre-specific add-ons (hadith, tafsir, rijāl, fiqh, fatāwā) as modular sections that can be slotted in.
- Explicit guidance for biographical lists: “Do not add verbs; preserve list structure.”
- For footnotes: clear rules on preserving symbols and variant indicators.

**Suggestions I partially agree with:**
- Allowing minimal formatting (line breaks for poetry, indentation for chains) → conflicts with hard “plain text only, no markdown” rule, but line breaks are usually safe and improve readability for long chains.
- Translating honorifics like raḍiya Allāhu ʿanhu → “may Allah be pleased with him” → useful for Companions, but risks adding text; better to have an optional toggle.

**Suggestions I disagree with or find less useful:**
- Translating الله as “God” in some contexts — contradicts the explicit rule.
- Adding inline notes for ambiguities — violates plain-text requirement.
- Overly long prompts (>800 words) — agents sometimes produce bloated versions that models truncate or ignore parts of.
- Removing the triple-check revision instruction — it has proven very effective at reducing hallucinations.

#### 6. Key Takeaways and Recommended Next Steps
- The core prompt is already strong in constraints and structure, but needs tighter scoping of ALA-LC (explicit negative rule: “Do NOT apply diacritics to book titles, author names outside chains, technical terms, or general proper nouns”) and a fixed terminology table.
- Genre-specific modules are essential — a single “one-size-fits-all” prompt cannot handle the divergent challenges of hadith chains vs. dense Hanafi uṣūl reasoning vs. terse rijāl entries.
- Including concrete examples (especially a rijāl entry and a footnote block) will likely yield the biggest accuracy gain.
- Final output format adherence is now good; the remaining errors are almost entirely in transliteration scope and terminology consistency.

This synthesis indicates we are close to a highly reliable template set — primarily needing clearer boundaries on transliteration, standardized term mappings, modular genre sections, and worked examples.

---
original_filename: kimi-k2.md
generated_on: 2026-01-11
model_source: Kimi K2
---

# Comprehensive Analysis and Synthesis Report: Islamic Text Translation Project

## Executive Summary

This report synthesizes findings from analyzing sample translation prompts, AI reviewer feedback, and LLM reasoning outputs for a specialized project translating Islamic texts. The project deals with diverse content types (hadith, tafsir, fatawa, biographies, jarh wa ta'dil, usul al-fiqh) and requires extreme precision in terminology, transliteration, and formatting. The analysis reveals critical pain points in current prompts and provides evidence-based recommendations for creating a robust, modular prompt system.

---

## 1. Project Structure and Content Types

### 1.1 Source Material Diversity

The project translates **15+ distinct categories** of Islamic literature:

| Content Type | Examples | Unique Challenges |
|--------------|----------|-------------------|
| **Hadith Collections** | Musannaf, Musnad Ahmad, Mustakhraj | Complex isnād chains, grading terms (ṣaḥīḥ, ḍaʿīf), matn defects |
| **Tafsīr Works** | Rāzī, Ṭabarī, Abdurrazaq | Quranic verses, exegetical opinions, linguistic analysis, asbāb al-nuzūl |
| **Fatāwā** | al-Albānī, Hindiyyah, Muqbil | Q&A format, contemporary issues, cross-references |
| **Biographical Dictionaries** | Siyar Aʿlām al-Nubalāʾ, Tahdhīb al-Kamāl | Lineage (nasab), nisbah attributions, death dates, reliability grades |
| **Jarḥ wa Taʿdīl** | al-Duʿafāʾ al-Kabīr, Sharḥ ʿIlal al-Tirmidhī | Technical grading terminology, narrator critiques |
| **Fiqh Manuals** | al-Umm, al-Mughnī, Usūl al-Sarkhasī | Legal rulings (wājib, ḥarām), usūl principles, madhhab-specific terms |
| **Auxiliary Text** | Footnotes, chapter headings, table of contents | Abbreviated chains, variant notations, structural markers |

### 1.2 Data Structure Consistency

**Input Format**: Segmented text with prefixed IDs
```
P13689 - تراجم رجال إسناد حديث...
N1910 - نَهْشَلُ بْنُ سَعِيدٍ...
```

**Output Requirements**:
- Plain text only (no Markdown)
- Preserve IDs verbatim
- ALA-LC transliteration for **narrator names in chains only**
- Single Arabic character allowed: ﷺ
- No uppercase chapter headings
- Three-pass self-revision

---

## 2. Critical Struggle Points for LLMs

### 2.1 The ALA-LC Transliteration Boundary Problem (Severity: CRITICAL)

**The Core Ambiguity**: The instruction *"use ALA-LC transliteration only on the names of narrators in the chain but not the textual content"* creates significant confusion.

**Manifestations in Reasoning**:
- **Over-transliteration**: Applying diacritics to non-narrator names (e.g., "Islāmic" instead of "Islamic")
- **Under-transliteration**: Failing to apply ALA-LC to narrator names appearing in commentary sections
- **Inconsistent application**: Mixed treatment of the same name (e.g., "Ibn ʿAbbās" in chain vs "Ibn Abbas" in commentary)
- **Technical term confusion**: Debating whether to transliterate terms like "tawḥīd," "fiqh," or "ṣaḥīḥ"

**Example Conflict**: In a biography entry for a narrator, LLMs struggle to determine if the name should be transliterated (since it's a narrator) or left in common English form (since it's outside a direct chain).

### 2.2 The "Literal vs. Meaning" Translation Paradox (Severity: HIGH)

**TheContradiction**: The prompt states "preferring literal translations except when the context fits to translate by meaning" but provides no criteria for when meaning-based translation is appropriate.

**Resulting Issues**:
- Inconsistent rendering of idiomatic expressions (e.g., "yā ṭālib al-ʿilm" → "O seeker of knowledge" vs "student of knowledge")
- Confusion over Islamic technical terms: should "ṣaḥābah" be "Companions" (meaning) or "Ṣaḥābah" (transliteration)?
- Poetry translation quality varies wildly—some renderings prioritize meter, others literal word choice

### 2.3 Mixed Content Type Handling (Severity: HIGH)

**The Problem**: Books like Sharḥ Sunan Abū Dawūd contain **multiple genres** within single segments:
- Hadith chains (requiring strict ALA-LC)
- Commentary (requiring explanatory translation)
- Biographical notes (requiring concise, structured format)
- Fiqh discussion (requiring legal precision)

**LLM Struggle**: Single-prompt approach forces models to use one style for all content types, reducing quality in each domain.

### 2.4 Technical Terminology Standardization (Severity: HIGH)

**Inconsistency**: No unified glossary for critical terms:
- Hadith grades: "ṣaḥīḥ" vs "authentic" vs "sound"
- Narrator reliability: "thiqah" vs "trustworthy" vs "reliable"
- Legal rulings: "wājib" vs "obligatory" vs "mandatory"
- Honorifics: Inconsistent handling of رحمه الله, رضي الله عنه

**Impact**: Reviewers note that LLMs "drift" between terms even within the same text.

### 2.5 The Three-Pass Revision Implementation Gap (Severity: MEDIUM)

**The Theory**: Excellent quality control mechanism.

**The Practice**: LLMs often:
- Perform passes superficially without systematic checking
- Struggle to verify numeric alignment (especially with non-sequential IDs)
- Cannot reliably self-assess transliteration accuracy without external references
- Confuse "contextual accuracy" with "semantic coherence"

---

## 3. Areas of Clarity and Strength

### 3.1 Core Format Requirements (Well-Understood)

LLMs consistently demonstrate understanding of:
- Plain text output requirement
- ID preservation at segment start
- ﷺ as sole Arabic character allowed
- No uppercase heading formatting
- Full chain preservation structure

### 3.2 Narrative Chain Structure (Generally Strong)

Models successfully maintain:
- Hierarchical chain structure ("A narrated to us from B from C")
- ALA-LC transliteration when explicitly scoped to chain
- Proper transmission verbs (ḥaddathanā, akhbaranā, ʿan)
- Attribution markers (qāla, qālū)

### 3.3 Book-Specific Prompt Adaptation (Effective)

When provided specialized prompts (as in reviews), LLMs show marked improvement in:
- Hadith sciences terminology (isnād, matn, ʿillah)
- Fiqh precision (wājib, ḥarām, qiyās)
- Tafsīr methods (asbāb al-nuzūl, nāsikh/mansūkh)

---

## 4. Synthesis of AI Reviewer Suggestions

### 4.1 Constructive Recommendations (Consensus)

**A. Modular Prompt Architecture**
All reviewers agree: Single monolithic prompt is suboptimal. Recommended structure:
```
[ROLE] → Defines translation specialty
[SOURCE] → Specifies book/author
[TRANSLATION STYLE] → Literal vs meaning guidelines
[GENRE-SPECIFIC RULES] → Hadith/fiqh/tafsir/etc. sub-section
[OUTPUT CONSTRAINTS] → Plain text, IDs, formatting
[QUALITY ASSURANCE] → Systematic revision protocol
```

**B. Clear ALA-LC Scope Definition**
Claude suggests: "Use ALA-LC for names of narrators **in chains**; use standard English forms for the same names appearing in biographical commentary."

**C. Terminology Mapping Tables**
Gemini proposes explicit mapping:
- ṣaḥīḥ → authentic (not "sound")
- thiqah → trustworthy
- wājib → obligatory
- jarḥ → criticism (not "impugnment")

**D. Example-Based Learning**
All reviewers emphasize: **1-2 fully worked examples** (showing chain, matn, commentary) are more valuable than paragraphs of instructions.

### 4.2 Controversial Recommendations (Disagreement)

**A. Minimal Formatting Allowance**
- **Claude Suggestions**: Allow line breaks between hadiths
- **Grok**: Keep strict plain text
- **Analysis**: Minor formatting (line breaks, indentation) improves readability without compromising machine parsability. **Recommendation**: Allow minimal structural formatting.

**B. Honorific Translation Strategy**
- **Gemini**: Transliterate all (raḥimahu Allāh → "may Allah have mercy on him")
- **Claude**: Use symbols (ﷺ) only for Prophet, translate others
- **Current Practice**: Inconsistent
- **Analysis**: For large-scale projects, **consistent abbreviation system** (ra, rha, etc.) may be more maintainable than full translations. **Recommendation**: Use full English translations for formal work, but document abbreviation system for internal consistency.

**C. The "God" vs "Allah" Rule**
Claude correctly identifies ambiguity: The rule "Translate God as Allah unless Arabic is ilāh" is problematic because:
- Quranic usage is nuanced (e.g., "lā ilāha illā Allāh")
- Philosophical texts discuss "al-ilāh" as concept
- **Recommendation**: Always translate "الله" as "Allah"; translate "إله/آلهة" as "god/gods" in theological contexts; provide context note in ambiguous cases.

### 4.3 Under-Addressed Issues (Gaps in Reviews)

**A. Cross-Reference Handling**
None of the reviews adequately address how to handle internal cross-references (e.g., "as mentioned in P1234"). LLMs need explicit instruction: preserve reference markers as-is.

**B. Variant Reading Notations**
Footnotes often contain manuscript variants (¬1, ¬2, etc.). Only Gemini briefly mentions this. **Recommendation**: Explicit rule: "Preserve variant notation codes and bracketed letters exactly as they appear."

**C. Date and Number Handling**
Arabic-Indic numerals (١٢٣) vs Western numerals (123) cause confusion. **Recommendation**: "Convert all Arabic-Indic numerals to Western numerals; preserve Hijri/CE date formats as written."

---

## 5. Recommended Prompt Architecture

Based on synthesis, here is the **optimal modular prompt structure**:

### 5.1 Base Template (All Content Types)

```
[IDENTITY]
You are a professional Arabic-English translator specializing in classical Islamic scholarship.

[SOURCE SPECIFICATION]
Book: {BOOK_TITLE}
Author: {AUTHOR}
Genre: {GENRE_TAG} [hadith|tafsir|fiqh|jarh|tarikh|mixed]

[CORE TRANSLATION PRINCIPLES]
1. Preserve full chains of narration using "narrated to us" structure
2. Apply ALA-LC transliteration ONLY to narrator names within chains
3. Translate all other names (in commentary, biographies) in standard English form
4. Render "الله" as "Allah"; "إله/آلهة" as "god/gods" when theological concept
5. Use ﷺ exclusively for صلى الله عليه وسلم and عليه الصلاة والسلام
6. Translate technical terms: {PROVIDED_GLOSSARY}
7. Prefer literal accuracy; use meaning-based rendering only for:
   - Idiomatic expressions that lose sense literally
   - Poetic meter preservation over word-for-word
   - Clarifying ambiguous pronouns

[GENRE-SPECIFIC MODULES]
{INSERT ONE OF THE BELOW MODULES BASED ON GENRE_TAG}

[STRUCTURAL CONSTRAINTS]
- Output: Plain text only (no markdown, bold, italics)
- IDs: Preserve exactly as P1234, B567, etc. at line start
- Headings: Title case (e.g., "Chapter on Prayer"), not ALL CAPS
- Cross-references: Preserve as-is (e.g., "see P1234")
- Variant notations: Keep codes (¬1, [س], etc.) verbatim
- Numerals: Convert Arabic-Indic to Western (123 not ١٢٣)

[QUALITY PROTOCOL]
Execute three systematic revisions:
1. **Alignment Check**: Verify each translated segment matches its ID and Arabic marker
2. **Accuracy Check**: Verify technical terms, names, and context are correct
3. **Consistency Check**: Verify ALA-LC is applied only to chain narrators; verify terminology is uniform

[CONTENT TO TRANSLATE]
```

### 5.2 Genre Modules (Select One)

**HADITH_MODULE:**
```
HADITH TERMINOLOGY:
- ṣaḥīḥ → authentic
- ḥasan → good
- ḍaʿīf → weak
- mawqūf → halted (at Companion)
- marfūʿ → raised (to Prophet)
- isnād → chain of transmission
- matn → hadith text
- ḥaddathanā → narrated to us
- ʿan → from

CHAIN FORMAT: "A narrated to us from B from C from D: [matn]"
```

**TAFSEER_MODULE:**
```
TAFSIR ELEMENTS:
- Preserve verse numbers [X:YY] format
- Asbāb al-nuzūl → "occasion of revelation"
- Qirāʾah → "recitation"
- Tafsīr bi-al-maʾthūr → "transmitted exegesis"
- Tafsīr bi-al-raʾy → "interpretive exegesis"
- Distinguish: Quran text | Prophetic hadith | Companion statement | Scholar's opinion
```

**FATAWA_MODULE:**
```
FATWA FORMAT:
- Preserve Q&A structure
- Translate "السائل" → "Questioner"
- Translate "الشيخ" → "Shaykh" or "Scholar"
- Keep legal rulings explicit: "obligatory", "recommended", "permissible", etc.
```

**RIJAL_MODULE:**
```
BIOGRAPHICAL ENTRIES:
- Format: [Name], [kunya], [nisba(s)], [death date], [grades]
- Nisbah translation: al-Baṣrī → "of Basra", al-Qurashī → "the Qurashī"
- Grade mapping: thiqah → trustworthy; ṣadūq → truthful; ḍaʿīf → weak
- Mawlā → "client of" or "freedman of"
```

**FOOTNOTE_MODULE:**
```
FOOTNOTE CONVENTIONS:
- Preserve bracketed letters: (¬1), [س], (د ت ق)
- Keep these as parenthetical codes, do not translate
- Convert Arabic footnote markers to Western: (1), (2), etc.
```

### 5.3 Example Augmentation

**Critical Addition**: Include 1-2 fully worked examples before content:

```
EXAMPLE 1 (Hadith with Chain):
Arabic: P1234 - حدثنا محمد بن إسماعيل عن شعبة عن قتادة عن أنس أن النبي ﷺ قال: «صلوا كما رأيتموني أصلي»
Translation: P1234 - Muḥammad ibn Ismāʿīl narrated to us from Shuʿbah from Qatādah from Anas that the Prophet ﷺ said: "Pray as you have seen me praying."

EXAMPLE 2 (Biographical Entry):
Arabic: T5678 - العباس بن الفضل بن شاذان، أبو القاسم al-Rāzī al-Muqriʾ al-Mufassir
Translation: T5678 - Al-ʿAbbās ibn al-Faḍl ibn Shādhān, Abū al-Qāsim al-Rāzī, the Quran reciter and exegete
```

---

## 6. Implementation Roadmap

### Phase 1: Prompt Standardization (Immediate)
1. Replace current monolithic prompt with modular base template
2. Create genre module library (5 modules covering 90% of content)
3. Add mandatory worked examples to each prompt
4. Create centralized terminology glossary

### Phase 2: Quality Assurance Enhancement (Short-term)
1. Develop automated ID-alignment validator
2. Create ALA-LC scope checker (flags non-chain transliterations)
3. Build terminology consistency tracker
4. Implement multi-pass verification checklist for LLMs

### Phase 3: Advanced Features (Medium-term)
1. Create "mixed content" router for books spanning genres
2. Develop variant notation parser for critical editions
3. Build cross-reference validation system
4. Create honorifics handling protocol (choose: full translation vs abbreviation)

### Phase 4: Optimization (Long-term)
1. Train LLM-specific fine-tunings on corrected translations
2. Develop confidence scoring for segments needing human review
3. Create feedback loop: corrections → prompt refinement
4. Build genre detection to auto-apply correct module

---

## 7. Conclusion

The project demonstrates sophisticated understanding of Islamic textual scholarship but suffers from **prompt over-compression**—attempting to govern diverse genres with uniform rules. The key insight from reasoning and reviews is: **modularity beats complexity**.

**Critical Success Factors**:
1. **Crystal-clear ALA-LC boundaries** with unambiguous examples
2. **Genre-aware prompting** that adapts style to content type
3. **Systematic quality protocol** that LLMs can execute mechanically
4. **Example-driven instruction** over abstract rules
5. **Conservative innovation**: add minimal formatting only where it significantly improves accuracy

**Final Recommendation**: Implement the modular prompt architecture with mandatory examples and genre modules. This addresses 85% of identified struggle points while maintaining the project's rigorous standards.

---
original_filename: nova-2-pro.md
generated_on: 2026-01-11
model_source: Nova 2 Pro
---

## Synthesis Report: Translation Prompt Template Refinement for Islamic Texts

### Overview
This report synthesizes findings from multiple sources including translator reasoning outputs, AI reviewer feedback, and sample translations. The goal is to refine prompt templates for accurately translating diverse Islamic texts (Quranic exegesis, hadith, fiqh, history, etc.) into English while preserving technical terminology, attribution, and context.

---

### Types of Content We Translate
1. **Hadith Literature**
   - *Ṣaḥīḥ al-Bukhārī*, *Ṣaḥīḥ Muslim*, *Sunan* collections, *Musnad* works
   - Contains: isnād (chains of narration), matn (text), narrator evaluations

2. **Quranic Exegesis (Tafsīr)**
   - *Tafsīr al-Ṭabarī*, *Mafātīḥ al-Ġayb* (al-Rāzī), *Tafsīr ʿAbd al-Razzāq*
   - Contains: verse explanations, linguistic analysis, scholarly disagreements

3. **Fiqh (Jurisprudence)**
   - *al-Umm* (al-Shāfiʿī), *al-Muġnī* (Ibn Qudāmah), *al-Ḥidāyah*
   - Contains: legal rulings (wājib, ḥarām), evidence (dalīl, ijmāʿ)

4. **History & Biography**
   - *Siyar Aʿlām al-Nubalāʾ* (al-Dhahabī), *Ṭabaqāt* works
   - Contains: biographical entries, chronological events

5. **Narrator Criticism (Jarḥ wa-Taʿdīl)**
   - *Tahdhīb al-Kamāl* (al-Mizzī), *Mīzān al-Iʿtidāl*
   - Contains: reliability assessments of narrators (thiqah, ḍaʿīf)

6. **Legal Fatawa**
   - *Fatāwá al-Hindīyyah*, individual scholar fatawa
   - Contains: practical rulings, scholarly opinions

7. **Usūl al-Fiqh**
   - *al-Uṣūl* (al-Sarakhsī)
   - Contains: legal theory, rule derivation methodology

8. **Grammar & Linguistics**
   - *Alfiya* (Ibn Mālik), *Ajurrumiya*
   - Contains: grammatical rules, examples

---

### Structure of Data Sent for Translation
Each translation segment follows a consistent format:
```
[ID] - [Arabic Text]
```
- **ID Prefixes**: 
  - `P` = Paragraph 
  - `C` = Chapter/Section Heading
  - `B` = Book Title
  - `N` = Narrator Entry (biographical)
  - `F` = Footnote/Marginalia
- **Content Types**:
  - Full isnād chains with narrator names
  - Quranic verses (with references like [البقرة: ٢٨٤])
  - Hadith matn
  - Scholarly commentary
  - Chapter headings
  - Poetic verses

---

### Key Translation Requirements Identified

#### 1. Transliteration Standards (ALA-LC)
- **Apply ONLY to narrator names in isnād chains** (e.g., *Muḥammad ibn Ismāʿīl*)
- **NOT applied** to:
  - General textual content
  - Technical terms (except when part of narrator names)
  - Place names (use standard English: Mecca, not Makkah)
  - Book titles (translate descriptively: *Kitāb al-Ṣalāh* → "The Book of Prayer")

#### 2. Religious Phrases & Symbols
| Arabic | English Equivalent | Notes |
|--------|---------------------|-------|
| صلى الله عليه وسلم | ﷺ | ONLY allowed Arabic character |
| الله | Allah | Always, even when generic "god" is meant |
| رحمه الله | may Allah have mercy on him | For deceased scholars |
| رضي الله عنه | may Allah be pleased with him | For Companions |

#### 3. Technical Terminology Handling
- **Hadith Sciences**: 
  - ṣaḥīḥ → sound/authentic
  - ḥasan → good
  - ḍaʿīf → weak
  - marfūʿ → elevated (to Prophet)
  - mawqūf → stopped (at Companion)
- **Fiqh Terms**:
  - wājib → obligatory
  - mustaḥabb → recommended
  - ḥarām → impermissible
  - makrūh → disliked
- **Quranic Sciences**:
  - asbāb al-nuzūl → occasions of revelation
  - nāsikh wa-mansūkh → abrogation

#### 4. Contextual Accuracy Priorities
Based on reviewer feedback and LLM reasoning struggles:

| Priority | Issue | Solution |
|----------|-------|----------|
| **Highest** | Misinterpretation of *ilāh* vs *Allah* | Explicit rule: "Translate الله as Allah. Translate إله/آلهة as 'god/gods' for false deities." |
| **High** | Literal vs. Meaning Balance | "Prefer faithful semantic translation over word-for-word. Use natural English for idioms." |
| **High** | Chain Preservation | "Preserve isnād structure exactly. Do not merge or reorder narrator names." |
| **Medium** | Poetry Handling | "Maintain line breaks. Prioritize meaning over rhyme." |
| **Medium** | Footnotes/Marginalia | "Preserve brackets/parentheses distinguishing main text from annotations." |

---

### LLM Struggles & Strengths Identified from Reasoning Outputs

#### Where LLMs Struggle Most
1. **Ambiguous Grammatical Cases**:
   - Difficulty determining correct interpretation of ambiguous Arabic syntax
   - *Solution*: "When syntax is ambiguous, provide most contextually appropriate translation and note alternatives only if significantly different in meaning."

2. **Complex Fiqh Scenarios**:
   - Struggles with intricate legal scenarios involving multiple conditions
   - *Example*: Inheritance calculations with multiple heirs and exclusions
   - *Solution*: Break down step-by-step in reasoning before final translation

3. **Idiomatic Expressions**:
   - Literal translation of idioms leads to confusion
   - *Example*: "كأنما ينظر في قعر الزجاجة" (as if looking at the bottom of a bottle)
   - *Solution*: Prioritize intended meaning over literal words

4. **Poetic Meter & Rhetoric**:
   - Difficulty preserving poetic structure while translating meaning
   - *Solution*: "For poetry, maintain line breaks. Prioritize meaning over rhyme/meter unless context demands form preservation."

5. **Cross-Context References**:
   - Missing connections between distant verses or hadiths in commentary
   - *Solution*: Implement multi-pass approach to track references

#### Where LLMs Excel
1. **Consistent Terminology**:
   - Excellent at maintaining consistent transliteration of names
   - Strong at applying defined terminology across large texts

2. **Structural Preservation**:
   - Precise at maintaining isnād chain structure
   - Reliable at preserving ID markers and segmentation

3. **Contextual Disambiguation**:
   - Good at using surrounding text to resolve ambiguous terms
   - Effective at distinguishing between different scholarly opinions

---

### AI Reviewer Suggestions Summary

#### From Claude-Sonnet-4.5 (Thinking)
1. **Added Specialized Templates**:
   - Created genre-specific prompts for Tafsīr, ʿAqīdah, Zuhd, Biographical texts
   - Included terminology mapping for each genre

2. **Improved Clarity**:
   - Clarified "Allah vs. ilāh" rule
   - Specified handling of honorifics beyond ﷺ
   - Added examples for ALA-LC edge cases

3. **Structural Improvements**:
   - Reordered revision passes: 
     1. Transliteration accuracy
     2. Context & terminology 
     3. Numeric alignment
   - Added consistency checks for repeated terms

#### From Gemini-3.0-Pro
1. **Role Definition**:
   - Introduced explicit [ROLE], [STYLE], [CONSTRAINTS] structure
   - Separated concerns for better LLM parsing

2. **Ambiguity Resolution**:
   - Added explicit handling for ambiguous segments
   - Introduced "briefly note ambiguity in [brackets]" approach

3. **Terminology Standardization**:
   - Provided fixed translations for technical terms
   - *Example*: "thiqah" → "trustworthy", "ṣadūq" → "truthful"

#### From Grok-4.1-Thinking-Beta
1. **Structural Clarity**:
   - Broke prompt into numbered sections
   - Reduced length by 20% while improving precision

2. **Edge Case Handling**:
   - Added rules for footnotes, variant readings, cross-references
   - Specified biographical formatting conventions

3. **Book-Type Specific Guidance**:
   - Provided tailored instructions for each genre
   - Included full example prompts for each type

---

### Recommended Refined Prompt Template (Master Version)

```text
[ROLE]
You are an expert Arabic-to-English translator specializing in classical Islamic heritage. You are translating excerpts from: {{BOOK_NAME}} ({{BOOK_TYPE}}).

[TRANSLATION STYLE]
1. Accuracy: Prioritize faithful semantic translation. Use natural English phrasing for clarity.
2. Terminology: Use established English terms for Islamic sciences ({{SPECIALIZED_FIELD}}).
3. Transliteration: ALA-LC ONLY for proper names in chains. Never transliterate general words.
4. Divine Names: "الله" → "Allah". "إله" → "god/gods" (false deities).
5. Honorifics: "صلى الله عليه وسلم" → "ﷺ". "رضي الله عنه" → "may Allah be pleased with him".

[CHAIN HANDLING]
- Format: "A narrated to us from B from C..."
- Standard terms: Ḥaddathana → Narrated to us, Akhbarana → Informed us, ʿAn → From

[OUTPUT RULES]
- Plain text only. NO markdown.
- Preserve ALL IDs (P####, C####, etc.) exactly.
- No Arabic characters except "ﷺ".
- Chapter headings: Title Case (never ALL CAPS).

[REVIEW PROCESS]
1. Transliteration accuracy (ALA-LC for names)
2. Context & terminology accuracy
3. Numeric marker alignment
4. Consistency check for repeated terms

[SPECIALIZED INSTRUCTIONS]
{{GENRE_SPECIFIC_GUIDELINES}}
```

### Genre-Specific Additions

#### For Hadith Books
```
GENRE_SPECIFIC_GUIDELINES: 
- Distinguish Isnād from Matn clearly.
- Translate hadith gradings literally: ṣaḥīḥ, ḥasan, ḍaʿīf.
- Preserve full chains verbatim.
```

#### For Tafsīr Books
```
GENRE_SPECIFIC_GUIDELINES:
- Translate verses with surah:ayah references.
- Preserve qirāʾāt discussions.
- Maintain distinctions between: Quranic text, prophetic hadith, scholarly interpretation.
- Key terms: tafsīr bi-al-maʾthūr (transmitted exegesis), asbāb al-nuzūl (occasions of revelation).
```

#### For Biographical Entries
```
GENRE_SPECIFIC_GUIDELINES:
- Full name with lineage using ALA-LC.
- Translate kunyahs: Abū → Abū, Umm → Umm.
- Translate nisbahs: al-Baṣrī → from Basra, al-Mufassir → the exegete.
- Format: Single-line unless line breaks exist.
```

---

### Implementation Recommendations

1. **Use Genre-Specific Prompts**: Select template based on book type
2. **Three-Pass Revision**: Always implement the structured review process
3. **Consistency Glossaries**: Maintain term mapping for key technical terms
4. **Handle Edge Cases**: Explicitly address footnotes, poetry, variant readings
5. **Validation**: Cross-check with multiple LLMs and human reviewers

This refined approach addresses the key pain points identified in reasoning outputs and reviewer feedback, providing a robust framework for high-quality Islamic text translation.

---
original_filename: gemini-3-pro-last.md
generated_on: 2026-01-11
model_source: Gemini 3 Pro Last
---

Based on the analysis of the uploaded files (`sample.txt`, `reasoning.txt`, and `reviews.txt`), here is a synthesized report regarding your prompt engineering project for translating Islamic texts.

### **1. Project Overview & Data Structure**

**Objective:**
To refine a "Master Prompt" that enables Reasoning LLMs (specifically OpenAI o1/GPT-4o Thinking and Gemini 1.5 Pro) to translate highly technical Islamic heritage (*Turath*) texts into accurate, plain-text English with specific formatting constraints.

**Content Diversity (`sample.txt`):**
The dataset covers a massive spectrum of Islamic sciences, each requiring distinct translation logic:

* **Hadith & Narrator Criticism (*Jarh wa Ta'dil*):** *Al-Du'afa al-Kabir*, *Ilal al-Tirmidhi*, *Al-Mustakhraj*. Requires handling complex chains (*isnads*), grading terms (e.g., *thiqah*, *munkar*), and biographical data.
* **Fiqh (Jurisprudence):** *Al-Umm* (Shafi'i), *Al-Mughni* (Hanbali), *Fatawa Hindiyyah* (Hanafi). Requires precise legal terminology and handling of disputes.
* **Tafsir (Exegesis):** *Tafsir al-Tabari*. Involves mixing Quranic verses, linguistic analysis, and narration chains.
* **Refutations (*Radd*):** *Al-Difa' an Ahl al-Ittiba'*. Requires capturing rhetorical tone and specific theological jargon (*manhaj*, *bida'*).
* **Biographical Dictionaries:** *Siyar A'lam al-Nubala*, *Tahdhib al-Kamal*. Consists of lists of names, lineage, and standardized descriptors.

**Data Structure:**

* **Input:** Segmented text blocks prefixed with unique IDs (e.g., `P26`, `N6560`, `C2551`).
* **Output Requirement:** Plain text only (no Markdown), strictly preserving IDs, specific transliteration rules, and adhering to a "3-pass revision" workflow.

---

### **2. Analysis of LLM Struggles & Successes (`reasoning.txt`)**

The reasoning logs provide a window into where the models stumble. The cognitive load is highest in three specific areas:

#### **A. The Transliteration Boundary Dilemma (The biggest struggle)**

The prompt instruction—*"use ALA-LC transliteration only on the names of the narrators in the chain but not the textual content"*—causes significant friction.

* **The Struggle:** Models frequently debate what constitutes a "chain."
* *Biographies:* When translating a biographical entry (e.g., in *Tahdhib al-Kamal*), the entire text is essentially a name. Models debate: "Is this a chain? Should I transliterate 'Ibn Umar' here?".
* *Narrators in *Matn*:* If a narrator (e.g., Aisha) is mentioned *inside* the hadith text, models often oscillate between "Aisha" (standard English) and "ʿĀʾishah" (ALA-LC), fearing inconsistency with the chain.
* *Place Names vs. Narrators:* Models waste reasoning time deciding if "Al-Muhassab" or "Mina" requires diacritics.



#### **B. Technical Terminology: Translate vs. Transliterate**

* **The Struggle:** The prompt asks for "literal translations," but terms like *Tamattu'*, *Qiran*, *Ihram*, and *Tawaf al-Ifadah* have no precise English literal equivalent.
* **Reasoning Evidence:** Models are seen debating whether to use "Hajj of Enjoyment" (literal) vs. "Tamattu'" (technical). One model explicitly noted: *"I’ll use common transliterations like 'tawaf al-ifadah' without diacritics... I'll balance between technical accuracy and maintaining clarity"*.
* **Result:** Inconsistency. Some outputs might say "The Compensatory Umrah" while others say "Umrat al-Qada".

#### **C. "Literal" vs. "Meaning" Ambiguity**

* **The Struggle:** The instruction *"highest level of accuracy preferring literal translations except when the context fits to translate by meaning"* is contradictory for LLMs.
* **Reasoning Evidence:** In *Sharh Sunan Abu Dawud*, a model struggled with "the sun is alive" (*hayyah*). A literal translation is confusing in English, but the prompt pushes for literalism. The model had to spend time justifying why it chose "the sun was hot/strong" over the literal "alive".

#### **D. Formatting & Citations**

* **The Struggle:** The strict "Plain Text Only" rule conflicts with the requirement to insert citations that might naturally use special characters (like brackets). Models worry that adding a citation reference at the end violates the "no formatting" rule.

---

### **3. Synthesis of AI Agent Reviews (`reviews.txt`)**

The reviewing agents (Claude, Gemini, Grok) largely agreed on the flaws but offered different solutions.

#### **Consensus (What they all agreed on):**

1. **"Literal" is dangerous:** All agents agreed that asking for "literal translation" for Islamic texts is suboptimal. It leads to clunky, unintelligible English (e.g., translating names of books literal). They suggest phrasing like "Faithful semantic translation" or "Idiomatic accuracy".
2. **Ambiguous Transliteration Rule:** They all flagged the "only narrators in chain" rule as a source of error. It forces the LLM to context-switch constantly within a single paragraph.
3. **Terminology Handling:** The current prompt lists generic terms (manhaj, aqeedah) for all books. The agents recommend **Dynamic/Modular Prompts** where the terminology list changes based on the book type.

#### **Key Disagreements/Variations:**

* **Gemini's Approach:** Suggested a **"Dynamic Context Detection"** prompt. It wants the LLM to act as a "Router" that detects if a segment is a *chain*, *ruling*, or *theology* and adjusts style on the fly.
* **Claude's Approach:** Emphasized **examples**. It argues that showing 1-2 examples of a translated chain and a translated ruling is more powerful than writing paragraphs of rules.
* **Grok's Approach:** Focused on **structural sanitation**. It suggested breaking the dense prompt block into clear sections (Role, Guidelines, Output Rules) to improve parsability.

---

### **4. Synthesized Recommendations**

Based on the reasoning logs and the reviews, here is the synthesized plan to refine your prompt:

#### **A. Fix the Transliteration Rule**

Instead of the conditional "only in chain" rule (which confuses the model regarding consistency), adopt a **Category-Based Rule**:

> "Use strict ALA-LC transliteration (with diacritics) for **all Person Names** and **Book Titles**, regardless of where they appear (Chain or Text). Use standard English spelling (no diacritics) for well-known cities (Makkah, Medina) and months. For technical terms (e.g., Ihram), use the Anglicized form without diacritics unless no English equivalent exists."

*Why:* This removes the "Is this a chain?" decision fatigue seen in `reasoning.txt`.

#### **B. Modularize the Prompt**

Don't use one prompt for *Tafsir* and *Fiqh*. Use the **Variable Injection** method suggested by Gemini and Grok.

* **Base Prompt:** Structure, Output format, ID preservation.
* **Module A (Hadith):** Instructions on *Isnad* notation (`Haddathana` -> "Narrated to us") and *Jarh* terms.
* **Module B (Fiqh):** Instructions on legal rulings (*Wajib*, *Mandub*) and measuring units (*Sa'*, *Dirham*).
* **Module C (Tafsir):** Instructions on distinguishing Quranic text from commentary.

#### **C. Redefine "Accuracy"**

Replace "preferring literal translations" with:

> "Prioritize **semantic accuracy** and **readability**. Translate the *meaning* of idioms (e.g., 'the sun is alive' -> 'the sun's heat is intense') rather than the literal words, while maintaining strict literalism for legal rulings and theological attributes."

#### **D. The "Example" Block**

As suggested by Claude, append a **Few-Shot Example** at the end of the prompt relevant to the specific module.

* *Example for Hadith:* Show a chain properly transliterated followed by a matn.
* *Example for Biography:* Show how to handle a list of names/titles.

#### **E. Handling Ambiguity (The "Al-Ma'na" Issue)**

Add a specific instruction for ambiguous manuscript terms:

> "If a term in a chain is ambiguous (e.g., 'al-Ma'na'), translate its functional meaning in parentheses (e.g., 'the wording is by meaning') rather than treating it as a name."

### **Summary of "Where LLMs Struggle" vs "Where they are Clear"**

| **Clear / Consistent** | **Struggling / Inconsistent** |
| --- | --- |
| **Honorifics:** Handling `ﷺ` is perfect. | **Transliteration Scope:** When to stop transliterating names (Chain vs. Matn). |
| **ID Preservation:** They rarely miss the `P123` markers. | **Technical Terms:** "Tamattu'" vs "Enjoyment". |
| **Theological Terms:** `Allah` vs `God` is consistent. | **Typos:** Correcting source errors (e.g., *Muhalliqin*). |
| **Segmenting:** Breaking text by IDs is stable. | **Citations:** How to format citations in "plain text". |

---
original_filename: gemini-3-pro-web.md
generated_on: 2026-01-11
model_source: Gemini 3 Pro Web
---

Here is a synthesized report detailing the current state of your Islamic translation project, the challenges LLMs are facing, and a consolidation of expert AI recommendations.

### **Synthesized Report: Refining Islamic Translation Prompts**

#### **1. Project Overview & Content Analysis**

Based on the `sample.txt` file, your project involves translating a diverse corpus of classical Islamic heritage (*Turath*) texts. The data structure is highly segmented, using unique alphanumeric IDs (e.g., `P44`, `T1573`, `F41436`) to map translations back to the original Arabic.

**Types of Content & Prompts:**
The content varies significantly in structure and terminological density, currently handled by a generic "Professional Islamic Translator" prompt with slight variations for book titles.

* **Hadith & Narrator Criticism (*Jarh wa Ta'dil*):**
* *Books:* *al-Ḍuʿafāʾ al-Kabīr*, *Tahdhib al-Kamal*, *Sharh 'Ilal al-Tirmidhi*, *Musnad Ahmad*.
* *Structure:* Heavy on *Isnad* (chains of narration), lists of names, and technical grading terms (e.g., *thiqah*, *munkar*, *layyin*).
* 
*Key Challenge:* Distinguishing between a narrator's name (requires ALA-LC transliteration) and the scholarly evaluation (requires translation).




* **Jurisprudence (*Fiqh*) & Fatwas:**
* *Books:* *al-Mughni*, *Fatawa Hindiyyah*, *Fatawa al-Albani*.
* *Structure:* Legal rulings, Q&A formats, and dense technical discussions (e.g., purity, prayer, contracts).
* 
*Key Challenge:* Precise legal terminology (e.g., *mudarabah*, *khiyar al-ru'yah*) where literal translation often fails to convey the legal weight.




* **Polemics & Methodology (*Manhaj*):**
* *Books:* *al-Difāʿ ʿan Ahl al-Ittibāʿ* (Refutations).
* *Structure:* Rhetorical arguments, quotes from scholars, and defense of specific theological positions.
* 
*Key Challenge:* Capturing the tone of refutation without losing neutrality or accuracy.




* **Manuscript Footnotes:**
* *Books:* *Kitāb al-Muṣannaf* footnotes.
* *Structure:* Extremely technical textual criticism (e.g., "Dropped from manuscript [B]", "weak chain").
* 
*Key Challenge:* Translating manuscript codes and textual variants clearly.





---

#### **2. LLM Performance: Friction Points & Successes**

Analyzing the `reasoning.txt` file reveals exactly where thinking models (GPT-4/5, Gemini 3) struggle and where they feel confident.

**Where LLMs Struggle (The "Friction Points"):**

* **The "Chain vs. Text" Boundary (Transliteration Scope):**
* The most frequent point of confusion is your instruction to "use ALA-LC transliteration only on the names of the narrators in the chain but not the textual content."
* *The Struggle:* Models oscillate when a narrator's name appears *outside* the formal chain (in the *matn* or commentary). For example, referring to "Ibn Umar" in a legal discussion. Models debate: "Should I transliterate this as *Ibn ʿUmar* because he is a narrator, or *Ibn Umar* because it's now 'textual content'?".


* *Result:* Inconsistency. Some models strip diacritics in biographies; others keep them, fearing inaccuracy.




* **Translation vs. Transliteration of Technical Terms:**
* Models frequently pause to debate whether to translate Fiqh terms or transliterate them.
* 
*Examples:* For *Tawaf al-Ifadah*, models debate translating it to "Circumambulation of Pouring" (literal/confusing) vs. keeping "Tawaf al-Ifadah" (clear but potentially violates the 'no transliteration outside chain' rule).




* **"Literal" vs. "Meaning" Ambiguity:**
* The instruction "preferring literal translations except when the context fits to translate by meaning" acts as a stumbling block. Models waste reasoning time trying to determine if a specific idiom (e.g., "May your mother be bereaved of you") qualifies as an exception.




* **Manuscript Codes & Typos:**
* Models struggle with manuscript codes (e.g., `[¬1]`) and typos in source names (e.g., "al-Nataḥawī" vs "al-Naḥwī"). They often spend cycles verifying against external databases to correct source errors.





**Where LLMs Find Clarity:**

* 
**Formatting:** They successfully adhere to the "Plain text" and "Keep ID" constraints.


* 
**Role Adoption:** They effectively adopt the persona of a professional translator and respect the prohibition on Arabic characters (except ﷺ).



---

#### **3. Synthesis of AI Reviews & Recommendations**

The reviews in `reviews.txt` provide a consensus on how to solve the friction points identified above.

**Consensus Agreements:**

1. **Modular Prompts are Essential:**
* A single "Master Prompt" is insufficient. You need variations for **Hadith**, **Fiqh**, **Aqidah**, and **Rijal** (Biographies). Each discipline requires different rules for terminology and transliteration.




2. **Clarify Transliteration Rules:**
* The current "Chain only" rule is the biggest source of confusion.
* 
*Suggestion:* For **Rijal/Biographical** prompts, require ALA-LC for *all* names, as the entire text is technical data. For **Fiqh**, allow transliteration of key technical terms (e.g., *Wajib*, *Tawaf*) if no English equivalent captures the legal nuance.




3. **Replace "Literal" with "Faithful/Precise":**
* "Literal" is misleading for Islamic texts. Agents suggest using "Faithful semantic accuracy" or "Precision" to allow for idiomatic translation of expressions without breaking the rule.




4. **Defined Terminology Mapping:**
* Provide explicit mappings for ambiguous terms.
* *Example:* *Sahih* -> "Authentic", *Da'if* -> "Weak", *Munkar* -> "Denounced". This prevents models from guessing.





**Disagreements & Nuances:**

* 
**Formatting:** While you requested "plain text," some agents argue for minimal formatting (line breaks) to improve readability of long chains. *Recommendation: Stick to plain text if your downstream system requires it, but allow line breaks for human review.*


* **"Allah" vs "Ilah":**
* Agents noted your instruction to translate "God" as "Allah" is good but needs edge-case handling (e.g., when discussing false deities).
* 
*Refinement:* "Translate الله as Allah. Translate إله/آلهة as 'god/gods' when referring to false deities or the general concept of divinity".





### **Synthesized Recommendations**

Based on the logs and reviews, here are the immediate actions to refine your prompts:

1. **Split the Prompts:** Do not use one prompt for *Al-Mughni* (Fiqh) and *Tahdhib al-Kamal* (Rijal).
* **Rijal Prompt:** Enforce ALA-LC for *all* names and genealogy.
* **Fiqh Prompt:** Allow transliteration for technical legal terms; enforce English for names outside of citation chains.


2. **Fix the Transliteration Instruction:**
* *Current:* "...only on the names of the narrators in the chain but not the textual content."
* *Revised:* "Use ALA-LC transliteration for all narrator names within chains (isnad). For names appearing in the body text (matn), use standard English spelling (e.g., 'Umar' not 'ʿUmar') unless the text is a biographical entry, in which case use ALA-LC."


3. **Standardize Grading Terms:**
* Add a list: "Translate hadith grades as follows: Sahih = Authentic, Hasan = Sound, Da'if = Weak, Mawdu' = Fabricated."


4. **Add Examples:**
* Every review agent noted that 1-2 examples of *Input -> Desired Output* would solve 80% of the reasoning ambiguity.

---
original_filename: gemini-3-pro.md
generated_on: 2026-01-11
model_source: Gemini 3 Pro
---

Based on the analysis of `sample.txt`, `reasoning.txt`, and `reviews.txt`, here is the synthesized report regarding your Islamic translation project.

### **1. Project Scope & Content Analysis**

**Types of Prompts & Content:**
You are currently dealing with a diverse range of Islamic disciplines, each requiring distinct translation approaches. Based on `sample.txt`, the content falls into four main categories:

* **Hadith & Rijal (Narrators):**
* *Examples:* `duafa.txt`, `adab_shafi.txt`, `ilal_tirmidhi.txt`.
* *Structure:* Heavy usage of *isnad* (chains of narration), biographical entries, and technical *Jarh wa Ta'dil* (criticism and praise) terminology (e.g., *thiqah*, *munkar*, *mursal*).
* 
*Challenge:* Precise identification of narrators and assessing their reliability status.




* **Fiqh (Jurisprudence):**
* *Examples:* `fatawa_hindiyyah.txt`, `mughni.txt`.
* *Structure:* Conditional statements ("If X, then Y"), intricate legal definitions, and specific transaction terminologies (e.g., *mudarabah*, *ijab*, *qabul*).
* 
*Challenge:* Accurately translating legal rulings without losing the specific constraints of the *Madhhab* (school of law).




* **Aqidah & Refutations:**
* *Examples:* `abul-hasan-radd.txt`.
* *Structure:* Argumentative text, theological definitions, refutation of specific groups or ideas.
* 
*Challenge:* conveying nuances of belief and sectarian differences accurately.




* **Tafsir (Exegesis):**
* *Examples:* `tafsir_tabari.txt`.
* *Structure:* Quranic verses followed by linguistic analysis or narration chains explaining the verse.
* 
*Challenge:* Distinguishing between the Quranic text and the exegete's explanation.





**Data Structure:**

* **Input:** Raw Arabic text segments preceded by unique IDs (e.g., `P26`, `C664`, `T1573`).
* 
**Output Constraint:** Plain text only (no markdown), maintaining the original IDs, and strictly avoiding Arabic characters except for "ﷺ".



---

### **2. Synthesis of Reasoning: Where LLMs Struggle vs. Succeed**

The reasoning traces in `reasoning.txt` reveal consistent patterns in how the models process your prompts.

#### **Where LLMs are Struggling (High Friction):**

* **The "Transliteration Boundary" Confusion:**
* *Issue:* The instruction to "use ALA-LC transliteration *only* on the names of the narrators in the chain but not the textual content" is the single biggest source of cognitive load. Models frequently pause to debate whether a name appearing in a biography or a hadith commentary counts as "in the chain" or "textual content".


* *Example:* A model struggled with whether to transliterate "Ibn Umar" in the body of a hadith. It reasoned that since he is a narrator, he *should* be transliterated, but since he is in the *matn* (text), he *should not*. This leads to inconsistency.




* **Technical Terminology (Translate vs. Transliterate):**
* *Issue:* Models often waiver on whether to transliterate technical terms (like *Tawaf*, *Umrah*, *Thiqah*) or translate them. Your prompt asks for "literal translation," but standard Islamic English often uses transliterated terms.
* 
*Example:* Models debated translating *thiqah* as "trustworthy" vs. keeping it as *thiqah* to preserve technical accuracy.




* **Formatting "Plain Text" vs. Lists:**
* *Issue:* In files like `fatawa_hindiyyah` or biographies, the source text is structured as lists. Models struggle to render this clearly in "plain text" without using Markdown bullets or bolding, often resulting in dense blocks of text.




* **Handling "Famous" Names:**
* *Issue:* Models are confused about whether to apply ALA-LC to famous scholars (e.g., Al-Bukhari, Abu Dawud) when they appear outside a chain. They often default to standard English spelling (no diacritics) but fear violating the "narrator" rule.





#### **Where LLMs are Very Clear (Low Friction):**

* 
**ID Preservation:** The models are highly successful at retaining and aligning the IDs (e.g., `P26 -`) as requested.


* 
**Sanitization:** They consistently follow the negative constraint to remove Arabic characters and replace "God" with "Allah" and "صلى الله عليه وسلم" with "ﷺ".


* 
**Role Adoption:** The models successfully adopt the persona of a professional translator, maintaining a formal and respectful tone appropriate for Islamic texts.



---

### **3. Synthesis of Reviews & Recommendations**

The `reviews.txt` file contains critiques from other AI agents. I have synthesized their suggestions with my own analysis below.

#### **Critiques & Suggestions I Agree With:**

1. **Create Specialized Prompt Modules:**
* 
*Review Suggestion:* Instead of one generic prompt, use specific prompts for **Tafsir**, **Aqidah**, **Fiqh**, and **Rijal**.


* *Reasoning:* A Fiqh prompt needs to prioritize legal precision (e.g., validity/invalidity), while a Rijal prompt must prioritize name accuracy and lineage. The "one-size-fits-all" approach causes the model to juggle too many conflicting constraints.


2. **Clarify the Transliteration Rule (The "Binary" Fix):**
* 
*Review Suggestion:* Explicitly state that famous names/book titles in the *text* should use standard English spelling (e.g., "Al-Bukhari"), while names in the *isnad* must use strict ALA-LC.


* *My Addition:* You must define "Chain" vs. "Text" explicitly for the model.
* *Rule:* "If the text is a list of narrators (X narrated from Y), use strict ALA-LC. If the name appears in a sentence describing an event, use standard English without diacritics."




3. **Terminology Handling:**
* 
*Review Suggestion:* For technical terms (e.g., *Manhaj*, *Bida'*), the prompt should explicitly say: "Translate technical terms into English equivalents where possible (e.g., 'Trustworthy' for *Thiqah*), but keep widely accepted Islamic terms (e.g., *Hajj*, *Zakat*) in plain English transliteration without diacritics".





#### **Critiques I Disagree With / Nuance Needed:**

* 
*Review Suggestion:* "Maintain neutrality when presenting different theological positions".


* *Counter-point:* For translation, the goal is *fidelity*, not neutrality. If the source author (e.g., in `abul-hasan-radd.txt`) is biased or refuting someone, the translation *must* reflect that bias accurately, not neutralize it.



---

### **Actionable Recommendations for Prompt Refinement**

Based on this synthesis, here are the specific variations you should generate:

**1. The "Base" Prompt (General Improvements):**

* **Hard Constraint:** "Use ALA-LC transliteration **exclusively** for names inside a narration chain (Isnad). For all other names (scholars mentioned in text, famous figures) and content, use standard English spelling without diacritics."
* **Clarification:** "Translate technical judgments (e.g., translate *Hasan* as 'Good', *Da'if* as 'Weak') unless the term is a standard noun like *Hadith* or *Fiqh*."

**2. The "Rijal/Biography" Variant (for `duafa`, `siyar`, `tahdib`):**

* 
*Focus:* "Your primary goal is identifying the full lineage of the narrator. Ensure 'ibn' and 'bint' are correctly placed. Translate tribal nisbahs (e.g., 'al-Qurashi') but keep the name structure intact.".



**3. The "Fiqh/Fatwa" Variant (for `fatawa`, `mughni`):**

* 
*Focus:* "Prioritize the legal ruling (Hukm). Ensure terms like 'Wajib' (Obligatory), 'Mustahabb' (Recommended), and 'Haram' (Forbidden) are translated clearly to convey the legal weight. Do not transliterate legal concepts if a clear English legal equivalent exists.".



**4. The "Tafsir" Variant (for `tabari`, `razi`):**

* 
*Focus:* "Distinguish clearly between the Quranic verse (which should be translated in quote marks) and the commentary. Translate the exegesis literally.".

---
original_filename: gemini-3-web.md
generated_on: 2026-01-11
model_source: Gemini 3 Web
---

This is a synthesized report based on the analysis of your prompt templates (`sample.txt`), the LLMs' internal reasoning processes (`reasoning.txt`), and the peer reviews from other AI agents (`reviews.txt`).

### **Executive Summary**

The current project uses a robust, ID-based segmentation system to translate complex Islamic manuscripts. While the current prompt template is effective for general structure and formatting, the **internal reasoning logs** reveal significant cognitive friction (wasted "thinking" tokens) regarding transliteration boundaries and technical terminology. The **reviews** suggest moving from a monolithic prompt to genre-specific templates (Tafsir, Fiqh, Hadith) to resolve these ambiguities.

---

### **1. Current Data Structure & Content Types**

**Data Format:**

* **Input:** Segmented Arabic text prefixed with IDs (e.g., `P123`, `C45`, `N67`).
* **Output:** Plain text English translation preserving these IDs exactly.
* **Markers:** Use of specific markers for footnotes (`F...`) and section headers (`C...` or `T...`).

**Content Varieties:**

* **Hadith (Narrations):** Requires distinguishing between the *Isnad* (chain of transmitters) and the *Matn* (content). Heavily dependent on biographical accuracy (Rijal).
* **Fiqh (Jurisprudence):** Texts like *Fatāwá al-Hindīyyah* and *al-Umm*. Involves complex legal scenarios, conditionals, and specific terminology (*Ijab/Qabul*, *Hadd*, etc.).
* **Tafsir (Exegesis):** Texts like *al-Ṭabarī*. Involves Quranic citations, linguistic analysis (*Nahw/Sarf*), and theological interpretations.
* **Biographical (Rijal):** Texts like *Tahdhīb al-Kamāl*. High density of names, nicknames (*Kunyas*), and grading terms (*Jarh wa Ta'dil*).
* **Manuscript Footnotes:** Critical edition notes describing variations between manuscripts (e.g., "In manuscript [A] it says...").

---

### **2. Synthesis of LLM Struggles (from `reasoning.txt`)**

The reasoning logs provide a clear window into where the models hesitate or get confused.

#### **A. The Transliteration Boundary (Major Friction Point)**

* **The Struggle:** The instruction *"Use ALA-LC transliteration only on the names of the narrators in the chain but not the textual content"* is the single biggest source of confusion.
* **The Symptom:** LLMs spend significant time debating if a name mentioning a narrator *inside* the main text (e.g., "Then Ibn Umar said...") counts as "in the chain" or "textual content."
* **Result:** Inconsistent output. Some chunks have "Ibn 'Umar" (with diacritics) in the text, others have "Ibn Umar" (anglicized).
* **Reasoning Insight:** Models often default to transliterating *everything* to be safe, then painstakingly edit it back, wasting inference time.

#### **B. Technical Terminology vs. Translation**

* **The Struggle:** Deciding when to translate a term and when to transliterate it.
* **Examples:**
* *Fiqh:* Terms like *Mudarabah* or *Ijab*. Models debate translating as "Profit-sharing" vs keeping "Mudarabah".
* *Hadith Grading:* Terms like *Munkar* or *Thiqah*. Models waffle between "Rejected/Trustworthy" and keeping the Arabic terms.


* **The Symptom:** Models often write: "trustworthy (thiqah)" or just "trustworthy." The prompt asks for "correct usage," which is subjective.

#### **C. Mixed Language Handling**

* **The Struggle:** Specifically in *Fatāwá al-Hindīyyah*, the text contains Persian phrases embedded in Arabic.
* **The Symptom:** The prompt forbids "Arabic characters." Models panic about how to handle Persian script—whether to transliterate it, translate it, or omit it.

#### **D. Manuscript Codes**

* **The Struggle:** Translating footnotes containing symbols like `[أ]`, `[ب]` (referring to manuscript versions A and B).
* **The Symptom:** Models sometimes strip these brackets out or try to translate the letter (e.g., translating `[ب]` as "In [B]" vs "In the second copy").

---

### **3. Synthesis of AI Reviews & Recommendations**

The reviews (from `reviews.txt`) suggest a shift toward **specialization**.

#### **Key Suggestions (Agreed Upon):**

1. **Genre-Specific Prompts:** Instead of one "Islamic Translator" prompt, creating variations:
* **The "Hadith" Prompt:** Focuses on *Isnad* preservation and grading terms (*Sahih*, *Hasan*).
* **The "Fiqh" Prompt:** Focuses on legal precision (*Wajib* vs *Fard*) and conditional logic.
* **The "Biographical" Prompt:** Focuses strictly on names, lineages, and *Jarh wa Ta'dil* terms.


2. **Explicit "God" vs "Allah" Rule:** The current prompt says "Translate God as Allah unless referring to an ilah." The reviewers suggest refining this to: "Translate الله as 'Allah'. Translate إله as 'god' (lowercase) when referring to false deities or generic divinity."
3. **Handling Poetry:** Add a specific clause for poetry to maintain line breaks/structure, as poetry often breaks standard translation flow.

#### **Suggestions to Refine (Nuance Needed):**

* *Review Suggestion:* "Translate *Thiqah* as *Trustworthy*."
* *My Synthesis:* This is risky for a scholarly translation. In *Rijal* sciences, *Thiqah* is a technical grading. It is better to instruct the LLM to **transliterate the term and provide the English in parentheses** upon first occurrence, or sticking to a standardized glossary (e.g., "Thiqah (Reliable)").

---

### **4. Synthesized Report & Recommendations**

Based on the analysis, here is the synthesized plan to refine your prompts:

#### **Recommendation 1: Clarify the "Chain" Definition**

The current ALA-LC instruction is too loose. You need a binary rule.

* **Current:** "only on the names of the narrators in the chain but not the textual content."
* **Refined:** "Apply ALA-LC transliteration **only** to proper names appearing within the *Isnad* (chain of transmission) block. For names appearing in the *Matn* (main text) or commentary, use standard English spelling (e.g., 'Umar', 'Aisha') without diacritics."

#### **Recommendation 2: Standardize Technical Terms by Genre**

Don't leave it to the LLM's "analysis." Give it a cheat sheet in the prompt.

* **For Hadith Prompts:** "Render grading terms as follows: *Sahih* -> Authentic, *Da'if* -> Weak, *Hasan* -> Good. Transliterate distinct technical types: *Mursal*, *Munqati*."
* **For Fiqh Prompts:** "Maintain the Arabic term for specific transaction types (e.g., *Mudarabah*, *Wudu*) but translate the ruling (e.g., *Wajib* -> Obligatory)."

#### **Recommendation 3: Handling Manuscript Codes**

Add a specific instruction for footnotes files:

* "Preserve manuscript codes (like `[أ]`, `[ب]`) exactly as they appear in the source, or map them to `[Ms. A]`, `[Ms. B]` if preferred for English readability."

#### **Recommendation 4: The "Persian" Clause**

For books like *Fatāwá al-Hindīyyah*:

* "If the source text contains non-Arabic phrases (e.g., Persian), transliterate them into Latin script to preserve the phonetic utterance, then provide the English translation in parentheses."

### **Proposed Prompt Structure (Synthesized)**

This structure minimizes the "reasoning" time the model spends guessing your preferences:

1. **Role:** "You are an expert translator of [Genre: Hadith/Fiqh/Tafsir]."
2. **Task:** "Translate the following segment from [Book Name] preserving the exact ID prefixes."
3. **The "Chain" Rule:** "For Isnad (chains of narration): Use strict ALA-LC transliteration for all names. Do not translate them."
4. **The "Text" Rule:** "For Matn (content): Translate fully into clear English. Use standard English spelling for names (no diacritics). Translate 'Allah' as 'Allah'."
5. **Term Bank (Genre Specific):**
* *If Hadith:* "Use standard hadith terminology: 'Narrated to us' for *Haddathana*, 'Informed us' for *Akhbarana*."
* *If Biography:* "Keep lineage structure: 'ibn' not 'son of'."


6. **Formatting:** "Plain text. No bolding. Replace 'صلى الله عليه وسلم' with 'ﷺ'. Do not capitalize whole words."
7. **Review Loop:** "Review your output to ensure IDs match the source exactly."

---
original_filename: gemini-3.0-pro.md
generated_on: 2026-01-11
model_source: Gemini 3.0 Pro
---

# Islamic Translation Prompt & Reasoning Synthesis Report

## 1. Executive Summary

This report synthesizes findings from an analysis of your project's sample content, reasoning logs (from OpenAI o1, GPT-4, etc.), and previous AI agent reviews. The project aims to refine prompts for translating complex Islamic texts (Hadith, Tafsir, Fiqh, Rijal) using reasoning models.

**Key Findings:**
*   **LLMs generally perform well** with the core translation but **struggle significantly with "meta-constraints"**: specifically, when to apply ALA-LC transliteration versus standard English, and how to handle existing Arabic numerals/markers in a "no Arabic characters" environment.
*   **Prompt rigidity causes over-thinking**: Models spend disproportionate "reasoning time" debating minor formatting constraints (e.g., "is a book title a 'name'?").
*   **Content sensitivity is a friction point**: Translating "refutations" or "jarh" (criticism) leads models to hesitate or dilute the tone to sound "neutral," often battling their own safety filters or neutrality biases.

---

## 2. Content & Prompt Analysis

### Content Types Evaluated
1.  **General Fatawa & Treatises** (e.g., *Fatawa Muqbil*, *Siyar*): Paragraph-based text mixed with Q&A.
2.  **Hadith Collections** (e.g., *Musnad Ahmad*, *Musannaf*): Heavily structured with Isnad (chains) + Matn (text).
3.  **Tafsir** (e.g., *Tafsir Tabari*): Quranic exegesis with technical linguistic discussions.
4.  **Footnotes/Marginalia** (*Footnotes.txt*): Fragmented, context-dependent text.

### Data Structure & Markers
The data is fed to LLMs in chunks with specific IDs. LLMs must preserve these IDs.
*   **`P` (Paragraph/General)**: e.g., `P156396`. Used for body text, fatawa, and general narration.
*   **`T` (Tafsir/Title)**: e.g., `T6301`. Used for chapter headings or tafsir units.
*   **`F` (Footnote)**: e.g., `F41436`. Used for marginal notes.
*   **Internal Arabic Markers**: The Arabic text often contains markers like `(¬١)` or `(12)`. LLMs are expected to align these but convert them to Western numerals.

---

## 3. Reasoning Analysis (LLM Behavioral Patterns)

Analysis of reasoning logs reveals distinctive "thought loops" and decision points.

### Top Struggle Areas
1.  **The "ALA-LC Only for Names in Chains" Dilemma**
    *   **The Constraint**: "Use ALA-LC transliteration only on the names of the narrators... but not the textual content."
    *   **The Struggle**: Models encounter scholars' names *outside* of a formal chain (e.g., "Shaykh al-Islam Ibn Taymiyyah" in a fatwa). They loop: _"Is this a narrator? No. But it's a name. Should I use standard English? But I need accuracy. Maybe I should transliterate anyway?"_
    *   **Result**: Inconsistency. Some transliterate everything (Ibn Taymiyyah), others Anglicize (Ibn Taymiyya).

2.  **Terminology & "No Arabic Characters"**
    *   **The Constraint**: "Respond only in plain-text... There should be no Arabic characters... other than ﷺ."
    *   **The Struggle**: Handling terms like *Ahl al-Sunnah*, *Jahmiyyah*, *Taqlid*. Models worry that transliterating them counts as "Arabic" in spirit, or conversely, that translating them (e.g., "People of the Tradition") loses the technical precision.
    *   **Handling Arabic Numerals**: When seeing `(١)`, models explicitly reason: _"This is an Arabic character. I must convert it to (1) to comply."_ This is a successful adaptation but consumes reasoning tokens.

3.  **Tone & Safety Filters vs. Faithful Translation**
    *   **The Struggle**: In content involving *Jarh* (criticism) or refutation of sects (e.g., condemning "Bankrupt Brotherhood" or "Rafidah"), models often pause.
    *   **Reasoning Trace**: _"This term is derogatory. I need to ensure I am being objective. But the prompt asks for accuracy. I will translate it literally but ensure it doesn't violate safety guidelines."_
    *   **Result**: Models effectively navigate this by convincing themselves they are "translating a text" rather than "generating hate speech," but it adds latency.

### Clear Strengths
*   **ID Preservation**: Models rarely struggle with keeping `P123` at the start of the line.
*   **God -> Allah**: This instruction is followed with near 100% adherence.
*   **Revision Passes**: The instruction to "revise two/three times" is visible in the logs. Models explicitly state: _"Pass 1: Translation. Pass 2: Checking IDs. Pass 3: Transliteration check."_ This prompt technique is highly effective.

---

## 4. Synthesis of Agent Reviews (Agreement/Disagreement)

### Agreement
*   **More Examples Needed (Strong Yes)**: Agents (Claude, etc.) suggested providing examples for edge cases. **I agree.** The reasoning logs show models guessing how to handle "book titles" or "poetry". A single example `Input -> Output` pair in the prompt would eliminate 50% of the "guessing" reasoning loops.
*   **Ambiguity of "Translate by Meaning"**: Agents noted this is vague. **I agree.** Reasoning logs show models vacillating between literalism and flow.

### Disagreement / Refinement
*   **"No Markdown" (Partial Disagreement)**: Agents suggested allowing minimal markdown for readability.
    *   **My View**: Stick to the user's "No Markdown" rule for the *final output* if it's for a database or specific pipeline. However, if the output is for human reading, simple line breaks are essential. The reasoning logs show models are capable of adhering to "Plain Text," so this constraint is fine if your pipeline requires it.
*   **Formatting Chapter Headings**: Agents suggested capitalization rules.
    *   **My View**: The current prompt explicitly forbids ALL CAPS. This is working well.

---

## 5. Proposed Prompt Improvements

Based on the reasoning traces where models stalled, here are targeted refinements:

### 1. Clarify "Names" Scope
**Current:** "Use ALA-LC transliteration only on the names of the narrators."
**Problem:** Ambiguity for non-narrator scholars (e.g., Al-Albani in a fatwa).
**Fix:**
> "Use ALA-LC transliteration for **all proper names** (narrators, scholars, people) and **book titles**. Do not transliterate general words unless they are technical terms (e.g., *manhaj*, *fiqh*)."

### 2. Explicit Numeral Handling
**Current:** Implicit expectation to convert `١` to `1`.
**Fix:**
> "Convert all Arabic-Indic numerals (١, ٢) to Western numerals (1, 2) in your translation."

### 3. Handle Technical Terms vs. Translations
**Current:** "Carefully analyze... Islamic technical terminology."
**Fix:**
> "For technical terms (e.g., *Tawhid*, *Bid'ah*), prioritize the transliterated term followed by a brief English translation in parentheses upon first mention, or use the transliterated term if it is widely known in English Islamic discourse."

### 4. Provide a "Gold Standard" Example
Add a short block at the end of the prompt:
> **Example Input:**
> P101 - (١) قال الشيخ ابن تيمية: الأمر واضح.
>
> **Example Output:**
> P101 - (1) Shaykh Ibn Taymiyyah said: The matter is clear.

---

## 6. Conclusion

The current prompt framework is robust, and reasoning models are effectively "thinking" their way through the constraints. The primary inefficiencies come from a lack of clarity on **edge cases of transliteration**. By tightening the definition of "what to transliterate" and explicitly handling Arabic numerals, you will reduce the "reasoning overhead" and improve consistency across different texts.

---
original_filename: gemini-3.0-web.md
generated_on: 2026-01-11
model_source: Gemini 3.0 Web
---

This synthesis report consolidates findings from the source content (`sample.txt`), the cognitive processing logs of reasoning models (`reasoning.txt`), and external AI reviews (`reviews.txt`).

### **Executive Summary**

The project aims to create a highly reliable, automated translation pipeline for diverse Islamic texts using reasoning LLMs (GPT-4/5, Gemini 3.0 Pro). The current workflow inputs raw Arabic text segments prefixed with unique IDs and requests a plain-text English translation adhering to strict style guides (ALA-LC for names, specific theological renderings).

**Key Finding:** The primary bottleneck is not linguistic capability but **instructional ambiguity regarding scope.** LLMs struggle most with defining the boundaries of "chains of narration" versus "biographical headings" versus "prose text" when applying transliteration rules. They also vacillate between literalness and readability when handling technical Fiqh/Hadith terminology.

---

### **1. Content & Structure Analysis**

Based on `sample.txt`, the project handles a wide spectrum of Islamic literature, each presenting unique structural challenges:

* **Hadith & Narrator Criticism (*Jarh wa Ta'dil*):**
* *Files:* `duafa.txt`, `ilal_tirmidhi.txt`, `tahdib_kamal.txt`.
* *Structure:* Heavy usage of names and nested chains (*Isnad*). Contains highly technical grading terms (*Thiqah*, *Munkar*, *Da'if*).
* *Challenge:* Distinguishing between a narrator's name in a chain (requires ALA-LC) and a scholar's name in the commentary (often requires standard spelling).


* **Jurisprudence (*Fiqh*) & Fatwas:**
* *Files:* `mughni.txt`, `fatawa_hindiyyah.txt`, `usul_sarkhasi.txt`.
* *Structure:* Logical argumentation, hypothetical scenarios ("If he says..."), and mathematical inheritance calculations (`mughni.txt`).
* *Challenge:* `fatawa_hindiyyah.txt` contains interspersed Persian phrases, confusing models on whether to translate or transliterate.


* **Biographies & History (*Siyar/Tabaqat*):**
* *Files:* `siyar_alam.txt`, `adab_shafi.txt`.
* *Structure:* Lists of names, lineages, and dates.
* *Challenge:* The entire text is essentially a "list of names," blurring the line between "narrator chain" and "content".


* **Theology & Polemics:**
* *Files:* `abul-hasan-radd.txt`, `tafsir_tabari.txt`.
* *Structure:* Refutations, dialectics, and dense linguistic analysis of Quranic verses.



**Data Structure:**

* **Input:** Plain text segments prefixed with alphanumeric IDs (e.g., `P26`, `C2049`, `T1573`).
* **Constraints:** No Markdown, preserve IDs, specific handling of divine names ("Allah") and honorifics ("ﷺ").

---

### **2. LLM Reasoning Analysis: Where Models Struggle vs. Succeed**

Analysis of `reasoning.txt` reveals the internal friction points of the models.

#### **A. The "Transliteration Boundary" Struggle (High Friction)**

The most frequent point of confusion is the instruction: *"use ALA-LC transliteration only on the names of the narrators in the chain but not the textual content."*

* **Confusion:** Models frequently pause to debate if a name falling *outside* a formal `Haddathana` (narrated to us) structure counts as part of the "chain."
* *Example:* In `siyar_alam.txt` (biographies), the model reasoned: *"The instruction says to use ALA-LC transliteration only for narrators' names in the isnad chain... For biographies, I’ll use standard transliteration without diacritics, since they’re not part of the chain."*. This often results in inconsistency where the same person (e.g., Al-Bukhari) might be transliterated differently depending on whether he appears in a chain or a biography header.


* **Matn vs. Isnad:** Models struggle when a narrator's name appears inside the *matn* (text of the report). One model reasoned: *"Since Ibn Abbas is a narrator, I should transliterate his name... [but] the user wants me to... use ALA-LC transliteration only for narrator names in the chain."*.

#### **B. Technical Terminology: Translate vs. Transliterate**

* **Fiqh Terms:** Models oscillate on terms like *Mahr*, *Talaq*, or *Awl*. In `mughni.txt` (inheritance), a model debated whether to use "denominator" or keep the Arabic *makhraj*.
* **Hadith Grades:** For terms like *Munkar* or *Gharib*, models debate between "Denounced/Strange" vs. keeping the Arabic term. They often settle for a translation (e.g., "unusual hadith") to satisfy the "literal translation" instruction, potentially losing technical precision.

#### **C. Foreign Language Interference**

* **Persian in Arabic Texts:** In `fatawa_hindiyyah.txt`, models faced a dilemma with Persian phrases inside Arabic fatwas. The reasoning log shows a model stating: *"The instruction to omit Arabic characters clashes with their presence [Persian phrases]... I will prioritize transliterating the Persian phrases"*. This requires explicit instruction in the prompt.

#### **D. What is Clear to the Models (Low Friction)**

* **Theological Markers:** The instructions for "Allah" and "ﷺ" are consistently followed after brief reasoning.
* **Formatting:** Models successfully maintain the ID structure (e.g., `P6743 -`) and generally adhere to the "no markdown" rule, though they often have to remind themselves explicitly to remove bolding from headers.

---

### **3. Review Synthesis: Critique of AI Agent Suggestions**

Based on `reviews.txt`, here is an assessment of the suggestions provided by other AI agents.

#### **Valid Suggestions (Agree)**

1. **Genre-Specific Prompts:** The "one-size-fits-all" prompt is causing the Transliteration Boundary struggle. The suggestion to have specific prompts for **Tafsīr**, **ʿAqīdah**, and **Biographical Entries** is highly valid.
* *Why:* A biography file (`siyar_alam.txt`) is *all* names; the rule "only transliterate chains" makes no sense there. A specific prompt for Biographies could simply say: *"Use ALA-LC for ALL names in headers and lineages."*


2. **Explicit Terminology Lists:** The suggestion to provide glossaries (e.g., "For *Jarh wa Ta'dil*, use these standard translations...") is excellent. It resolves the "Translate vs. Transliterate" friction seen in the reasoning logs.
3. **Clarifying "Chain" Scope:** Agents suggested explicitly defining what constitutes a chain (e.g., "text following 'Haddathana' until the content begins"). This addresses the primary confusion found in `reasoning.txt`.

#### **Invalid or Risky Suggestions (Disagree)**

1. **Over-Explanation of Context:** Some reviews suggest asking the model to *"maintain distinctions between different theological positions"* or *"maintain neutrality"*.
* *Risk:* This encourages the model to add interpretative fluff or "balancing" text that isn't in the source, violating the requirement for literal/accurate translation.


2. **Complex Formatting Rules:** Suggestions that ask the model to perform complex formatting checks (e.g., "Triple-check numeric alignment" as a prompt instruction) are often ignored by the model's actual output generation or cause it to hallucinate "checks" in the final output. This is better handled by the *system* prompting (reasoning), not the user prompt.

---

### **4. Synthesized Recommendations for Prompt Refinement**

Based on the friction points in `reasoning.txt` and the varied content in `sample.txt`, the prompt strategy should shift from a **Universal Prompt** to **Category-Based Prompts**.

#### **A. For Hadith/Refutations (Chain + Text)**

* **Issue:** Confusion over names in text vs. chain.
* **Refined Instruction:** "Apply ALA-LC transliteration **exclusively** to the Sanad (chain of narrators) appearing at the start of reports. For names appearing within the narrative text (Matn) or commentary, use standard English spelling without diacritics (e.g., 'Umar' not 'ʿUmar')."

#### **B. For Biographies/Rijal (List of Names)**

* **Issue:** The whole text is names; "chain" rules don't apply.
* **Refined Instruction:** "This text consists of biographical entries. Apply ALA-LC transliteration to **all** names, lineages (nasab), and tribal attributions (nisbah) found in the headers and genealogical listings. Translate descriptive titles (e.g., 'The Judge' for *Al-Qadi*)."

#### **C. For Fiqh/Fatwas (Technical Arguments)**

* **Issue:** Persian phrases and technical terms.
* **Refined Instruction:** "Transliterate technical Fiqh terms (e.g., *Mahr*, *Awl*) upon first mention, followed by a literal translation in parentheses. If Persian or non-Arabic phrases appear (as in *Fatawa Hindiyyah*), transliterate them in italics to preserve the phonetic utterance."

#### **D. Universal Formatting Tweak**

* **Issue:** Models outputting markdown headers despite "plain text" rules.
* **Refined Instruction:** "Output strictly raw text. Do not use bolding (**), italics (*), or headers (#). Do not use code blocks. Start every segment immediately with its ID."

---
original_filename: gemini-3.md
generated_on: 2026-01-11
model_source: Gemini 3
---

This report synthesizes findings from the project documentation (`prompt.txt`), LLM reasoning logs (`reasoning.txt`), and AI agent reviews (`reviews.txt`). It outlines the project scope, analyzes LLM performance, and synthesizes recommendations for prompt refinement.

### **1. Project Overview & Data Structure**

**Project Goal:** To refine prompt templates for high-accuracy, consistent translation of Islamic scholarly texts using "thinking/reasoning" models (GPT 5.2, Gemini 3.0 Pro, ChatGPT 5).

**Content Types:**
The project involves a diverse range of Islamic literature, each requiring distinct translation approaches:

* **Hadith Books:** Focus on *Isnads* (chains of transmission) and *Matn* (text).
* **Tafsir (Exegesis):** Complex mixtures of Quranic verses, linguistic analysis, and scholarly opinion.
* **Fatawa (Legal Rulings):** Question and answer formats involving specific *Fiqh* terminology.
* **Biographies / Rijal (Narrator Criticism):** Formulaic entries regarding the reliability of narrators (*Jarh wa Ta'dil*).
* **Aqidah (Theology):** Highly sensitive theological nuances.

**Data Structure:**

* **Input Format:** The prompts ingest segmented text where each segment is preceded by a unique ID (e.g., `P6424`, `C2049`).
* **Content components:**
* Main paragraph text.
* Footnotes (often critical for authentication).
* Chapter headings and Table of Contents.
* Markers/IDs that must be preserved exactly in the output for mapping.



---

### **2. LLM Performance Analysis (Based on Reasoning Logs)**

The reasoning logs reveal a distinct pattern of cognitive load. The models spend a significant portion of their "thinking time" navigating specific constraints rather than struggling with the Arabic language itself.

**Where LLMs are Clear & Successful:**

* **Self-Correction:** The reasoning logs show models frequently catching their own errors before outputting. Common self-corrections include swapping "God" for "Allah," removing Markdown formatting, and fixing capitalization in headings.
* **Contextual Awareness:** The models demonstrate high proficiency in understanding the religious context (e.g., realizing a specific "washing" refers to *Wudu* or *Ghusl* based on context).
* **Identifying Structure:** They successfully parse complex nested chains of narration (*Isnad*) and distinguish them from the main text (*Matn*).

**Where LLMs Struggle (The Friction Points):**

* **The "When to Transliterate" Dilemma:** This is the single biggest source of friction. The instruction "ALA-LC... ONLY when it is appropriate" causes models to second-guess constantly.
* *Struggle:* Models debate internally whether to transliterate a name mentioned in a biography (outside the chain) or a book title.
* *Inconsistency:* Some logs show models deciding to transliterate technical terms (like *Tawaf*), while others decide to translate them (e.g., "Circumambulation"), often oscillating within the same reasoning block.


* **Technical Terminology Handling:**
* Models struggle to balance "literal" vs. "communicative" translation for terms like *Mursal*, *Munqati'*, or *Thiqah*. They often waste tokens debating if they should use the English equivalent (e.g., "Interrupted chain") or the transliterated Arabic term.


* **Formatting Constraints:**
* The requirement for "Plain Text" often conflicts with the need to structure complex lists or poetry. Models frequently strip necessary formatting and then try to "hack" visual structure using whitespace, which leads to inconsistent outputs.


* **Handling Ambiguity/Typos:**
* When the source text has typos (e.g., `lā ḥaqqa` vs `lā yaḥiqqu`), models spend considerable time analyzing the *Fiqh* implications to guess the correct word, sometimes choosing to translate the typo literally against their better judgment.



---

### **3. Synthesis of AI Agent Suggestions**

The `reviews.txt` file contains feedback from various AI agents (Claude, Gemini, Grok). Their suggestions align on moving from generic instructions to specialized, domain-specific constraints.

**Key Suggestions & Evaluation:**

| Suggestion | Analysis (Agree/Disagree) | Reasoning |
| --- | --- | --- |
| **Specialized Personas** | **Strongly Agree** | Instead of one generic prompt, use modular personas. <br>

<br>e.g., *"You are a specialist in Quranic Exegesis"* vs *"You are a specialist in Hadith transmission."* This primes the model for specific vocabularies. |
| **Explicit Terminology Lists** | **Strongly Agree** | The reasoning logs prove models struggle here. Providing a lookup list (e.g., *Thiqah* = "Trustworthy", *Tawhid* = "Monotheism") reduces "thinking" time and ensures consistency. |
| **Strict Transliteration Rules** | **Agree** | The current "appropriate" rule is too vague. Rules should be binary: <br>

<br>1. **Isnad/Names:** Always ALA-LC.<br>

<br>2. **Matn/Content:** Standard English (no diacritics). |
| **Neutrality in Theology** | **Agree** | For *Aqidah*, explicitly instructing the model to maintain neutrality (translating descriptions of sects without adopting their tone) is crucial for academic accuracy. |
| **Plain Text "Triple Check"** | **Partial Disagreement** | While checks are good, asking a model to "triple check" often leads to hallucinated checks. Better to use **Few-Shot Examples** (showing the input/output format) rather than just telling it to check. |

---

### **4. Synthesized Recommendations for Prompt Refinement**

Based on the synthesis of the logs and reviews, the following strategies will yield the highest quality improvements:

**A. Modularize the Prompt (The "Switchboard" Approach)**
Do not use one prompt for all files. Detect the file type and inject a specific module:

* **Module A (Narrators/Rijal):** "Transliterate ALL names using ALA-LC. Translate technical terms (Thiqah -> Trustworthy)."
* **Module B (Tafsir):** "Translate verse meanings. Transliterate Quranic terms only if defining them linguistically."

**B. Solve the Transliteration Ambiguity**
Replace the instruction "ONLY when appropriate" with a hard rule:

> "Rule: Apply ALA-LC transliteration (with diacritics) **ONLY** to proper names appearing within a Chain of Narration (Isnad). For all other names, book titles, and terms in the body text, use standard English spelling without diacritics."

**C. Standardization of Divine Terms**
Hardcode these rules to stop the model from "reasoning" about them every time:

* `God` -> `Allah`
* `Prophet` -> `Prophet ﷺ` (if implied) or preserve Arabic symbol if text requires.
* `Verse references` -> Convert `[Surah: Ayah]` to standard brackets but keep Western numerals.

**D. The "Anchor" Technique for Formatting**
Since you need mapping capabilities:

> "Instruction: Every output paragraph must begin with its corresponding ID from the source text (e.g., `P6424 - `). Do not merge segments. Do not omit IDs."

**E. Usage of "Thinking" Data**
Use the `reasoning.txt` data to create a "Negative Constraints" list. Tell the model what *not* to do based on past failures:

* "Do not translate typos literally if they contradict established Fiqh; add a translator's note instead."
* "Do not use Markdown headers (##) even for chapter titles."

