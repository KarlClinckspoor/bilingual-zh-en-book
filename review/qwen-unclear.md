# Qwen review of the stories: sentences for a native speaker

In November 2026 the Qwen model (qwen4-max) read all 61 stories in context and flagged 455 of 5,965
sentences as "awkward" or "wrong". Claude then checked each flagged sentence:

| Levels | Flagged | Fixed | Rejected | Open (below) |
| --- | ---: | ---: | ---: | ---: |
| HSK 1–3 | 160 | 27 | 131 | 2 |
| HSK 4–5 | 158 | 32 | 122 | 4 |
| HSK 6 | 137 | 27 | 109 | 1 |

The fixes are in the `.zhb` sources (and the rebuilt `.jsonl` and PDFs, release v1.1 of each level).
Rejections were mostly cases where Qwen was wrong, or where it only preferred another style; many of its
suggestions would also have broken a level's word list. Every decision, with a short reason, is in
`qwen-decisions-hsk1-3.tsv`, `qwen-decisions-hsk4-5.tsv` and `qwen-decisions-hsk6.tsv` (id, FIX / REJECT /
UNCLEAR, note).

The seven sentences below are open: judgement calls a native speaker should make. For each one, ask:
"Is the original natural, or would you change it?" Any change is small.

## HSK 1–3 stories: cases left open

The Qwen model reviewed the HSK 1, 2 and 3 stories (22–51) and flagged 160 sentences as "awkward"
or "wrong". Claude checked each one as a Mandarin editor. 27 were real problems and were fixed in
the `.zhb` sources: 17 changes to the Chinese and 10 to the English only. 131 were rejected because
Qwen was wrong (for example, it said 一千八百多年 was too long for Kong Rong, who lived about 1,870
years ago) or the point was only a style preference. Many "better" suggestions would also have used
words above the level (所, 栋, 输入, 司机, 视频, 睡懒觉…). Two cases could not be settled without
breaking the HSK 1–2 vocabulary rule, so a native speaker (and you) should decide. They are listed
below. Every decision, with a short reason, is in `review/qwen-decisions-hsk1-3.tsv`.

### 28-birthday#home-2.0

- **Chinese:** 房间里的人都跑出来了：“小雨，生日好！”
- **English:** Everyone came running out of the room. “Happy birthday, Xiaoyu!”
- **Qwen (wrong):** 生日好 is not the Chinese birthday greeting; it must be 生日快乐.
- **Qwen's suggestion:** 房间里的人都跑出来了：“小雨，生日快乐！”
- **Note:** Qwen is right about the language. The fixed greeting is 生日快乐, and 生日好 is not
  something people say (unlike 新年好). But 快乐 is an HSK 2 word, and this is an HSK 1 story with
  the strict rule (100% of words at HSK 1 or below). I could not find a natural HSK 1 way to say
  "Happy birthday". Options:
  1. Allow one exception and write 生日快乐. I recommend this: learners will meet the phrase
     everywhere, and teaching them 生日好 is worse than one HSK 2 word. hsk_report would then show
     about 99.7% and 1 word above HSK 1.
  2. Keep 生日好 as it is.
  3. Rewrite the line without a greeting (for example 小雨，今天是你的生日！), which is weaker as a
     surprise.
  Ask a native speaker whether 生日好 sounds acceptable at all. If it doesn't, option 1 is best.

### 37-two-rivers#sea-2.2

- **Chinese:** 小兰说：“我妈妈也是在重庆出生的，后来她跟爷爷回了兰州。”
- **English:** Xiaolan said, “My mum was born in Chongqing too. Later she came back to Lanzhou with
  Grandpa.”
