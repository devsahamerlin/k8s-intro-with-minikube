```shell
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: mongodb-pvc
  labels:
    app: mongodb
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 5Gi
  storageClassName: standard # Ensure this matches your cluster's storage class
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mongodb
  labels:
    app: mongodb
    component: database
spec:
  replicas: 1
  strategy:
    type: Recreate  # Prevents multiple pods from using the same PVC
  selector:
    matchLabels:
      app: mongodb
  template:
    metadata:
      labels:
        app: mongodb
        component: database
    spec:
      containers:
      - name: mongodb
        image: mongo:7.0 
        ports:
        - containerPort: 27017
          name: mongodb
        env:
        - name: MONGO_INITDB_ROOT_USERNAME
          valueFrom:
            secretKeyRef:
              name: mongodb-secret
              key: username
        - name: MONGO_INITDB_ROOT_PASSWORD
          valueFrom:
            secretKeyRef:
              name: mongodb-secret
              key: password
        volumeMounts:
        - name: mongodb-storage
          mountPath: /data/db
        resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "500m"
        livenessProbe:
          exec:
            command:
            - mongosh
            - --eval
            - "db.adminCommand('ping')"
          initialDelaySeconds: 30
          periodSeconds: 10
          timeoutSeconds: 5
          failureThreshold: 3
        readinessProbe:
          exec:
            command:
            - mongosh
            - --eval
            - "db.adminCommand('ping')"
          initialDelaySeconds: 10
          periodSeconds: 5
          timeoutSeconds: 5
          failureThreshold: 3
      volumes:
      - name: mongodb-storage
        persistentVolumeClaim:
          claimName: mongodb-pvc
---
apiVersion: v1
kind: Service
metadata:
  name: mongodb
  labels:
    app: mongodb
spec:
  selector:
    app: mongodb
  ports:
    - protocol: TCP
      port: 27017
      targetPort: 27017
      name: mongodb
  type: ClusterIP
  clusterIP: None  # Headless service for stable network identity
---
apiVersion: v1
kind: Secret
metadata:
  name: mongodb-secret
type: Opaque
stringData:
  username: admin
  password: changeme123
```

```shell
minikube status
minikube start

kubectl apply -f backend/pvc.yml
kubectl apply -f backend/secret.yml
kubectl apply -f backend/mongodb-deployment.yml
kubectl apply -f backend/backend.yml

kubectl port-forward svc/backend --address 0.0.0.0 5002:5002

kubectl apply -f frontend/frontend.yml
kubectl port-forward svc/frontend --address 0.0.0.0 80:80

kubectl get storageclass

kubectl get all -l app=mongodb

kubectl get pvc mongodb-pvc

kubectl describe pvc mongodb-pvc

kubectl get pv
```

### TroubleShouting

```shell
kubectl logs frontend-8686cc7dbb-q25q 
kubectl describe pod frontend-8686cc7dbb-q25q  
```