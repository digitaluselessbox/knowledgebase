# SSH Config (`~/.ssh/config`)

The `~/.ssh/config` file allows you to configure SSH connections centrally.

Instead of specifying the SSH key for every SSH or Git command, you can define it once in this file.

This makes SSH and Git commands simpler, cleaner, and easier to maintain.

---

# Location

The file is located in your home directory:

```text
~/.ssh/config
```

If it does not exist yet, you can create it easily:

```bash
nano ~/.ssh/config
```

After saving the file, set the correct permissions:

```bash
chmod 600 ~/.ssh/config
```

---

# Example

```text
Host github-homeautomation
    HostName github.com
    User git
    IdentityFile ~/.ssh/homeautomation_github
    IdentitiesOnly yes
```

---

# Explanation

## Host

```text
Host github-homeautomation
```

`Host` is a freely chosen alias.

It does **not** have to match the actual server name.

You can later use this alias in SSH and Git commands.

Example:

```bash
ssh github-homeautomation
```

oder

```bash
git clone git@github-homeautomation:USERNAME/REPOSITORY.git
```

---

## HostName

```text
HostName github.com
```

The actual target server.

The `Host` alias is internally resolved to this server.

---

## User

```text
User git
```

The username for the SSH connection.

For GitHub, this is always:

```text
git
```

Your actual GitHub username is used later in the repository path.

---

## IdentityFile

```text
IdentityFile ~/.ssh/homeautomation_github
```

Specifies which private SSH key should be used.

The corresponding public key (`.pub`) must first be added to GitHub as a Deploy Key or SSH Key.

---

## IdentitiesOnly

```text
IdentitiesOnly yes
```

SSH uses only the specified key.

This prevents SSH from automatically trying other keys.

This setting is especially recommended when multiple SSH keys exist on the same system.

---

# Without SSH Config

Without a configuration file, the key must be specified for every connection.

Example:

```bash
ssh -i ~/.ssh/homeautomation_github git@github.com
```

oder

```bash
GIT_SSH_COMMAND="ssh -i ~/.ssh/homeautomation_github" git clone git@github.com:USERNAME/REPOSITORY.git
```

These commands are longer and more error-prone.

---

# With SSH Config

Once the configuration has been created, the following is sufficient:

```bash
git clone git@github-homeautomation:USERNAME/REPOSITORY.git
```

SSH automatically uses the correct key.

---

# Multiple GitHub Keys

A major advantage of SSH configuration is support for multiple keys.

Example:

```text
Host github-homeautomation
    HostName github.com
    User git
    IdentityFile ~/.ssh/homeautomation_github

Host github-work
    HostName github.com
    User git
    IdentityFile ~/.ssh/company_key

Host github-private
    HostName github.com
    User git
    IdentityFile ~/.ssh/private_key
```

All connections go to `github.com` but use different SSH keys.

This cleanly separates personal projects, company projects, and deploy keys.

---

# Using Deploy Keys

For servers such as a Raspberry Pi, using a Deploy Key is recommended.

Steps:

1. Generate a dedicated SSH key pair.
2. Add the public key (`*.pub`) as a Deploy Key in the GitHub repository.
3. Store the private key securely on the Raspberry Pi.
4. Configure `~/.ssh/config` accordingly.
5. Clone the repository using the defined host alias.

This ensures the Raspberry Pi has access only to the intended repository.

---

# Testing the Connection

You can test the SSH connection:

```bash
ssh -T github-homeautomation
```

The first time you connect, you will see:

```text
Are you sure you want to continue connecting (yes/no)?
```

After confirmation, the host is stored in `~/.ssh/known_hosts`.

If authentication succeeds, GitHub confirms the connection.

---

# Best Practices

* Use a separate SSH key for each system or repository.
* Never share or commit private keys.
* Public keys (`*.pub`) can be shared.
* Whenever possible, create Deploy Keys with read-only permissions.
* Use the `~/.ssh/config` file to manage keys centrally.
* Choose meaningful host aliases (e.g. `github-homeautomation`, `github-work`, `github-private`).

---

# Conclusion

The `~/.ssh/config` file greatly simplifies working with SSH.

Instead of specifying the correct key for every connection, the mapping is defined once in a central location. This is especially useful when working with multiple GitHub repositories or different SSH keys, resulting in a clean and maintainable configuration.
