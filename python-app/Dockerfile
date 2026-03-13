# Base image
FROM python:3.12-slim

# Repertoire de travail
WORKDIR /app

# Copie des fichiers
COPY requirements.txt .
COPY app.py .

# Installation des dépendances
RUN pip install --no-cache-dir -r requirements.txt

# Commande par défaut
CMD ["python", "app.py"]
