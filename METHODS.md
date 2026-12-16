# Methods — AquaTrace EDU Virtual Water Calculator

This document records where the calculator's 81 food and drink values come
from, how each value was derived, and what the values can and cannot claim.
Every item in the app carries a visible method tag; this file is the public
record behind those tags.

## The learning design the values serve

The calculator is built as a critical-thinking exercise in three steps:

1. **Hypothesis** — before seeing any numbers, the student guesses the total
   virtual water behind everything they ate and drank yesterday.
2. **Blind inventory** — the student records yesterday's food and drinks from
   an 81-item menu. The water values are hidden during this step, so the
   numbers cannot anchor or revise the first guess.
3. **Assessment and reflection** — the app reveals the estimated total, the
   guess-vs-result ratio, a scale comparison (direct household tap water in
   Japan; the Japanese daily dietary virtual-water average), the category
   share, and a per-item breakdown. The student writes a short reflection on
   why their mental model differed from the result.

The values are therefore teaching-grade estimates: accurate enough that the
surprise is real, labelled honestly where they are estimates rather than
measurements.

## Method tags

| Tag | Meaning | Items |
|---|---|---:|
| **WFN** | Water Footprint Network coefficients — values taken from the published global water-footprint studies of Mekonnen & Hoekstra (see Literature). | 25 |
| **RECIPE** | Composite dish recipe breakdown — the dish is decomposed into its main ingredients, each ingredient's virtual water is taken from the WFN coefficients or the sources below, and the parts are summed for a typical serving. | 40 |
| **MoE** | Ministry of the Environment, Japan (環境省) Virtual Water data — values taken from the Ministry's virtual-water database (natto, tofu, soy milk). | 3 |
| **EST** | Estimate — no directly published coefficient was available, so the value is an informed estimate (aquaculture / feed / processing for the flagged seafood items; beverage estimates for four drinks). Estimates are flagged in the app (EST ⚑) and are never presented as measured values. | 13 |

Total: 81 items (WFN 25 + RECIPE 40 + MoE 3 + EST 13).

Values are **liters of virtual water per serving as listed** (e.g. one bowl,
one piece, one cup). Virtual water here means the water consumed along the
supply chain to produce the item — predominantly the water used to grow feed
and ingredients — following the water-footprint accounting of Hoekstra et
al. (2011).

## Item table

### Staples & Dishes

| Item | 項目 | Serving | Virtual water (L) | Method |
|---|---|---|---:|---|
| White rice | 白米 (ご飯) | 1 bowl (150g) | 375 | WFN |
| Onigiri (Rice ball) | おにぎり | 1 pc | 260 | RECIPE |
| Shokupan (Toast bread) | 食パン | 1 slice | 110 | WFN |
| Curry rice | カレーライス | 1 plate | 880 | RECIPE |
| Gyudon (Beef bowl) | 牛丼 | 1 bowl | 1740 | RECIPE |
| Katsudon (Pork cutlet bowl) | カツ丼 | 1 bowl | 1275 | RECIPE |
| Oyakodon (Chicken & egg bowl) | 親子丼 | 1 bowl | 1010 | RECIPE |
| Ramen / Cup Noodle | ラーメン・カップ麺 | 1 bowl | 540 | RECIPE |
| Udon | うどん | 1 bowl | 240 | RECIPE |
| Soba | そば | 1 bowl | 180 | RECIPE |
| Yakisoba | 焼きそば | 1 plate | 455 | RECIPE |
| Sushi | 寿司 | 6 pcs | 510 | RECIPE |
| Konbini Bento | コンビニ弁当 | 1 box | 810 | RECIPE |
| Konbini Sandwich | サンドイッチ | 1 pack | 430 | RECIPE |
| Korokke (Croquette) | コロッケ | 1 pc | 220 | RECIPE |
| French fries | フライドポテト | 1 pack | 110 | RECIPE |
| Pizza | ピザ | 1 slice | 240 | RECIPE |
| Pasta | パスタ | 1 plate | 410 | RECIPE |
| Imoni (Yamagata taro & beef soup) | 山形芋煮 (牛肉) | 1 bowl | 500 | RECIPE |
| Hayashi Rice | ハヤシライス | 1 plate | 850 | RECIPE |
| Omurice | オムライス | 1 plate | 900 | RECIPE |

