Sure, here are some sample CKAD-style questions:

### **CKAD Sample Questions**

1. **Deploy a Web Application:**
   - Create a `Deployment` named `webapp` using the image `nginx:1.19` with 3 replicas.
   - Expose the Deployment as a Service named `webapp-service` on port 80.
   - Verify that the Service is reachable from within the cluster.

2. **Manage Configuration Using ConfigMap:**
   - Create a `ConfigMap` named `app-config` with the key-value pair `APP_COLOR=blue`.
   - Update the `webapp` Deployment to use this ConfigMap as an environment variable.
   - Verify the environment variable is correctly set inside the running pods.

3. **Add Resource Limits:**
   - Modify the `webapp` Deployment to include the following resource requests and limits:
     - **CPU Request**: 100m
     - **Memory Request**: 256Mi
     - **CPU Limit**: 200m
     - **Memory Limit**: 512Mi

4. **Create a Multi-container Pod:**
   - Create a Pod named `multi-pod` with two containers:
     - `app-container` using the image `nginx:1.19`.
     - `sidecar-container` using the image `busybox` that continuously outputs logs.

5. **Implement a Readiness Probe:**
   - Update the `webapp` Deployment to include a readiness probe that checks the `/` path on port `80`.
   - Use an initial delay of 5 seconds and a period of 10 seconds.

6. **Configure Ingress:**
   - Create an Ingress resource named `webapp-ingress` that routes traffic to `webapp-service` on the path `/webapp`.

7. **Troubleshoot a Broken Pod:**
   - There is a Pod named `broken-pod` in the namespace. Identify and fix the issue preventing it from starting.

8. **Perform a Rolling Update:**
   - Update the `webapp` Deployment to use image `nginx:1.21` and ensure zero downtime during the update.

9. **Create a Secret and Mount it:**
   - Create a `Secret` named `db-credentials` with the keys `username` and `password`.
   - Mount this Secret into a new Pod named `db-client` at the path `/etc/credentials`.

10. **Perform a Canary Deployment:**
    - Create a new Deployment `webapp-canary` with the image `nginx:1.21` and 1 replica.
    - Route 10% of the traffic from `webapp-service` to `webapp-canary`.

Let me know if you'd like to expand on any of these questions!