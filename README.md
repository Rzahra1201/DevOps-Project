 Irancell DevOps Project

 1. Project Overview

This project automates the installation and configuration of an Nginx web server on Ubuntu using Ansible.

The deployment includes installing Nginx, configuring the HTTP port, and deploying a custom HTML welcome page using Jinja2 templates.

 2. Project Objectives

- Automate server configuration using Ansible.
- Install and enable Nginx.
- Configure the HTTP listening port (default: 80).
- Deploy a custom `index.html` welcome page.
- Use Ansible roles and Jinja2 templates.
- Validate Nginx configuration before reloading the service.
- Ensure idempotent execution.

 3. Technologies

- Ubuntu Linux
- Ansible
- Nginx
- SSH
- YAML
- Jinja2
- HTML

 4. Project Structure

The project uses the following Ansible structure:

```text
project/
├── inventory.ini
├── playbook.yml
├── README.md
└── roles/
    └── nginx/
        ├── tasks/
        │   └── main.yml
        ├── handlers/
        │   └── main.yml
        └── templates/
            ├── nginx.conf.j2
            └── index.html.j2
```

 5. Deployment Steps

 Step 1: Check Ansible Connectivity

```bash
ansible all -i inventory.ini -m ping
```

 Step 2: Validate Playbook Syntax

```bash
ansible-playbook -i inventory.ini playbook.yml --syntax-check
```

 Step 3: Run in Check Mode

```bash
ansible-playbook -i inventory.ini playbook.yml --check
```

 Step 4: Execute the Playbook

```bash
ansible-playbook -i inventory.ini playbook.yml
```

 6. Verification

Check Nginx configuration:

```bash
sudo nginx -t
```

Check Nginx service:

```bash
sudo systemctl status nginx
```

Check listening port:

```bash
sudo ss -tlnp | grep ':80'
```

Test the website:

```bash
curl -i http://192.168.19.130
```

You can also open the following address in a browser:

```text
http://192.168.19.130
```

 7. Expected Result

The web server should respond successfully on port 80 and display:

**Welcome to Irancell DevOps Assignment!**

Deployed automatically via Ansible.

 8. Ansible Features

- Reusable role-based configuration.
- Jinja2 templates for Nginx and HTML files.
- Handlers to reload Nginx when configuration changes.
- Configuration validation before reloading.
- Ansible modules instead of unnecessary shell commands.
- Idempotent deployment.

 9. Conclusion

This project demonstrates automated web server deployment using Ansible, Ubuntu, and Nginx.

It provides a repeatable configuration process and verifies the successful deployment of a custom website over HTTP.

 10. Environment

- Operating System: Ubuntu (tested version: specify your version)
- Web Server: Nginx
- Ansible: specify your installed version
- HTTP Port: 80