### Meat, Egg, Soy

| Item | 項目 | Serving | Virtual water (L) | Method |
|---|---|---|---:|---|
| Karaage (Fried chicken) | 鶏の唐揚げ | 1 serving | 500 | RECIPE |
| Tonkatsu (Pork cutlet) | とんかつ | 1 pc | 700 | RECIPE |
| Pork Shogayaki | 豚の生姜焼き | 1 serving | 610 | RECIPE |
| Yakitori | 焼き鳥 | 2 skewers | 345 | RECIPE |
| Hamburg Steak | ハンバーグ | 1 pc | 1170 | RECIPE |
| Nikujaga | 肉じゃが | 1 bowl | 800 | RECIPE |
| Yakiniku (BBQ beef) | 焼肉 (牛肉) | 1 serving | 1860 | RECIPE |
| Tamagoyaki | 卵焼き | 1 pc | 340 | RECIPE |
| Egg (Boiled / Raw) | 卵 (生卵・ゆで卵) | 1 pc | 165 | WFN |
| Natto (Fermented soybeans) | 納豆 | 1 pack | 100 | MoE |
| Tofu (Hiyayakko) | 豆腐 (冷奴) | 1/2 block | 150 | MoE |
| Miso soup | 味噌汁 | 1 bowl | 70 | RECIPE |

### Seafood ⚑

| Item | 項目 | Serving | Virtual water (L) | Method |
|---|---|---|---:|---|
| Grilled Salmon (Shioyaki) | 焼き鮭 | 1 fillet | 240 | EST ⚑ |
| Saba-miso-ni (Simmered mackerel) | サバの味噌煮 | 1 fillet | 140 | EST ⚑ |
| Grilled Saba (Mackerel) | サバの塩焼き | 1 fillet | 90 | EST ⚑ |
| Aji (Horse mackerel) | アジフライ・塩焼き | 1 pc | 80 | EST ⚑ |
| Iwashi (Sardine) | イワシ | 1 pc | 60 | EST ⚑ |
| Tuna sashimi | マグロ刺身 | 5 slices | 60 | EST ⚑ |
| Ebi tempura | エビ天ぷら | 2 pcs | 160 | EST ⚑ |
| Unagi (Farmed eel) | うなぎ蒲焼 | 1 fillet | 400 | EST ⚑ |
| Nori (Seaweed) | 焼き海苔 | 1 sheet | 1 | EST ⚑ |

### Vegetable Sides

| Item | 項目 | Serving | Virtual water (L) | Method |
|---|---|---|---:|---|
| Mixed Konbini Salad | ミックスサラダ | 1 bowl/pack | 70 | WFN |
| Yasai Itame (Veg stir-fry) | 野菜炒め | 1 serving | 205 | RECIPE |
| Kimchi | キムチ | 1 small plate | 20 | WFN |
| Potato salad | ポテトサラダ | 1 serving | 135 | RECIPE |
| Ohitashi (Spinach) | ほうれん草のお浸し | 1 portion | 40 | WFN |
| Tsukemono (Pickles) | 漬物 | 1 portion | 30 | WFN |

### Fruit

| Item | 項目 | Serving | Virtual water (L) | Method |
|---|---|---|---:|---|
| Banana | バナナ | 1 pc | 95 | WFN |
| Apple | りんご | 1 pc | 200 | WFN |
| Mikan (Mandarin) | みかん | 2 pcs | 55 | WFN |
| La France (Yamagata pear) | 山形ラ・フランス | 1 pc | 180 | WFN |
| Strawberry | いちご | 5 pcs | 60 | WFN |
| Persimmon (Kaki) | 柿 | 1 pc | 160 | WFN |
| Watermelon | スイカ | 1 slice | 45 | WFN |
| Grapes | ぶどう | 1 bunch | 120 | WFN |

### Sweets & Snacks

