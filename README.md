# 小五中文科學習遊戲（第二段考）

A single-file browser game for Primary 5 Chinese (中文科) second-term exam
revision. It runs offline by opening `index.html`; no build step is needed to
play, no frameworks and no CDN.

## What it teaches

- **詞語辨析** — 近義詞、四字詞、以詞代意、配搭（振奮／振作、薄弱／虛弱等）
- **四字詞・關聯詞・修辭** — 讓步、條件、選擇關聯詞；明喻、暗喻、擬人、排比；引用分類
- **句子變身** — 改寫（感嘆、反問、設問、被字句）、擴張、重組、續寫比喻
- **句義・段義・排句** — 言外之意、找中心句、排句成段
- **標點・修辭** — 冒號、頓號、引號、省略號；修辭辨析
- **閱讀理解** — 記敘文《外婆的舊手錶》、說明文《仙人掌》、人物記敘《拾荒的老婆婆》、遊記《地質公園》
- **中閱篇章（已併入各單元）** — 中閱補習篇章按文體併入閱讀1–4（記敘文、說明文、遊記與描寫文），語文運用題按能力併入訓練1–5；不再另設中閱特訓卡
- **第一段考題型重溫卷** — 按學校第一段考題型改編的 100 分點選卷（非原卷）
- **第二段考預測模擬卷** — 同格式 100 分預測卷（非學校官方試卷）

## Summary Enhancement

Every unit and the 隨機小測 finish with a **學習報告**:

- skill-by-skill performance (e.g. 近義詞辨析, 關聯詞, 記敘文閱讀);
- weak skills with a matching 溫習卡 and a short improvement tip;
- a review of the questions she got wrong (her answer, correct answer and
  explanation);
- a **「立即加強練習」** button that replays the missed questions and then serves
  related questions from a built-in practice bank, with a before/after
  comparison by skill.

Reports are shown after the lesson only; stars are saved between sessions.
Mock papers keep their existing per-section scores and 錯題再練.

## Modes

- **單人模式** — 自己挑戰，收集星星。
- **親子對戰** — 家長與孩子輪流出戰。
- **九個單元 + 隨機小測** — 訓練1–5（詞語、句子、標點等）及閱讀1–4（記敘文、說明文、遊記與描寫文），中閱篇章已併入；每單元先看溫習卡，再從題庫隨機抽 10 題作答，每次重新進入都會抽到不同組合。小測從全部單元隨機抽 20 題。
- **第一段考題型重溫卷** — 100 分、12 節：供詞填充、不供詞填充、詞義辨析、以詞代意、改寫擴張、重組、句義段義、排句、標點、三篇閱讀理解。
- **第二段考預測模擬卷** — 100 分、12 節，題型與第一段考相同，並以中閱五年級四、五題庫更新（破折號、書名號、成語、句類等）。
- **考試分析與攻略** — 列出第一段考題型分佈、第二段考預測和每節答題技巧。
- **錯題再練** — 模擬卷完成後，可把錯題變成點選式 MC 再練。

All answers are tap-only (MC, multi-select, word bank, ordering, sentence
reordering, punctuation); children never need to type Chinese.

## How to play

1. Open `index.html` in any modern browser, or visit:
   <https://kennethgame2021-hub.github.io/p5-chinese-game/>
2. Enter the family password (ask a parent).
3. Pick a unit or a paper. Read the review cards, then answer.
4. After a unit, read the 學習報告, then press 「立即加強練習」 to practise the
   weak skills straight away.
5. Stars are saved in the browser with `localStorage`.

## Exam inference

The first Chinese exam is 50 minutes and contains language-use sections plus
three reading passages:

| 節 | 題型 | 分數 | 第一段考內容 |
|---|---|---|---|
| 一 | 供詞填充 | 6% | 12 詞選 6，考配搭 |
| 二 | 不供詞填充 | 10% | 成語、近義詞 |
| 三 | 詞義辨析 | 4% | 振奮／振作等 |
| 四 | 以詞代義 | 4% | 解釋畫線部分 |
| 五 | 改寫句子 | 3% | 反問改感嘆 |
| 六 | 擴張句子 | 3% | 加入原因、情態 |
| 七 | 重組句子 | 3% | 詞語排句 |
| 八 | 句義綜合 | 4% | 歸納三句主旨 |
| 九 | 句義辨析 | 2% | 言外之意 |
| 十 | 段義理解 | 2% | 找段落中心 |
| 十一 | 排句成段 | 4% | 邏輯排序 |
| 十二 | 標點符號 | 9% | 冒號、頓號、引號、省略號 |
| 十三 | 閱讀理解（甲） | 20% | 記敘文：小鬧鐘 |
| 十三 | 閱讀理解（乙） | 20% | 描寫文：雨中校園 |
| 十三 | 閱讀理解（丙） | 10% | 實用文：店舖海報 |

The predicted paper mirrors the same format and now draws on the updated 中閱
banks (五年級四、五): its language sections use the latest workbook items
(破折號、書名號、成語、句類、雙重否定), and its three reading sections use
adapted workbook passages (安徒生、舞獅、南丫島日記). It is clearly labelled
as a prediction, not an official school paper.

## Extending for later lessons

The content is data-driven so later lessons can be added without redesigning the
interface:

```
build-sources/p5-chinese-game/
  units.js        # u1–u9 main lessons; z1–z15 are hidden 中閱 source banks
  paperFirst.js   # PAPER_KEYS + PAPERS.A (first-exam format replay)
  paperSecond.js  # PAPERS.S (second-exam prediction) + ANALYSIS
  shell.html      # engine and UI (rarely needs changes)
  build.js        # combines the files into games/p5-chinese-game/index.html
```

Give each new unit a `cls` of `uc1`–`uc6` to reuse the existing card colours
(the quiz keeps `ucm`). Set `draw: 10` on a unit to show 10 random questions per
round from a larger bank; append more questions to `questions:[...]` at any time
and the totals and random draw update automatically. New 中閱 questions go into
the hidden z banks; `zhongyueTarget` merges them into u1–u9 by passage/skill at
load time, so no separate cards are shown. A new paper should keep the
same 12-section/100-mark pattern unless the school confirms a different format.

After editing, run:

```powershell
node C:\Users\kenya\learning-games\build-sources\p5-chinese-game\build.js
node C:\Users\kenya\learning-games\build-sources\tests\check_p5_chinese.js
node C:\Users\kenya\learning-games\build-sources\tests\test_p5_chinese.js
node C:\Users\kenya\learning-games\build-sources\tests\test_p5_summary_all.js
```

When the school confirms the second-exam lessons, add the new unit(s) and update
`ANALYSIS` in `paperSecond.js`.

## Notes

- Exam and workbook content is adapted for private revision; student names,
  classes and scores were removed.
- Reading passages are based on the source materials; the game does not
  reproduce the school paper or workbook in full.
- The 中閱 passages are adapted from the family's 中閱 workbook (五年級二、
  五年級三、五年級四、五年級五), with open-ended writing tasks converted into
  tap-only questions; they are merged into the nine main lessons rather than
  shown as separate cards.
- Open-ended question types are converted to tap-only options.
- The game stores progress only in the current browser; 「重設全部進度」 clears it.
- Sound is on by default and can be muted; all visuals are inline (no external
  images or fonts).
