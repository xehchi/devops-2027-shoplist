# בוחן שיעור 3: אסתר סקיבין

1. ב
2. ג
3. reverse proxy הוא שרת שמקבל את הבקשות מבחוץ ומעביר כל אחת לשרת הפנימי המתאים. ב-ShopList זה Nginx, שמעביר ל-backend או ל-stats.
4. ב
5. היא מגיעה בנתיב `/products`. ב-`nginx.conf` כתוב `proxy_pass http://backend:5000/` עם לוכסן בסוף, ולכן Nginx מוריד את `/api/` מהנתיב.
6. כי אף אחד מבחוץ לא צריך לפנות אליו ישירות. Nginx מגיע אליו ברשת הפנימית של Compose לפי השם `backend`.
7. `down` מוחק את ה-containers ואת הרשת, וה-volumes נשארים. `down -v` מוחק גם את ה-volumes, ואיתם את המוצרים.
8. ב
9. `depends_on` רק קובע ש-postgres יתחיל לפני ה-backend, אבל לא מחכה שהוא יהיה מוכן לקבל חיבורים. בשביל זה צריך `healthcheck` ו-`condition: service_healthy`.
10. ב
11. הראשונה היא named volume ש-Docker מנהל, ושומרת את הנתונים של postgres. השנייה היא bind mount: קובץ מהמחשב שלנו (`init.sql`) שנכנס ל-container.
12. ב
13. `docker compose config`. היא מראה את השגיאה ואת מספר השורה.
14. כי הקובץ עולה ל-Git וכולם רואים אותו. שמים את הסיסמה בקובץ `.env` שלא עולה ל-Git (ב-`.gitignore`), ובקובץ ה-Compose כותבים `${POSTGRES_PASSWORD}`.
15. ב-`nginx.conf` יש הפניות ל-`backend` ול-`stats`. כשמריצים את ה-frontend לבד אין סרוויסים בשמות האלה, Nginx לא מוצא אותם (`host not found in upstream`) ולא עולה.
