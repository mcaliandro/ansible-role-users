Ansible role for Linux users and groups management
=========

This role allows you to manage Linux users and groups, sudoers, and authorized SSH keys.


Requirements
------------

- `ansible-core` 2.20 or later;
- `sudo` installed on the host, only to add sudoers rules: the role does not install it, and stops before changing anything if it is missing.

From collection [ansible.posix](https://docs.ansible.com/projects/ansible/latest/collections/ansible/posix/index.html), version 2.2.2:
- [authorized_key](https://docs.ansible.com/projects/ansible/latest/collections/ansible/posix/authorized_key_module.html) module to manage SSH authorized keys.

From collection [community.general](https://docs.ansible.com/projects/ansible/latest/collections/community/general/index.html), version 13.4.0:
- [sudoers](https://docs.ansible.com/projects/ansible/latest/collections/community/general/sudoers_module.html) module to manage sudoers files.


Role Variables
--------------

A description of the settable variables for this role (see `defaults/main.yml`).

The role checks its variables before changing anything on the host, and stops if a mandatory field is missing, a field is unknown (for example, misspelled) or a value is not allowed.

### Manage groups
Use the list `users_groups` to specify the groups to be added or removed from the host using `ansible.builtin.group` module.

For example:
```yaml
users_groups:
  - { name: sysadmin, gid: 2000 }
  - { name: developer, state: absent }
```

List of common fields for both regular and system groups:
- `name` (mandatory): name of the group; 
- `gid` (optional): group's GID; by default, a regular group must have `1000 <= GID <= 59999`, while a system group `1 <= GID <= 999`;
- `system` (optional): whether the group is a system group (`system=true`) or a regular (`system=false`, default);
- `state` (optional): whether to add (`state=present`, default) or remove (`state=absent`) a group; the role stops if the group is still the primary group of a user.

The role adds the groups first, then manages the users in the order of `users_users`, and removes the groups last. So, a group can be removed in the same run that removes its users or moves them to another primary group, but its name and GID can be used again only from the next run.

### Manage users
Use the list `users_users` to specify the users to be added or removed from the host using `ansible.builtin.user` module.

For example:
```yaml
users_users:
  - { name: alice, groups: [sysadmin], password: "HASHED_PASSWORD" }
  - { name: bob, state: absent, remove_home: true }
```

List of common fields for both regular and system users:
- `name` (mandatory): name of the user;
- `gecos` (optional): description of the account;
- `group` (optional): primary group associated to the user; it must already exist on the host or be listed in `users_groups`, and the role doesn't change its GID; by default, if `group` is not set, the system creates a primary group with the same name of the user, and with `GID = UID` when that GID is free. If a group with that name already exists, the role stops: set `group` to use it. To choose the GID, add the group to `users_groups` and set it as `group`;
- `groups` (optional): exact list of supplementary groups: the user is removed from any other group, and `groups: []` removes the user from all of them; by default, if `groups` is not set, the current supplementary groups are left unchanged;
- `shell` (optional): user's shell; by default, regular user is set with `/bin/bash`, system user with `/sbin/nologin`;
- `uid` (optional): user's UID; by default, a regular user must have `1000 <= UID <= 59999`, while a system user `1 <= UID <= 999`;
- `system` (optional): whether the user is a system user (`system=true`) or a regular (`system=false`, default);
- `state` (optional): whether to add (`state=present`, default) or remove (`state=absent`) a user; the user's private group (primary group with the same name) is removed too, even if it has other members, but the role stops if it is the primary group of another user; a primary group with a different name is kept;
- `remove_home` (optional but allowed only if `state=absent`): delete the user along with its home directory and mail spool; by default, they are kept. The role stops if the user is logged in or has running processes.

For a regular user, the role creates automatically the home directory, while these additional fields should be specified:
- `password` (optional): the encrypted hash of the user's password; if not set, the password of an existing user is left unchanged, while a new user has no usable password;
- `update_password` (optional): when to apply `password`: at every run (`update_password=always`, default), so a password changed on the host is reset, or only when the user is created (`update_password=on_create`), so later changes of `password` are ignored for that user;
- `password_lock` (optional): whether to lock the user's password (`password_lock=true`) or to unlock it (`password_lock=false`, allowed only if `password` is set); if not set, the lock is left unchanged.

**NOTE**: Applying a new `password` to a locked user also unlocks it, unless `password_lock=true` is set. To unlock a user without replacing the password chosen on the host, set also `update_password=on_create`.

For a system user, no home directory is created and SSH keys are not allowed, while the password is locked by default.

### Manage SSH authorized keys
Use the list `users_authorized_keys` to specify the list of SSH authorized keys for each user.
The role uses `ansible.posix.authorized_key` module to manage such keys.

For example:
```yaml
users_authorized_keys:
  - user: alice
    ssh_keys: ["ALICE's_SSH_KEY"]
```

- `user` (mandatory): the user the keys belong to, already on the host or listed in `users_users`;
- `ssh_keys` (mandatory): the complete list of the user's keys, each with its options, if any. Any other key in the user's `authorized_keys` file is deleted, and `ssh_keys: []` deletes them all.

The keys of the users not listed in `users_authorized_keys` are left unchanged.

**WARNING**: The keys added by other tools (for example `cloud-init`) or by the user are deleted too. If you list the user that Ansible connects with, include the key it uses, or you will be locked out of the host.

SSH keys are allowed only for regular users with their home directory under `/home`. So, the role stops before changing anything on the host if the user is a system user, has the home directory elsewhere (like `root`), is marked `state=absent`, or does not exist and is not listed in `users_users`.

In check mode, the keys of the users that do not exist yet are skipped.

### Manage sudoers
Use the list `users_sudoers_rules` to add or remove sudoers rules using `community.general.sudoers` module.
The rules will be stored as dedicated drop-in files within the directory `/etc/sudoers.d/`.

For example:
```yaml
users_sudoers_rules:
  - file: 10-sysadmin-group
    group: sysadmin
    commands: ['/usr/bin/systemctl']
  - { file: 20-developer-group, state: absent }
```

**NOTE**: This role makes distinction between rules to be applied to a user or a group. So, each rule must have exactly one of the `group` and `user` fields.

**NOTE**: `sudo` ignores the files whose name contains `.` or ends in `~`, so the role refuses to add them. They can still be removed with `state=absent`.

**WARNING**: `state=absent` removes any file in `/etc/sudoers.d/`, even if it was not created by this role. Files like `90-cloud-init-users` may be what allows the user that Ansible connects with to run `sudo` without a password: if you remove such a file, add a rule that replaces it, or Ansible will be locked out. The role adds all the rules first and then removes the files, so both can be done in the same run:
```yaml
users_sudoers_rules:
  - { file: 10-ansible, user: ansible, nopassword: true }
  - { file: 90-cloud-init-users, state: absent }
```

The role checks the filenames and the fields before changing anything on the host, while the syntax of each file is checked with `visudo` when it is installed.

- `file` (mandatory): filename associated to the sudoers rule, without `/`; each file can be listed only once;
- `state` (optional): whether to add (`state=present`, default) or remove (`state=absent`) the rule; to remove it, only `file` is needed and the other fields are ignored, but they must be valid;
- `user` (mandatory, but not in conjunction with `group`): the user the sudoers rule is applied to;
- `group` (mandatory, but not in conjuction with `user`): the group the sudoers rule is applied to;
- `defaults` (optional): list of `Defaults` directives to include in the rule, each written as it is; by default, the list is empty;
- `host` (optional): the host where the rule is applied to; by default, it is set to `ALL`;
- `runas` (optional): the target user; by default, it is set to `ALL`;
- `commands` (optional): list of commands allowed by the rule, each written as it is (a comma within a command must be escaped as `\,`); by default, it is set to `[ALL]`;
- `noexec` (optional): whether to prevent a command to run further sub-commands (`noexec=true`) or not (`noexec=false`, default);
- `nopassword` (optional): whether a password is required to be prompted (`nopassword=false`, default) or not (`nopassword=true`).


Dependencies
------------

None.


Example Playbook
----------------

```yaml
# Usage:
#   ansible-playbook -l <host/group> users.yml
---
- name: Manage Linux users and groups
  hosts: all
  become: true

  roles:
    - mcaliandro.users
```


License
-------

Apache License


Author Information
------------------

Created in 2026 by Matteo Caliandro, <mcaliandro.dev@gmail.com>
