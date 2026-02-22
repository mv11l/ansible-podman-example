# Ansible podman example

```bash
podman-conpose up -d --build
pipenv shell
ansible-galaxy install -r requirements.yml
ansible-playbook -i inventory.podman.yml install_python.yml
```
