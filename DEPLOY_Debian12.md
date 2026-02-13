# Deploy ETL en Debian 12 (Docker)

## 1) Requisitos
- Debian 12 actualizado
- Docker y Docker Compose plugin

### Instalar Docker (resumen)
```bash
sudo apt-get update
sudo apt-get install -y ca-certificates curl gnupg
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/debian/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/debian $(. /etc/os-release && echo $VERSION_CODENAME) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin
```

## 2) Preparar directorios y configuración
```bash
sudo mkdir -p /home/fits/etl-data/etl_upsert
sudo mkdir -p /home/fits/etl-data/etl_analysis
sudo mkdir -p /home/fits/etl-data/etl_consol
```

Copiar `.env.example` a `.env` y ajustar credenciales/paths:
```bash
cp /home/fits/etl-deploy/.env.example /home/fits/etl-deploy/.env
```

## 3) Levantar stack
```bash
cd /home/fits/etl-deploy
docker compose up -d --build
```

## 4) Verificación rápida
```bash
curl -s http://127.0.0.1:3001/status | jq .
curl -s http://127.0.0.1:3002/status | jq .
curl -s http://127.0.0.1:3003/status | jq .
```

## 5) Integrar con etl-monitor (host)

Variables en el entorno del monitor (ejemplo con systemd):
```
ETL_DOCKER_BIN=docker
ETL_DOCKER_COMPOSE_BIN=docker\ compose
ETL_DOCKER_COMPOSE_FILE=/home/fits/etl-deploy/docker-compose.yml
ETL_DOCKER_PROJECT_DIR=/home/fits/etl-deploy
ETL_UPSERT_LOG_PATH=/home/fits/etl-data/etl_upsert/etl_upsert.log
ETL_CONSOL_SPEC_PATH=/home/fits/codigo/Desktop/etl_consol/tcode-spec.json
```

Reiniciar el monitor después de definir variables.

## 6) Logs y estado
```bash
docker compose ps
docker logs --tail 200 etl_upsert
docker logs --tail 200 etl_analysis
docker logs --tail 200 etl_consol
```
