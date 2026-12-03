# שיעור 2 — חלק 2: תשובות

1. מהתיקייה הראשית של הריפו:
   ```shell
   docker build -t greeter:v1 lessons/02-docker-basics/homework/greeter
   ```

2. ```shell
   docker run -d -p 9000:8000 --name greeter greeter:v1
   ```
   השרת ב-`app.py` מאזין בפורט 8000, ולכן מחברים את 9000 במחשב ל-8000 ב-container.

3. מוסיפים משתנה סביבה עם `-e GREETING=Shalom`:
   ```shell
   docker run -d -p 9000:8000 --name greeter -e GREETING=Shalom greeter:v1
   ```

4. `{"message":"Shalom, Rivka!"}`

5. `FROM`, `WORKDIR`, `COPY requirements.txt` ו-`RUN pip install` יסומנו `CACHED`, כי לא השתנה בהם כלום. `COPY app.py` ירוץ מחדש כי הקובץ השתנה, וגם כל מה שאחריו. בגלל ש-`app.py` מועתק אחרי ההתקנה, שינוי בקוד לא מריץ שוב את `pip install`.