- **Qwen (wrong):** Logical slip: Xiaolan's mother is not Grandpa's daughter (Xiaochuan's dad is),
  so she could not have "come back" to Lanzhou with Grandpa as a child. The family link also makes
  the two children siblings rather than cousins.
- **Qwen's suggestion:** 小兰说：“我妈妈也是在重庆出生的，后来她跟我爸爸回了兰州。”
- **Note:** Qwen's reasoning is wrong. Xiaolan is Xiaochuan's 表妹 (a cousin through a female
  line), so her mother can be Grandpa's daughter. Xiaochuan's father is Grandpa's son, so the two
  children are cousins, as the story says. Qwen's fix would make the sentence pointless. There is a
  different small issue, though. If Grandpa is Xiaolan's mother's father, then in standard Mandarin
  Xiaolan calls him 外公 or 姥爷, not 爷爷. She says 爷爷 here and also in whose-2.1. Both words are
  HSK 7, so they can't go into an HSK 2 story. Options:
  1. Leave it. Many readers won't notice, and some families or regions use 爷爷 loosely. The
     narrator calls him 爷爷 from Xiaochuan's side anyway.
  2. Make Xiaolan a 堂妹 (a cousin through the father's line) so that 爷爷 is correct. Then her
     *father* would be Grandpa's son, and this line would become 我爸爸也是在重庆出生的，后来他跟爷爷回了兰州。
     Intro.1 (表妹) and the English "cousin" would also change. 堂 is probably above HSK 2 (check
     with hsk_report), so intro.1 might have to say just 妹妹 or describe the relationship.
  Ask a native speaker whether a 表妹 calling her maternal grandfather 爷爷 sounds wrong in a
  children's text.

## HSK 4–5 stories: sentences to ask a native speaker about

The Qwen model reviewed the HSK 4 and HSK 5 stories (01–21) and flagged 158 sentences as "awkward" or
"wrong". Claude went through each one: 32 were real problems and are fixed in the `.zhb` sources, 122 were
rejected (Qwen was wrong, or it was only a style preference), and the 4 below are judgement calls where
native speakers might disagree. For each one you get the sentence, Qwen's complaint and suggestion, and a
short note on the options. Ask a native speaker: "Is the original sentence natural, or would you change
it?" If they prefer the alternative, the change is small and I can make it. The full list of decisions is
in `review/qwen-decisions-hsk4-5.tsv`.

---

### 1. `01-tea#road-3.1` (HSK 4, *Tea*)

- **Chinese:** 很多路又窄又陡，只能走人和马，人们用马或者自己的背把一包一包的茶运过去。
- **English:** Many paths were narrow and steep, passable only by people and horses, so the tea was carried
  across bundle by bundle, on horseback or on people's own backs.
- **Qwen:** 用马或者自己的背 puts an animal and a body part side by side as the means of transport, which
  sounds unnatural.
- **Qwen's suggestion:** 很多路又窄又陡，只能走人和马，人们就用马驮着茶，或者自己背着一包一包的茶运过去。
- **Note:** The sentence is grammatical and clear. Using one verb for two kinds of object ("by horse or
  on their own backs") is a little loose, but I think a native writer might well write it. Qwen's version is
  more vivid but adds 驮 (tuó, to carry on an animal's back), a rare word. Options: keep it as it is, or use
  the suggestion and gloss 驮.

### 2. `07-solar-terms#today-3.2` (HSK 4, *The 24 Solar Terms*)

- **Chinese:** 春天要早起，多到外面活动；夏天要注意别太热；秋天天气干燥，可以多吃梨；冬天要注意保暖，多吃一些温暖的食物。
- **English:** get up early in spring and spend more time outdoors; take care not to overheat in summer; in dry
  autumn weather, eat plenty of pears; and in winter, stay warm and eat warming food.
- **Qwen:** 温暖的食物 is not idiomatic for "warming food". 温暖 is for emotional warmth or the weather, not for
  food. Use 温热的食物 or 暖身的食物.
- **Qwen's suggestion:** …冬天要注意保暖，多吃一些温热的食物。
- **Note:** 温暖的食物 does turn up in everyday writing, but 温热的食物 (warm food) or 暖和身体的食物 (food that
  warms you) may sound more natural. There is also a meaning question. "Warming food" in Chinese medicine
  means 温性食物 (food with a "warm" nature, such as lamb or ginger), not warm-temperature food. Ask which
  wording a native speaker would use here.

### 3. `12-watch-repairer#hands-3.3` (HSK 5, *The Watch Repairer*)

- **Chinese:** 然后再一个一个地装回去，最后还要调时间，一天快几秒、慢几秒都要调好。
- **English:** Then they go back in one by one, and finally the timing has to be adjusted, until even a few
  seconds fast or slow a day is put right.
- **Qwen:** 调时间 means setting the time shown on the dial, not adjusting how accurately the watch runs. The
  context (a few seconds fast or slow a day) needs 校准. The last clause is also loose.
- **Qwen's suggestion:** 然后再一个一个地装回去，最后还要校准走时，哪怕一天快几秒或慢几秒，也要调到准确。
- **Note:** Qwen is technically right that regulating a watch is 调快慢 / 校准 / 调走时, not 调时间. But the
  next clause makes the meaning clear, and in casual speech 调时间 might cover it. Options: keep it; make the
  smallest change, 调时间 → 调快慢 (the trade term); or use Qwen's longer version, which adds the
  higher-level words 校准 and 走时. Ask whether 调时间 sounds wrong to a native ear here.

### 4. `19-silk-road#return-4.2` (HSK 5, *Camel Bells in the Desert*)

- **Chinese:** 现在我知道了，这条路上最贵的东西，是人和人之间的信任，再有钱的人也买不起。
- **English:** Now I know that the most valuable thing on this road is trust between people. Even the richest
  man couldn't afford to buy it.
- **Qwen:** 买不起 means "can't afford". The point is that trust can't be bought at any price, which is
  买不到. The English repeats the same error.
- **Qwen's suggestion:** …是人和人之间的信任，再有钱的人也买不到。
- **Note:** The writer seems to have chosen 买不起 on purpose. V得起/V不起 is one of this story's target
  grammar points, and it follows on from 最贵的东西: the thing is so expensive that even the richest
  can't afford it. That is a figure of speech, not a slip. The usual phrase for "money can't buy it",
  though, is 再有钱也买不到. Ask whether 买不起 reads as clever or as a mistake. If they say mistake,
  change it to 买不到 and the English to "…and no amount of money can buy it." Check that the story still
  uses V不起 enough times after the change.

## HSK 6 stories: cases left open

The Qwen model reviewed the HSK 6 stories (52–61) and flagged 137 sentences as "awkward" or "wrong".
Claude checked each one as a Mandarin editor. 27 were real problems and were fixed in the `.zhb`
sources. 109 were rejected because Qwen was wrong (for example, it miscounted characters three times)
or the point was only a style preference. One case could not be settled with confidence and is
listed below for a native speaker, ideally one who plays Go, to decide. All decisions, with a short
reason for each, are in `review/qwen-decisions-hsk6.tsv`.

### 55-go-club#game-5.2

- **Chinese:** 数完棋子，白棋赢了三目半。
- **English:** When the stones were counted, white had won by three and a half points.
- **Qwen's issue:** 目 (points) comes from counting territory (数目), not from counting stones
  (数子), so "数完棋子" does not fit "赢了三目半".
  **Qwen's suggestion:** 数完目，白棋赢了三目半。
- **Why it's unclear:** Under Chinese rules players count stones and empty points (数子), and
  official results were traditionally given in 子 (for example 白胜1¾子). A 3½-point (目) result is
  typical of Japanese/Korean rules, where you count territory. But many Chinese players and
  online servers count under Chinese rules and still state the margin in 目, so the sentence may be
  completely normal for a Hangzhou club. Whether it sounds wrong depends on current Chinese Go
  usage, which a Go-playing native speaker can confirm quickly.
- **Options:**
  1. Leave it as it is, if 数子 followed by a result in 目 sounds normal.
  2. 数完目，白棋赢了三目半。 (Qwen's version: territory counting, Japanese-style.)
  3. 数完棋，白棋赢了三目半。 (neutral: "when the game was counted").
  The English needs no change in any of these cases.
