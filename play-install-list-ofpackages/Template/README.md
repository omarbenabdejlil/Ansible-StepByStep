## Last template exercice correction  :

### Navigate to /home/bob/playbooks/inventory/ directory. A report template named inventory.csv.j2 is given under the templates directory.


### Update the template to print the requested details of all hosts defined in /home/bob/playbooks/inventory/inventory file. Further update /home/bob/playbooks/inventory/generate-inventory.yml playbook to generate the report and place it on the student-node node at /tmp/inventory.csv.



### Use below variables from the gathered facts for each host.

```bash
ansible_architecture
ansible_distribution_version
ansible_memtotal_mb
ansible_processor_cores
ansible_processor_count
```



### Syntax Check

### Run the Playbook to make sure it works fine

"/tmp/inventory.csv" contains the details of all hosts defined in "/home/bob/playbooks/inventory/inventory" file?
