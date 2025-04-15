# Kubernetes Deployment

Deploying PaperMC in Kubernetes provides several benefits:

- High availability and recovery
- Easier scaling and resource management
- Integration with monitoring and logging systems
- Standardized deployment practices

This guide covers various Kubernetes deployment scenarios for your PaperMC server.

## Basic Kubernetes Deployment

Here's a simple StatefulSet deployment for PaperMC:

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: papermc
  labels:
    app: papermc
spec:
  serviceName: papermc
  replicas: 1
  selector:
    matchLabels:
      app: papermc
  template:
    metadata:
      labels:
        app: papermc
    spec:
      containers:
        - name: papermc
          image: lexfrei/papermc:latest
          imagePullPolicy: IfNotPresent
          ports:
            - containerPort: 25565
              protocol: TCP
              name: minecraft-tcp
            - containerPort: 25565
              protocol: UDP
              name: minecraft-udp
          volumeMounts:
            - name: data
              mountPath: /data
          resources:
            requests:
              memory: "4G"
              cpu: "1000m"
            limits:
              memory: "4G"
              cpu: "2000m"
  volumeClaimTemplates:
    - metadata:
        name: data
      spec:
        accessModes: ["ReadWriteOnce"]
        resources:
          requests:
            storage: 30Gi
---
apiVersion: v1
kind: Service
metadata:
  name: papermc
  labels:
    app: papermc
spec:
  type: LoadBalancer
  ports:
    - port: 25565
      targetPort: minecraft-tcp
      protocol: TCP
      name: minecraft-tcp
    - port: 25565
      targetPort: minecraft-udp
      protocol: UDP
      name: minecraft-udp
  selector:
    app: papermc
```

Save this as `papermc.yaml` and apply it with:

```bash
kubectl apply -f papermc.yaml
```

## Kubernetes with Dynmap

If you're using the Dynmap plugin, you'll need to expose port 8123 and potentially set up an Ingress:

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: papermc
  labels:
    app: papermc
spec:
  serviceName: papermc
  replicas: 1
  selector:
    matchLabels:
      app: papermc
  template:
    metadata:
      labels:
        app: papermc
    spec:
      containers:
        - name: papermc
          image: lexfrei/papermc:latest
          imagePullPolicy: IfNotPresent
          ports:
            - containerPort: 25565
              protocol: TCP
              name: minecraft-tcp
            - containerPort: 25565
              protocol: UDP
              name: minecraft-udp
            - containerPort: 8123
              protocol: TCP
              name: dynmap
          volumeMounts:
            - name: data
              mountPath: /data
          resources:
            requests:
              memory: "4G"
              cpu: "1000m"
            limits:
              memory: "4G"
              cpu: "2000m"
  volumeClaimTemplates:
    - metadata:
        name: data
      spec:
        accessModes: ["ReadWriteOnce"]
        resources:
          requests:
            storage: 30Gi
---
apiVersion: v1
kind: Service
metadata:
  name: papermc
  labels:
    app: papermc
spec:
  ports:
    - port: 25565
      targetPort: minecraft-tcp
      protocol: TCP
      name: minecraft-tcp
    - port: 25565
      targetPort: minecraft-udp
      protocol: UDP
      name: minecraft-udp
    - port: 8123
      targetPort: dynmap
      protocol: TCP
      name: dynmap
  selector:
    app: papermc
---
apiVersion: v1
kind: Service
metadata:
  name: minecraft-external
  labels:
    app: papermc
spec:
  type: LoadBalancer
  ports:
    - port: 25565
      targetPort: minecraft-tcp
      protocol: TCP
      name: minecraft-tcp
    - port: 25565
      targetPort: minecraft-udp
      protocol: UDP
      name: minecraft-udp
    - port: 8123
      targetPort: dynmap
      protocol: TCP
      name: dynmap-external
  selector:
    app: papermc
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: dynmap-ingress
  annotations:
    kubernetes.io/ingress.class: "nginx"
spec:
  rules:
    - host: map.example.com  # Change to your actual domain
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: papermc
                port:
                  name: dynmap
```

## Kubernetes with Plugins

You can use an init container to download plugins during pod initialization:

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: papermc
  labels:
    app: papermc
spec:
  serviceName: papermc
  replicas: 1
  selector:
    matchLabels:
      app: papermc
  template:
    metadata:
      labels:
        app: papermc
    spec:
      initContainers:
        - name: plugin-downloader
          image: curlimages/curl:latest
          command:
            - /bin/sh
            - -c
            - |
              mkdir -p /plugins-temp
              # Example plugin downloads
              curl -L -o /plugins-temp/Dynmap-3.7-beta-5.jar https://dev.bukkit.org/projects/dynmap/files/latest
              curl -L -o /plugins-temp/EssentialsX-2.21.0.jar https://github.com/EssentialsX/Essentials/releases/download/2.21.0/EssentialsX-2.21.0.jar
              # Add more plugins as needed
          volumeMounts:
            - name: plugins-volume
              mountPath: /plugins-temp
      containers:
        - name: papermc
          image: lexfrei/papermc:latest
          imagePullPolicy: IfNotPresent
          ports:
            - containerPort: 25565
              protocol: TCP
              name: minecraft-tcp
            - containerPort: 25565
              protocol: UDP
              name: minecraft-udp
            - containerPort: 8123
              protocol: TCP
              name: dynmap
          volumeMounts:
            - name: data
              mountPath: /data
            - name: plugins-volume
              mountPath: /data/plugins
          resources:
            requests:
              memory: "4G"
              cpu: "1000m"
            limits:
              memory: "4G"
              cpu: "2000m"
      volumes:
        - name: plugins-volume
          emptyDir: {}
  volumeClaimTemplates:
    - metadata:
        name: data
      spec:
        accessModes: ["ReadWriteOnce"]
        resources:
          requests:
            storage: 30Gi
