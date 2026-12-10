# Mozakerty — كلمات أكسفورد

A free, single-page English vocabulary trainer for Arabic speakers, built on the Oxford 3000 and Oxford 5000 word lists: **5,000 words in 170 study days, five levels, A1 to C1.**

**Live site:** https://ahmedamr4264847.github.io/mozakerty/

## The problem I set out to solve

I'm a student in Egypt, and English is the thing standing between me and the schools I want to apply to. Most vocabulary tools I could use wanted a subscription, or gave me a word and a translation and stopped there: nothing to read, nothing to hear, no honest count of what I actually knew.

I wanted one page that did four things. Follow a real word list instead of random words. Make me meet every word inside a text instead of on a flashcard. Let me hear it. And tell me the truth about how much I had done. Not a demo with twenty words — the whole list.

So I specified it, level by level and day by day, until it covered Oxford 3000 and Oxford 5000 in full.

## What it does

| Level | Words | Days | Short passages | Grammar rules | Reviews every 5 days |
|---|---|---|---|---|---|
| A1 | 900 | 28 | 96 | 4 | 6 |
| A2 | 793 | 26 | 81 | 4 | 5 |
| B1 | 690 | 23 | 70 | 4 | 5 |
| B2 | 1,317 | 45 | 135 | 9 | 9 |
| C1 | 1,300 | 48 | 96 | 6 | 10 |
| **Total** | **5,000** | **170** | **478** | **27** | **35** |

**One day.** Three short passages with ten new words marked in each, thirty a day. You hear the passage first with the words hidden, then read it with the Arabic meaning and the audio for every word. Tap any word for its meaning. "عارفها" marks a word you already know and swaps in a word that fits the same sentence. The day's words move into "كلماتي" (my words) when you finish the day.

**Reviews.** Every five days a consolidation block: long passages built from that block's words, then questions on them. From day eight onward, a spaced review pulls back the words from three, seven and fourteen days earlier. Each part of a level ends with a review of the previous part. The "أخرى" screen gives eight more reviews per level: words or grammar, first half or second half, quick or full.

**Grammar.** 27 rules, placed at a fixed day in each level, each with one video from a YouTube teacher and a quiz of its own. 210 quiz questions in total.

**Reading.** 1,446 comprehension questions across 482 passages.

**Tests.** A three-minute placement test, a short test at the midpoint of each level (in A1 to B2 a review of the previous part comes first), then at the end of a level the level test and a cumulative test over every earlier level, fresh questions each attempt. There is also a link to the full EF SET exam.

**Audio.** 4,863 word recordings and 462 passage recordings.

**My words.** Add your own words, or paste a text from your book and tap any word in it.

## How it is built

- One compiled React page, `index.html` (3.5 MB), plus an `assets` folder. Open the file and it runs; no server and no build step for you.
- `assets` holds 68 audio packs (78 MB in total) and 13 font files.
- Audio is pre-recorded and cut into packs. The page fetches the pack for the word you touched, and prefetches the audio for the screen you are on up to about 12 MB, skipping that on data saver or 2G.
- Progress is saved in the browser. An optional account (Google, email or phone) keeps a copy so progress moves between devices.
- No server, no ads, no analytics.

## Credits

- **The word lists.** Oxford 3000 and Oxford 5000 (Oxford University Press) set the order of the words. The Arabic meanings, the passages, the questions and the reviews were written for this project. This site is not affiliated with or endorsed by Oxford University Press.
- **The grammar videos.** Embedded from YouTube and belonging to their channels, including Oxford Online English, BBC Learning English, British Council LearnEnglish Teens, Ellii, engVid, mmmEnglish, Woodward English, Anglo-Link and others.
- **The voice.** The pronunciation and passage audio was generated with a text-to-speech service and stored as files, so it plays instantly.
- **The exam link.** The full level test links to EF SET.

## Who made it

I designed it: the level split, what each day contains, the review rhythm, the tests, the wording and the Arabic meanings. I used it every day while it was being built and reported what broke.

An AI assistant (Instinct) wrote the code, from my instructions. I'm saying that plainly because it's true, and because the design decisions are the part I'm claiming.

## What I would improve

- Publish the readable source. Today the repo holds the compiled page only, so nobody can read how it works.
- Make the page fully self-contained: the fonts still load from an outside link instead of shipping with the page.
- Split the page so it opens faster on a phone.
- Add a license.
- Lighter audio for slow connections.

## Links

- Site: https://ahmedamr4264847.github.io/mozakerty/
- Repo: https://github.com/Ahmedamr4264847/mozakerty

---

## بالعربي

الموقع ده صفحة واحدة مجانية لتعلم كلمات الإنجليزي، مبنية على قوائم أكسفورد 3000 وأكسفورد 5000: 5,000 كلمة في 170 يوم على خمس مستويات من A1 لـ C1.

كل يوم فيه 3 قطع قصيرة، وكل كلمة ليها معناها بالعربي وصوتها. تسمع القطعة الأول والكلمات مخفية، بعدين تفتحها وتقراها وتجاوب على أسئلتها. كل 5 أيام مراجعة، والكلمات القديمة بترجعلك تاني (من 3 و7 و14 يوم لورا)، وفي آخر كل مستوى امتحان. فيه كمان 27 قاعدة جرامر، كل واحدة بفيديو وامتحان.

أنا صممت الموقع واختبرته يوم بيوم، والكود كتبه مساعد ذكاء اصطناعي (Instinct) على تعليماتي.

قوائم الكلمات من أكسفورد 3000 وأكسفورد 5000، وفيديوهات الجرامر من قنواتها على يوتيوب، والنطق اتولّد بخدمة تحويل نص لكلام ومحفوظ في ملفات. الموقع مش تابع لأكسفورد.

مفيش إعلانات ومفيش اشتراك ومفيش تتبع. تقدمك بيتحفظ في المتصفح، ولو سجلت دخول بيتحفظ في حسابك كمان.

اللينك: https://ahmedamr4264847.github.io/mozakerty/
