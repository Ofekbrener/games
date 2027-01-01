# אנימציות ונכסים — מהעמודים שאתה עוקב אחריהם

מתוך "איך לבנות משחקים טובים עם AI" (@ludo.ai, @game_feel_prompts, @ui_motion_prompts, @motionbykrit).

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
