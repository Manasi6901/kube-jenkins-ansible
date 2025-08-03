# 🚀 Jenkins + Ansible on Kubernetes (Kubeadm Cluster)

This project demonstrates how to deploy Jenkins and Ansible as containerized services inside a **Kubernetes cluster** built using **Kubeadm**. Jenkins is used for continuous integration, and Ansible is used for infrastructure automation and configuration management. All container images are built from scratch (no DockerHub images used).

---

## 📌 Project Overview

- Set up a **multi-node Kubernetes cluster** using `kubeadm`
- Deployed **Jenkins** and **Ansible** as Kubernetes pods
- Wrote custom **Dockerfiles** for Jenkins and Ansible images
- Automated deployment using **Kubernetes YAML manifests**
- No use of pre-built images — everything is built and deployed manually
- Ansible and Jenkins communicate via **Kubernetes service names**

---

## 🧰 Tech Stack

- 🐳 Docker (for building Jenkins and Ansible images)
- ☸️ Kubernetes (kubeadm-based cluster)
- 🧪 Jenkins (for CI/CD tasks)
- 🔧 Ansible (for provisioning/automation tasks)
- 🐙 Git + GitHub (for version control)

---

## 📂 Project Structure

```bash
.
├── ansible
│   ├── Dockerfile
│   ├── ansible.cfg
│   ├── inventory.ini
│   ├── playbook.yaml
│   └── ansible-pod.yaml
├── jenkins
│   ├── Dockerfile
│   └── jenkins-pod.yaml
└── README.md
🚀 Setup Instructions
1️⃣ Prerequisites
2+ Linux VMs (for master and worker nodes)

Docker installed on all nodes

kubeadm, kubelet, kubectl installed

Basic understanding of Kubernetes & Docker

2️⃣ Build Docker Images
Jenkins:
bash
Copy code
cd jenkins/
docker build -t custom-jenkins:latest .
Ansible:
bash
Copy code
cd ansible/
docker build -t custom-ansible:latest .
Transfer the images to all worker nodes if not using a registry:

bash
Copy code
docker save custom-jenkins:latest -o jenkins.tar
scp jenkins.tar user@worker-node:/tmp
ssh user@worker-node
docker load -i /tmp/jenkins.tar
Repeat the same for custom-ansible.

3️⃣ Deploy to Kubernetes
Apply Jenkins Pod:
bash
Copy code
kubectl apply -f jenkins/jenkins-pod.yaml
Apply Ansible Pod:
bash
Copy code
kubectl apply -f ansible/ansible-pod.yaml
4️⃣ Access Jenkins UI
Find Jenkins Pod IP or expose it using a NodePort or port-forward:

bash
Copy code
kubectl port-forward jenkins-pod-name 8080:8080
Then visit: http://localhost:8080

5️⃣ Run Ansible Playbook (Inside Pod)
bash
Copy code
kubectl exec -it ansible-pod-name -- /bin/bash
ansible-playbook -i inventory.ini playbook.yaml
📌 Notes
Jenkins and Ansible are not exposed outside the cluster by default.

All configuration files (inventory, playbooks, and Dockerfiles) are fully customizable.

You can extend the Jenkins pipeline to call the Ansible container to trigger playbooks remotely.
