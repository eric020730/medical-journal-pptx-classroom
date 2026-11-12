# Speaker Notes: English Medical Keywords with Natural Chinese Narration

The default deliverable is a script the presenter can read aloud directly in a
Taiwanese medical-teaching or journal-club setting: **English medical keywords
connected by natural Traditional Chinese narration**. Apply this default across
Journal Reading topics unless the user requests a different language style.
Preserve clinical accuracy while making each sentence easy to say and understand
on first hearing.

## Medical terminology and Chinese/English transitions

- Prefer the specialty's established English terms for diseases, imaging
  findings, relevant anatomy, techniques/sequences, and clinical or statistical
  concepts. Match the terms on the English slides. For chest CT, examples include
  `GGO`, `reticulation`, `traction bronchiectasis`, `honeycombing`,
  `centrilobular nodules`, and `subpleural sparing`; choose the current article's
  terms rather than imposing this vocabulary on every specialty.
- Introduce an unfamiliar abbreviation with its full English term at the first
  meaningful use. Add a short Chinese explanation once when the audience needs
  it, then continue with the same English term or established abbreviation.
  Familiar clinical English can be used directly. Do not revert to Chinese names
  by default or repeatedly read both languages as a glossary.
- Keep the sentence structure, explanatory verbs, causal links, qualifications,
  and transitions naturally Chinese. English terminology should make the talk
  sound like a physician explaining the paper, not create fragmented English
  phrases or English word order inside Chinese. Ordinary phrases such as
  「這篇的優點」「不過」「接著比較」 need no forced English replacement.
- Emphasize important English terms in **bold** when first introduced, with
  selective later emphasis where useful. Professional tone comes from precise
  terminology and clear reasoning; do not add unsupported terminology or findings
  merely to increase the amount of English.

## Voice and sentence construction

- Use natural Taiwanese Traditional Chinese with the professional tone of a
  physician explaining the article to colleagues or trainees. Avoid both literal
  English syntax and forced casualness.
- Write complete sentences. Give each sentence one main idea; split it when a
  second qualification, comparison, or calculation makes it hard to say.
- Name the subject and comparison clearly. Replace vague references such as
  「這個方向」「這種層次」 with the actual disease, finding, group, or denominator.
- Prefer concrete Chinese verbs and familiar connecting language. Keep key
  clinical/statistical terms in English, explaining an unfamiliar concept briefly
  before relying on shorthand.
- Connect observations to their meaning with ordinary language such as
  「因為」「所以」「不過」「接著看」 when needed. Vary openings and endings; do not
  add a stock transition to every page.
- Explain the reason behind a result or caution. Do not merely translate or
  recite the English slide body.
- Preserve numbers, denominators, uncertainty, and limits. Distinguish article
  findings, cited literature, educational synthesis, and hypothetical examples
  in speakable language. Do not add medical claims to make a sentence smoother.

## Scannable formatting without fragmented speech

1. Use a short speaking paragraph or a bullet-separated chunk for each thought.
   Both should contain complete connected sentences. Scanning must not come at
   the cost of spoken continuity; there is no two-second rule.
2. Put a lead emoji in the first 96 characters as a navigation cue, not spoken
   text. Content slides end with a natural takeaway led by ✅, 💡, or ⚠ in
   the latter half of the note. Fit its wording to the individual page.
3. Figure/table notes open with a bracketed source header, for example
   「【圖片說明 — Figure 4】📌」。 Describe every visible labeled panel in order
   using 「【A 圖】」「【B 圖】」 or the actual visible labels. After the marker,
   write sentences the presenter can say while pointing to that panel.
4. For tables, identify the comparison, explain the few values that matter, and
   state their implication. Do not read every cell or recite the entire title.
5. Keep each page specific. Repeated generic introductions, identical endings,
   copied note templates, or phrase padding do not satisfy the requirement.

## Separate speaking content from production records

Keep crop coordinates, original/replacement label handling, source hashes,
recomposition geometry, build/QA status, and similar bookkeeping in run
manifests or QA reports. Do not fill narration with how the presentation was
produced. Genuine clinical evidence limits and the identification of a
hypothetical teaching case still belong in the talk. Keep source locators in
separate reference metadata when they do not need to be read aloud.

## Examples of the intended change

| Before | Preferred speaking style |
| --- | --- |
| 軸位電腦斷層可見雙側磨玻璃陰影和片狀實變。 | Axial CT 可見 bilateral GGO 和 patchy consolidation。接著看它們的 distribution。 |
| 先看主要型態和分布，再與先前影像比較。 | 先看 dominant pattern 和 distribution，再和 prior CT 比較。 |
| 較 thick-walled 的 cystic spaces。 | 這些 cystic spaces 的 wall 比較厚，還要一起看它們的排列和周圍變化。 |
| 這篇的 strength，是有很多 CT 和 pathology correlation。 | 這篇的優點，是提供很多 radiologic-pathologic correlation，讓我們理解影像背後的原因。 |
| 先看主要終點、效果大小與信賴區間。 | 先看 primary endpoint，再比較 effect size 和 confidence interval，最後討論臨床意義。 |
| 各病因的確認強度可能不同。 | 不同疾病用來確診的方法並不完全一樣。有些有病理結果，有些則是綜合病歷和追蹤影像來判斷。 |

These examples illustrate register and Chinese/English transitions, not universal
phrase replacements or article facts. Apply the same style to other specialties
using their own vocabulary. Use the current article's actual diagnostic methods
and findings; do not copy example findings into an unrelated deck.

A figure note can remain easy to scan and directly speakable:

```text
【圖片說明 — Figure N】📌 我們先看左邊的影像。

【A 圖】……。這裡要注意的是……。

【B 圖】接著看另一個切面。……，所以……。

💡 把兩張圖放在一起看，這個病例最值得記住的是……。
```

## Mandatory page-by-page oral review

- Read every note in slide order at a speaking cadence, including title,
  outline, dividers, figures, tables, references, and closing. A careful silent
  review is acceptable; identify it accurately. Do not claim audible/TTS review
  unless performed.
- Check whether a presenter can say each sentence without restructuring it,
  whether a listener can identify its subject and point immediately, and whether
  transitions make sense across neighboring slides. Revise awkward phrases.
- Check that key medical terms remain in English consistently, abbreviations
  are introduced where needed, and switches between Chinese and English are easy
  to say. Remove repeated bilingual glosses and repair unnatural mixed-language
  modifiers while retaining natural Chinese explanatory sentences.
- Recheck medical meaning, values, denominators, and caution strength after
  simplifying. Keep limitations and avoid implying an unestablished diagnosis.
- Check every visible panel description against its figure and preserve all
  required labels. Do not invent a finding, measurement, panel, or clinical case.
- Save the actual result as `oral-review.json` in the run directory: canonical
  spec SHA-256, reviewer, actual review method, every reviewed page number,
  concrete revised examples, and unresolved issues. Substantive changes require
  another read-through of affected text in context.
- Automatic QA checks presence, Traditional Chinese, repetition, markers, and
  panel coverage. It does not certify terminology choice or Chinese/English
  speaking fluency. Do not deliver while awkward narration remains unresolved.
