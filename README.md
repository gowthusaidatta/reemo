# Reemo Remote Desktop Setup

This project uses **Reemo** for remote desktop access.

## Downloads

Choose the installer that matches the Windows system architecture:

| Architecture | Installer                                         |
| ------------ | ------------------------------------------------- |
| **ARM64**    | `https://download.reemo.io/reemo.setup.arm64.exe` |
| **x64**      | `https://download.reemo.io/reemo.setup.x64.exe`   |

## Installation

1. Download the appropriate installer.
2. Run the `.exe` file.
3. Follow the Reemo setup wizard.
4. When prompted for the Reemo Personal/Studio Key, use the key below.
5. Complete the installation.
6. Verify that the computer appears in the Reemo dashboard.

## Aditya Reemo Key

```text
4a770af21c2c
```

**Important:** This key provides access to the associated Reemo setup. Do not share this README publicly or commit the key to a public repository.

## Architecture

### ARM64

Use:

```text
reemo.setup.arm64.exe
```

### x64

Use:

```text
reemo.setup.x64.exe
```

Use the installer matching the computer's CPU architecture.

## Troubleshooting

### Computer is Offline

Check that:

* The computer is powered on.
* The computer has an internet connection.
* The Reemo Agent is running.
* The Reemo key is correct.

### Connection Issues

Check the Windows firewall and network configuration if the Reemo Agent cannot connect.

## Official Resources

* [Reemo Documentation](https://doc.reemo.io/)
* [Reemo Support](https://reemo.io/support/)

## Security

The Reemo key is sensitive information. If this repository is public, **remove the key before publishing it** and use a secure secret-management method instead.
