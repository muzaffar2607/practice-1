FROM python:3.12-alpine

WORKDIR /app

COPY reqs.txt .
RUN pip3 install -r reqs.txt

COPY . .

ENV ENV=PROD
ENV AUTHOR=STUDENT_NAME

EXPOSE 5000

CMD ["flask", "run", "--host", "0.0.0.0", "--port", "5000"]

