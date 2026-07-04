# i2i Academy - Containerization Assignment

This repository contains a simple static Nginx web page containerized and deployed using **Docker** and **Docker Compose**.

## Project Structure
- `index.html`: A styled, modern static HTML page containing a custom message.
- `docker-compose.yml`: Configuration file to run the `nginx:latest` service, map port `8080` to container port `80`, and mount `index.html`.
- `solution.txt`: Written answers to the theoretical questions about Containerization (under the 5-sentence limit).
- `.gitignore`: Configured to exclude IDE files and logs.

---

## Local Deployment

### Prerequisites
Make sure you have **Docker** and **Docker Compose** installed on your local machine. If you are using Windows, make sure **Docker Desktop** is running.

### Steps to Run
1. Open your terminal and navigate to the project directory:
   ```bash
   cd i2i-Academy-Containerization-1
   ```
2. Build and start the container in detached mode:
   ```bash
   docker compose up -d
   ```
3. Open your browser and navigate to:
   [http://localhost:8080](http://localhost:8080)
4. To stop and remove the container:
   ```bash
   docker compose down
   ```

---

## Cloud VM Deployment

To deploy this exact same setup on your Cloud VM:

### 1. Install Docker on Cloud VM
If Docker is not already installed on your VM, you can install it quickly using the official script:
```bash
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
```

### 2. Copy the Files to VM
You can transfer the files to your Cloud VM in one of two ways:
* **Option A**: Clone this public GitHub repository directly inside your VM:
  ```bash
  git clone <your-github-repo-link>
  cd i2i-Academy-Containerization-1
  ```
* **Option B**: Copy files manually using `SCP` or `SFTP` from your local machine.

### 3. Run the Container
Navigate to the directory containing `docker-compose.yml` on the VM and execute:
```bash
sudo docker compose up -d
```

### 4. Access the Site
Open your browser and navigate to:
`http://<your-vm-public-ip>:8080`

> [!IMPORTANT]
> Make sure your Cloud Provider's **Security Group** or **Firewall Rules** allow incoming traffic on port **8080** (Inbound Rules).
