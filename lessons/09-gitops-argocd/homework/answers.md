# שיעור 9 — תשובות (ד6)

1. ה-runner רץ בשרתים של GitHub, וה-cluster שלי רץ ב-Docker Desktop במחשב שלי. אין ל-runner דרך להגיע אליו, וגם לא הייתי רוצה לתת לו את ה-kubeconfig. לכן Argo CD רץ בתוך ה-cluster ומושך מ-Git (pull), במקום שה-pipeline ידחוף (push).

2. Sync status אומר אם מה שב-cluster זהה למה שכתוב ב-Git. Health status אומר אם המשאבים עובדים. דוגמה: ב-Git תגית שלא קיימת ב-ghcr. ‏Argo CD מסנכרן, אז זה Synced, אבל ה-pod ב-`ImagePullBackOff`, אז זה Degraded.

3. Argo CD לא מריץ `helm install`. הוא מריץ `helm template` ומחיל את ה-YAML בעצמו, ולכן Helm לא שומר release ב-namespace, ו-`helm list` ריק.

4. בלי `selfHeal` היו נשארים 4 pods של stats, ו-Argo CD היה מסמן OutOfSync ומחכה. רק sync, ידני או אוטומטי אחרי commit חדש, היה מחזיר את המספר ל-2.

5. כי Git הוא מקור האמת. `helm rollback` או הכפתור משנים רק את ה-cluster, ו-selfHeal מחזיר מיד את מה שכתוב ב-Git. ‏`git revert` יוצר commit חדש, אז רואים בהיסטוריה מה בוטל ולמה, ו-Argo CD מסנכרן אליו.

6. push שנעשה עם `GITHUB_TOKEN` לא מפעיל ריצות חדשות של workflows. GitHub עושה את זה בכוונה, כדי למנוע בדיוק לולאה כזאת.

7. כדי שהתגית תיכתב ב-Git רק אחרי ששלושת ה-images כבר ב-`ghcr.io`. בלי `needs`, ‏deploy היה רץ במקביל, Argo CD היה מנסה למשוך image שעוד לא קיים ומקבל `ImagePullBackOff`. אם ה-build נכשל, התגית השבורה הייתה נשארת ב-Git.

8. מסתכלים ב-Git: ב-`values-registry.yaml` כתובה התגית שרצה, וה-commit האחרון `Deploy <תגית>` מראה מתי עלתה. אפשר לראות את זה גם באתר של Argo CD: Synced ל-commit הזה.
