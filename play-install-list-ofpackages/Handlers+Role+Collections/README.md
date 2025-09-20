# Role module ! This is very awesome be ready samouha , this will push you to the top !!

## Here You need to start your ansible-galaxy proiject first so run : 

### Lets say your project will be named mysql https://galaxy.ansible.com/ui/repo/published/community/mysql/ : 


```bash
export name_role=mysql
ansible-galaxy init $name_role
```

### By default the role is stored under /etc/ansible/roles/'$name_role' or you can just add it in a folder at the same workdir which your playbook already on it

## [!] - Some commands to memorise : 


1) `ansible-galaxy list` ==> this will give you what roles ,collections or whatever you have been downloaded from the galaxy rep !! ----

2) `ansible-galaxy dump | grep ROLE` ==> this will prompt the default role dir which located as a local store of roles

3) If you have role folder under your project and you want to save under it , simply use:  `ansible-galaxy install $name_role -p ./roles` 


# Ansible Quick Reference Recap

---

## 1️⃣ Ansible Module Categories

| Category       | Purpose                                           | Examples                        |
|----------------|---------------------------------------------------|--------------------------------|
| System         | Manage system-level resources                     | `user`, `group`, `service`, `iptables` |
| Files          | Create/update/delete files and directories       | `file`, `copy`, `lineinfile`, `blockinfile` |
| Commands       | Execute commands or scripts on a system          | `command`, `shell`, `raw`       |
| Packages       | Install or remove packages                        | `yum`, `apt`, `pip`            |
| Cloud/Networking | Provision cloud resources, manage networks      | `ec2_instance`, `azure_rm_vm`, `vmware_guest` |

---

## 2️⃣ Ansible Plugins

| Plugin Type         | Purpose                                                      | Example                                         |
|--------------------|--------------------------------------------------------------|------------------------------------------------|
| Inventory           | Provide a list of hosts                                      | `aws_ec2`, `ini`, `yaml`                       |
| Connection          | Define how Ansible connects to hosts                         | `ssh`, `winrm`, `docker`                        |
| Action              | Control how a module is executed                             | `assemble`, `include_tasks`                     |
| Callback            | Change how results are displayed or logged                  | `default`, `json`, `slack`                      |
| Lookup              | Fetch external data                                          | `file`, `env`, `aws_ssm`                        |
| Filter              | Transform data inside templates                               | `upper`, `lower`, `replace`                     |

---

## 3️⃣ Ansible Handlers

| Feature                 | Description                                                     | Example                         |
|-------------------------|-----------------------------------------------------------------|--------------------------------|
| Special task type        | Runs only when notified by another task                        | Restart a service after config changes |
| Idempotent               | Runs **once per host** even if notified multiple times         | `notify: Restart nginx`        |
| Common use cases         | Service restart, reload daemons, trigger scripts               | `service: name=nginx state=restarted` |

---

## 4️⃣ Ansible Roles

| Feature              | Description                                                      | Example                                    |
|---------------------|------------------------------------------------------------------|--------------------------------------------|
| Purpose             | Organize tasks, handlers, templates, variables into reusable units | `nginx_setup`, `mysql_install`             |
| Structure           | `tasks/`, `handlers/`, `templates/`, `files/`, `vars/`, `defaults/`, `meta/` | — |
| Usage               | Include in a playbook via `roles:`                                | `roles: - nginx_setup`                      |
| Advantage           | Modular, reusable, maintainable                                  | Run same role on multiple hosts/playbooks  |

---

## 5️⃣ Ansible Collections

| Feature              | Description                                                        | Example                                         |
|---------------------|--------------------------------------------------------------------|------------------------------------------------|
| Purpose             | Bundle roles, modules, plugins, playbooks into one package         | `amazon.aws`, `community.general`             |
| Source              | Ansible Galaxy (or private collections)                             | `ansible-galaxy collection install amazon.aws` |
| Usage               | Modules called with namespace `collection_name.module_name`        | `amazon.aws.ec2_instance`                      |
| Advantage           | Reusable, versioned, organized                                     | Easy to share and update                       |

---

## 6️⃣ Common Key Concepts Recap

| Concept             | Easy Explanation                                                 |
|--------------------|------------------------------------------------------------------|
| Idempotency         | Running a task multiple times → system ends in same state       |
| Dynamic Inventory   | Ansible automatically fetches host list from cloud (e.g., EC2)  |
| Free-form argument  | A single string argument for a module, available as `_raw_params` |
| Handlers            | “On-change tasks” triggered only when something changes         |

---

