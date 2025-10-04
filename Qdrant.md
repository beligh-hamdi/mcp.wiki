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
          env:
            - name: QDRANT__SERVICE__API_KEY
              valueFrom:
                secretKeyRef:
                  name: qdrant-secret
                  key: api-key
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


### Workloads -> Secrets

```
name: qdrant-secret

key: api-key

value: 7a23bae062bd5815606a7ced63ec81db286d840bb85619d0fce61809df4cf04d

```


QDRANT__SERVICE__API_KEY: "7a23bae062bd5815606a7ced63ec81db286d840bb85619d0fce61809df4cf04d"



https://medium.com/@fadil.parves/qdrant-self-hosted-28a30106e9dd

https://sliplane.io/blog/self-hosting-qdrant-with-docker-on-ubuntu-server