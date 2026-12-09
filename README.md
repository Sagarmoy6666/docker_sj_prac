# docker_sj_prac

Docker Hands on Activities

---

## 1. Install & Check Docker

```bash
sudo apt update
sudo apt install -y docker.io git
sudo systemctl enable --now docker
systemctl status docker
sudo usermod -aG docker ubuntu
or
sudo usermod -aG docker $USER
sudo systemctl restart docker
docker version
docker info
```

> **Note:** After `usermod`, log out and log back in (or run `newgrp docker`) so `docker` works without `sudo`.

---

## 2. Run Docker

```bash
docker run hello-world
```

---

## 3. Docker Hub Usage

```bash
docker login -u <dockerhub-username>
docker tag myapp:1.0 <dockerhub-username>/myapp:1.0
docker push <dockerhub-username>/myapp:1.0
```

## 4. Docker Components:



<img width="1344" height="650" alt="Tab 1 widget" src="https://github.com/user-attachments/assets/cd6ca8ab-1442-413d-b672-186bf8d187ca" />

## 5. Docker work flow

Dockerfile --(build)--> Docker Image --(run)--> Docker Container
