# Linux Package Management with dpkg

## 1. Introduction

`dpkg` is a low-level package management tool used in Debian-based Linux distributions such as Ubuntu and Debian.

It is responsible for installing, removing, inspecting, and managing `.deb` packages.

Unlike APT, dpkg does not automatically resolve and install package dependencies.

## 2. Common dpkg Commands

### 2.1 Install a Package (`-i`)

The `-i` option installs a Debian package (`.deb` file).

```bash
sudo dpkg -i package.deb
```

**Explanation:**
- `sudo`: Executes the command with administrative privileges.
- `dpkg`: Runs the Debian package manager.
- `-i`: Installs the specified package.
- `package.deb`: The package file to install.

### 2.2 List Installed Packages (`-l`)

The `-l` option displays information about installed packages.

```bash
dpkg -l
```

To search for a specific package:

```bash
dpkg -l package-name
```

### 2.3 Search for a Package Owner (`-S`)

The `-S` option identifies which installed package owns a specific file.

```bash
dpkg -S /usr/bin/ls
```

This is useful when you want to find out which package provided a particular file.

### 2.4 Show Package Information (`-s`)

The `-s` option displays detailed information about a package.

```bash
dpkg -s package-name
```

The output includes information such as:
- Package status
- Version
- Architecture
- Dependencies
- Description

### 2.5 Audit Package Status (`-C`)

The `-C` option checks for packages that are partially installed or incorrectly configured.

```bash
sudo dpkg -C
```

It helps identify package management problems that may require attention.

### 2.6 Remove a Package (`-r`)

The `-r` option removes an installed package but keeps its configuration files.

```bash
sudo dpkg -r package-name
```

### 2.7 Purge a Package (`-P`)

The `-P` option removes a package along with its system-wide configuration files.

```bash
sudo dpkg -P package-name
```

**Difference between `-r` and `-P`:**

| Option | Package files | Configuration files |
|---|---|---|
| `-r` | Removed | Retained |
| `-P` | Removed | Removed |

### 2.8 Display Help (`--help`)

The `--help` option displays available commands and usage information.

```bash
dpkg --help
```

## 3. Summary

| Command | Description |
|---|---|
| `dpkg -i` | Install a `.deb` package |
| `dpkg -l` | List packages |
| `dpkg -S` | Find the package owning a file |
| `dpkg -s` | Show package information |
| `dpkg -C` | Audit package status |
| `dpkg -r` | Remove a package |
| `dpkg -P` | Purge a package and its configuration |
| `dpkg --help` | Display help information |

## 4. Key Takeaways

- `dpkg` is a low-level package management tool.
- It works with Debian package files (`.deb`).
- It can install, remove, inspect, and manage packages.
- It does not automatically resolve package dependencies.
- APT is a higher-level package management tool that handles dependency resolution.

---

**Learning Path:** Linux Fundamentals → Package Management → System Administration

# Linux Package Management with APT

## 1. Introduction

APT (Advanced Package Tool) is a high-level package management system used in Debian-based Linux distributions, such as Ubuntu and Debian.

APT simplifies software management by allowing users to install, update, upgrade, remove, and inspect packages.

Unlike `dpkg`, APT automatically resolves package dependencies and retrieves packages from configured software repositories.

APT uses `dpkg` as its underlying package installation and management system.

## 2. APT vs dpkg

| Feature | dpkg | APT |
|---|---|---|
| Management level | Low-level | High-level |
| Package installation | Local `.deb` files | Repositories and local packages |
| Dependency resolution | No automatic resolution | Automatic resolution |
| Repository management | No | Yes |
| Package search | Limited to local package database | Searches repository package indexes |
| Package updates | No repository update mechanism | Supports package updates |

**Key concept:** APT manages package retrieval and dependencies, while dpkg performs low-level package operations.

## 3. Display APT Help

The `--help` option displays available APT commands and their usage.

```bash
apt --help
```

It provides a quick overview of common operations, including:

- install
- remove
- purge
- update
- upgrade
- search
- show
- list
- autoremove

For more detailed information about a specific command, use its manual page:

```bash
man apt
```

## 4. Updating Package Information

### 4.1 apt update

```bash
sudo apt update
```

