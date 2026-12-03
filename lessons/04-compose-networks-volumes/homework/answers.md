# שיעור 4 — תשובות (ד10)

1. stats מגיע ל-backend דרך הרשת ש-Compose יוצר, לפי השם: `http://backend:5000`. בשביל זה לא צריך `ports`. הדפדפן לא מגיע ל-backend ישירות: הוא פונה ל-Nginx ב-`localhost:8080`, ו-Nginx מעביר את בקשות `/api/` ל-backend.

2. אחרי `down` ו-`up` המוצרים נשארים, כי הם ב-named volume `postgres-data`, ו-`down` לא מוחק volumes. `down -v` מוחק גם את ה-volume, ובהפעלה הבאה postgres מתחיל עם מסד ריק.

3. זה bind mount: בצד שמאל יש נתיב לקובץ במחשב (`../sql/init.sql`), ולא שם של volume. אם משנים את `init.sql` אחרי שהמסד נוצר, לא קורה כלום: postgres מריץ את הקבצים ב-`/docker-entrypoint-initdb.d` רק כשתיקיית הנתונים ריקה. כדי שהשינוי ייכנס צריך `down -v` ו-`up`.

4. הרשת: `docker_default`, וה-volume: `docker_postgres-data`. Compose נותן לפרויקט את שם התיקייה שבה נמצא הקובץ (`docker`), ומוסיף אותו לפני כל שם. לרשת הוא מוסיף `_default`, ול-volume את השם שכתבנו בקובץ.

5. ב-image הסופי יש Nginx, את הקבצים הבנויים מ-`/app/dist` ואת `nginx.conf`. אין בו Node, `build.js` או קבצי המקור. אין `CMD` כי הוא עובר בירושה מ-`nginx:1.30-alpine`. ל-stats לא צריך multi-stage כי אין לו שלב בנייה: הוא מריץ את `server.js` כמו שהוא, ובלי חבילות חיצוניות.

6. `single`: ‏101MB, `multi`: ‏101MB, `kitchen`: ‏244MB. `multi` ו-`single` כמעט באותו גודל כי שניהם מבוססים על `nginx:1.30-alpine`, וההבדל ביניהם הוא רק כמה קבצי טקסט קטנים. `kitchen` גדול כי יש בו את כל Node.

7. Nginx בוחר את ה-`location` עם הקידומת הארוכה ביותר שמתאימה, ו-`/api/stats` ארוך מ-`/api/`. בגלל הלוכסן בסוף `http://backend:5000/`, ‏Nginx מחליף את `/api/` ב-`/`, אז `/api/products` מגיע ל-backend בתור `/products`.
