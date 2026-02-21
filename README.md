# Ansible podman example

```bash
podman-conpose up -d --build
pipenv shell
pipenv install -r requirements.txt
ansible-playbook -i inventory.podman.yml install_python.yml
```
