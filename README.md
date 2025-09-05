# Stack de Observabilidad en Kubernetes con Prometheus y Grafana

Este repositorio contiene un proyecto práctico para construir e implementar un stack de observabilidad desde cero. El objetivo es monitorear una aplicación Node.js desplegada en un clúster de Kubernetes local, utilizando Prometheus para la recolección de métricas y Grafana para su visualización.

## 🎯 Objetivo
El resultado final es un clúster de Kubernetes con una aplicación instrumentada, un servidor Prometheus que recolecta sus métricas y un dashboard en Grafana que las visualiza de forma clara e interactiva.

## 🛠️ Tecnologías Utilizadas
* **Kubernetes (Kind)**: Para crear un clúster local.
* **Docker**: Para containerizar la aplicación.
* **Node.js / Express**: Para la aplicación de ejemplo.
* **prom-client**: Librería para instrumentar la aplicación Node.js y exponer métricas.
* **Prometheus**: Para la recolección y almacenamiento de métricas.
* **Grafana**: Para la visualización de datos y creación de dashboards.

## 🏗️ Arquitectura
El flujo de datos sigue este camino:
```bash
[Usuario]--genera tráfico-->[App Node.js]--expone-->[/metrics]--scrapeado por-->[Prometheus]--usado por-->[Grafana Dashboard]
```
---

## 🚀 Cómo Replicar el Entorno

### 1. Prerrequisitos
Asegúrate de tener instalado en tu sistema:
* [Docker Desktop](https://www.docker.com/products/docker-desktop/)
* [Kind](https://kind.sigs.k8s.io/docs/user/quick-start/)
* [kubectl](https://kubernetes.io/docs/tasks/tools/)

### 2. Clonar el Repositorio
```bash
git clone https://github.com/cTapiaDev/demo-metricas-prometheus.git
cd demo-metricas-prometheus
```

### 3. Pasos de Instalación
Ejecuta estos comandos en orden desde tu terminal.
#### A. Crear el Clúster de Kubernetes
```bash
kind create cluster
```
#### B. Construir y Cargar la Imagen de la Aplicación
```bash
# Construye la imagen usando el Dockerfile del repositorio
docker build -t mi-app:v1 .

# Carga la imagen dentro del clúster Kind
kind load docker-image mi-app:v1
```
#### C. Desplegar la Aplicación
```bash
kubectl apply -f app-deployment.yaml
```
#### D. Desplegar Prometheus
```bash
# Crea el namespace para el monitoreo
kubectl create namespace monitoring

# Crea el ConfigMap con las reglas de scrapeo
kubectl create configmap prometheus-config -n monitoring --from-file=prometheus.yml=prometheus-config.yaml

# Despliega Prometheus (Deployment, Service y RBAC)
kubectl apply -f prometheus-deployment.yaml
```
#### E. Desplegar Grafana
```bash
kubectl apply -f grafana-deployment.yaml
```

### 4. Acceder a los Servicios
Para acceder a las interfaces web, necesitarás ejecutar comandos `port-forward` en terminales separadas.
#### A. Acceder a Prometheus
```bash
kubectl port-forward -n monitoring svc/prometheus-service 9090:9090
```
* **URL:** `http://localhost:9090`
#### B. Acceder a Grafana
```bash
kubectl port-forward -n monitoring svc/grafana 3000:3000
```
* **URL:** `http://localhost:3000`
* **Usuario:** `admin`
* **Contraseña:** `admin` (te pedirá cambiarla al primer inicio de sesión).
#### C. Generar Tráfico en la Aplicación
```bash
kubectl port-forward svc/mi-app-service 8080:8080
```
* **URL:** `http://localhost:8080` (refresca esta página varias veces para generar métricas).
---

## 🧹 Limpieza del Entorno
Para detener y eliminar todos los recursos creados, ejecuta los siguientes comandos:
```bash
# Elimina el clúster de Kubernetes y todo lo que contiene
kind delete cluster

# (Opcional) Elimina la imagen Docker de tu sistema
docker rmi mi-app:v1
```
