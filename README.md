# CoreDNS in Kubernetes – Hands-On Lab 🚀

This lab provides a **practical and beginner-friendly guide** to understand how CoreDNS works inside Kubernetes.
You will explore DNS resolution, internal service discovery, external forwarding, caching, and security aspects like `pods insecure`.

---

## 📌 Lab Objectives

By the end of this lab, you will be able to:

* Understand the role of CoreDNS in Kubernetes.
* Inspect the CoreDNS configuration.
* Test internal service DNS resolution.
* Test external DNS resolution.
* Explore DNS caching behavior.
* Understand the impact of `pods insecure`.
* Troubleshoot common DNS issues in Kubernetes.

---

## 🧠 Prerequisites

Make sure you have:

* A running Kubernetes cluster (Minikube, Kind, kubeadm, or cloud).
* `kubectl` installed.
* Basic Kubernetes knowledge.

---

## 🏗️ Step 1 – Verify CoreDNS is Running

```bash
kubectl get pods -n kube-system
```

Expected output:

```
coredns-xxxxx   Running
coredns-yyyyy   Running
```

---

## 🔎 Step 2 – Inspect CoreDNS ConfigMap

```bash
kubectl -n kube-system get configmap coredns -o yaml
```

Focus on the `Corefile`.
This file defines how DNS queries are processed.

---

## 🧪 Step 3 – Deploy a Test Application

Create a namespace:

```bash
kubectl create ns dns-lab
```

Deploy nginx:

```bash
kubectl run nginx --image=nginx -n dns-lab
kubectl expose pod nginx --port=80 -n dns-lab
```

---

## 🔬 Step 4 – Test Internal DNS Resolution

Create a test pod:

```bash
kubectl run test-pod -it --rm --image=busybox -n dns-lab -- sh
```

Inside the pod:

```bash
nslookup nginx
```

Expected:

* CoreDNS resolves the service to a ClusterIP.

Try the full domain:

```bash
nslookup nginx.dns-lab.svc.cluster.local
```

---

## 🌍 Step 5 – Test External DNS Forwarding

Inside the same pod:

```bash
nslookup google.com
```

This confirms that CoreDNS forwards external queries to upstream resolvers.

---

## ⚡ Step 6 – Observe DNS Cache

Run multiple lookups:

```bash
nslookup google.com
```

Check CoreDNS logs:

```bash
kubectl logs -n kube-system -l k8s-app=kube-dns
```

Notice reduced latency after the first query.

---

## 🔐 Step 7 – Explore `pods insecure`

Check your CoreDNS configuration:

```bash
kubectl -n kube-system edit configmap coredns
```

Look for:

```
pods insecure
```

This allows direct Pod DNS resolution.

---

### Create Two Namespaces

```bash
kubectl create ns team-a
kubectl create ns team-b
```

Create pods:

```bash
kubectl run pod-a -n team-a --image=nginx
kubectl run pod-b -n team-b --image=nginx
```

Get Pod IP:

```bash
kubectl get pod -n team-b -o wide
```

Convert IP to DNS format:

Example:

```
10.244.1.6 → 10-244-1-6.team-b.pod.cluster.local
```

Test lookup:

```bash
kubectl exec -it pod-a -n team-a -- nslookup 10-244-1-6.team-b.pod.cluster.local
```

If `pods insecure` is enabled, the lookup will succeed.

---

## ⚠️ Why is this Important?

This demonstrates:

* Information exposure between namespaces.
* Potential DNS enumeration risks.
* Why Service abstraction is recommended.

---

## 🔄 Step 8 – Disable `pods insecure`

Modify the CoreDNS config and reload.

Test again.

The lookup should fail.

---

## 📊 Step 9 – Monitor CoreDNS with Prometheus

If Prometheus is installed:

* Access metrics on port `9153`.
* Observe query latency and cache hits.

---

## 🧯 Step 10 – Troubleshooting DNS

Common checks:

```bash
kubectl get svc -n kube-system
kubectl describe pod <pod-name>
kubectl exec -it <pod> -- cat /etc/resolv.conf
kubectl logs -n kube-system -l k8s-app=kube-dns
```

---

## 💡 Best Practices

* Use Services instead of direct Pod access.
* Monitor CoreDNS metrics.
* Scale CoreDNS in large clusters.
* Consider NodeLocal DNSCache.
* Secure multi-tenant clusters.

---

## 🚀 Advanced Topics (Optional)

* NodeLocal DNSCache
* Multi-cluster DNS
* Headless services
* DNS performance tuning
* High availability CoreDNS

---

## 🎯 Conclusion

CoreDNS is a critical component in Kubernetes networking.
Understanding its behavior helps improve:

* Reliability
* Performance
* Security
* Observability

---

## ⭐ Contribution

Feel free to fork and extend this lab.

If you found this useful, give it a ⭐!

---

Happy learning! 🚀
