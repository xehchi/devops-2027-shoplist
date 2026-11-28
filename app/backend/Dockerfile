# ShopList backend - Flask (Python)
FROM python:3.11-slim

WORKDIR /app

# requirements first, so the layer is cached and pip does not run again
# on every change to app.py
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY app.py .

EXPOSE 5000

CMD ["python", "app.py"]
