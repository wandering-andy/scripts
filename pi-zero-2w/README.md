# Pi Zero 2 W boot templates

These are sanitized examples based on a Raspberry Pi OS boot partition. They configure first-boot Wi-Fi and SSH, clone Quartermaster's `pi-zero-2w` branch, and enable SPI and the UART for the SX1262/GNSS HAT. They do **not** install or start Quartermaster. Hardware support is untested.

Use the files from the actual image as the starting point: boot settings and partition IDs vary between images. Back up the boot partition before editing it. Cloud-init reads `user-data` and `network-config` on first boot; editing them later does not necessarily reconfigure an existing system.

Before first boot:

1. In `network-config`, replace the Wi-Fi placeholders and set the two-letter regulatory country for your location.
2. In `user-data`, replace the public-key placeholder with your SSH public key. SSH password login is disabled; without a valid key you may be unable to log in. The example grants passwordless sudo to `wardriver`.
3. In `cmdline.txt`, replace the root PARTUUID placeholder with the root PARTUUID from **your image's original cmdline.txt**. Keep the entire file on one line. An incorrect ID prevents boot.
4. Merge the `config.txt` changes into your image's file rather than assuming this example matches your OS. Enable SPI and UART; remove the serial console from `cmdline.txt` so the GNSS can use it.

Keep the populated files private: the boot partition contains the Wi-Fi password in plaintext. Never commit credentials or device-specific identifiers. Cloud-init may retain a copy of its input on the root filesystem.

## Changes from the original files

- Wi-Fi credentials, SSH key, hostname, timezone and partition identifier were replaced with examples or placeholders. The Tailscale auth key and GitHub SSH-key import were removed. The supplied password was removed, and password SSH login is disabled.
- `user-data` checks out `pi-zero-2w` rather than the repository's default branch. The Tailscale installation and authentication commands were omitted; configure Tailscale separately after login. The fallback filesystem expansion command was omitted because its device-path calculation was incorrect; use Raspberry Pi OS's documented expansion method if needed.
- `config.txt` adds `enable_uart=1`; `cmdline.txt` removes the serial login console to leave the UART available for GNSS. The existing SPI, I2C and host-mode settings are retained. The USB host overlay and other image-specific settings should be verified for the target hardware.
