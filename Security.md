# Security

## Locking down root

SSH access to the `root` user is allowed on fresh server installs. The `secure-root.yml` playbook does a few things to lock the server down:

* Creates users with `sudo` privileges
* Disable SSH `root` login
* Disable password authentication for SSH access
* Set better SSH defaults

## Usage

1. Configure variables (see Configuration)
2. Ensure server is created (but not provisioned with `server.yml`)
3. Run `secure-root.yml` playbook (`ansible-playbook -i hosts/ENVIRONMENT secure-root.yml`)
4. Update `server.yml` settings (see below)
5. Run `server.yml` playbook with `--ask-sudo-pass` option

By default `server.yml` has its `remote_user` set to `root`. Make the following changes:

```diff
- remote_user: root
+ remote_user: admin
+ sudo: True
```

### Configuration

* `sudoers` (in `group_vars/all`) - contains a list of dictionaries of users to create
* `sudoer_passwords` (in `vars/sudoer_passwords`) -  dictionary of user => password pairs used when creating users with sudo privileges

Here's an example list of `sudoers`:

```yaml
sudoers:
  - user: admin
    groups:
      - sudo
  - user: another_user
    groups:
      - sudo
```

`user` is the key to be used when creating the user and `groups` is an array used to determine the groups the user belongs to. The first item in the array will be used when setting the user's primary group.

Here's an example list of `sudoer_passwords`:

```yaml
sudoers:
  admin: $6$rounds=100000$JUkj1d3hCa6uFp6R$3rZ8jImyCpTP40e4I5APx7SbBvDCM8fB6GP/IGOrsk/GEUTUhl1i/Q2JNOpj9ashLpkgaCxqMqbFKdZdmAh26/
  another_user: $6$rounds=100000$r3ZZsk/uc31cAxQT$YHMkmKrwgXr3u1YgrSvg0wHZg5IM6MLEzqOraIXqh5o7aWshxD.QaNeCcUX3KInqzTqaqN3qzo9nvc/QI0M1C.
```

The passwords were generated using the python command [found here](http://docs.ansible.com/faq.html#how-do-i-generate-crypted-passwords-for-the-user-module). The passwords generated here are `example_password` and `another_password`, respectively. The ansible user module doesn't handle any encryption and passwords must be encrypted beforehand. It's also recommended `vars/sudoer_passwords.yml` be encrypted using one of the encryption methods described in the [passwords](#passwords) section of this document. Passwords are stored separately in order to ease the separation of encrypted var files and are looked up based on the user name.
