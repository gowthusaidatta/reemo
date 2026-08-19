# Reemo Remote Desktop Setup

This project uses **Reemo** for remote desktop access.

Reemo allows you to remotely access and control a computer through a web browser. The Reemo Agent must be installed on the computer that you want to access.

## Downloads

Choose the installer that matches your Windows system architecture:

| Architecture | Installer                     |
| ------------ | ----------------------------- |
| **ARM64**    | Reemo Windows ARM64 installer |
| **x64**      | Reemo Windows x64 installer   |

**ARM64:** `https://download.reemo.io/reemo.setup.arm64.exe`

**x64:** `https://download.reemo.io/reemo.setup.x64.exe`

You can also find the latest official installers on the [Reemo Download page](https://reemo.io/download/?trk=public_post_main-feed-card-text&utm_source=chatgpt.com).

## Installation

1. Download the appropriate installer for your computer.
2. Run the `.exe` installer.
3. Follow the Reemo setup wizard.
4. When prompted, enter your **Personal Key / Studio Key**.
5. Complete the installation.
6. The Reemo Agent will run in the background and the computer should appear in your Reemo portal.

## Reemo Key

The Reemo key is required to link the computer to the Reemo account.

**Do not commit the actual key to Git or share it publicly.**

Configure it locally using your private key:

```text
REEMO_KEY=<YOUR_PRIVATE_KEY>
```

> **Security:** If a real Reemo key has already been committed to a public or shared repository, revoke/rotate it and replace it with a new key.

## Architecture

### ARM64

Use the ARM64 installer on Windows ARM64 devices:

`reemo.setup.arm64.exe`

### x64

Use the x64 installer on standard Intel/AMD 64-bit Windows devices:

`reemo.setup.x64.exe`

Using the native installer for your CPU architecture is recommended.

## Troubleshooting

### Computer shows as Offline

Check that:

* The computer is powered on and connected to the internet.
* The Reemo Agent is running.
* The configured Personal/Studio Key is correct.

### Black screen

Reemo requires a monitor to be connected to the remote Windows computer for normal desktop capture. For headless systems, Reemo provides a virtual monitor driver.

### Connection performance

Reemo generally performs best when UDP connectivity is available. If UDP is blocked by a firewall or network, Reemo can use a TCP relay, which may increase latency and reduce performance.

## Official Documentation

* [Reemo Documentation](https://doc.reemo.io/?utm_source=chatgpt.com)
* [Reemo Installation Guide](https://doc.reemo.io/agent/installation.html?utm_source=chatgpt.com)
* [Reemo Support](https://reemo.io/support/?utm_source=chatgpt.com)

## Security

Never store Personal Keys, Studio Keys, passwords, API tokens, or other credentials directly in this repository.

For local development, use environment variables or another secure secret-management solution.

---

**Note:** Replace `<YOUR_PRIVATE_KEY>` with your actual Reemo key only on the machine where Reemo is being configured.
