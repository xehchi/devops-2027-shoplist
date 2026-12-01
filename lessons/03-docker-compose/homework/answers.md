# שיעור 3 — חלק 2: תשובות

### 1. בקובץ שכתבתן יש שני services מאותו image. כמה containers ירוצו? כמה images ייבנו?

**שני containers, image אחד.** כל service הוא container נפרד עם שם משלו ופורט משלו. אבל ה-`build: context:` זהה בשניהם — אותו Dockerfile ואותם קבצים — ולכן Docker בונה image אחד, נותן לו שם אוטומטי, ומריץ ממנו שני containers. בשנייה שבה כל אחד מהם מקבל `GREETING` אחר, הם מתנהגים אחרת.

---

### 2. מה תחזיר הכתובת `http://localhost:9001/hello/Rivka`? ומה `http://localhost:9002/hello/Rivka`?

```json
{"message":"Shalom, Rivka!"}
{"message":"Hello, Rivka!"}
```

אותו קוד בדיוק — ההבדל היחיד הוא משתנה הסביבה `GREETING`, שכל container מקבל אחר.

---

### 3. למה אי אפשר לתת לשני ה-services את אותו פורט במחשב, אבל אפשר לתת להם את אותו פורט בתוך ה-container?

הפורט **במחשב** הוא משאב יחיד: כל פורט יכול להיות תפוס על ידי תהליך אחד בלבד. אם שניהם ינסו להיפתח על 9001, השני ייכשל עם `port is already allocated`.

הפורט **בתוך ה-container** שייך ל-container עצמו. לכל container יש מרחב רשת משלו, ולכן `8000` של `greeter-he` ו-`8000` של `greeter-en` הם שני עולמות נפרדים שלא מתנגשים. ה-`-p` הוא בדיוק הגשר שביניהם.

---

### 4. רוצות להוסיף greeter שלישי בצרפתית (`Bonjour`, פורט 9003). מה בדיוק מוסיפים לקובץ?

מוסיפים service שלישי, באותה הזחה בדיוק כמו השניים הראשונים:

```yaml
  # greeter בצרפתית: עונה Bonjour, פתוח במחשב בפורט 9003
  greeter-fr:
    build:
      context: ../../02-docker-basics/homework/greeter
    environment:
      GREETING: Bonjour
    ports:
      - "9003:8000"
```

לא נוגעים בשני ה-services הקיימים — כל service עצמאי.

---

### 5. בקובץ שלכן אין `volumes`. למה greeter לא צריך volume, ו-postgres כן?

**greeter לא צריך** כי אין לו שום נתון שצריך לשרוד. הוא שומר הכל בזיכרון בלבד, ואם ה-container נמחק — אין מה לאבד. הוא חסר־מצב (stateless).

**postgres כן צריך** כי מסד הנתונים שומר קבצים על הדיסק שבתוך ה-container. אחרת, ברגע שעושים `docker compose down`, ה-container נמחק — ואיתו כל הטבלאות והמוצרים. ה-volume מחזיק את התיקייה `/var/lib/postgresql/data` **מחוץ** ל-container, כך שהיא נשארת גם כשה-container נעלם.
