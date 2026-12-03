# שיעור 3 — חלק 2: תשובות

1. ירוצו שני containers, אחד לכל service. Compose בונה image לכל service שיש לו `build`, אז ייבנו שני images (`homework-greeter-he` ו-`homework-greeter-en`). ה-build השני מהיר, כי כל השכבות כבר ב-cache.

2. `http://localhost:9001/hello/Rivka` מחזיר `{"message":"Shalom, Rivka!"}`, ו-`http://localhost:9002/hello/Rivka` מחזיר `{"message":"Hello, Rivka!"}`.

3. פורט במחשב יכול להיות תפוס רק על ידי תהליך אחד, אז שני services על אותו פורט במחשב יתנגשו (`port is already allocated`). לכל container יש רשת משלו, ולכן 8000 בתוך כל אחד מהם לא מתנגש עם השני.

4. service שלישי:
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

5. greeter לא שומר שום מידע, אז אם ה-container נמחק לא הולך לאיבוד כלום. postgres שומר את הטבלאות בתיקייה `/var/lib/postgresql/data`, ובלי volume הן נמחקות יחד עם ה-container.
