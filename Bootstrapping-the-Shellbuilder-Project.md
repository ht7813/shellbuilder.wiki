# Bootstrapping the Shellbuilder Project

## Overview

Shellbuilder uses itself for building (a self-hosting design). To resolve this "chicken-and-egg" problem, we provide a bootstrap script that handles initial setup.

## Prerequisites

- Git
- Bash (v4.0+ recommended)
- Standard Unix tools (chmod, cp, sudo)

## Installation Steps

### 1. Clone the Repository

```bash
git clone https://github.com/ht7813/shellbuilder.git
cd shellbuilder
```

*Note: Replace with your actual repository URL if different*

### 2. Run the Bootstrap Script

```bash
./bootstraper.sh
```

This will:
- Perform initial build
- Create necessary directories
- Generate the `shellbuilder` executable

### 3. Install the Executable

After bootstrapping, you'll find the build output in:

```bash
ls build/
# Output: dist  shellbuilder
```

To install system-wide:

```bash
chmod +x build/shellbuilder  # Add execute permission
sudo cp build/shellbuilder /usr/local/bin  # Install to system path
```

*Why /usr/local/bin?*  
We recommend `/usr/local/bin` over `/usr/bin` because:
- It's the standard location for locally built software
- Doesn't interfere with system package manager files
- Typically earlier in PATH for easier override

## Verification

Confirm successful installation:

```bash
which shellbuilder
# Should return: /usr/local/bin/shellbuilder

shellbuilder version
# Should display version information
```

## Design Notes

1. **Manual Permission Setting**: The bootstrap process intentionally doesn't set execute permissions to:
   - Follow security best practices
   - Make the installation process explicit
   - Allow for custom installation paths

2. **Self-hosting**: After bootstrap, you can use the installed Shellbuilder to rebuild itself:
   ```bash
   shellbuilder clean
   shellbuilder build
   ```

## Troubleshooting

If you encounter permission issues:
```bash
# Ensure bootstrap script is executable
chmod +x bootstraper.sh

# For installation failures, try:
sudo mkdir -p /usr/local/bin
sudo chown $(whoami) /usr/local/bin
```