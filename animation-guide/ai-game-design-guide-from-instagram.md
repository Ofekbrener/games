# בניית משחקים טובים יותר עם AI
## מדריך מעשי מהשמורים באינסטגרם של @ofekbrener

נוצר: 19 בדצמבר 2026

---

## מה מצאתי בבדיקה

עברתי על הפוסטים השמורים בחשבון **@ofekbrener**.

- אינסטגרם דיווח על **54** פריטים שמורים.
- בפועל הוחזרו לבדיקה **41** פריטים נגישים. בדקתי גם בסדר עולה וגם דרך אוסף "כל הפוסטים", ובשני המקרים התקבלו אותם 41 פריטים. לכן ייתכן ש־13 פריטים אינם נגישים דרך החיבור הנוכחי, נמחקו, או אינם מוחזרים מסיבה אחרת.
- מתוך 41 הפריטים שנבדקו, רק **פריט אחד** היה רלוונטי ישירות לפיתוח משחקים.
- שאר הפריטים היו בעיקר בנושאי כושר, פיזיותרפיה, מוביליטי, הומור ותוכן אישי, ולכן לא הכנסתי אותם למדריך.

### המקור הרלוונטי

**יוצר:** @thegamedevatlas  
**קישור לריל:** https://www.instagram.com/reel/Df7nsczt7xA/

הריל ממליץ על ארבעה סרטוני YouTube חינמיים בנושא עיצוב משחקים. לא היו בריל עצמו פרומפטים ל־AI. הפרומפטים במסמך הזה הם תרגום מעשי שלי לעקרונות מהסרטונים, כדי שתוכל להשתמש בהם עם ChatGPT, Muse, Gemini, Cursor או כל כלי AI אחר.

---

## ארבעת המשאבים מהריל

### 1. The Design Philosophy of Famous Game Designers

**ערוץ:** The Game Overanalyser  
**נושא:** איך מעצבים כמו Sid Meier, Will Wright, Shigeru Miyamoto ו־Hideo Kojima חושבים על משחקים.  
**איך לגשת:** חפש ב־YouTube את הכותרת המדויקת:

```text
The Design Philosophy of Famous Game Designers | Sid Meier, Will Wright, Miyamoto and Kojima
```

**קישור שנמצא בחיפוש:** https://videohighlight.com/v/3CYCVT_G6Zk

#### מה לקחת מזה

- **Sid Meier:** משחק טוב הוא שרשרת של החלטות מעניינות. החלטה מעניינת היא לא בחירה בין טוב לרע, אלא בחירה בין יתרונות וחסרונות אמיתיים.
- **Will Wright:** משחק יכול להיות מערכת חיה שיוצרת מצבים מפתיעים, לא רק רצף של משימות כתובות מראש.
- **Miyamoto:** מתחילים מהפעולה הכיפית ומהתחושה של השחקן, לא מהסיפור או מהגרפיקה.
- **Kojima:** מכניקות יכולות להעביר רעיון ורגש, לא רק לשמש ככלי להתקדמות.

#### איך להשתמש בזה עם AI

אל תבקש מה־AI רק "תמציא לי משחק". בקש ממנו לבדוק:

1. מה ההחלטה המעניינת שהשחקן מקבל שוב ושוב?
2. מה המחיר של כל בחירה?
3. איזו מערכת יוצרת מצבים לא צפויים?
4. מה הפעולה המרכזית שחייבת להרגיש טוב כבר ב־30 השניות הראשונות?
5. האם המכניקה מחזקת את הרעיון והרגש של המשחק?

#### פרומפט מוכן

```text
Act as a senior game designer. Analyze my game idea through four lenses:

1. Sid Meier: What interesting decisions will the player repeatedly make?
   For each decision, show the benefit, cost, risk, and information available.
2. Will Wright: Which simple systems can interact to create emergent situations?
3. Shigeru Miyamoto: What is the core action that must feel fun within 30 seconds,
   before story, progression, or graphics are added?
4. Hideo Kojima: How can the mechanics themselves express the theme or emotion?

My idea:
[DESCRIBE YOUR GAME]

Constraints:
- Platform: [WEB / PC / MOBILE]
- Session length: [X MINUTES]
- Development time available: [X DAYS/WEEKS]
- Engine or technology: [GODOT / UNITY / HTML-CANVAS / OTHER]

Return:
- The strongest part of the idea
- The weakest or most generic part
- Three ways to make the core decision more interesting
- One small prototype I should build first
- What I should explicitly NOT build yet
```

