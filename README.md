# shares – מאגר קבצים וגיבויי ROM

מאגר ציבורי לשיתוף ושמירת קבצים, סקריפטים וגיבויים.

## מה יש כאן

- קובצי ZIP של אפליקציות ופרויקטים (למשל `YtDownloader-debug.zip`, `app-debug-aligned-debugSigned.zip`, `MIDlet.rar`)
- שירים, סרטונים וקבצים שנוצרו בפרויקטים אחרים (`generated-song*.zip`, `generated-video*.zip`, `song*.zip`, `yout.zip` ועוד)
- צילומי מסך
- **סקריפטים לגיבוי מחיצות אנדרואיד** (`.sh`): גיבוי מחיצות מ-`/dev/block/bootdevice/by-name` לתיקיית `/storage/sdcard0/full_rom_backup_<תאריך>` באמצעות `dd`:
  - גרסה אחת שומרת קובץ `.img` גולמי
  - גרסה שנייה דוחסת את הגיבוי ב-`gzip`
  - שתיהן מדלגות על מחיצת `userdata` ודורשות root

## גיבוי אוטומטי יומי

ה-workflow `.github/workflows/upload_repo.yml` רץ בכל יום בשעה 03:00 UTC וגם בהפעלה ידנית:

- אורז את תוכן הריפו באמצעות `git archive` לקובץ `dist/shares.zip`
- יוצר Release בשם `daily-<run_id>` ומצרף אליו את ה-ZIP

## שימו לב

הריפו ציבורי – כל הקבצים שמועלים אליו גלויים לכל. אין להעלות מידע אישי, סיסמאות או מפתחות.
