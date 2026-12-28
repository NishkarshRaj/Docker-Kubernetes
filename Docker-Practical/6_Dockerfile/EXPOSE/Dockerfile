FROM python:3-alpine
WORKDIR /app
COPY index.html .
EXPOSE 80
CMD ["python3", "-m", "http.server", "80", "--bind", "0.0.0.0"]