---

### 2. How To Think Like A Game Designer

**ערוץ:** Game Maker's Toolkit  
**קישור:** https://www.youtube.com/watch?v=iIOIT3dCy5w  
**נושא:** מסגרת MDA — Mechanics, Dynamics, Aesthetics.

#### מה לקחת מזה

- **Mechanics — מכניקות:** החוקים, המספרים והפעולות. לדוגמה: לשחקן יש 3 לבבות, אויב גורם נזק של 1, ותחמושת נדירה.
- **Dynamics — דינמיקות:** איך השחקן מתנהג בפועל בגלל החוקים. לדוגמה: הוא מתקדם לאט, בורח מקרבות או חוסך תחמושת.
- **Aesthetics — חוויה/רגש:** מה השחקן מרגיש. לדוגמה: פחד, מתח, שליטה, סקרנות או סיפוק.

הטעות הנפוצה היא להעתיק מכניקה ממשחק אחר בלי להבין איזו התנהגות ואיזה רגש היא יצרה שם. אותה מכניקה יכולה לעבוד מצוין במשחק אחד ולהרוס משחק אחר.

#### איך להשתמש בזה עם AI

לפני שמבקשים קוד, מבקשים מה־AI לפרק כל מכניקה ל־MDA ולבדוק אם היא מתאימה לחזון המשחק.

#### פרומפט מוכן

```text
Use the MDA framework to analyze this game mechanic.

Game vision:
[WHAT SHOULD THE PLAYER FEEL? FOR EXAMPLE: TENSE, CLEVER, POWERFUL, RELAXED]

Core loop:
[DESCRIBE WHAT THE PLAYER DOES REPEATEDLY]

Mechanic I want to add or borrow:
[DESCRIBE THE MECHANIC AND THE GAME IT COMES FROM, IF ANY]

Analyze:
1. Mechanics: What exact rules, values, limits, and feedback are involved?
2. Dynamics: How will different types of players actually behave because of it?
3. Aesthetics: What emotions will it create?
4. Fit: Does it support or conflict with my game vision?
5. Tuning: Which 3 numbers should I expose as variables so I can tune the feeling?
6. Alternatives: Give me 3 variants — safer, bolder, and simpler.

Do not write code yet. First help me decide whether this mechanic belongs in the game.
```

---

### 3. Cursed Problems in Game Design

**מרצה:** Alex Jaffe, Riot Games  
**מסגרת:** GDC 2019  
**קישור:** https://www.youtube.com/watch?v=8uE6-vIi1rQ

#### מה לקחת מזה

"בעיה מקוללת" היא בעיית עיצוב שאין לה פתרון מושלם, כי היא נובעת מהתנגשות בין שתי הבטחות מרכזיות לשחקן.

דוגמאות לרעיון:

- רוצים שכל שחקן ירגיש חזק, אבל גם רוצים תחרות הוגנת ומאוזנת.
- רוצים חופש מוחלט, אבל גם סיפור הדוק ומבוים.
- רוצים שלל נדיר ומיוחד, אבל גם שוק חופשי שבו אפשר לקנות הכול.
- רוצים שיתוף פעולה, אבל נותנים פרס גדול רק לשחקן אחד.

במצב כזה, עוד איזון מספרי לא יפתור את הבעיה. צריך לבחור על מה מוותרים, איפה שמים גבול, או איך משנים את ההבטחה לשחקן.

ארבע משפחות של תגובות שמוזכרות בהרצאה:

- **Barriers — חסמים:** חותכים אפשרות ששוברת את ההבטחה.
- **Gates — שערים:** מאפשרים את הדבר, אבל רק בתנאים או בזמן מסוים.
- **Carrots — תמריצים:** מעודדים התנהגות רצויה בלי לאסור את החלופה.
- **S'mores:** פתרונות שמנסים לחבר בין שני הצדדים ולתת לשחקנים דרך ליהנות מהמתח במקום להילחם בו.

#### איך להשתמש בזה עם AI

זה אחד השימושים החשובים ביותר ב־AI בתחילת פרויקט: לזהות מוקדם אם הרעיון מכיל סתירה פנימית שתבזבז שבועות.

#### פרומפט מוכן

