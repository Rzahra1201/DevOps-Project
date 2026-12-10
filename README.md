Irancell DevOps Project

 1. Project Introduction
This project is an automation task for deploying a web server using Ansible and Nginx on Ubuntu Linux.

The project automatically configures Nginx and deploys a custom HTML welcome page.

 2. Scenario Objective
The main objectives of this project are:

- Automate server configuration using Ansible.
- Install and configure Nginx.
- Change the default HTTP port from 80 to 8080.
- Deploy a custom HTML welcome page.
- Verify the web server functionality.

 3. Tools and Technologies

- **Ubuntu:** Linux operating system used for the servers.
- **Ansible:** Automation and configuration management tool.
- **Nginx:** Web server used to serve the website.
- **SSH:** Secure connection between the source and destination servers.
- **HTML:** Used to create the welcome page.

 4. Project Execution Steps

Step 1: Check Ansible Connectivity

```bash
ansible all -i inventory.ini -m ping
```

 Step 2: Check Playbook Syntax

```bash
ansible-playbook -i inventory.ini playbook.yml --syntax-check
```

 Step 3: Run Playbook in Check Mode

```bash
ansible-playbook -i inventory.ini playbook.yml --check
```

 Step 4: Execute Playbook

```bash
ansible-playbook -i inventory.ini playbook.yml
```

 5. Port 8080 Verification

Check whether Nginx is listening on port 8080:

```bash
sudo ss -tlnp | grep 8080
```

Check Nginx service status:

```bash
sudo systemctl status nginx
```

Test the website locally:

```bash
curl http:/192.168.19.130:8080
```
 6. Final Result

Nginx is configured to listen on port 8080.

The custom welcome page is successfully deployed.

The website can be accessed through a web browser using:

```text
http://SERVER-IP:8080
```

 Welcome Message

**Welcome to Irancell DevOps Assignment!**

Deployed automatically via Ansible on port 8080.

 7. Conclusion

This project demonstrates basic DevOps automation using Ansible, Ubuntu, SSH, and Nginx.

It provides an automated deployment process and verifies the successful operation of the web server on port 8080.
