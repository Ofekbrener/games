# המשחק הראשון שלך ב־20 דקות — ״קפיצה למים״

בחרתי לך את רעיון 6 מהמדריך כי הוא הכי טוב להתחלה: פעולה אחת (תזמון), בלי אויבים, בלי מפה, אבל עם המון מקום לאנימציה וסאונד — בדיוק מה שביקשת.

**הלופ:** דמות על מקפצה. לוחצים כדי לקבוע עוצמה, משחררים, והיא עפה לבריכה. נחיתה במרכז = נתז ענק + ניקוד גבוה. פספוס = נתז קטן ומצחיק. 60 שניות, כמה שיותר קפיצות מדויקות.

## שלב 1 (5 דקות) — רק הלופ, בלי יופי
העתק ל־AI:

```text
Build a tiny browser game in one HTML file: "Pool Jump".
One button only: hold to charge jump power (show a power bar), release to jump.
The character flies in an arc into a pool. Score by landing distance from pool center:
perfect / good / miss. 60-second timer, score, restart button.
No images, simple shapes only. Make it playable first, pretty later.
```

עצור כאן ובדוק: האם כיף ללחוץ ולשחרר גם בלי גרפיקה? אם לא — שנה את מהירות הטעינה לפני שממשיכים.

## שלב 2 (5 דקות) — אנימציה
```text
Add animation only, don't change gameplay:
- squash before jump, stretch in the air
- anticipation: character crouches while charging, shakes at full power
- splash crown + ripples on landing, bigger splash = better score
- screen shake only on a perfect landing
```

## שלב 3 (5 דקות) — סאונד
```text
Add synthesized sounds with Web Audio (no files):
- rising pitch while charging
- whoosh on release, pitch rises with power
- splash: noise burst, bigger on perfect
- combo: each perfect in a row raises the success note by one semitone
```

## שלב 4 (5 דקות) — כוונון אחד
שנה **ערך אחד בלבד** ושחק שוב: מהירות טעינה, גודל אזור ה־perfect, או זמן המשחק. זה בדיוק התרגיל ממעבדת האב־טיפוס — ככה מרגישים איזון, לא מנחשים אותו.

## סיימת כש…
- [ ] אפשר לשחק סיבוב מלא בלי באגים
- [ ] כיבוי הסאונד מרגיש כמו משחק אחר לגמרי (מבחן ה־Game Feel מהמדורה)
- [ ] שלחת את הקובץ לחבר אחד ושאלת רק: ״הבנת מה לעשות בלי הסבר?״

הצעד הבא אחרי זה: אותו תהליך בדיוק על רעיון שלך — לא שלי.