```text
Act as a game design consultant specializing in "cursed problems":
design problems with no perfect solution because two core player promises conflict.

My game:
[DESCRIBE THE GAME]

Core promises to the player:
1. [PROMISE 1]
2. [PROMISE 2]
3. [PROMISE 3]

Current problem or fear:
[DESCRIBE IT]

Tasks:
1. Is this merely a hard problem, or a cursed problem? Explain why.
2. Identify the exact promises that conflict.
3. Predict how players will exploit the system.
4. Propose solutions using:
   - Barriers
   - Gates
   - Carrots
   - S'mores / embracing the tension
5. For each solution, state clearly what I gain and what I sacrifice.
6. Recommend the best option for a small prototype and explain what to test in playtesting.

Be direct. If my core promises cannot all survive, tell me which one to weaken.
```

---

### 4. The 100 Games That Taught Me Game Design

**ערוץ:** Game Maker's Toolkit  
**איך לגשת:** חפש ב־YouTube את הכותרת המדויקת:

```text
The 100 Games That Taught Me Game Design
```

**עמוד נלווה עם הסרטון והרשימה:** https://gmtk.substack.com/p/the-100-games-that-taught-me-game

#### מה לקחת מזה

הסרטון עובר על 100 משחקים, ובכל אחד מתמקד בשיעור עיצובי אחד. הערך הוא לא לראות את הכול בבת אחת, אלא לבנות "אוצר מילים" של פתרונות:

- איך יוצרים עקומת קושי
- איך נותנים לשחקן מידע
- איך יוצרים קצב של מתח ורגיעה
- איך מערכת פשוטה יוצרת עומק
- איך פרס, עונש ואקראיות משנים התנהגות
- איך שלב מלמד בלי טקסט ארוך

#### איך להשתמש בזה עם AI

במקום לבקש רעיון מאפס, בקש מה־AI למצוא משחקי השראה לפי הבעיה הספציפית שלך, ולהסביר מה בדיוק ללמוד מהם ומה לא להעתיק.

#### פרומפט מוכן

```text
I am designing a game and need reference games for one specific design problem.

My game:
[GENRE, CORE LOOP, PLATFORM]

Design problem:
[FOR EXAMPLE: TEACHING WITHOUT TEXT / DIFFICULTY CURVE / PLAYER INFORMATION /
PACING / RANDOMNESS / REWARD SYSTEM / ENEMY VARIETY]

Give me 5 reference games. For each one:
1. The one design lesson I should study
2. The exact mechanic or moment to pay attention to
3. Why it works in that game
4. How I could adapt the principle to my game without copying it directly
5. What would break if I copied it blindly
6. A tiny prototype exercise based on that lesson

Prefer games I can study quickly. Tell me what to play or watch first.
```

---

## שיטת עבודה מומלצת עם AI

### שלב 1: חזון במשפט אחד

לפני קוד, לפני גרפיקה ולפני רשימת פיצ'רים, ענה:

- מי השחקן?
- מה הוא עושה שוב ושוב?
- מה הוא מרגיש?
- מה ההחלטה המעניינת?
- כמה זמן נמשך סשן?
- למה המשחק הזה שונה ממשחקים דומים?

### שלב 2: בדיקת MDA

לכל מכניקה מרכזית:

```text
מכניקה → התנהגות שחקן → רגש
```

אם אתה לא יודע איזה רגש המכניקה אמורה ליצור, עדיין לא צריך לבנות אותה.

### שלב 3: בדיקת בעיות מקוללות

חפש סתירות בין הבטחות. במיוחד כשאתה אומר:

- "גם וגם"
- "חופש מלא אבל..."
- "פשוט אבל עמוק מאוד"
- "לכולם"
- "בלי תסכול אבל מאתגר מאוד"

### שלב 4: אב־טיפוס קטן

האב־טיפוס הראשון צריך לבדוק דבר אחד בלבד:

- האם התנועה כיפית?
- האם ההחלטה מעניינת?
- האם השחקן מבין מה לעשות בלי הסבר?
- האם הלופ מחזיק 3 דקות?

### שלב 5: פלייטסט

אל תשאל רק "היה כיף?". צפה ותעד:

- איפה השחקן נתקע?
- מה הוא ניסה לעשות ולא הצליח?
- מתי הוא חייך, נלחץ או השתעמם?
- איזו אסטרטגיה הוא מצא?
- האם הוא רצה לשחק שוב מיד?

### שלב 6: שיפור ממוקד

