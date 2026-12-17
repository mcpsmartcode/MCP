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
