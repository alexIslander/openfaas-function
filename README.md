# Quarkus OpenFaaS Function

This project demonstrates how to deploy a Quarkus-based OpenFaaS function to a local KinD Kubernetes cluster.

## Prerequisites

- Docker Desktop
- KinD (Kubernetes in Docker)
- Maven
- Java 21
- kubectl

## Project Structure

```
.
├── src/
│   ├── main/
│   │   ├── docker/
│   │   │   └── Dockerfile.jvm
│   │   ├── java/
│   │   └── resources/
│   │       └── application.properties
├── .env.example
├── .gitignore
├── kind-config.yaml
└── README.md
```

## Configuration

### Environment Variables

1. Copy the example environment file:
```bash
cp .env.example .env
```

2. Update the `.env` file with your values:
```bash
QUARKUS_CONTAINER_IMAGE_GROUP=your-dockerhub-username
QUARKUS_CONTAINER_IMAGE_NAME=your-function-name
QUARKUS_CONTAINER_IMAGE_TAG=latest
```

### Application Properties

The `application.properties` file contains non-sensitive configuration:
```properties
# Kubernetes configuration
quarkus.kubernetes.deployment-target=kind
quarkus.kubernetes.deploy=true
quarkus.container-image.build=true
quarkus.kubernetes.service-type=ClusterIP
quarkus.kubernetes.ingress.expose=true
quarkus.kubernetes.ingress.class=nginx
quarkus.kubernetes.namespace=default
quarkus.kubernetes.cluster=dev-openfaas

# Application configuration
quarkus.http.port=8080
quarkus.http.cors=true
```

## Local Development

1. Start the KinD cluster:
```bash
kind create cluster --name dev-openfaas --config kind-config.yaml
```

2. Install NGINX Ingress Controller:
```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml
```

3. Wait for the ingress controller:
```bash
kubectl wait --namespace ingress-nginx \
  --for=condition=ready pod \
  --selector=app.kubernetes.io/component=controller \
  --timeout=90s
```

4. Build and deploy:
```bash
./mvnw clean package -Dquarkus.kubernetes.deploy=true
```

5. Load the image into KinD:
```bash
kind load docker-image your-dockerhub-username/your-function-name:latest --name dev-openfaas
```

6. Restart the deployment:
```bash
kubectl rollout restart deployment openfaas-function
```

## Testing

Test the function:
```bash
curl -i http://localhost/hello
```

Expected response:
```
HTTP/1.1 200 OK
Content-Type: text/plain;charset=UTF-8
Content-Length: 23

Hello from Quarkus REST
```

## Production Deployment

For production deployments, use Kubernetes secrets:

1. Create a secret:
```bash
kubectl create secret generic quarkus-config \
  --from-literal=QUARKUS_CONTAINER_IMAGE_GROUP=your-group \
  --from-literal=QUARKUS_CONTAINER_IMAGE_NAME=your-function \
  --from-literal=QUARKUS_CONTAINER_IMAGE_TAG=latest
```

2. Update the deployment to use the secret:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: openfaas-function
spec:
  template:
    spec:
      containers:
      - name: openfaas-function
        envFrom:
        - secretRef:
            name: quarkus-config
```

## Troubleshooting

### Common Issues

1. **ImagePullBackOff**
   - Ensure the image is loaded into KinD
   - Verify image name and tag

2. **Ingress Controller Not Ready**
   - Check if the node is labeled with `ingress-ready=true`
   - Verify ingress controller pod status

3. **RunContainerError**
   - Check container logs
   - Verify Dockerfile configuration

## Security Notes

- Never commit `.env` file to version control
- Use different configurations for development and production
- Rotate secrets regularly in production
- Use Kubernetes secrets for sensitive information



## Additional Resources

- [Quarkus Kubernetes Guide](https://quarkus.io/guides/kubernetes)
- [KinD Documentation](https://kind.sigs.k8s.io/)
- [NGINX Ingress Controller](https://kubernetes.github.io/ingress-nginx/)