בכל סבב משנים דבר אחד או שניים, בודקים שוב, ורק אז מוסיפים תוכן.

---

## ספריית פרומפטים

### פרומפט־על: שותף פיתוח משחקים

השתמש בזה בתחילת שיחה חדשה עם AI.

```text
You are my game development partner: part game designer, part technical lead,
part playtest analyst.

Rules:
1. Protect the core player experience. Challenge features that do not support it.
2. Prefer a small playable prototype over a large design document.
3. Separate facts, assumptions, and open questions.
4. When I ask for a feature, first explain its MDA:
   mechanics, likely player dynamics, and intended emotion.
5. Watch for cursed problems: conflicts between core player promises.
6. Give me options with trade-offs, then recommend one.
7. When writing code, make the smallest working change, keep values tunable,
   and explain how to test it.
8. Do not add progression, menus, story, inventory, multiplayer, or polish
   unless they are necessary for the current prototype goal.
9. End important answers with: "Next playable step:" and one concrete task.

My project:
- Game idea: [ ]
- Genre: [ ]
- Platform: [ ]
- Engine/technology: [ ]
- Session length: [ ]
- Target player feeling: [ ]
- Core loop: [ ]
- Current stage: [IDEA / PROTOTYPE / PLAYABLE / POLISH]
- Time I can invest: [ ]
```

### פרומפט: מרעיון גולמי למסמך משחק של עמוד אחד

```text
Turn my rough idea into a one-page game design document.

Rough idea:
[YOUR IDEA]

Constraints:
- I am building this mostly with AI assistance.
- Development time: [ ]
- Platform: [ ]
- Engine/technology: [ ]
- Session length: [ ]

Include:
1. Working title
2. One-sentence pitch
3. Target player and intended feeling
4. Core loop in 5 steps or fewer
5. The main interesting decision
6. Main mechanics, analyzed with MDA
7. Win/lose or session-end condition
8. First prototype scope
9. Explicitly out of scope
10. Biggest design risk
11. Possible cursed problem
12. Three playtest questions

Keep it practical. If the idea is too big, cut it down and show me the smaller version.
```

### פרומפט: יצירת רעיונות עם מגבלות טובות

```text
Generate 10 small game ideas using these constraints:

- Genre or inspiration: [ ]
- Platform: [ ]
- One core verb: [JUMP / BUILD / HIDE / TRADE / AIM / COLLECT / ESCAPE / OTHER]
- Session length: [ ]
- I must be able to prototype it in: [TIME]
- Technology: [ ]
- Theme or mood: [ ]
- Must avoid: [ ]

For each idea give:
1. Title and one-sentence pitch
2. Core loop
3. The interesting decision
4. The intended player emotion
5. Why it is feasible to prototype quickly
6. The biggest risk

Then rank the top 3 by fun potential, originality, and feasibility.
Do not give me generic clones with a new skin.
```

### פרומפט: מפרט אב־טיפוס לפני קוד

```text
Before writing code, create a prototype specification.

Prototype goal:
[THE ONE QUESTION THIS PROTOTYPE MUST ANSWER]

Game concept:
[SHORT DESCRIPTION]

Technology:
[ENGINE / LANGUAGE / LIBRARIES]

Specify:
1. Player controls
2. Entities and their states
3. Rules and tunable values
4. Win/lose/reset conditions
5. Minimal UI and feedback
6. File/module structure
7. Implementation order in small testable steps
8. Acceptance tests: how I will know each step works
9. What to fake, simplify, or leave out

Keep the prototype as small as possible while still answering the prototype goal.
```

### פרומפט: כתיבת קוד בלי לאבד שליטה

```text
Implement only the next step of my game prototype.

Context:
- Engine/technology: [ ]
- Existing files/code: [PASTE OR DESCRIBE]
- Current working behavior: [ ]
- Next step to implement: [ONE STEP ONLY]
- Values that must be easy to tune: [ ]

Requirements:
1. Make the smallest change that completes this step.
2. Do not refactor unrelated code.
3. Do not add features I did not request.
4. Explain where each change goes.
5. Give me the complete code for changed files or clearly marked patches.
6. Tell me exactly how to run and test it.
7. List likely errors and how to recognize them.
8. End with the next smallest step, but do not implement it yet.
```

### פרומפט: דיבוג

