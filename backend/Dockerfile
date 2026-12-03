FROM python:3.12-slim
RUN apt-get update && apt-get install -y --no-install-recommends git \
    && rm -rf /var/lib/apt/lists/*
RUN git clone https://github.com/Allelore05/SSS2026.git /src
WORKDIR /src/backend
COPY requirements.txt . 

RUN python3 -m pip install -r requirements.txt
COPY . .
CMD ["fastapi", "run", "main.py", "--host", "0.0.0.0", "--port", "8000"]
EXPOSE 8000



