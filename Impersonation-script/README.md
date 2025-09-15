# GCP Impersonation Script Setup

This guide explains how to install and use the GCP Impersonation script for system-wide access on your machine.

## Steps to Install

### Step 1: Move the Script to `/usr/local/bin`

To make the script available for all users, move it to the `/usr/local/bin` directory:

```sh
sudo mv /path/to/your/script/gcp.sh /usr/local/bin/
```

Replace `/path/to/your/script` with the actual location of your `gcp.sh` file.

### Step 2: Make the Script Executable

Grant execute permissions to the script:

```sh
sudo chmod +x /usr/local/bin/gcp.sh
```

## Usage

Once installed, you can run the script from anywhere using:

```sh
gcp.sh <project-id>
```

Replace `<project-id>` with your actual GCP project ID.

## Notes
- You may need to provide your password for `sudo` commands.
- Ensure you have the necessary permissions to move files and change permissions in `/usr/local/bin`.

## Troubleshooting
- If you encounter a "command not found" error, verify that `/usr/local/bin` is in your system's `PATH`.
- Use `echo $PATH` to check your current `PATH` variable.
