# Namespace
```
kubectl create namespace note-taker
```

# Secret (config/secret.yaml):

```
kubectl apply -f config/secret.yaml
```

# Base de datos (database/):

```
kubectl apply -f database/).
```

# Backend (backend/):

```
kubectl apply -f backend/).
```

# Frontend (frontend/ — una vez crees sus manifiestos deployment.yaml y service.yaml):

```
kubectl apply -f frontend/).
```

# Ingress (network/ingress.yaml):

```
kubectl apply -f network/ingress.yaml
```
