
# CI/CD Pipeline using Jenkins, Ansible, and Docker

This project sets up a CI/CD pipeline from scratch using Jenkins, Ansible, and Docker (without DockerHub).

## Pipeline Flow

1. Jenkins pulls code from a Git repository.
2. Jenkins builds a Docker image using a custom Dockerfile.
3. Jenkins uses Ansible to deploy the container on a remote Linux server.

## Folder Structure

- `Jenkinsfile` - Jenkins pipeline definition.
- `Dockerfile` - Docker build instructions.
- `ansible/` - Ansible playbook and inventory.
- `app/` - Sample application code (a simple web server).

## Prerequisites

- Jenkins installed on the host machine (with Docker and Ansible installed).
- Remote Linux server accessible over SSH.
- SSH keys setup for Ansible to access the remote server.

## Steps

1. Clone this repo.
2. Set up Jenkins credentials and SSH agent.
3. Run the Jenkins pipeline.

## Run Ansible manually (optional)
```bash
cd ansible
ansible-playbook -i inventory playbook.yml
```

## Author
Vibhava Ni
