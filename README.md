# OpenTelemetry Collector with Dynatrace Integration

This repository contains a Helm chart for deploying OpenTelemetry Collector configured to send telemetry data (traces, metrics, and logs) to Dynatrace.

## Overview

The project provides:
- **Helm Chart**: Pre-configured OpenTelemetry Collector deployment
- **Dynatrace Integration**: Direct OTLP export to Dynatrace
- **CI/CD Pipeline**: Automated deployment to AWS EKS
- **Observability**: Comprehensive telemetry collection (traces, metrics, logs)

## Architecture

The OpenTelemetry Collector is configured with:
- **Receivers**: OTLP (gRPC/HTTP) and host metrics
- **Processors**: Memory limiter, batch processing, resource detection
- **Exporters**: Dynatrace OTLP endpoint and debug output
- **Extensions**: Health check endpoint

## Prerequisites

- Kubernetes cluster (local or cloud)
- Helm 3.x
- kubectl configured
- Dynatrace environment with API token

## Local Testing

### 1. Setup Local Kubernetes

**Option A: Using minikube**
```bash
minikube start
minikube addons enable ingress
```

**Option B: Using kind**
```bash
kind create cluster --name otel-test
```

**Option C: Using Docker Desktop**
- Enable Kubernetes in Docker Desktop settings

### 2. Clone and Prepare

```bash
git clone <repository-url>
cd OTEL-COLLECTOR-DYNATRACE
```

### 3. Configure Dynatrace Settings

Edit `otel-collector-dynatrace/values.yaml`:

```yaml
exporters:
  otlp/dynatrace:
    endpoint: "https://YOUR_ENVIRONMENT_ID.live.dynatrace.com/api/v2/otlp"
    headers:
      Authorization: "Api-Token YOUR_DYNATRACE_API_TOKEN"
```

Replace:
- `YOUR_ENVIRONMENT_ID`: Your Dynatrace environment ID
- `YOUR_DYNATRACE_API_TOKEN`: Your Dynatrace API token with OTLP ingestion scope

### 4. Install Dependencies

```bash
cd otel-collector-dynatrace
helm dependency build
```

### 5. Deploy to Local Cluster

```bash
helm install otel-collector . \
  --namespace otel-system \
  --create-namespace \
  --values values.yaml
```

### 6. Verify Deployment

```bash
# Check pods
kubectl get pods -n otel-system

# Check services
kubectl get svc -n otel-system

# Check logs
kubectl logs -n otel-system deployment/otel-collector-otel-agent
```

### 7. Test Telemetry Collection

**Port Forward for Testing:**
```bash
kubectl port-forward -n otel-system svc/otel-collector-otel-agent 4317:4317 4318:4318
```

**Send Test Data:**
```bash
# Using curl for HTTP
curl -X POST http://localhost:4318/v1/traces \
  -H "Content-Type: application/json" \
  -d '{"resourceSpans":[{"spans":[{"traceId":"test","spanId":"test","name":"test-span"}]}]}'

# Check if data appears in Dynatrace
```

## Configuration Options

### Key Configuration Files

- `Chart.yaml`: Helm chart metadata and dependencies
- `values.yaml`: OpenTelemetry Collector configuration
- `.github/workflows/deploy-otel-collector.yml`: CI/CD pipeline

### Customization

**Modify Receivers:**
```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318
```

**Adjust Resource Limits:**
```yaml
processors:
  memory_limiter:
    limit_mib: 1500
    spike_limit_mib: 25
```

**Configure Service Type:**
```yaml
service:
  type: LoadBalancer  # or ClusterIP, NodePort
```

## Troubleshooting

### Common Issues

1. **Pod Not Starting**
   ```bash
   kubectl describe pod -n otel-system <pod-name>
   ```

2. **Configuration Errors**
   ```bash
   kubectl logs -n otel-system deployment/otel-collector-otel-agent
   ```

3. **Dynatrace Connection Issues**
   - Verify API token permissions
   - Check endpoint URL format
   - Validate network connectivity

### Health Check

The collector exposes a health check endpoint:
```bash
kubectl port-forward -n otel-system svc/otel-collector-otel-agent 13133:13133
curl http://localhost:13133
```

## Production Deployment

The repository includes GitHub Actions workflow for automated deployment to AWS EKS:

1. Configure repository secrets:
   - `AWS_IAM_ROLE_ARN`
   - `DYNATRACE_API_TOKEN`
   - `DYNATRACE_ENDPOINT_URL`

2. Set repository variables:
   - `AWS_REGION`
   - `RELEASE_NAME`
   - `DT_ENV_ID`

3. Push to `develop` branch to trigger deployment

## Monitoring

Once deployed, monitor the collector through:
- Dynatrace dashboards for received telemetry
- Kubernetes metrics for collector performance
- Health check endpoint for service status

## Contributing

1. Fork the repository
2. Create a feature branch
3. Test changes locally
4. Submit a pull request

## License

[Add your license information here]