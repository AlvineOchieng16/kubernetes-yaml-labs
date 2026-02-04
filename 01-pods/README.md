## Pods

This example demonstrates how to create a basic Kubernetes Pod using a YAML manifest.

### Files
- pod.yaml – Defines a single nginx Pod

### Deploy
kubectl apply -f pod.yaml

### Verify
kubectl get pods

### Cleanup
kubectl delete -f pod.yaml
