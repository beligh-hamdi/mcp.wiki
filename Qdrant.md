# Storage -> PVC (PersisentVolumeClaims)

- qdrant-snapshots
- qdrant-storage


# Workloads -> Deployments

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: qdrant
  namespace: beligh-hamdi-dev
spec:
  replicas: 1
  selector:
    matchLabels:
      app: qdrant
  template:
    metadata:
      labels:
        app: qdrant
    spec:
      containers:
        - name: qdrant
          image: qdrant/qdrant:latest-unprivileged
          ports:
            - containerPort: 6333
              name: http
            - containerPort: 6334
              name: grpc
          volumeMounts:
            - name: qdrant-storage
              mountPath: /qdrant/storage
            - name: qdrant-snapshots
              mountPath: /qdrant/snapshots
      volumes:
        - name: qdrant-storage
          persistentVolumeClaim:
            claimName: qdrant-storage
        - name: qdrant-snapshots
          persistentVolumeClaim:
            claimName: qdrant-snapshots
```