```text
Help me debug this game issue systematically.

Technology:
[ENGINE / LANGUAGE / VERSION]

Expected behavior:
[ ]

Actual behavior:
[ ]

Steps to reproduce:
1. [ ]
2. [ ]
3. [ ]

Error message:
[PASTE EXACT ERROR]

Relevant code:
[PASTE SMALLEST RELEVANT CODE]

Recent changes:
[ ]

Tasks:
1. List the most likely causes, ranked.
2. For each cause, give me one quick test to confirm or eliminate it.
3. Do not rewrite the whole system.
4. After identifying the cause, propose the smallest fix.
5. Explain how to prevent the same bug from returning.
```

### פרומפט: Game Feel — לגרום לפעולה להרגיש טוב

```text
Help me improve the game feel of this action without adding new mechanics.

Action:
[MOVEMENT / JUMP / SHOOTING / HITTING / COLLECTING / OTHER]

Current implementation:
[DESCRIBE CONTROLS, TIMING, ANIMATION, SOUND, CAMERA, PARTICLES]

Desired feeling:
[FAST / HEAVY / SNAPPY / FLOATY / POWERFUL / PRECISE / CHAOTIC]

Suggest improvements in:
1. Input responsiveness
2. Acceleration, deceleration, and timing
3. Animation and anticipation/recovery
4. Camera movement
5. Sound
6. Particles, flash, squash/stretch, hit-stop, or screen shake
7. UI and score feedback

For each suggestion:
- Exact parameter to change
- Starting value or range to test
- Expected effect on player feeling
- Risk if overdone

Prioritize the 5 changes with the highest impact for the least work.
```

### פרומפט: עיצוב שלב ראשון שמלמד בלי טקסט

```text
Design the first level or first 3 minutes of my game.

Game:
[GENRE AND CORE LOOP]

Mechanics to teach:
1. [ ]
2. [ ]
3. [ ]

Constraints:
- Teach through level layout and safe experimentation, not long text.
- Introduce one idea at a time.
- First success should happen within 30 seconds.
- First meaningful choice should happen within 2 minutes.

Return:
1. A minute-by-minute or room-by-room breakdown
2. What the player sees, does, and learns in each step
3. Where failure is safe and where stakes begin
4. Visual cues and feedback
5. Common ways players may misunderstand the level
6. How to test whether the teaching worked
```

### פרומפט: איזון וסימולציה

```text
Help me balance this game system.

System:
[COMBAT / ECONOMY / PROGRESSION / ENEMY WAVES / RESOURCE LOOP]

Current values:
[PASTE TABLE OR LIST]

Player behavior I want:
[ ]

Player behavior I want to prevent:
[ ]

Tasks:
1. Identify dominant strategies and useless options.
2. Show the important formulas and breakpoints.
3. Suggest a small set of value changes, one variable at a time.
4. Create a simple simulation or spreadsheet model I can run.
5. Define metrics to collect in playtests.
6. Tell me which values should remain hand-tuned for feel rather than mathematical balance.
```

### פרומפט: ניתוח פלייטסט

```text
Analyze this playtest and turn it into design decisions.

Game and prototype goal:
[ ]

What I observed:
[PASTE NOTES, TIMESTAMPS, PLAYER QUOTES, DEATHS, CONFUSION POINTS]

Player background:
[EXPERIENCED / CASUAL / FIRST TIME / GENRE FAN]

Tasks:
1. Separate observations from interpretations.
2. Identify the top 3 friction points.
3. Identify the strongest moment of fun or emotion.
4. Explain likely causes using MDA.
5. Recommend changes ranked by impact and effort.
6. Tell me what NOT to change yet.
7. Give me the exact goal and questions for the next playtest.
```

### פרומפט: צמצום היקף ו־MVP

```text
My game idea is too big. Help me cut it to a strong MVP.

Full idea:
[ ]

Available time:
[ ]

Must-have fantasy or feeling:
[ ]

Technology and my current skill level:
[ ]

Return:
1. The smallest version that still delivers the core fantasy
2. Features to keep, postpone, and delete
3. A build order by playable milestones
4. What each milestone proves
5. Risks that could still kill the project
6. A definition of "done" for version 1

Be ruthless. A finished small game is better than an unfinished large one.
```

### פרומפט: כיוון אמנותי ונכסים עם AI

