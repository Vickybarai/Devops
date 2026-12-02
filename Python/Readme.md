### Python for Devops 

* **Docker SDK syntax error:** `docker.fromenv()` will raise an `AttributeError`. The correct method is `docker.from_env()`.
* **Docker SDK purpose:** It handles **container automation/management**, not container orchestration. Orchestration (scheduling, scaling, self-healing across nodes) is handled by Kubernetes or Docker Swarm.
* **Fabric modern usage:** Fabric v2/v3 is no longer just a "fabfile" CLI tool—it is commonly imported directly into Python scripts using `Connection` and `SerialGroup`/`ThreadingGroup` objects.

---

### Beginner Demo Code

These basic snippets are for new learners to understand the syntax:

#### 1. Docker SDK for Python
```python
import docker

client = docker.from_env()

# To pull an image
client.images.pull("python:3.4")
```

#### 2. PyYAML
```python
import yaml

# To read the YAML file
with open("config.yaml", "r") as file:
    data = yaml.safe_load(file)
```

#### 3. Requests Module
```python
import requests

# Examples of supported HTTP methods
requests.get("[https://api.example.com](https://api.example.com)")
requests.put("[https://api.example.com](https://api.example.com)")
requests.delete("[https://api.example.com](https://api.example.com)")
```

#### 4. Pytest
```python
def add(a, b):
    return a + b

def test_add():
    assert add(1, 2) == 3
```

---

### Production Reality & Better Alternatives

This list is solid for interviews and scripting, but knowing **when not to use these** separates a junior from a senior DevOps engineer:

| Package | When to Use in Production | When NOT to Use (Better Alternative) |
| :--- | :--- | :--- |
| **Boto3 / Azure SDK** | Dynamic automation: Lambda functions, cost-cleanup scripts (deleting unattached EBS volumes), custom reporting. | Provisioning core infrastructure (VPCs, EKS, RDS). Use **Terraform** or **Pulumi** instead—SDK scripts don't track state. |
| **Paramiko / Fabric** | Quick ad-hoc scripts, legacy on-prem servers without agents, or bastions. | Managing fleets of cloud VMs. Use **Ansible** for configuration management or **AWS SSM Session Manager** (no open SSH port 22 or key rotation headaches). |
| **Requests** | Synchronous API calls, webhook triggers, health checks. Always pass `timeout=10` or your CI/CD pipeline can hang forever. | High-concurrency API polling (e.g., checking 200 endpoints at once). Use **`httpx`** or **`aiohttp`** for async execution. |
| **PyYAML** | Reading config files safely with `yaml.safe_load()` (never `yaml.load()`, which allows arbitrary code execution). | Modifying existing K8s/CI YAML files while keeping comments and formatting intact. PyYAML strips comments; use **`ruamel.yaml`** instead. |
| **Kubernetes Client** | Building custom controllers, operators, or complex dynamic pod inspections. | Standard deployments in CI/CD. Stick to **Helm**, **Kustomize**, or **ArgoCD**. |
| **Pytest** | Testing your automation logic with `pytest` + `moto` (for mocking AWS Boto3 calls without touching real cloud resources). | — (Always use this for non-trivial scripts.) |
