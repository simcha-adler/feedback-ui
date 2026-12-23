# Changelog

## 1.6.1

- לחיצת Enter שפותחת דיאלוג לא מאשרת אותו. שאר אותה לחיצה נבלע עד שחרור המקש; Enter הבא מאשר כרגיל.

## 1.6.0

- ניגודיות: `prefers-contrast: more` מחזק גבול, טקסט משני וטבעת פוקוס. `data-fb-contrast="more"` או `"normal"` על `.fb-container` או אב כופה. `forced-colors` נשאר על צבעי המערכת.
- מתג כבוי: המסילה בצבע הגבול, והעיגול בצבע הטקסט עם צל קל. במצב דולק העיגול נשאר בהיר.

## 1.5.0

- `form`: Enter בשדה טקסט או במתג עובר לשדה הבא, ובשדה האחרון שולח. ב־`textarea` Enter יורד שורה. ב־`select` Enter פותח את הרשימה. Ctrl+Enter ו־Cmd+Enter שולחים מכל שדה.
- `form`: אחרי עזיבת שדה לא תקין מופיעה שורת הסבר מתחתיו. ערך תקין מסיר אותה. בשליחה מופיעות השורות על כל השדות הלא תקינים. `prompt` לא השתנה.

## 1.4.0

- שדה `checkbox` בטופס מוצג כמתג ברוחב השורה. ה־input נשאר `type="checkbox"`, והערך נשאר `true` / `false`.
- `dist/feedback.js` (ה־ESM ל־`import`) לא ממוזער ובלי sourcemap. `dist/feedback.min.js` נשאר ממוזער עם sourcemap, לתגית סקריפט. `dist/feedback.js.map` הוסר.

## 1.3.0

- `urgent: true` על אובייקט דיאלוג — מציג את הקריאה עכשיו. הדיאלוג הפתוח יורד מהמסך בלי לפתור את ה־Promise (שדות נשמרים) וחוזר אחרי שהדחוף נסגר. מחרוזת לא מפעילה. עדיין דיאלוג אחד ב־`showModal`.

## 1.2.2

- `closeOnBackdrop: true` — עמעום רקע עדין ובלי blur (מחלקה `fb-close-on-backdrop`). בלי הדגל העמעום נשאר כפי שהיה.

## 1.2.1

- README באנגלית לדף npm. עברית ב־`README.he.md`.

## 1.2.0

- `closeOnBackdrop` אופציונלי על אובייקט דיאלוג. ברירת מחדל: הרקע לא סוגר. עם הדגל: סגירה בערך הביטול, רק אם press ו־release שניהם על הרקע.
- `Feedback.setToastPosition` / `getToastPosition` — שישה מיקומים (`top|bottom`-`start|center|end`). ברירת מחדל `bottom-center`.
- `vars` על אובייקט דיאלוג — משתני CSS למופע הזה בלבד (`--fb-dialog-max`, `--fb-primary`, …). ערך מחרוזת כמו בגיליון, בלי המרת מספרים. לא דולף לתור הבא. לא על טוסטים.
- הודעות ולידציה של `prompt`/`form` ממילון `feedbackLocale` (`validationRequired`, `validationType`, …), לא משפת הדפדפן.
- `form` / `prompt`: רק טיפוסי קלט בסיסיים; ערך חזרה פרימיטיב בלבד. `type` לא ברשימה → דחיית ה־Promise בבנייה.

## 1.1.0

- `Feedback.setLocale` / `getLocale` — מילון טקסטים מובנים. ברירת מחדל עברית; `'en'` מובנה; שפה אחרת כאובייקט `feedbackLocale`.
- קטלוג לא ממוזער: `src/feedback.locales.js` → `dist/feedback.locales.js`, ייצוא `@simcha-adler/feedback-ui/locales`.

## 1.0.0

- דיאלוגים (`alert` / `confirm` / `prompt` / `menu` / `selector` / `form`) עם תור, טוסטים, ESM + IIFE.
- `alert` / `confirm` / `prompt` מקבלים מחרוזת או אובייקט. אין `simple*`.
- `size`: `sm` | `md` | `lg` לכל דיאלוג (`md` כברירת מחדל).
- `Feedback.closeAll()` — סגירת הדיאלוג הפתוח וריקון התור. טוסטים לא נסגרים.