```

## Resource Management with VPA

The Vertical Pod Autoscaler (VPA) can automatically adjust resource requirements based on usage:

```yaml
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
  name: minecraft-vpa
spec:
  targetRef:
    apiVersion: "apps/v1"
    kind: Deployment
    name: minecraft-server
  updatePolicy:
    updateMode: "Auto"
  resourcePolicy:
    containerPolicies:
      - containerName: "*"
        minAllowed:
          memory: "1Gi"
          cpu: "500m"
        maxAllowed:
          memory: "8Gi"
          cpu: "2"
```

This VPA configuration:
- Automatically adjusts CPU and memory requirements based on observed usage
- Sets minimum and maximum resource boundaries
- Helps optimize resource allocation for variable workloads

### VPA Prerequisites

To use VPA, you need to install the VPA components in your cluster:

```bash
git clone https://github.com/kubernetes/autoscaler.git
cd autoscaler/vertical-pod-autoscaler/
./hack/vpa-up.sh
```

## Using ConfigMaps for server.properties

You can use ConfigMaps to manage your server configuration:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: minecraft-config
data:
  server.properties: |
    server-port=25565
    motd=Kubernetes Minecraft Server
    max-players=20
    view-distance=10
    spawn-protection=0
    white-list=true
    enforce-whitelist=true
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: papermc
spec:
  # ... other configuration ...
  template:
    spec:
      containers:
        - name: papermc
          # ... other configuration ...
          volumeMounts:
            - name: data
              mountPath: /data
            - name: config
              mountPath: /data/server.properties
              subPath: server.properties
      volumes:
        - name: config
          configMap:
            name: minecraft-config
```

## Scheduled Backups with CronJobs

You can set up regular backups using Kubernetes CronJobs:

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: minecraft-backup
spec:
  schedule: "0 2 * * *"  # Every day at 2 AM
  jobTemplate:
    spec:
      template:
        spec:
          containers:
          - name: backup
            image: bitnami/kubectl:latest
            command:
            - /bin/sh
            - -c
            - |
              # Create timestamp for backup name
              TIMESTAMP=$(date +%Y%m%d%H%M%S)
              
              # Use kubectl to copy files from the minecraft pod
              PODS=$(kubectl get pods -l app=papermc -o jsonpath='{.items[0].metadata.name}')
              
              # Run backup command in the pod - we just create a timestamped backup 
              # in the container's own volume which is persisted
              kubectl exec $PODS -- sh -c "cd /data && tar -czf backup-$TIMESTAMP.tar.gz world world_nether world_the_end server.properties"
              
              echo "Backup completed: backup-$TIMESTAMP.tar.gz"
          restartPolicy: OnFailure
```

## Persistent Storage Considerations

When running in Kubernetes, consider these storage options:

1. **Standard StorageClass**: Works for most use cases, but performance varies
2. **SSD-backed StorageClass**: Better for busy servers with many players
3. **Local PersistentVolume**: Best performance but limits pod scheduling

Example with a specific StorageClass:

```yaml
volumeClaimTemplates:
  - metadata:
      name: data
    spec:
      accessModes: ["ReadWriteOnce"]
      storageClassName: "fast-ssd"  # Specify your storage class
      resources:
        requests:
          storage: 30Gi
```

## Multiple Environments

You can use Kubernetes namespaces to run different Minecraft environments:

```bash
# Create namespaces
kubectl create namespace minecraft-prod
kubectl create namespace minecraft-test

# Apply to specific namespace
kubectl apply -f papermc.yaml -n minecraft-prod
```

## Monitoring with Prometheus and Grafana

Add monitoring with annotations for Prometheus to scrape metrics:

```yaml
template:
  metadata:
    annotations:
      prometheus.io/scrape: "true"
      prometheus.io/port: "9225"  # If you add a metrics exporter
```

You'll need to add a metrics exporter sidecar for this to work effectively.

## Production Best Practices

For production Kubernetes deployments:

1. **Use Node Affinity**: Schedule your Minecraft server on nodes with appropriate resources
2. **Set Pod Disruption Budget**: Protect your server from being evicted
3. **Use Liveness and Readiness Probes**: Ensure proper health monitoring
4. **Configure Resource Limits Appropriately**: Avoid OOM kills
5. **Use a Specific Image Tag**: Don't use `:latest` in production

Example with these best practices:

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: papermc
spec:
  # ... other configuration ...
  template:
    spec:
      affinity:
        nodeAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            nodeSelectorTerms:
            - matchExpressions:
              - key: minecraft/dedicated
                operator: In
                values:
                - "true"
      containers:
        - name: papermc
          image: lexfrei/papermc:1.21.5  # Use specific version tag
          livenessProbe:
            tcpSocket:
              port: 25565
            initialDelaySeconds: 180
            periodSeconds: 60
          readinessProbe:
            tcpSocket:
              port: 25565
            initialDelaySeconds: 180
            periodSeconds: 30
          # ... other configuration ...
---
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: papermc-pdb
spec:
  minAvailable: 1
  selector:
    matchLabels:
      app: papermc
```
