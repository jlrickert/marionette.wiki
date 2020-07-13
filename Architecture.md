# Terminology

- controller: Ansible controller that is located at a centralized controller

# Directory Layout

- roles
- playbooks
- group_vars
- host_vars
## group_vars

These are manually edited and handled by the controller

## Roles

Contains generic tasks to fulfill the role.  Variables should be passed in form the controller

## Playbooks

Should 