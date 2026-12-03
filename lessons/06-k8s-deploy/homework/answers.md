# שיעור 6 — תשובות (ד10)

1. השמות ש-Compose נותן נגזרים משם התיקייה (`docker-backend`), ואנחנו רוצות שם קבוע שאנחנו בוחרות ושכתוב בקבצי ה-YAML. בלי `imagePullPolicy: Never`, ‏Kubernetes עלול לנסות להוריד את `shoplist-backend:local` מ-Docker Hub. שם אין image כזה, וה-pod יגיע ל-`ErrImagePull` / `ImagePullBackOff`.

2. הפקודה:
   ```shell
   kubectl get secret postgres-secret -n shoplist -o jsonpath="{.data.POSTGRES_PASSWORD}" | base64 -d
   ```
   התוצאה: `shoppass`. base64 הוא קידוד ולא הצפנה, ולכן כל מי שיכולה לקרוא את ה-Secret יכולה לפענח את הסיסמה בפקודה אחת. ה-Secret רק מפריד את הסיסמה מה-Deployment ומאפשר לתת לו הרשאות נפרדות.

3. `postgres-pvc.yml`: הנתונים נשמרים ב-PVC, וה-pod החדש מתחבר לאותו PVC. הפקודה `kubectl delete pvc postgres-pvc -n shoplist` הייתה מוחקת אותם (או מחיקה של כל ה-namespace).

4. ה-backend יכול לעלות לפני postgres, לא להצליח להתחבר, ולהיות מופעל מחדש עד ש-postgres מוכן. ה-readinessProbe על `/health` דואגת שה-pod לא ייכנס ל-endpoints של ה-Service, ולא יקבל בקשות, עד שהוא עונה.

5. בדפדפן הנורית של ה-backend נהייתה אדומה והמוצרים לא נטענו. ה-pods של backend לא נפלו, הם נשארו `1/1 Running`. `get endpoints backend` הראה `<none>`, כי ה-Service מחפש pods עם התווית `app: backnd` ואין pod כזה. ל-Service אין לאן להעביר בקשות.

6. משתני סביבה נקראים רק כשה-pod עולה, ולכן pod שכבר רץ לא רואה את השינוי ב-ConfigMap. הפתרון: `kubectl rollout restart deployment/backend -n shoplist`, שמעלה pods חדשים שקוראים את הערך החדש.

7. `namespace: shoplist` מופיע בכל קובץ חוץ מ-`namespace.yml`, ושם `shoplist` הוא השם של ה-namespace עצמו. כלומר בכל 12 הקבצים. בשביל עותק ב-`shoplist-test` צריך לשנות את כולם, וגם את ה-`nodePort` ב-`frontend-service.yml`, כי 30080 כבר תפוס. Helm פותר בדיוק את זה.

## בונוס

**ד11.** אחרי שינוי ה-image ל-`shoplist-frontend:multi`, ה-Deployment יצר pod חדש, וה-pod הישן נמחק רק אחרי שהחדש עלה (rolling update). לכן לא הייתה שנייה שבה האפליקציה לא עבדה. בתחתית הדף הופיעה שורת `Build:`.

**ד12.** עם readiness בלבד, backend שנתקע יוצא מה-endpoints ולא מקבל בקשות, אבל הוא נשאר תקוע ואף אחד לא מפעיל אותו מחדש. עם liveness, ה-kubelet רואה שהבדיקה נכשלה 3 פעמים, הורג את ה-container ומפעיל אותו מחדש. אסור ש-liveness יבדוק את postgres: אם postgres נופל, כל ה-pods של backend יופעלו מחדש בלולאה, וזה לא יעזור, כי הבעיה בכלל לא בהם.