Downloads the latest package information from configured repositories.

This operation updates the local package index but does not install or upgrade packages.

**Purpose:**
- Refresh available package versions.
- Retrieve updated repository metadata.
- Prepare the system for package installation and upgrades.

## 5. Upgrading Packages

### 5.1 apt upgrade

```bash
sudo apt upgrade
```

Upgrades installed packages to their latest available versions.

It installs available upgrades without removing currently installed packages to resolve dependency changes.

### 5.2 apt full-upgrade

```bash
sudo apt full-upgrade
```

Performs a more comprehensive system upgrade.

Unlike `apt upgrade`, this command can install new packages or remove existing packages when necessary to resolve dependency changes.

**Important:** Review the proposed changes before confirming, especially when packages may be removed.

### 5.3 apt dist-upgrade

```bash
sudo apt dist-upgrade
```

This is the traditional APT command for performing a distribution-aware upgrade.

It can handle changing dependencies by installing or removing packages when required.

On modern APT versions, `apt full-upgrade` provides the corresponding functionality.

**Important distinction:**

`dist-upgrade` does not automatically mean upgrading Ubuntu to a new major release. Distribution release upgrades require a separate release-upgrade procedure.

### Upgrade comparison

| Command | Installs new dependencies | Can remove packages |
|---|---|---|
| `apt upgrade` | Limited | No, not to resolve upgrades |
| `apt full-upgrade` | Yes | Yes |
| `apt dist-upgrade` | Yes | Yes |

## 6. Installing Packages

### 6.1 apt install

```bash
sudo apt install package-name
```

Installs a package and automatically resolves its dependencies.

Example:

```bash
sudo apt install nginx
```

APT downloads Nginx and the required dependencies from configured repositories.

### 6.2 Installing Multiple Packages

```bash
sudo apt install nginx git curl
```

Installs multiple packages in one operation.

### 6.3 Reinstalling a Package

```bash
sudo apt install --reinstall nginx
```

Reinstalls an already installed package.

This can be useful when package-managed files are damaged or missing.

## 7. Removing Packages

### 7.1 apt remove

```bash
sudo apt remove package-name
```

Removes the package while generally retaining its system-wide configuration files.

### 7.2 apt purge

```bash
sudo apt purge package-name
```

Removes the package and its system-wide configuration files managed by the package manager.

### 7.3 apt autoremove

```bash
sudo apt autoremove
```

Removes automatically installed dependencies that are no longer needed by other installed packages.

### 7.4 apt clean

```bash
sudo apt clean
```

Removes downloaded package files from the local APT cache.

### 7.5 apt autoclean

```bash
sudo apt autoclean
```

Removes outdated package files from the local cache that can no longer be downloaded.

## 8. Searching for Packages

### 8.1 apt search

```bash
apt search package-name
```

Searches available package information in configured repositories.

Example:

```bash
apt search nginx
```

This displays packages matching the search term.

## 9. Displaying Package Information

### 9.1 apt show

```bash
apt show package-name
```

Displays detailed information about a package.

The output may include:

- Package name
- Version
- Architecture
- Dependencies
- Package size
- Description
- Repository information

Example:

```bash
apt show nginx
```

## 10. Listing Packages

### 10.1 List All Available Packages

```bash
apt list
```

Displays package information known to APT.

### 10.2 List Installed Packages

```bash
apt list --installed
```

Displays packages currently installed on the system.

### 10.3 List Upgradable Packages

```bash
apt list --upgradable
```

Displays installed packages for which newer versions are available.

## 11. Understanding APT Cache

APT maintains a local cache of package metadata and information.

The `apt-cache` command allows users to query this information without installing packages.

### 11.1 apt-cache search

```bash
apt-cache search package-name
```

Searches the local package metadata.

Example:

```bash
apt-cache search nginx
```

### 11.2 apt-cache show

```bash
apt-cache show package-name
```

Displays available package records from the local package cache.

### 11.3 apt-cache policy

```bash
apt-cache policy package-name
```

Displays package version information and repository priorities.

Example:

```bash
apt-cache policy nginx
```

This is useful for checking:
- Installed version
- Candidate version
- Available repository versions
- Package priorities

