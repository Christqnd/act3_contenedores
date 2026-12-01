# Despliegue en Kubernetes: Quarkus + Angular + PostgreSQL

Actividad 3 de la asignatura **Contenedores** del Máster en DevOps (UNIR). Lleva a **Kubernetes** la aplicación de tres capas de [`act2_contenedores`](https://github.com/Christqnd/act2_contenedores), que allí se ejecuta con Docker Compose.

## Componentes

| Carpeta | Recursos | Imagen |
|---|---|---|
| `database/` | `Deployment` de PostgreSQL, `Service` (5432) y `PersistentVolumeClaim` de 1 GiB | `christqnd2409/my-database` |
| `backend/` | `Deployment` de la API Quarkus y `Service` tipo `LoadBalancer` (8080) | `christqnd2409/my-backend` |
| `frontend/` | `Deployment` del frontend Angular y `Service` tipo `LoadBalancer` (80) | `christqnd2409/my-frontend` |
| `secrets/` | `Secret` con el usuario, la base y la clave de PostgreSQL | — |

- La base de datos y el backend leen las credenciales del `Secret` (`envFrom` y `secretKeyRef`), sin escribirlas en los `Deployment`.
- Los datos de PostgreSQL persisten en el volumen del `PersistentVolumeClaim`.

## Uso

```bash
# 1. Pon tu propia clave en secrets/db-secret.yaml
# 2. Despliega todo, en orden: secret → base de datos → backend → frontend
./deploy.sh
kubectl get pods,svc,pvc

# 3. Elimina el despliegue
./teardown.sh
```

Requisitos: un clúster de Kubernetes (Minikube, Kind o uno en la nube) y `kubectl`. Sin proveedor cloud, cambia los `Service` a `NodePort` o usa `minikube tunnel`.