| Item | 項目 | Serving | Virtual water (L) | Method |
|---|---|---|---:|---|
| Chocolate bar | 板チョコ | 1 bar (50g) | 850 | WFN |
| Melonpan | メロンパン | 1 pc | 220 | RECIPE |
| Anpan (Sweet bean bun) | あんパン | 1 pc | 170 | RECIPE |
| Cake slice | ショートケーキ | 1 slice | 290 | RECIPE |
| Ice cream | アイスクリーム | 1 cup | 130 | WFN |
| Pudding | プリン | 1 cup | 170 | RECIPE |
| Yogurt | ヨーグルト | 1 cup | 100 | WFN |
| Potato chips | ポテトチップス | 1 bag | 120 | RECIPE |
| Pocky / Chocolate snack | ポッキー・チョコ菓子 | 1 box | 140 | RECIPE |
| Cookies | クッキー | 1 pack | 125 | WFN |
| Mochi (Rice cake) | お餅・大福 | 2 pcs | 170 | RECIPE |
| Senbei (Rice cracker) | せんべい | 1 pack | 65 | RECIPE |

### Drinks

| Item | 項目 | Serving | Virtual water (L) | Method |
|---|---|---|---:|---|
| Drip coffee (Black) | ドリップコーヒー | 1 cup | 189 | WFN |
| Cafe latte | カフェラテ | 1 cup | 340 | RECIPE |
| Canned coffee | 缶コーヒー | 1 can | 190 | RECIPE |
| Green tea (PET / Cup) | 緑茶 | 500ml / cup | 36 | WFN |
| Mugicha (Barley tea) | 麦茶 | 500ml | 10 | EST |
| Oolong tea | 烏龍茶 | 500ml | 60 | EST |
| Black tea | 紅茶 | 1 cup | 36 | WFN |
| Dairy Milk | 牛乳 | 1 glass (200ml) | 200 | WFN |
| Soy milk | 豆乳 | 1 glass (200ml) | 55 | MoE |
| Apple juice | りんごジュース | 1 glass | 220 | WFN |
| Orange juice | オレンジジュース | 1 glass | 180 | WFN |
| Cola / Soda | コーラ・炭酸飲料 | 500ml | 100 | EST |
| Sports drink | スポーツドリンク | 500ml | 55 | EST |
## Literature consulted

- Mekonnen, M. M., & Hoekstra, A. Y. (2011). The green, blue and grey water
  footprint of crops and derived crop products. *Hydrology and Earth System
  Sciences*, 15, 1577–1600. https://doi.org/10.5194/hess-15-1577-2011
- Mekonnen, M. M., & Hoekstra, A. Y. (2010). *The green, blue and grey water
  footprint of farm animals and animal products*. Value of Water Research
  Report Series No. 48. UNESCO-IHE, Delft.
- Hoekstra, A. Y., Chapagain, A. K., Aldaya, M. M., & Mekonnen, M. M.
  (2011). *The Water Footprint Assessment Manual: Setting the Global
  Standard*. Earthscan, London.
- Ministry of the Environment, Japan (環境省). Virtual Water (仮想水)
  portal and calculator. https://www.env.go.jp/water/virtual_water/
- ecoinvent Association. *ecoinvent database, version 3.10* (life-cycle
  inventory data consulted for processing and beverage estimates).
  https://ecoinvent.org/

## Limitations, stated plainly

- **Estimates are labelled, not hidden.** The 13 EST items — nine seafood
  items (flagged ⚑ in the app) and four drinks (mugicha, oolong tea,
  cola/soda, sports drink) — rest on aquaculture/feed/processing or beverage
  estimates, not on published coefficients.
- **Recipe values are composites.** A RECIPE value is only as good as its
  assumed ingredient breakdown and serving size; a different restaurant's
  gyudon will differ.
- **Global coefficients, local servings.** WFN coefficients are global or
  national averages applied to typical Japanese servings. The tool teaches
  orders of magnitude and supply-chain structure; it does not certify the
  footprint of any specific product.
- **One day, self-reported.** The inventory is whatever the student
  remembers eating yesterday. The guess-vs-result gap — the pedagogical
  signal — is robust to that; the absolute total is approximate.

## Data note

The app can send an anonymous result row (guess, total, ratio, top items,
reflection, Gapminder-quiz answer, language — no name, email, or student ID)
to a class sheet for research on students' water use and SDG 6 knowledge.
Sending is always the student's explicit tap; nothing is sent automatically.
Forks and self-hosters: replace `SHEET_ENDPOINT` in `index.html` with your
own receiver, or set it to `""` to disable sending entirely.
