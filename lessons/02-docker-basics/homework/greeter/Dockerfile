# image בסיס של Python, עם גרסה מדויקת ולא latest
FROM python:3.11-slim

# תיקיית העבודה של האפליקציה בתוך ה-container
WORKDIR /app

# מעתיקים קודם רק את רשימת התלויות, כדי שה-cache של השכבה יעבוד
COPY requirements.txt .

# מתקינים את התלויות. אם נטפרי חוסמת, מוסיפים --trusted-host
RUN pip install --no-cache-dir -r requirements.txt

# רק עכשיו מעתיקים את הקוד עצמו, כדי ששינוי בו לא יבנה מחדש את ההתקנה
COPY app.py .

# מתעד שהאפליקציה מאזינה בפורט 8000 (לא פותח אותו בפועל)
EXPOSE 8000

# מריץ את השרת בצורת exec, כלומר בלי shell באמצע
CMD ["python", "app.py"]
