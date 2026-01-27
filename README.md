# Private Docker Registry v2 on Kubernetes

This repository provides a complete Kubernetes setup for deploying a private Docker Registry v2 with HTTPS, authentication, and persistent storage.

## Features

- 🔐 **Basic Authentication** with htpasswd
- 🔒 **TLS/HTTPS** termination at Ingress
- 💾 **Persistent Storage** (20Gi PVC)
- 🚀 **Ingress-nginx** compatible ingress with optimizations for large images
- 🌐 **NodePort fallback** for local clusters
- 🧹 **Garbage Collection** CronJob (optional)
- 📊 **Health Probes** (liveness and readiness)
- 🗑️ **Delete API enabled** for image removal

## Prerequisites

1. **Kubernetes cluster** (v1.19+)
2. **kubectl** configured to access your cluster
3. **Ingress-nginx controller** installed (for Ingress)
   - Install with: `kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/cloud/deploy.yaml`
   - Or check the [official documentation](https://kubernetes.github.io/ingress-nginx/deploy/) for the latest version
4. **htpasswd** utility for generating auth credentials (from apache2-utils package)
5. **openssl** for generating TLS certificates (optional, for testing)

## Quick Start

### 1. Generate Authentication Credentials

Create htpasswd credentials for registry access:

```bash
# Install htpasswd if not available
# Ubuntu/Debian: sudo apt-get install apache2-utils
# RHEL/CentOS: sudo yum install httpd-tools
# macOS: brew install httpd

# Generate htpasswd for user 'admin' with password 'secretpassword'
htpasswd -Bbn admin secretpassword

# Example output:
# admin:$2y$05$hX.5cuMkFLNA4fFUuu.AweaAXj4piW.EB0FXllDiXypyNDagQw9CW
```

**Update the secret:** Edit `k8s/01-secrets-auth.yaml` and replace the `htpasswd` value with your base64-encoded credentials:

```bash
# Generate base64 encoded htpasswd
htpasswd -Bbn admin secretpassword | base64 -w0

# Or create the secret directly with kubectl (after creating namespace):
kubectl create namespace docker-registry
htpasswd -Bbn admin secretpassword > /tmp/htpasswd
kubectl create secret generic registry-auth \
  --from-file=htpasswd=/tmp/htpasswd \
  -n docker-registry
rm /tmp/htpasswd
```

### 2. Generate TLS Certificate

For **testing**, generate a self-signed certificate:

```bash
# Generate self-signed certificate for registry.local
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /tmp/tls.key -out /tmp/tls.crt \
  -subj "/CN=registry.local/O=registry.local"

# Create the TLS secret
kubectl create secret tls registry-tls \
  --cert=/tmp/tls.crt \
  --key=/tmp/tls.key \
  -n docker-registry

# Clean up temporary files
rm /tmp/tls.key /tmp/tls.crt
```

For **production**, use proper certificates from:
- **cert-manager** (recommended for Kubernetes)
- **Let's Encrypt** (free, automated certificates)
- Your organization's CA

### 3. Deploy the Registry

Apply the manifests in order:

```bash
# Navigate to the k8s directory
cd k8s

# Apply all manifests in order
kubectl apply -f 00-namespace.yaml
kubectl apply -f 01-secrets-auth.yaml   # Or skip if created with kubectl
kubectl apply -f 02-secrets-tls.yaml    # Or skip if created with kubectl
kubectl apply -f 03-pvc.yaml
kubectl apply -f 04-deployment.yaml
kubectl apply -f 05-service.yaml
kubectl apply -f 06-ingress.yaml

# Optional: NodePort for local access
kubectl apply -f 07-nodeport-optional.yaml

# Optional: Garbage collection CronJob
kubectl apply -f 08-gc-cronjob-optional.yaml
```

Or apply all at once:

```bash
kubectl apply -f k8s/00-namespace.yaml
kubectl apply -f k8s/01-secrets-auth.yaml
kubectl apply -f k8s/02-secrets-tls.yaml
kubectl apply -f k8s/03-pvc.yaml
kubectl apply -f k8s/04-deployment.yaml
kubectl apply -f k8s/05-service.yaml
kubectl apply -f k8s/06-ingress.yaml
```

### 4. Configure DNS/Hosts

Add `registry.local` to your `/etc/hosts` or local DNS:

```bash
# Get your ingress controller IP
kubectl get ingress -n docker-registry

# Add to /etc/hosts (replace <INGRESS-IP> with actual IP)
echo "<INGRESS-IP> registry.local" | sudo tee -a /etc/hosts

# For minikube:
echo "$(minikube ip) registry.local" | sudo tee -a /etc/hosts
```

### 5. Verify Deployment

```bash
# Check pod status
kubectl get pods -n docker-registry

# Check service
kubectl get svc -n docker-registry

# Check ingress
kubectl get ingress -n docker-registry

# View logs
kubectl logs -n docker-registry -l app=registry

# Test the registry API (should return {} and HTTP 200)
curl -k https://registry.local/v2/
```

## Using the Registry

### Docker Login

```bash
# Login to the registry
docker login registry.local
# Username: admin
# Password: secretpassword (or your configured password)

# If using self-signed certificate, you may need to:
# 1. Add --insecure-registry flag to Docker daemon
# 2. Or add the certificate to Docker's trusted CAs
```

### Configure Docker for Insecure Registry (Testing Only)

For self-signed certificates, configure Docker daemon:

**Linux:**
```bash
# Edit /etc/docker/daemon.json
sudo tee /etc/docker/daemon.json > /dev/null <<EOF
{
  "insecure-registries": ["registry.local"]
}
EOF

# Restart Docker
sudo systemctl restart docker
```

**Docker Desktop (macOS/Windows):**
- Open Docker Desktop Settings → Docker Engine
- Add `"insecure-registries": ["registry.local"]` to the JSON configuration
- Apply & Restart

**Note:** The above configuration is for the Docker daemon. To trust self-signed certificates properly:

**Linux:**
```bash
# Copy the certificate to Docker's trusted CA directory
sudo mkdir -p /etc/docker/certs.d/registry.local
sudo cp tls.crt /etc/docker/certs.d/registry.local/ca.crt
sudo systemctl restart docker
```

**macOS (Docker Desktop):**
- Add the certificate to Keychain Access and trust it for SSL

**Windows (Docker Desktop):**
- Add the certificate to the Trusted Root Certification Authorities

### Push an Image

```bash
# Tag an image for your private registry
docker tag nginx:latest registry.local/nginx:latest

# Push the image
docker push registry.local/nginx:latest
```

### Pull an Image

```bash
# Pull from your private registry
docker pull registry.local/nginx:latest
```

### List Images in Registry

```bash
# List all repositories
curl -k -u admin:secretpassword https://registry.local/v2/_catalog

# List tags for a specific image
curl -k -u admin:secretpassword https://registry.local/v2/nginx/tags/list
```

### Delete an Image

```bash
# Get the manifest digest (use Docker-Content-Digest header)
DIGEST=$(curl -k -u admin:secretpassword \
  -I -H "Accept: application/vnd.docker.distribution.manifest.v2+json" \
  https://registry.local/v2/nginx/manifests/latest \
  | grep -i docker-content-digest | awk '{print $2}' | tr -d '\r')

# Delete the image manifest
curl -k -u admin:secretpassword -X DELETE \
  https://registry.local/v2/nginx/manifests/$DIGEST

# Note: Deleted images won't free disk space until garbage collection runs
```

## Using NodePort (Alternative Access)

If you deployed the NodePort service (07-nodeport-optional.yaml):

```bash
# Get node IP
kubectl get nodes -o wide

# Access via NodePort (port 32000)
docker login <NODE-IP>:32000

# Push/pull images
docker tag nginx:latest <NODE-IP>:32000/nginx:latest
docker push <NODE-IP>:32000/nginx:latest
```

## Garbage Collection

The optional CronJob (08-gc-cronjob-optional.yaml) runs garbage collection daily at 03:30 UTC.

**Important:** Garbage collection requires the registry to be stopped, so the CronJob:
1. Scales the deployment to 0 replicas
2. Runs `registry garbage-collect`
3. Scales the deployment back to 1 replica

### Manual Garbage Collection

To run garbage collection manually:

```bash
# Scale down the registry
kubectl scale deployment/registry --replicas=0 -n docker-registry

# Wait for pod to terminate
kubectl wait --for=delete pod -l app=registry -n docker-registry --timeout=60s

# Run garbage collection
kubectl run registry-gc-manual \
  --image=registry:2 \
  --restart=Never \
  --rm -i \
  -n docker-registry \
  --overrides='{
    "spec": {
      "containers": [{
        "name": "registry-gc",
        "image": "registry:2",
        "command": [
          "/bin/sh",
          "-c",
          "registry garbage-collect /etc/docker/registry/config.yml"
        ],
        "env": [
          {
            "name": "REGISTRY_STORAGE_FILESYSTEM_ROOTDIRECTORY",
            "value": "/var/lib/registry"
          },
          {
            "name": "REGISTRY_STORAGE_DELETE_ENABLED",
            "value": "true"
          }
        ],
        "volumeMounts": [{
          "name": "registry-storage",
          "mountPath": "/var/lib/registry"
        }]
      }],
      "volumes": [{
        "name": "registry-storage",
        "persistentVolumeClaim": {
          "claimName": "registry-pvc"
        }
      }]
    }
  }' \
  --attach=true \
  --timeout=600s

# Clean up if needed
kubectl delete pod registry-gc-manual -n docker-registry --ignore-not-found=true

# Scale back up
kubectl scale deployment/registry --replicas=1 -n docker-registry
```

## Kubernetes Integration

### Using in Pod Specs

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-app
spec:
  containers:
  - name: app
    image: registry.local/nginx:latest
  imagePullSecrets:
  - name: registry-credentials
```

### Create ImagePullSecret

```bash
kubectl create secret docker-registry registry-credentials \
  --docker-server=registry.local \
  --docker-username=admin \
  --docker-password=secretpassword \
  -n your-namespace
```

## Configuration

### Change Registry Host

To use a different hostname (e.g., `registry.example.com`):

1. Update the Ingress host in `06-ingress.yaml`:
   ```yaml
   spec:
     tls:
     - hosts:
       - registry.example.com  # Change here
       secretName: registry-tls
     rules:
     - host: registry.example.com  # And here
   ```

2. Generate a new TLS certificate for the new hostname

3. Update your DNS/hosts file

### Adjust Storage Size

Edit `03-pvc.yaml` to change the PVC size:

```yaml
resources:
  requests:
    storage: 50Gi  # Change from 20Gi
```

### Add Storage Class

Edit `03-pvc.yaml` to specify a storage class:

```yaml
spec:
  storageClassName: fast-ssd  # Add your storage class
  accessModes:
    - ReadWriteOnce
```

### Change Resource Limits

Edit `04-deployment.yaml` to adjust CPU/memory:

```yaml
resources:
  requests:
    memory: "512Mi"  # Increase if needed
    cpu: "500m"
  limits:
    memory: "1Gi"
    cpu: "1000m"
```

## Troubleshooting

### Pod Not Starting

```bash
# Check pod status and events
kubectl describe pod -n docker-registry -l app=registry

# Check logs
kubectl logs -n docker-registry -l app=registry

# Common issues:
# - PVC not bound: Check StorageClass and PV availability
# - Auth secret missing: Verify secret exists and has correct key
# - Image pull errors: Check internet connectivity
```

### Cannot Login to Registry

```bash
# Test API access (should require auth)
curl -k https://registry.local/v2/

# Test with credentials
curl -k -u admin:secretpassword https://registry.local/v2/

# Check auth secret
kubectl get secret registry-auth -n docker-registry -o yaml
```

### Ingress Not Working

```bash
# Check ingress-nginx controller is running
kubectl get pods -n ingress-nginx

# Check ingress status
kubectl describe ingress registry -n docker-registry

# Check ingress logs
kubectl logs -n ingress-nginx -l app.kubernetes.io/component=controller
```

### Certificate Errors

```bash
# For testing with self-signed certificates, configure Docker daemon
# See "Configure Docker for Insecure Registry" section above

# Or trust the certificate on your system (see platform-specific instructions above)
```

### Garbage Collection Fails

```bash
# Check CronJob history
kubectl get jobs -n docker-registry

# Check job logs
kubectl logs -n docker-registry -l app=registry-gc

# Ensure ServiceAccount has correct permissions
kubectl auth can-i patch deployments --as=system:serviceaccount:docker-registry:registry-gc -n docker-registry
```

## Maintenance

### Backup Registry Data

```bash
# Get the PVC name
kubectl get pvc -n docker-registry

# Create a backup pod
kubectl run backup-pod \
  --image=busybox \
  --restart=Never \
  -n docker-registry \
  --overrides='{
    "spec": {
      "containers": [{
        "name": "backup",
        "image": "busybox",
        "command": ["sleep", "3600"],
        "volumeMounts": [{
          "name": "registry-storage",
          "mountPath": "/var/lib/registry"
        }]
      }],
      "volumes": [{
        "name": "registry-storage",
        "persistentVolumeClaim": {
          "claimName": "registry-pvc"
        }
      }]
    }
  }'