```text
Create an art direction brief for my game.

Game:
[GENRE, MOOD, PLATFORM, CAMERA VIEW]

References I like:
[ ]

Technical limits:
[2D/3D, PIXEL ART/VECTOR/LOW POLY, RESOLUTION, PERFORMANCE]

Define:
1. Visual pillars in 3 words
2. Color palette and when to use accent colors
3. Shape language for player, enemies, rewards, and hazards
4. Readability rules: how the player instantly understands danger and opportunity
5. UI style
6. Animation principles
7. A reusable image-generation prompt template for characters
8. A reusable prompt template for environments
9. Negative prompts / things to avoid
10. How to keep generated assets consistent across the game

Prioritize gameplay readability over decorative detail.
```

### פרומפט: דמויות, דיאלוג ו־NPC

```text
Help me design an NPC or character for my game.

Game context:
[WORLD, GENRE, TONE]

Character role in gameplay:
[QUEST GIVER / ENEMY / COMPANION / MERCHANT / RIVAL / OTHER]

What the player should feel about them:
[ ]

Constraints:
- Dialogue length: [ ]
- Must communicate this gameplay information: [ ]
- Must never break these rules: [ ]

Return:
1. Character concept and motivation
2. How their mechanics express their personality
3. 10 short dialogue lines for different game states
4. Reactions to player success, failure, and repeated interaction
5. What information they reveal, hide, or distort
6. Risks: how this character could annoy players or break pacing
```

---

## צ'ק־ליסט לפני שמבקשים מה־AI לכתוב קוד

- [ ] אני יכול להסביר את הלופ המרכזי במשפט או שניים.
- [ ] אני יודע מה השחקן אמור להרגיש.
- [ ] יש החלטה מעניינת אחת לפחות.
- [ ] בדקתי אם יש בעיה מקוללת.
- [ ] האב־טיפוס בודק שאלה אחת ברורה.
- [ ] הגדרתי מה לא בונים עכשיו.
- [ ] הערכים החשובים ניתנים לכוונון בקלות.
- [ ] אני יודע איך אבדוק שהשלב הבא עובד.
- [ ] אני מבקש מה־AI צעד קטן אחד, לא את כל המשחק בבת אחת.
- [ ] אחרי כל צעד אני מריץ, משחק ובודק בעצמי.

---

## תוכנית צפייה ועבודה מעשית

### מפגש 1: חשיבה כמעצב

צפה ב־**How To Think Like A Game Designer**.  
אחר כך קח רעיון אחד ופרק אותו ל־MDA בעזרת הפרומפט המתאים.

### מפגש 2: החלטות מעניינות

צפה ב־**The Design Philosophy of Famous Game Designers**.  
כתוב את חמש ההחלטות החשובות במשחק שלך. מחק החלטות שיש להן תשובה נכונה אחת ברורה.

### מפגש 3: בעיות מקוללות

צפה ב־**Cursed Problems in Game Design**.  
רשום את ההבטחות שלך לשחקן וחפש התנגשויות ביניהן לפני שאתה בונה מערכות גדולות.

### מפגש 4: השראה ממוקדת

מתוך **The 100 Games That Taught Me Game Design**, בחר רק את החלקים שרלוונטיים לבעיה הנוכחית שלך. אל תנסה לצפות בהכול לפני שמתחילים לבנות.

### מפגש 5: אב־טיפוס

בנה גרסה קטנה שבודקת את הפעולה או ההחלטה המרכזית. בלי תפריטים מורכבים, בלי סיפור ארוך ובלי מערכת התקדמות מלאה.

### מפגש 6: פלייטסט ושיפור

תן למישהו לשחק בלי להסביר יותר מדי. תעד מה קרה, נתח עם AI, שנה דבר אחד מרכזי ובדוק שוב.

---

## הערה חשובה על עבודה עם AI

AI מצוין ביצירת אפשרויות, כתיבת קוד ראשוני, ניתוח, סימולציה והצעת חלופות. הוא פחות טוב בידיעה אם משהו באמת כיף.

השילוב החזק הוא:

```text
אתה מגדיר חזון וטעם
        ↓
AI מציע, מפרק ובונה מהר
        ↓
אתה משחק ובודק עם אנשים אמיתיים
        ↓
AI עוזר לנתח ולשפר
        ↓
חוזרים על הלופ
```

המטרה היא לא לבקש מה־AI "תעשה לי משחק טוב", אלא להשתמש בו כדי לקבל החלטות עיצוב טובות יותר, לבנות אב־טיפוס מהר יותר, וללמוד מהר יותר מהפלייטסטים.
