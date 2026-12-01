# שיעור 2 — חלק 2: תשובות

### 1. איזו פקודה תבנה מה-Dockerfile image בשם `greeter` עם התגית `v1`? (מהתיקייה הראשית של הריפו.)

```shell
docker build -t greeter:v1 lessons/02-docker-basics/homework/greeter
```

`-t` נותן ל-image שם ותגית. הנתיב בסוף הוא תיקיית ה-context — המקום שממנו Docker מעתיק את הקבצים.

---

### 2. איזו פקודה תריץ אותו ברקע, בשם `greeter`, כך שבדפדפן נגיע אליו דרך `http://localhost:9000`?

```shell
docker run -d -p 9000:8000 --name greeter greeter:v1
```

`-d` מריץ ברקע, `--name` קובע את השם, ו-`-p 9000:8000` פותח את פורט 9000 במחשב ומעביר אותו לפורט 8000 בתוך ה-container — שם `app.py` מאזין.

---

### 3. מה צריך להוסיף לפקודה משאלה 2 כדי שהברכה תהיה `Shalom` במקום `Hello`?

מוסיפים משתנה סביבה עם `-e`:

```shell
docker run -d -p 9000:8000 --name greeter -e GREETING=Shalom greeter:v1
```

`app.py` קורא `os.environ.get('GREETING', 'Hello')` — כלומר בלי המשתנה ברירת המחדל היא `Hello`.

---

### 4. מה תחזיר הכתובת `http://localhost:9000/hello/Rivka` אחרי השינוי משאלה 3?

```json
{"message":"Shalom, Rivka!"}
```

הפונקציה `hello` מחזירה `f'{GREETING}, {name}!'` — כלומר הברכה מהמשתנה, פסיק, השם מהכתובת, וסימן קריאה.

---

### 5. שיניתן שורה ב-`app.py` ובניתן שוב. אילו שלבים יסומנו `CACHED`, ואילו ירוצו מחדש? למה?

**יסומנו `CACHED`:** `FROM`, `WORKDIR`, `COPY requirements.txt` ו-`RUN pip install`.

**ירוצו מחדש:** `COPY app.py`, `EXPOSE` ו-`CMD` (השניים האחרונים כמעט לא לוקחים זמן).

**הסיבה:** Docker בונה בשכבות. ברגע ששכבה משתנה, כל השכבות שאחריה נבנות מחדש — אבל אלה שלפניה נשארות ב-cache. מכיוון ש-`app.py` מועתק **אחרי** ההתקנה, שינוי בו לא מבטל את שכבת ה-`pip install`, שהיא האיטית. אילו היינו מעתיקים את `app.py` לפני ההתקנה, כל שינוי בקוד היה מריץ `pip install` מחדש.
