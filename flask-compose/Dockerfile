FROM python:3.12 AS builder
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir --prefix=/install -r requirements.txt

# Next stage, different from above, anything not copied from above explicitly below is lost at the end.
FROM python:3.12-slim
WORKDIR /app
COPY --from=builder /install /usr/local
COPY . .
# Purely metadata, you still have to specify port with -p command during docker run / build
EXPOSE 5000
CMD ["python", "app.py"]
