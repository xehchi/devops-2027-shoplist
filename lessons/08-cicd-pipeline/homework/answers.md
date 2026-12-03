# שיעור 8 — תשובות (ד7)

1. CI: כל push נבדק ונבנה אוטומטית. Continuous Delivery: כל גרסה שעברה את הבדיקות מוכנה להתקנה, אבל מישהו מחליט מתי להתקין. Continuous Deployment: גם ההתקנה קורית לבד. ה-pipeline שלי עושה CI ו-Delivery: הוא בודק, בונה ומעלה images ל-`ghcr.io`, ואת `helm upgrade` הרצתי ביד.

2. אי אפשר להסתמך על משהו שנמצא רק במחשב שלי, כמו קובץ שלא עשיתי לו commit או image שכבר בנוי אצלי, ולכן אין "אצלי זה עובד". וגם אין שאריות מריצה קודמת שיכולות להסתיר תקלה: כל ריצה מתחילה מאפס.

3. כדי שלא ייבנו ויעלו images מקוד שלא עבר בדיקות. בלי `needs`, ‏`build` היה רץ במקביל ל-`test`. עם שגיאת תחביר ב-backend, ‏`test` היה נכשל, אבל image שבור כבר היה עולה ל-`ghcr.io`.

4. התגית של ה-commit לא משתנה, אז אני יודעת בדיוק איזה קוד רץ ב-cluster ויכולה לחזור לגרסה קודמת. ו-`latest` זזה בכל push: עם `imagePullPolicy: IfNotPresent` ה-cluster לא יוריד את הגרסה החדשה, ו-pods שונים יכולים להריץ גרסאות שונות.

5. GitHub יוצר לכל ריצה token זמני, `secrets.GITHUB_TOKEN`, וה-workflow מתחבר איתו ל-`ghcr.io` ב-`docker login`. ההרשאות שלו נקבעות ב-`permissions`, אצלי `packages: write`.

6. ב-Secrets של הריפו: Settings ← Secrets and variables ← Actions ← New repository secret, למשל `DOCKERHUB_TOKEN`. ה-workflow קורא אותו עם `${{ secrets.DOCKERHUB_TOKEN }}` בצעד ה-login, ו-GitHub מסתיר את הערך בלוג.

7. כל פקודה מחזירה exit code: ‏0 זה הצלחה, וכל מספר אחר זה כישלון. כש-`py_compile` מצא שגיאת תחביר הוא החזיר 1. ‏GitHub סימן את הצעד באדום, לא הריץ את הצעדים שאחריו, ו-`build` לא רץ.

8. התגית היא 7 התווים הראשונים של `GITHUB_SHA`, ו-`workflow_dispatch` רץ על אותו commit, אז התגית זהה. זו לא בעיה: אותו קוד מקבל אותה תגית, וה-image נדחף מחדש עם אותו תוכן.

9. העתקתי ביד את התגית מה-Summary והרצתי `helm upgrade` עם `--set` לכל סרוויס. הייתי רוצה שזה יקרה לבד אחרי כל ריצה ירוקה: שה-pipeline יכתוב את התגית ב-Git, וכלי בתוך ה-cluster (Argo CD) יתקין אותה.