# Copy data from the pod
kubectl cp docker-registry/backup-pod:/var/lib/registry ./registry-backup

# Clean up
kubectl delete pod backup-pod -n docker-registry
```

### Update Registry Version

```bash
# Edit deployment to use new version (check Docker Hub for latest)
kubectl set image deployment/registry registry=registry:2 -n docker-registry

# Or edit the deployment directly
kubectl edit deployment registry -n docker-registry
```

### Monitor Registry

```bash
# Watch pod status
kubectl get pods -n docker-registry -w

# Stream logs
kubectl logs -n docker-registry -l app=registry -f

# Check resource usage
kubectl top pods -n docker-registry
```

## Security Considerations

1. **Change default credentials:** Always use strong, unique passwords
2. **Use proper TLS certificates:** Self-signed certificates are only for testing
3. **Regular backups:** Back up both the registry data and PVC
4. **Network policies:** Consider adding NetworkPolicies to restrict access
5. **RBAC:** The garbage collection ServiceAccount has minimal permissions
6. **Vulnerability scanning:** Regularly scan images stored in the registry
7. **Audit logs:** Enable audit logging for compliance requirements

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│                        Internet                          │
└────────────────────────┬────────────────────────────────┘
                         │
                    HTTPS (TLS)
                         │
┌────────────────────────┴────────────────────────────────┐
│                  Ingress Controller                      │
│              (nginx-ingress, TLS termination)            │
└────────────────────────┬────────────────────────────────┘
                         │
                      HTTP (internal)
                         │
┌────────────────────────┴────────────────────────────────┐
│               Service (ClusterIP:5000)                   │
└────────────────────────┬────────────────────────────────┘
                         │
                  ┌──────┴───────┐
                  │              │
┌─────────────────┴──┐  ┌────────┴──────────────────────┐
│  Deployment (1)    │  │  PVC (20Gi)                   │
│  ├─ registry:2     │──│  └─ /var/lib/registry         │
│  ├─ Basic Auth     │  │                                │
│  ├─ Health Probes  │  └────────────────────────────────┘
│  └─ Delete API     │
└────────────────────┘
         │
         │ (Optional)
         │
┌────────┴─────────────────────────────────────────────────┐
│             CronJob (Garbage Collection)                  │
│  Schedule: 30 3 * * * (Daily at 03:30)                   │
│  └─ Scale down → GC → Scale up                           │
└──────────────────────────────────────────────────────────┘
```

## File Structure

```
k8s/
├── 00-namespace.yaml              # Namespace: docker-registry
├── 01-secrets-auth.yaml           # Basic auth (htpasswd) secret
├── 02-secrets-tls.yaml            # TLS certificate secret
├── 03-pvc.yaml                    # 20Gi persistent volume claim
├── 04-deployment.yaml             # Registry deployment (1 replica)
├── 05-service.yaml                # ClusterIP service (port 5000)
├── 06-ingress.yaml                # Ingress with TLS termination
├── 07-nodeport-optional.yaml     # NodePort service (port 32000)
└── 08-gc-cronjob-optional.yaml   # Garbage collection CronJob + RBAC
```

## References

- [Docker Registry Documentation](https://docs.docker.com/registry/)
- [Docker Registry Configuration](https://docs.docker.com/registry/configuration/)
- [ingress-nginx Documentation](https://kubernetes.github.io/ingress-nginx/)
- [Kubernetes Documentation](https://kubernetes.io/docs/)

## License

See [LICENSE](LICENSE) file for details.

## Contributing

Contributions are welcome! Please open an issue or submit a pull request.
