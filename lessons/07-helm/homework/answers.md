# שיעור 7 — תשובות (ד9)

**ד6:** כשה-image של ה-backend היה שבור, האפליקציה המשיכה לעבוד. ה-pod החדש נתקע ב-`ErrImageNeverPull`, והישנים המשיכו לענות.

1. chart הוא האריזה: התבניות ו-`values.yaml`, בתיקייה `helm/shoplist`. release הוא התקנה אחת של ה-chart ב-cluster, עם שם וערכים משלה. בשיעור: ה-chart `./helm/shoplist` הותקן כ-release בשם `shop` ב-namespace `shop`.

2. ה-namespace נבחר בזמן ההתקנה, ולא אמור להיות קבוע בתוך ה-chart. במקומו כתוב בכל קובץ `{{ .Release.Namespace }}`, ואת ה-namespace יוצר `--create-namespace` בפקודת ה-install.

3. מ-`values.yaml` של ה-chart. Helm טוען קודם את `values.yaml`, ומעליו את הקובץ מ-`-f`. רק המפתחות שכתובים ב-`values-big.yaml` מוחלפים, וכל השאר, כמו `nodePort`, נשארים מ-`values.yaml`.

4. ה-Deployment מחליף pods בהדרגה (rolling update): הוא מוחק pod ישן רק אחרי שה-pod החדש מוכן. ה-pod החדש לא עלה אף פעם, אז הישנים נשארו, וה-Service המשיך להעביר אליהם בקשות.

5. כי Helm לא מוחק היסטוריה. rollback הוא עוד revision, עם התוכן של revision 2. כך רואים בהיסטוריה גם את התקלה וגם את החזרה אחורה.

6. `helm uninstall` היה מוחק גם את ה-PVC, ואיתו את הנתונים של postgres. בהתקנה מחדש היה נוצר PVC ריק, והמוצרים היו נעלמים.

7. המפתח `replica` לא קיים, אז Helm כתב `replicas:` בלי ערך. Kubernetes מתייחס לזה כאילו השדה חסר ומשתמש בברירת המחדל, 1. לכן אין שגיאה, אבל `values-big.yaml` לא ישפיע ותמיד יהיה pod אחד. מגלים את זה ב-`helm template`: רואים `replicas:` ריק.

8. זיכרון: אם postgres עובר את 512Mi, ה-container נהרג (`OOMKilled`) ו-Kubernetes מפעיל אותו מחדש. CPU: אם הוא צריך יותר מליבה אחת, הוא פשוט מואט (throttling). ההבדל הוא כי אפשר לחלק זמן CPU ולתת פחות, אבל אי אפשר לקחת חזרה זיכרון שכבר בשימוש.

9. גיבוי הוא משימה שרצה ונגמרת, ו-CronJob מריץ Job לפי שעה קבועה. Deployment אמור לרוץ כל הזמן: כשה-`pg_dump` היה מסתיים, Kubernetes היה מפעיל אותו מחדש שוב ושוב, והגיבויים היו ממלאים את הדיסק.
