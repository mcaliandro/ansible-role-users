# Testing this role with Molecule

Molecule tests the role on real machines: fresh virtual machines of every supported release.
**Molecule does not create or destroy them.** You provide them, list them in an inventory, run the tests, then throw them away.

```
provide fresh machines  ->  molecule test  ->  throw the machines away
```

A test only counts on machines that have never been used before: the role changes users, groups, SSH keys and sudoers, so a second run on the same machines proves nothing.


## Requirements

On your workstation:
- [Molecule](https://ansible.readthedocs.io/projects/molecule/) and ansible-core;
- network access to Ansible Galaxy on the first run (Molecule installs the collections in `requirements.yml`).

Test machines, one per supported release (Debian 12, Debian 13, Ubuntu 24.04, Ubuntu 26.04):
- **fresh**: never used for a test (see [Fresh machines only](#fresh-machines-only));
- **throwaway**: the role changes the system; never point the tests at a machine you care about;
- reachable over SSH from your workstation, with key authentication;
- a user with passwordless `sudo`;
- Python 3 (any cloud image has it);
- **cloud-init** installed: `prepare.yml` waits for `cloud-init status --wait` before testing;
- no users named `alice`, `bob`, `carol`, `dave`, `erin` or `frank`, and these IDs unused: 450, 451, 452, 460, 2000, 2001, 2010, 2011, 2020, 2100, 59999.


## Scenarios

| Scenario | Tests | Extra hardware |
|---|---|---|
| `default` | regular and system groups and users, passwords, SSH authorized keys, sudoers rules and drop-ins, removal of users, groups and drop-ins | none |

It runs on all four supported releases.


## Describe the machines: `inventory.yml`

Each scenario reads `molecule/<scenario>/inventory.yml`. The file is **not committed** (`.gitignore`): it describes your machines, not the role. Create it before the first run, one host per release:

```yaml
---
all:
  vars:
    ansible_user: <user with passwordless sudo>
    ansible_ssh_private_key_file: <path to the private key>
    # Throwaway machines get new host keys every time they are recreated:
    # don't check them and don't save them in ~/.ssh/known_hosts.
    ansible_ssh_common_args: >-
      -o StrictHostKeyChecking=no
      -o UserKnownHostsFile=/dev/null
      -o IdentitiesOnly=yes

  hosts:
    <debian12 machine>:
    <debian13 machine>:
    <ubuntu2404 machine>:
    <ubuntu2604 machine>:
```

Host names must resolve from your workstation; otherwise set `ansible_host: <address>` on each host.
Only disable host key checking for throwaway test machines.


## Run a test

From the role's root directory, with fresh machines listed in the scenario's inventory:

```shell
molecule test
```

The steps (`test_sequence` in `molecule.yml`):

| Step | What it does |
|---|---|
| `dependency` | installs the collections in `requirements.yml` |
| `destroy` | **destroys nothing**: there is no `destroy.yml`, so it only resets Molecule's own state |
| `syntax` | syntax check of `converge.yml` |
| `prepare` | waits for SSH and cloud-init, refuses used machines, marks them as used, adds the scenario's fixtures |
| `converge` | applies the role with the scenario's variables |
| `idempotence` | applies the role again: it must report **zero changed** tasks |
| `verify` | checks the result with plain Ansible asserts |
| `destroy` | resets Molecule's state again |

Then throw the machines away.


## Development loop

While working on a change, run the steps one at a time on the same machines:

```shell
molecule converge      # runs prepare the first time, then converge
molecule idempotence
molecule verify
```

Molecule remembers that `prepare` ran and skips it afterwards. **After replacing the machines with fresh ones, reset that state first**, or `prepare` is skipped:

```shell
molecule reset
```

A final `molecule test` on fresh machines is what counts.


## Rules

### Fresh machines only
`prepare.yml` writes a marker, `/var/lib/molecule-prepared`, and refuses any machine that already has it ("already used by a test"). Replace the machines with fresh ones and rerun.

### Never add a `destroy.yml`
The scenario has no `create.yml` or `destroy.yml` (`managed: false`): Molecule never touches the machines' lifecycle. A `destroy.yml` would run in the middle of every `molecule test`.

### Idempotence must be zero
The second converge must report no changed task. No `molecule-idempotence-notest` tags.

### Checks are plain Ansible
`verify.yml` uses `ansible.builtin.assert` (and the modules it needs to read the state). No Testinfra.

### Each scenario is self-contained
Each scenario has its own `prepare.yml`: the common part (wait for SSH and cloud-init, refuse used machines, write the marker) plus its own fixtures. `converge.yml` and `verify.yml` are kept in sync: what converge sets, verify checks.

### Never commit the inventory
`molecule/*/inventory.yml` and `molecule/*/molecule.log` are gitignored.


## Logs

Every Ansible step appends its output to `molecule/<scenario>/molecule.log` (gitignored), run after run. Molecule's own messages (step headers, the idempotence summary) are only on the terminal.
