# AquaTrace EDU — Virtual Water Calculator

**How much hidden water did you eat and drink yesterday? Guess first — then check.**

A bilingual (English / 日本語) critical-thinking lab that estimates the
virtual water — the supply-chain water — behind a day of food and drink, and
confronts the student's first guess with the result.

**▶ Try it live:** https://lazincip.github.io/virtual-water-calculator/
No sign-up, no download — it runs in the browser, on phones, tablets, and PCs.

![AquaTrace EDU — Virtual Water Calculator](screenshot.png)

## The three steps

1. **Make a guess (hypothesis).** Before seeing any numbers, record your
   intuitive guess for the virtual water in everything you ate and drank
   yesterday.
2. **What did you actually eat and drink?** Build yesterday's menu from 81
   foods and drinks. The water values stay hidden during this step, so they
   cannot change your first guess.
3. **Check your results.** Your guess vs. the estimated footprint, the ratio
   between them, a scale comparison (Japan's direct household tap water; the
   Japanese daily dietary virtual-water average), category shares, a
   per-item breakdown — and a short reflection on why your mental model
   differed from reality.

Every item shows its method tag — **WFN** (Water Footprint Network),
**MoE** (Ministry of the Environment, Japan), **RECIPE** (composite dish
breakdown), or **EST** (estimate, flagged as an estimate). See
[METHODS.md](METHODS.md) for the full 81-item table, the literature behind
the values, and the limitations, stated plainly.

## Why this tool exists

Most water calculators ask for grams and return a number. Japan's Ministry
of the Environment calculator (82 items, gram-input form) and the Water
Footprint Network's personal calculator both do that well. Neither is built
as a learning sequence. This one is: **hypothesis → blind inventory →
assessment and reflection**, bilingual, with every value method-tagged, and
linked to a textbook unit — so the surprise a student feels at Step 3
becomes a discussable, researchable event (SDG 6: clean water and
sanitation), not just a number on a screen.

It is the hands-on companion to **Unit 6, "Water and the Future" (pp. 51–58)**
of *Balanced English II — Academic English* (SielpA Books), the Yamagata
University English-program textbook. The unit's eight pages stay the same;
this is the one extra tool.

## Authors

- **Lazaro M. Echenique-Diaz**
- **Jason Peppard**
- **Bryan Jennings**

Institute of Arts and Sciences, Yamagata University （山形大学 基盤教育院）

## How to cite

Please cite this software using the metadata in [CITATION.cff](CITATION.cff)
(GitHub's "Cite this repository" button uses it directly).

> Echenique-Diaz, L. M., Peppard, J., & Jennings, B. (2026). *AquaTrace EDU —
> Virtual Water Calculator* (Version 1.0.0) [Software]. Institute of Arts
> and Sciences, Yamagata University. https://doi.org/10.5281/zenodo.25263854

The concept DOI, which always resolves to the latest version, is
[10.5281/zenodo.25263853](https://doi.org/10.5281/zenodo.25263853).
> https://lazincip.github.io/virtual-water-calculator/

## Data and privacy

At Step 3, a student may tap **"Send my result to the class sheet
(anonymous)"**. One anonymous row is sent — guess, total, ratio, top items,
reflection, Gapminder-quiz answer, language. No name, email, or student ID
is collected, and nothing is sent without the student's explicit tap. The
rows support research on students' water use and SDG 6 knowledge.

Teachers who fork or self-host this tool: replace `SHEET_ENDPOINT` in
`index.html` with your own receiver, or set it to `""` to disable sending
entirely, so your students' rows go to your sheet — not ours.

## 日本語

昨日食べた食事や飲み物の背後に隠れた「仮想水（バーチャルウォーター）」を推計する、
英語・日本語対応のクリティカルシンキング教材です。まず直感で予想し（仮説）、
数値を見ずに昨日の飲食を記録し（ブラインド・インベントリ）、最後に予想と結果の
ギャップを考察します。全81項目に算定方法（WFN／環境省／RECIPE／推定）が表示され、
推定値は推定として明示されます。山形大学の英語教科書『Balanced English II』
Unit 6 "Water and the Future"（pp. 51–58）の補助教材として開発されました。

**ライブ版:** https://lazincip.github.io/virtual-water-calculator/
（登録・ダウンロード不要。スマートフォン、タブレット、PCのブラウザで動作します。）

## Acknowledgments

Developed with the *Balanced English* textbook team — Douglas Gloag, Lan Wu,
and Eamon Watters — whose unit design this tool serves.

## License

Apache License 2.0 — see [LICENSE](LICENSE). Teachers everywhere: use it,
fork it, translate it. A citation is appreciated.