### 11.4 apt-cache depends

```bash
apt-cache depends package-name
```

Displays the dependencies declared for a package.

Example:

```bash
apt-cache depends nginx
```

This helps identify which other packages a package depends on.

### 11.5 apt-cache rdepends

```bash
apt-cache rdepends package-name
```

Displays reverse dependencies: packages that depend on the specified package.

Example:

```bash
apt-cache rdepends nginx
```

### 11.6 apt-cache stats

```bash
apt-cache stats
```

Displays statistics about the local package cache, including the number of package records and dependency relationships.

### 11.7 apt-cache check

```bash
apt-cache check
```

Checks the local package cache for consistency and dependency-related problems.

It is a diagnostic operation and does not install or remove packages.

## 12. Understanding Package Dependencies

A dependency is another package or capability required by a software package.

For example, an application may require specific libraries to function correctly.

APT automatically handles dependency resolution during installation and upgrades.

### Dependency inspection

```bash
apt-cache depends nginx
```

Displays dependencies declared by the Nginx package.

To inspect reverse dependencies:

```bash
apt-cache rdepends nginx
```

**Important:** `depends` and `rdepends` describe package relationships. They do not necessarily mean every listed package is installed.

## 13. Practical Example: Installing and Inspecting Nginx

The following workflow demonstrates common APT operations.

### Step 1: Update repository information

```bash
sudo apt update
```

### Step 2: Search for Nginx

```bash
apt search nginx
```

### Step 3: Inspect package information

```bash
apt show nginx
```

### Step 4: Check available versions

```bash
apt-cache policy nginx
```

### Step 5: Inspect dependencies

```bash
apt-cache depends nginx
```

### Step 6: Install Nginx

```bash
sudo apt install nginx
```

### Step 7: Verify installation

```bash
apt list --installed | grep nginx
```

### Step 8: Check available upgrades

```bash
apt list --upgradable
```

### Step 9: Remove Nginx (optional)

```bash
sudo apt remove nginx
```

## 14. Important APT Commands Reference

| Command | Description |
|---|---|
| `apt --help` | Display command help |
| `man apt` | Open the APT manual |
| `apt update` | Refresh package indexes |
| `apt upgrade` | Upgrade installed packages |
| `apt full-upgrade` | Upgrade packages with dependency changes |
| `apt dist-upgrade` | Distribution-aware package upgrade |
| `apt install` | Install packages |
| `apt install --reinstall` | Reinstall a package |
| `apt remove` | Remove a package |
| `apt purge` | Remove a package and its system-wide configuration |
| `apt autoremove` | Remove unnecessary automatic dependencies |
| `apt clean` | Clear downloaded package cache files |
| `apt autoclean` | Remove obsolete cached package files |
| `apt search` | Search available packages |
| `apt show` | Display package information |
| `apt list` | List packages |
| `apt list --installed` | List installed packages |
| `apt list --upgradable` | List upgradable packages |
| `apt-cache search` | Search local package metadata |
| `apt-cache show` | Display cached package records |
| `apt-cache policy` | Display package version and repository priorities |
| `apt-cache depends` | Display package dependencies |
| `apt-cache rdepends` | Display reverse dependencies |
| `apt-cache stats` | Display package cache statistics |
| `apt-cache check` | Check package cache consistency |

## 15. Key Takeaways

1. APT is a high-level package management tool for Debian-based Linux distributions.
2. APT automatically resolves package dependencies.
3. `apt update` refreshes repository metadata.
4. `apt upgrade` upgrades installed packages.
5. `apt full-upgrade` can install or remove packages to resolve dependency changes.
6. `apt-cache` provides tools for inspecting local package metadata.
7. `apt-cache depends` displays package dependencies.
8. `apt-cache rdepends` displays reverse dependencies.
9. `apt remove` and `apt purge` have different configuration-file removal behavior.
10. APT uses dpkg to perform low-level package operations.

---

**Learning Path:** Linux Fundamentals → Package Management → APT

**Level:** Beginner

**Topic:** Advanced Package Tool (APT)

**Environment:** Ubuntu / Debian

**Documentation Type:** Technical Learning Notes

**Status:** Beginner

**Topic:** Debian Package Management with dpkg
