# MCP
מערכת לניהול המשרד שלנו

## אירוח ונתונים
האתר מתארח ב-Firebase Hosting והנתונים נשמרים ב-Firestore (תוכנית Spark החינמית).
הכניסה היא עם חשבון Google, ורק מיילים שמופיעים ב-`firestore.rules` מקבלים גישה.

### הקמה בפעם הראשונה
1. יוצרים פרויקט ב-https://console.firebase.google.com
2. Build > Firestore Database > Create database (מיקום: eur3 או europe-west).
3. Build > Authentication > Get started > Sign-in method > Google > Enable.
4. Project settings > Your apps > Web app (`</>`), ומעתיקים את ה-config לקובץ `firebase-config.js`.
5. מכניסים את המיילים המורשים לקובץ `firestore.rules`.
6. מתקינים את הכלי ומעלים:
   ```
   npm install -g firebase-tools
   firebase login
   firebase use --add
   firebase deploy
   ```

### עדכון האתר
אחרי שינוי בקבצים: `firebase deploy`
אחרי שינוי ברשימת המיילים בלבד: `firebase deploy --only firestore:rules`

## שעות הטמעה
המודול **שעות הטמעה** מציג את השעות של כל הסמינרים. השרת של כל סמינר שולח אליו עדכונים ישירות ל-Firestore, בלי Cloud Functions, ולכן מספיקה תוכנית Spark החינמית.

### הפעלה (פעם אחת)
`firebase deploy` מעלה גם את האתר וגם את חוקי האבטחה. צריך את שניהם.

### חיבור סמינר
1. במודול שעות הטמעה: **חיבור סמינר**, ושומרים.
2. מעתיקים את שתי השורות שמופיעות אל `backend/.env` בשרת של הסמינר, ומפעילים אותו מחדש.

לכל סמינר מפתח משלו. עם המפתח אפשר רק לעדכן את השעות של אותו סמינר, ואי אפשר לקרוא שום נתון. המפתחות נשמרים רק ב-Firestore ובקובץ הגיבוי, ואסור להעלות אותם לריפו. מחיקת הסמינר מהמודול מבטלת את המפתח שלו.

### מבנה הנתונים
- `hours/{key}`: סמינר מחובר (שם והערות). המזהה הוא המפתח.
- `hoursSync/{key}`: העדכון האחרון. `payload` הוא JSON כטקסט, במבנה שמתועד ב-`docs/CONFIGURATION.md` של seminarbeclick, ו-`receivedAt` הוא זמן השרת.
