# שיעור 5 — תשובות

## חלק א — מפת ה-cluster

| רכיב | איפה הוא רץ (הנהלה / כל node) | מה הוא עושה, במשפט אחד | אנלוגיה |
|---|---|---|---|
| API server | הנהלה | הכניסה היחידה ל-cluster: כל פקודה, מ-`kubectl` או מרכיב אחר, עוברת דרכו | המזכירות של בית הספר |
| etcd | הנהלה | שומר את כל המצב של ה-cluster: מה צריך לרוץ ומה רץ | תיק התלמידים בארכיון |
| scheduler | הנהלה | מחליט על איזה node ירוץ כל pod חדש | רכזת המערכת, שמחליטה באיזו כיתה כל שיעור |
| controller manager | הנהלה | משווה כל הזמן בין מה שצריך לרוץ למה שרץ, ומתקן | סגנית המנהלת, שבודקת שבכל כיתה יש מורה |
| kubelet | כל node | מקבל הוראות מההנהלה ודואג שה-containers על ה-node שלו ירוצו | המורה בכיתה |
| container runtime | כל node | מוריד images ומריץ את ה-containers בפועל | הלוח והגיר: הכלים שבהם השיעור קורה |
| kube-proxy | כל node | מעביר בקשות שמגיעות ל-Service ל-pods שמאחוריו | השלטים במסדרון שמפנים לכיתה הנכונה |
| coredns | pods ב-namespace `kube-system`, על ה-nodes | מתרגם שם של Service לכתובת IP. זה אותו רעיון כמו "השם הוא הכתובת" ב-Compose | ספר הטלפונים של בית הספר |

## חלק ב — תרחישים

1. **scale.** `kubectl` שולח את הבקשה ל-API server, והוא שומר ב-etcd שצריך 4 pods. ה-controller manager רואה שיש 2 במקום 4, ויוצר שני pods חדשים. ה-scheduler משבץ כל pod חדש ל-node. ה-kubelet על ה-node מפעיל את ה-container דרך ה-container runtime, וכשהוא עולה ה-pod עובר ל-Running.

2. **שלוש בלילה.** ה-kubelet רואה שה-container יצא ומפעיל אותו מחדש באותו pod, וב-`RESTARTS` המספר עולה. אם הוא קורס שוב ושוב, הסטטוס יהיה `CrashLoopBackOff`, וה-kubelet מחכה יותר זמן בין ניסיון לניסיון. אם מוחקים את כל ה-pod, ה-controller manager רואה שחסר pod ל-Deployment ויוצר pod חדש, עם שם חדש.

3. **node נכבה.** אחרי זמן קצר ה-node מסומן `NotReady`, וה-pods שרצו עליו נוצרים מחדש על שני ה-nodes שנשארו (controller manager ו-scheduler). ב-Docker Desktop יש node אחד, והוא המחשב עצמו. אם המחשב נכבה, אין לאן להעביר את ה-pods, וכל ה-cluster למטה עד שהמחשב יידלק.

4. **מהכיתה לענן.** `imagePullPolicy: Never` לא יעבוד, כי על ה-nodes של EKS אין את ה-images שבנינו במחשב, וה-pods ייכשלו עם `ErrImageNeverPull`. צריך להעלות את ה-images ל-registry (ECR או ghcr) ולהשתמש ב-`IfNotPresent` או `Always`. ‏NodePort פותח פורט על ה-nodes בענן, ואין אליהם גישה מבחוץ כמו ל-`localhost`. צריך Service מסוג `LoadBalancer` או Ingress.

5. **pod בודד.** pod שנוצר עם `kubectl run` הוא pod לבד, ואין אף אחד שאחראי להחזיר אותו. ה-pod של `web` שייך ל-Deployment, וה-controller manager דואג שתמיד יהיה המספר שכתוב ב-`replicas`. כדי ש-stats יחזור תמיד, מריצים אותו כ-Deployment.

## בונוס

עם `replicas: 0` כל ה-pods של greeter נמחקים, אבל ה-Service נשאר, כי הוא משאב נפרד. אין לו אף pod מאחוריו, ולכן הדפדפן לא יקבל תשובה מ-`localhost:30090`.
