### Storage -> PVC (PersisentVolumeClaims)

- qdrant-snapshots
- qdrant-storage


### Workloads -> Deployments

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

### Networking -> Services

```yaml
apiVersion: v1
kind: Service
metadata:
  name: qdrant
  namespace: beligh-hamdi-dev
spec:
  selector:
    app: qdrant
  ports:
    - name: http
      port: 6333
      targetPort: 6333
    - name: grpc
      port: 6334
      targetPort: 6334
  type: ClusterIP
```

### Networking -> Routes

```yaml
apiVersion: route.openshift.io/v1
kind: Route
metadata:
  name: qdrant-http
  namespace: beligh-hamdi-dev
spec:
  to:
    kind: Service
    name: qdrant
  port:
    targetPort: http
  tls:
    termination: edge
    insecureEdgeTerminationPolicy: Redirect
```

```yaml
apiVersion: route.openshift.io/v1
kind: Route
metadata:
  name: qdrant-grpc
  namespace: beligh-hamdi-dev
spec:
  to:
    kind: Service
    name: qdrant
  port:
    targetPort: grpc
  tls:
    termination: passthrough
```