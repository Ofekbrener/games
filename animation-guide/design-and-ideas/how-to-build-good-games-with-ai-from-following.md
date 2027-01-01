# איך לבנות משחקים טובים עם AI
## רעיונות, אנימציות, סאונדים ו־Game Feel — מהעמודים שאתה עוקב אחריהם באינסטגרם

נוצר: 19 בדצמבר 2026  
מבוסס על בדיקת רשימת העוקבים־אחריהם בחשבונות @ofekbrener ו־@ofeklifts, ועל הפוסטים האחרונים של העמודים הרלוונטיים.

---

## מה מצאתי

בדקתי את כל מי שאתה עוקב אחריו:

- **@ofekbrener:** 725 חשבונות
- **@ofeklifts:** 3 חשבונות, בלי עמודי פיתוח משחקים

### העמודים שבאמת רלוונטיים לבניית משחקים עם AI

| עמוד | מה הוא נותן לך | למה הוא חשוב |
|---|---|---|
| [@ludo.ai](https://www.instagram.com/ludo.ai/) | יצירת נכסי משחק עם AI: ספרייטים, אנימציות, מודלים תלת־ממדיים, SFX, מוזיקה, קולות, וידאו ורעיונות למשחקים | זה הכלי המרכזי שלך לנכסים, אנימציה וסאונד במקום אחד |
| [@game_feel_prompts](https://www.instagram.com/game_feel_prompts/) | אותה סצנה ב־6 גרסאות אפקט, עם פרומפטים להעתקה ל־AI | מלמד אותך לא לבקש "אפקט יפה", אלא להשוות בין 6 פתרונות מדויקים |
| [@ui_motion_prompts](https://www.instagram.com/ui_motion_prompts/) | דפוסי תנועה ל־UI עם פרומפטים וקוד | חשוב לתפריטים, כפתורים, חנות, מספרים, כרטיסים ומסכי ניצחון |
| [@motionbykrit](https://www.instagram.com/motionbykrit/) | פירוק Game Feel לחמישה צעדים: מדורה, כרטיס, מים, דיאלוג, בנייה, Level Up, כרייה, מהירות וקפיצה | מלמד איך להפוך פעולה שטוחה לחוויה חיה בעזרת צורה, אור, חלקיקים, סאונד ותזמון |

### עמודים סמוכים, לא בדיוק AI־משחקים

| עמוד | מה מצאתי |
|---|---|
| [@itay3.d](https://www.instagram.com/itay3.d/) | אמן תלת־ממד, מעצב שלבים ומפתח משחקים. יש לו [ArtStation](https://www.artstation.com/itayzur1) ומשחק פלטפורמה ב־Unity בשם JumpQuest ב־[itch.io](https://itay01302gmailcom.itch.io/jumpquest). שימושי להשראה בתלת־ממד ובעיצוב שלבים, לא כעמוד AI. |
| [@avnerhaddad](https://www.instagram.com/avnerhaddad/) | בביו כתוב Game Dev Co Founder, אבל העמוד עצמו הוא בעיקר פאוורליפטינג. |
| [@shaibarak42](https://www.instagram.com/shaibarak42/) | בביו: AI Designer ו־Web Developer. הפוסטים האחרונים אישיים, לא מדריכי משחקים. |
| [@ai_arik_ariav](https://www.instagram.com/ai_arik_ariav/) | AI כללי בעברית, הרצאות וסרטונים. לא ממוקד משחקים. |
| [@jullshe.art](https://www.instagram.com/jullshe.art/) | בביו: איורים בסגנון משחקי ואפל. הפוסטים האחרונים אישיים, לכן זה יותר השראה ויזואלית מאשר מקור לימוד. |

הערה: את @thegamedevatlas, שממנו הגיע הריל במדריך הקודם, שמרת אבל אתה לא עוקב אחריו כרגע לפי הרשימה שנבדקה.

### קישורים שימושיים מהביו של העמודים

- Ludo AI: http://www.ludo.ai/ig
- פרומפטים חינמיים של Game Feel: https://game-feel-prompts.pages.dev/
- פרומפטים וקוד של UI Motion: https://ui-motion-prompts.pages.dev/
- YouTube של Motion by Krit: http://youtube.com/@motionwithkrit
- חבילת SFX של Motion by Krit: https://motionwithkrit.itch.io/game-feel-sfx-pack

---

## הרעיון המרכזי: משחק טוב לא נבנה מפרומפט אחד

הטעות הכי נפוצה בבניית משחק עם AI היא לבקש:

```text
Make me a fun game about a knight fighting monsters.
```

התוצאה בדרך כלל נראית טוב בתמונה, אבל מרגישה שטוחה במשחק.

השיטה שעולה מהעמודים שאתה עוקב אחריהם היא אחרת:

```text
רעיון קטן וברור
    ↓
לופ מרכזי שאפשר לשחק תוך דקה
    ↓
נכסים עקביים באותו סגנון
    ↓
אנימציות למצבים החשובים
    ↓
סאונד לכל פעולה חשובה
    ↓
Game Feel: תגובה מיידית, חלקיקים, רעידת מצלמה, Hit Stop
    ↓
UI שזז ומגיב
    ↓
פלייטסט, שינוי אחד, בדיקה חוזרת
```

AI מאיץ כל שלב, אבל אתה עדיין צריך להחליט מה כיף, מה ברור ומה מיותר.

---

# חלק 1: רעיונות למשחקים

## איך לבחור רעיון שאפשר באמת לסיים

רעיון טוב לפרויקט AI ראשון צריך לעמוד בחמישה תנאים:

1. **פעולה מרכזית אחת:** קפיצה, ירי, בנייה, חפירה, התחמקות, איסוף, מיון או תזמון.
2. **החלטה מעניינת:** בטוח וקטן מול מסוכן וגדול, מהיר מול מדויק, התקפה מול הגנה.
3. **סשן קצר:** 60 שניות עד 5 דקות.
4. **נכסים מעטים:** דמות אחת, 2–3 אויבים, רקע אחד, כמה אייקונים.
5. **רגע "וואו" אחד:** פיצוץ, Level Up, פתיחת כרטיס נדיר, קומבו, בוס שמתעצבן או מבנה שקופץ למקום.

אם הרעיון דורש עולם פתוח, מלאי, דיאלוגים ארוכים, מולטיפלייר ו־50 שלבים — הוא גדול מדי לגרסה ראשונה.

## פרומפט ליצירת רעיונות

```text
Generate 12 small game ideas I can prototype with AI assistance.

Constraints:
- Platform: [WEB / PC / MOBILE]
- Engine: [GODOT / UNITY / PHASER / HTML CANVAS]
- Session length: 60 seconds to 5 minutes
- One core verb only
- Maximum assets: 1 hero, 3 enemies/obstacles, 1 background, 10 icons
- Must include one strong "juice moment": explosion, combo, level up,
  rare reward, boss enrage, perfect timing, or satisfying build placement
- Theme/mood: [ ]
- Avoid: open world, long story, inventory, multiplayer

For each idea:
1. Title and one-sentence pitch
2. Core loop in 4 steps
3. The interesting decision
4. Required sprites and animations
5. Required sound effects and music mood
6. The one juice moment
7. Why it can be prototyped in [TIME]
8. Biggest risk

Then rank the top 3 by fun potential, originality, and feasibility.
```

## 10 רעיונות קטנים שאפשר לבנות עם הכלים שלך

### 1. חמדן או חכם?

אוספים מטבעות בטוחים בצד אחד של המסך, ויהלומים מסוכנים ליד אויבים בצד השני. כל 10 שניות האויבים מהירים יותר.

- **אנימציה:** ריצה, איסוף, פגיעה, יהלום מנצנץ.
- **סאונד:** מטבע שעולה בפיץ' בכל קומבו, אזעקה לפני גל אויבים.
- **רגע וואו:** מגנט XP שמושך את כל הגבישים אליך.

### 2. כורה בחלל

חופרים מטה, בוחרים בין עפרה בטוחה לעפרה נדירה שמחממת את המקדחה. אם החום מגיע למקסימום, מפסידים חלק מהשלל.

- **אנימציה:** מקדחה רועדת, סדקים בסלע, אבנים עפות.
- **סאונד:** חפירה, שבירת סלע, צפצוף חום, פיצוץ קטן.
- **רגע וואו:** וריד זהב שמתפוצץ לחלקיקים.

### 3. בוס שמתעצבן

קרב בוס של 90 שניות. בכל פעם שהבוס יורד מתחת ל־30% חיים, הוא נכנס למצב Enrage ומשנה דפוס התקפה.

- **אנימציה:** שאגה, עיניים זוהרות, רעידת זירה, Afterimages.
- **סאונד:** שאגה, דופק, מכה כבדה, מוזיקה שמתגברת.
- **רגע וואו:** המילה ENRAGED נטרקת למסך אות אחרי אות.

### 4. מדורה אחרונה

שומרים על מדורה שלא תכבה בלילה. אוספים עצים, מגרשים צללים עם אור, ובוחרים אם לצאת רחוק בשביל עץ גדול.

- **אנימציה:** להבות, גיצים, עשן, צללים מתקרבים.
- **סאונד:** פצפוץ אש, רוח, ינשוף, צעדים בחושך.
- **רגע וואו:** זריקת בול עץ שמדליקה את כל המסך.

### 5. קלף נדיר

משחק קלפים מהיר שבו כל קלף נדיר נפתח באנימציה ארוכה יותר. צריך להחליט אם לשמור קלף בטוח או להמר על פתיחה נוספת.

- **אנימציה:** ריחוף, רעידה, היפוך איטי, פרץ אור, ברק הולוגרפי.
- **סאונד:** רשרוש, עליית מתח, פעמון נדירות, קהל קטן.
- **רגע וואו:** קלף Legendary שמקפיא את המסך לשנייה.

### 6. קפיצה למים

דמות קופצת לבריכות בגבהים שונים. ככל שהקפיצה מדויקת יותר, הנתז גדול יותר והניקוד גבוה יותר.

- **אנימציה:** Squash לפני קפיצה, Stretch באוויר, נתז, אדוות, בועות.
- **סאונד:** קפיץ, שריקה באוויר, Sploosh עמוק, טיפות.
- **רגע וואו:** קפיצה מושלמת שמרעידה את המצלמה קלות.

### 7. בונה כפר בדקה

מניחים בתים, עצים ובארות על גריד. כל מבנה נותן בונוס אם הוא ליד מבנה מתאים, אבל הזמן רץ.

- **אנימציה:** Ghost לפני הנחה, נפילה קטנה, Squash, אבק, חלונות נדלקים.
- **סאונד:** קליק עץ, Thud, פעמון בונוס, ציפורים.
- **רגע וואו:** שכונה שלמה נדלקת בבת אחת.

### 8. חנות של שיקויים

לקוחות מבקשים שיקוי בצבע ובצורה מסוימת. מערבבים מרכיבים מהר, אבל מרכיב נדיר נותן טיפ גדול ומסכן פיצוץ.

- **אנימציה:** בועות, ערבוב, בקבוק רועד, עשן צבעוני.
- **סאונד:** מזיגה, בועות, פקק, מטבעות, פיצוץ קטן.
- **רגע וואו:** שיקוי מושלם שזוהר ומקפיץ את הלקוח.

### 9. מגן אחרון

אויבים תוקפים מכל הכיוונים. מסובבים מגן כדי לחסום, וכל חסימה מושלמת טוענת מתקפת נגד.

- **אנימציה:** ניצוצות חסימה, מד מגן, הבהוב, גל הדף.
- **סאונד:** מתכת, צלצול חסימה מושלמת, שאגת מתקפת נגד.
- **רגע וואו:** חסימה אחרונה ב־1 HP שמקפיאה זמן.

### 10. מרוץ נגד הרוח

רצים על גגות, הרוח דוחפת לכיוונים משתנים. אפשר לקחת סיכון ולקפוץ רחוק בשביל קיצור.

- **אנימציה:** צעיף מתנופף, קווי מהירות, נחיתה עם אבק.
- **סאונד:** רוח שעולה עם המהירות, צעדים, נחיתה כבדה.
- **רגע וואו:** Gust שמעיף אותך מעל בניין שלם.

---

# חלק 2: נכסים עם Ludo AI

לפי הביו של @ludo.ai, הכלי מיועד ליצירת ספרייטים, אנימציות, מודלים תלת־ממדיים, SFX, מוזיקה, קולות, וידאו ורעיונות למשחקים. בפוסטים האחרונים הם הדגישו גם חיבור MCP לעוזרי AI כמו Claude ו־Cursor, כך שאפשר לבקש נכסים מתוך סביבת העבודה.

## סדר עבודה נכון לנכסים

### שלב 1: קבע סגנון אחד

לפני שיוצרים 30 נכסים, קבע:

- פיקסל־ארט / מצויר / Low Poly / תלת־ממד מסוגנן
- זווית מצלמה: Side-Scroll, Top-Down, Isometric
- פלטת צבעים: 5–8 צבעים מרכזיים
- עובי קו ורמת פירוט
- צבעי סכנה, פרס, שחקן ואויב

צור תמונת Reference אחת טובה, והשתמש בה כעוגן סגנון לכל שאר הנכסים.

### שלב 2: צור דמות בסיס אחת

אל תתחיל מאנימציה. קודם דמות סטטית ברורה:

- צללית קריאה גם בגודל קטן
- פנים וכיוון ברורים
- בלי פרטים קטנים שנעלמים במשחק
- רקע שקוף

### שלב 3: אנימציות לפי מצבים

לכל דמות, רשום מצבים לפני יצירה:

| מצב | מתי משתמשים | לופ? |
|---|---|---|
| Idle | עמידה | כן |
| Run/Walk | תנועה | כן |
| Jump | קפיצה | לא |
| Fall | נפילה | כן/לא |
| Attack | התקפה | לא |
| Hurt | פגיעה | לא |
| Death | מוות | לא |
| Celebrate | ניצחון | לא |

### שלב 4: אויבים ואובייקטים

כל אויב צריך צללית וצבע שונים מהשחקן. אם צריך לקרוא טקסט כדי להבין מה מסוכן, העיצוב לא ברור מספיק.

### שלב 5: רקע בשכבות

אחד הפוסטים האחרונים של Ludo הראה פירוק תמונה שטוחה לשכבות שקופות לפרלקס ב־Godot. העיקרון:

- שכבות רחוקות זזות לאט
- שכבות קרובות זזות מהר
- שכבת המשחק עצמה נשארת קריאה ונקייה

ערכי התחלה שהם הציעו ל־Parallax2D ב־Godot:

```text
Sky + mountains: 0.05
Mist:            0.20
Tower + bridge:  0.45
Path + sign:     0.70
Foreground:      1.15
```

### שלב 6: UI ואייקונים

פוסט נוסף של Ludo הדגיש ש־SVG מתאים לאייקונים, HUD, לוגו ותגים, כי הוא נשאר חד בכל גודל וקטן במשקל. לתמונות מצוירות, פיקסל־ארט ודמויות עדיף PNG או WebP.

כלל פשוט:

```text
אייקון / HUD / לוגו / תג  → SVG אם המנוע תומך היטב
דמות / רקע מצויר / פיקסל → PNG או WebP
```

## שלוש טעויות פיקסל־ארט ש־Ludo הזהירו מהן

1. **הגדלה של 150% או 175%:** חלק מהפיקסלים מוכפלים וחלק לא.
2. **פילטר Linear:** מורח את הקצוות החדים.
3. **ערבוב גדלי פיקסל:** גיבור ב־2x ליד אויב ב־1x וקיר ב־4x נראה חובבני.

התיקון:

- הקטן כל קובץ ל־1:1 אמיתי.
- בנה את הסצנה ב־1:1.
- הגדל את כל הסצנה ב־2x, 3x או 4x בלבד.
- השתמש ב־Nearest ב־Godot או Point ב־Unity.

## פרומפט לדמות עקבית

```text
Create a game sprite character with a consistent, readable style.

Character:
[WHO IS IT? ROLE, PERSONALITY, KEY PROP]

Art direction:
- Style: [16-BIT PIXEL ART / HAND-PAINTED 2D / LOW POLY]
- Camera/view: [SIDE-SCROLL / TOP-DOWN / ISOMETRIC]
- Palette: [LIST 5-8 COLORS]
- Silhouette: bold and readable at small size
- Outline: [THICK DARK / NONE / COLORED]
- Background: transparent
- No text, no watermark, no extra characters

Gameplay readability:
- Player color must stand out from enemies and background
- Danger elements use [RED/ORANGE]
- Rewards use [GOLD/MINT]
- Face and facing direction must be clear

Generate one clean base sprite first. Do not animate yet.
```

## פרומפט לאנימציית ספרייט

```text
Animate this exact character sprite. Keep the same character design,
palette, proportions, outline, and art style in every frame.

Animation:
- Action: [RUN / JUMP / ATTACK / HURT / IDLE]
- Direction: [RIGHT / LEFT / DOWN / UP]
- Loop: [YES/NO]
- Duration: [0.4-1.0 SECONDS]
- Frames: [8 / 12 / 16]
- Motion: [DESCRIBE START, MIDDLE, END]
- Exaggeration: clear anticipation, strong main pose, quick recovery
- Background: transparent
- Keep feet/base position stable unless the action requires movement

Export as a clean spritesheet with equal frame sizes and no text.
```

## פרומפט לרקע פרלקס

```text
Create a layered 2D game background in one consistent art style.

Setting:
[PLACE, TIME OF DAY, MOOD]

Camera:
[SIDE-SCROLL / TOP-DOWN]

Separate transparent layers:
1. Sky and far mountains
2. Mist / distant silhouettes
3. Midground landmarks
4. Ground path
5. Foreground plants/props

Rules:
- Gameplay area must stay readable
- No characters, no text, no UI
- Same palette and lighting across layers
- Layers must align when stacked
- Leave the center visually calm so sprites stand out
```

---

# חלק 3: אנימציות שמרגישות טוב

אנימציה טובה במשחק היא לא רק "הדמות זזה". היא מספרת לשחקן:

- מה עומד לקרות
- מה קרה עכשיו
- כמה כוח היה בפעולה
- האם הצליח או נכשל

## חמשת הצעדים של Motion by Krit

מהרילס של @motionbykrit עולה דפוס קבוע: לוקחים פעולה שטוחה ומוסיפים שכבות.

### דוגמה: מדורה

1. **צורה:** לשונות להבה גדולות, לבן־חם באמצע וכתום בקצוות.
2. **אור:** הילה חמה מהבהבת.
3. **גיצים:** ניצוצות עולים ונעלמים.
4. **סאונד:** רחש אש רך מתחת לכל השאר.
5. **תגובת עולם:** צללים רוקדים, דמות מתחממת, אויבים מתרחקים.

### דוגמה: פתיחת קלף נדיר

1. **Build-up:** הקלף מרחף ורועד, זהב דולף ממנו.
2. **Slow flip:** ההיפוך נתקע על הקצה ואז נטרק.
3. **Light burst:** הבזק וטבעת אור.
4. **Foil shine:** ברק צבעוני עובר על הקלף.
5. **סאונד ופרס:** עליית מתח, פעמון, מספרים וקונפטי.

### דוגמה: קפיצה למים

1. **Splash:** כתר מים במקום הנחיתה.
2. **Ripples:** טבעות מתפשטות ומנענעות סירה קרובה.
3. **Sound:** Sploosh עמוק ואז טיפות.
4. **Bubbles:** בועות עולות מהמקום שבו הדמות שקעה.
5. **תגובת עולם:** דגים בורחים, מצלמה רועדת קלות.

### דוגמה: דיאלוג חי

1. **Typewriter:** אותיות מופיעות אחת־אחת.
2. **Pauses:** עצירה קצרה בפסיק ובנקודה.
3. **Sound:** בליפ קטן לכל אות, בפיץ' שמתאים לדמות.
4. **Text effects:** מילים שמחות מתנופפות, מילים כועסות רועדות.
5. **פרצוף ותנועה:** הדמות מגיבה רגשית למשפט.

### דוגמה: הנחת מבנה

1. **Ghost:** עותק שקוף עוקב אחרי העכבר, ירוק אם אפשר ואדום אם לא.
2. **Drop:** המבנה נופל מרחק קטן, מתכווץ ומתייצב.
3. **Dust:** טבעת אבק.
4. **Sound:** Thud עץ ואבן.
5. **עולם חי:** חלונות נדלקים, אנשים יוצאים, ציפורים עפות.

## עקרונות אנימציה שצריך לזכור

### Anticipation — הכנה

לפני מכה גדולה, הדמות נמשכת אחורה. זה גם נותן תחושת כוח וגם מזהיר את השחקן.

### Squash and Stretch — כיווץ ומתיחה

- לפני קפיצה: הדמות מתכווצת.
- באוויר: הדמות נמתחת.
- בנחיתה: הדמות מתכווצת שוב ומתאוששת.

### Follow-through — המשך תנועה

צעיף, שיער, גלימה, חרב או אוזניים ממשיכים לזוז אחרי שהדמות עצרה.

### Easing — לא ליניארי

כמעט שום דבר לא צריך לזוז במהירות קבועה. תנועה טובה מאיצה, מאטה, קופצת או נטרקת.

### Hit Stop — הקפאה קצרה

בפגיעה חזקה מקפיאים את המשחק ל־30–100 מילישניות. המוח קורא את העצירה ככוח. אם זה ארוך מדי, זה מרגיש כמו לאג.

### Screen Shake — רעידת מצלמה

- קצרה: 100–300 מילישניות.
- דועכת: חזק בהתחלה, חלש בסוף.
- פרופורציונלית: מכה קטנה = רעידה קטנה, פיצוץ = רעידה גדולה.
- אם הכול רועד, שום דבר לא מרגיש גדול.

## שיטת 6 הגרסאות של Game Feel Prompts

העמוד @game_feel_prompts מציג אותה סצנה בשש גרסאות. זו שיטה מצוינת לעבודה עם AI:

1. בוחרים רגע אחד: פגיעה, חיים נמוכים, בוס מתעצבן, מגנט XP, ניצחון.
2. מבקשים 6 גרסאות שונות באמת.
3. משווים באותה סצנה.
4. בוחרים אחת או משלבים שתיים־שלוש.
5. מכווננים מספרים: זמן, גודל, תדירות, צבע, מרחק.

דוגמאות מהפוסטים האחרונים שלהם:

- **Boss Enrage:** גוון אדום וקיטור, גלי קול מהשאגה, עיניים עם שובלים, Afterimages, המילה ENRAGED נטרקת, קצה הזירה פועם.
- **Low Health:** וינייטה אדומה פועמת, לב דופק, צבעי עולם דוהים, מד חיים מהבהב, סדקים בפינות המסך, דמות מזיעה ומתנשפת.
- **XP Magnet:** גבישים מתעקלים פנימה, מערבולת, מתיחה ובליעה, סולם צלילים עולה, גל פולס, מיזוג לכדור אחד.
- **Taking Damage:** הדיפה לאחור, הבהוב, הבזק אדום, לב HUD נסדק, מספר נזק, Hit Stop עם Squash.

## פרומפט: 6 גרסאות לאפקט אחד

```text
Design 6 different game-feel versions of the same moment.

Moment:
[TAKING DAMAGE / LOW HEALTH / BOSS ENRAGE / LEVEL UP / VICTORY / COLLECTING XP]

Game context:
- Genre: [ ]
- Camera: [SIDE-SCROLL / TOP-DOWN / FIRST PERSON]
- Art style: [PIXEL ART / CARTOON / 3D]
- Current scene: [DESCRIBE WHAT IS ON SCREEN]
- Intended emotion: [PANIC / POWER / RELIEF / GREED / TRIUMPH]

For each version:
1. Name
2. Exact visual effect
3. Animation timing in milliseconds
4. Sound effect
5. Camera effect, if any
6. UI effect, if any
7. Numbers I can tune
8. Risk: how it could become annoying or unreadable

Make the 6 versions genuinely different, not recolors.
Then recommend the best single version and the best 2-effect combo.
```

---

# חלק 4: סאונדים ומוזיקה

סאונד הוא חצי מהתחושה. פעולה בלי סאונד מרגישה כאילו לא קרה כלום, גם אם האנימציה יפה.

## מפת סאונד למשחק קטן

לפני שמייצרים סאונדים, בונים טבלה:

| אירוע | סאונד | תחושה | הערות |
|---|---|---|---|
| לחיצת כפתור | קליק קצר | תגובה מיידית | וריאציית פיץ' קטנה |
| קפיצה | קפיץ/ווש עולה | קלילות | לא ארוך מדי |
| נחיתה | Thud רך | משקל | חזק יותר מנפילה גבוהה |
| איסוף מטבע | צלצול קצר | פרס | פיץ' עולה בקומבו |
| פגיעה באויב | מכה + מתכת | כוח | שכבות: גוף, חומר, הד |
| פגיעה בשחקן | חבטה נמוכה | סכנה | שונה בבירור מפגיעה באויב |
| חיים נמוכים | דופק | פאניקה | לא חזק מדי, לא מעצבן |
| Level Up | פעמון עולה | הישג | רגע חגיגה קצר |
| ניצחון | ג'ינגל קצר | סגירה | 1–3 שניות |
| הפסד | טון יורד | אכזבה | לא להעניש את השחקן באוזניים |
| רקע | רוח/יער/מערה | מקום | לופ שקט שלא מתחרה באפקטים |
| מוזיקה | לופ קצר | קצב ומצב רוח | מתגבר בקרב, נרגע בבטחה |

## כללי סאונד טוב

1. **כל פעולה חשובה מקבלת סאונד.** גם Hover בתפריט.
2. **שכבות:** מכה טובה היא לא צליל אחד. היא גוף נמוך + חומר + ניצוץ גבוה.
3. **וריאציית פיץ':** שינוי אקראי של כ־5–10% בכל השמעה מונע עייפות.
4. **קומבו עולה:** כל איסוף רצוף גבוה מעט מהקודם.
5. **חותכים שקט בתחילת הקובץ:** הסאונד חייב לנחות בדיוק עם האנימציה.
6. **לא הכול חזק:** אם כל צליל צועק, שום דבר לא חשוב.
7. **סאונד הוא מידע:** פיץ' יכול לסמן קומבו, קריטי, סכנה או נדירות.

## פרומפטים לסאונד ב־Ludo או בכלי אודיו אחר

### SFX לפעולה

```text
Create a short game sound effect.

Event: [JUMP / COIN COLLECT / SWORD HIT / EXPLOSION / LEVEL UP]
Game style: [CUTE PIXEL / DARK FANTASY / SCI-FI / CARTOON]
Emotion: [LIGHT / POWERFUL / DANGEROUS / REWARDING]
Duration: [0.2-1.0 SECONDS]
Layers: [BODY / MATERIAL / SPARKLE / TAIL]
No music, no voice, no background noise.
Clean start with no silence at the beginning.
Make it readable on laptop and phone speakers.
```

### מוזיקת רקע בלופ

```text
Create a looping game music track.

Scene: [MENU / EXPLORATION / COMBAT / BOSS / VICTORY]
Mood: [COZY / TENSE / HEROIC / MYSTERIOUS]
Genre/instruments: [CHIPTUNE / PIANO AND STRINGS / SYNTH / ORCHESTRAL]
Tempo: [BPM]
Duration: [30-60 SECONDS], seamless loop
Intensity: low enough to sit under sound effects
No vocals, no sudden loud peaks, no long intro.
```

### אווירה

```text
Create a looping ambience track for a game scene.

Place: [FOREST AT NIGHT / CAVE / SPACE STATION / RAINY CITY]
Sounds: [WIND, DISTANT OWL, WATER DROPS, SOFT MACHINES]
Mood: [SAFE / LONELY / DANGEROUS]
Duration: 20 seconds, seamless loop
Very quiet, no music, no voices, no sudden events.
```

### קול דמות

```text
Design a short character voice for a game.

Character: [AGE, PERSONALITY, SPECIES/ROLE]
Voice qualities: [WARM / CROAKY / BRAVE / NERVOUS / ROBOTIC]
Lines to record:
1. [GREETING]
2. [HURT]
3. [VICTORY]
4. [WARNING]
Keep each line short, clear, and usable during gameplay.
No background music or noise.
```

## מוזיקה אדפטיבית פשוטה

לא צריך מערכת מורכבת. שלוש שכבות מספיקות:

- **בטוח:** מלודיה שקטה.
- **מתח:** מוסיפים בס או פעימה.
- **קרב/בוס:** מוסיפים תופים וכלים חדים.

עוברים בין שכבות בהדרגה, לא בקטיעה.

---

# חלק 5: UI שמרגיש חי

העמוד @ui_motion_prompts מלמד עיקרון חשוב: פרומפט מעורפל נותן UI מעורפל. צריך לקרוא לתנועה בשם מדויק.

במקום:

```text
Make the menu feel nice.
```

בקש:

```text
Use a springy pop-in for the reward card, a count-up animation for coins,
a soft glow sweep on the rare item, and a squash press effect on buttons.
```

## תנועות UI שכדאי להכיר

- **Pop-in:** כרטיס קופץ פנימה עם Overshoot קטן.
- **Count-up:** מספר מטבעות נספר למעלה.
- **Per-digit roll:** ספרות מתגלגלות כמו מונה.
- **Glow sweep:** ברק עובר על פריט נדיר.
- **Confetti burst:** פיצוץ קונפטי בניצחון.
- **Squash press:** כפתור מתכווץ בלחיצה.
- **Lift and tilt:** כרטיס מתרומם ונטה בגרירה.
- **Jiggle and snap:** אייקון רועד קלות וננעל למקום.
- **Ring fill:** טבעת מתמלאת בלחיצה ארוכה.
- **Fade + blur:** רקע מתטשטש מאחורי חלון.

## פרומפט ל־UI של משחק

```text
Design the UI motion for this game screen.

Screen: [MAIN MENU / SHOP / LEVEL UP CHOICE / VICTORY / GAME OVER]
Game style: [ ]
Platform: [MOBILE TOUCH / PC MOUSE / CONTROLLER]
Main action the player must understand: [ ]

For each element — title, buttons, currency, reward card, background —
specify:
1. Entrance animation and timing
2. Hover/press feedback
3. Sound effect
4. What happens on success
5. What happens on failure or not enough currency
6. Easing curve: ease-out, spring, bounce, or snap

Keep the main action readable within 1 second.
Do not animate everything at once.
```

---

# חלק 6: שיטת בנייה מלאה, צעד אחר צעד

## יום 1: רעיון ולופ

- בחר רעיון קטן.
- כתוב לופ מרכזי ב־4 צעדים.
- הגדר רגש מרכזי אחד.
- הגדר מה לא בונים.

## יום 2: אב־טיפוס מכוער אבל משחקי

- צורות פשוטות, בלי נכסים יפים.
- תנועה, מטרה, ניצחון/הפסד, Restart.
- אם זה לא כיף בצורות, גרפיקה לא תציל את זה.

## יום 3: נכסים עקביים

- דמות בסיס ב־Ludo.
- אויב אחד או שניים.
- רקע אחד.
- אייקונים ל־HUD.

## יום 4: אנימציות

- Idle, Run, Jump, Attack, Hurt.
- בדוק שהרגליים לא מחליקות ושהצללית ברורה.
- הוסף Squash, Anticipation ו־Follow-through.

## יום 5: סאונד

- בנה מפת סאונד.
- צור SFX לפעולות המרכזיות.
- הוסף מוזיקת לופ ואווירה שקטה.
- בדוק עם אוזניות ובלי אוזניות.

## יום 6: Game Feel

- שיטת 6 הגרסאות לרגע אחד חשוב.
- Hit Stop, רעידת מצלמה, חלקיקים, הבהוב פגיעה.
- UI: כפתורים, מספרים, כרטיס פרס.

## יום 7: פלייטסט ותיקון

- תן לאדם אחר לשחק בלי להסביר.
- תעד איפה הוא נתקע ומה הוא ניסה לעשות.
- שנה דבר אחד מרכזי.
- בדוק שוב.

---

# חלק 7: פרומפט־על לכל הפרויקט

```text
You are my game development partner. Help me build a small, finished game
with AI tools, not a huge unfinished one.

Project:
- Idea: [ ]
- Genre: [ ]
- Platform: [ ]
- Engine: [GODOT / UNITY / PHASER / HTML CANVAS]
- Session length: [ ]
- Core verb: [ ]
- Intended player feeling: [ ]
- Art style: [ ]
- Time available: [ ]

Rules:
1. Protect the core loop. Challenge features that do not support it.
2. Build a greybox prototype before pretty assets.
3. Keep one consistent art style and palette.
4. Every important action needs animation, sound, and feedback.
5. Use the 6-variants method for key game-feel moments.
6. Prefer small testable steps. After each step, tell me how to test.
7. Watch for scope creep: no open world, inventory, multiplayer,
   or long story unless I explicitly approve it.
8. End each major answer with:
   - Next playable step
   - Assets needed
   - Sounds needed
   - What to playtest

Current stage: [IDEA / GREYBOX / ASSETS / ANIMATION / SOUND / JUICE / PLAYTEST]
Current problem: [ ]
```

---

# חלק 8: צ'ק־ליסט לפני שמפרסמים או מראים לחברים

## משחקיות

- [ ] מבינים מה לעשות תוך 10 שניות בלי הסבר ארוך.
- [ ] הפעולה המרכזית כיפית גם בלי פרסים.
- [ ] יש החלטה מעניינת אחת לפחות.
- [ ] אפשר להפסיד ואפשר להתחיל מחדש מהר.
- [ ] הקושי עולה בהדרגה.

## אנימציה

- [ ] Idle, תנועה, פעולה, פגיעה וניצחון/מוות קיימים.
- [ ] יש Anticipation לפני פעולות גדולות.
- [ ] יש Squash and Stretch ברגעים הנכונים.
- [ ] האנימציה לא מעכבת את השליטה.
- [ ] הצללית ברורה גם בגודל קטן.

## סאונד

- [ ] כל פעולה חשובה נשמעת.
- [ ] פגיעה בשחקן שונה מפגיעה באויב.
- [ ] קומבו עולה בפיץ'.
- [ ] מוזיקה לא מכסה אפקטים.
- [ ] אין שקט בתחילת קבצי SFX.
- [ ] אפשר להשתיק מוזיקה ואפקטים בנפרד.

## UI

- [ ] הכפתור החשוב ברור מיד.
- [ ] מספרים משתנים באנימציה, לא קופצים בלי הקשר.
- [ ] פרס נדיר מקבל רגע חגיגה.
- [ ] חיים נמוכים נראים ונשמעים.
- [ ] לא הכול זז בבת אחת.

## טכני

- [ ] פיקסל־ארט מוגדל רק במספרים שלמים, עם Nearest/Point.
- [ ] שמות קבצים ברורים: `hero_run_01.png`, `sfx_coin.wav`, `music_combat_loop.ogg`.
- [ ] יש גיבוי לפרויקט.
- [ ] בדקת זכויות שימוש בנכסים שנוצרו לפני פרסום מסחרי.
- [ ] המשחק רץ טוב על המכשיר שבו אנשים באמת ישחקו.

---

## סיכום קצר

מהעמודים שאתה עוקב אחריהם אפשר לבנות שיטה שלמה:

- **@ludo.ai** נותן לך נכסים, אנימציות, סאונדים, מוזיקה וקולות.
- **@game_feel_prompts** מלמד אותך להשוות 6 גרסאות של אותו רגע.
- **@ui_motion_prompts** מלמד אותך לקרוא לתנועת UI בשם מדויק.
- **@motionbykrit** מראה איך מפרקים תחושה טובה לחמישה צעדים: צורה, אור/חלקיקים, סאונד, תזמון ותגובת עולם.
- **@itay3.d** יכול לתת השראה לתלת־ממד, שלבים ומשחק Unity קטן שפורסם ב־itch.io.

הנוסחה:

```text
רעיון קטן + לופ ברור + נכסים עקביים + אנימציה עם כוונה
+ סאונד לכל פעולה + Game Feel מדוד + פלייטסט אמיתי
= משחק קטן שמרגיש גדול
```
