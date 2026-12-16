# MUST READ --- PrismaDroid 6.2.17 Setup Guide

**Language: English**\
**Document:** Local account setup, floating windows activation, and
Developer options

> This guide is written for PrismaDroid 6.2.17. Android menu names may
> vary by device brand and ROM version. Follow the wizard and the status
> shown by PrismaDroid; do not change unrelated system options.

## 1. Before you begin

-   Make sure PrismaDroid is installed and opens normally.
-   Floating windows require **Android 10 or newer**.
-   Have Wi-Fi available to start Shizuku through Wireless debugging.
-   Install **Shizuku** from its official source:
    https://shizuku.rikka.app/
-   Use a trusted Wi-Fi network during pairing.
-   Keep your local account password private and secure.

## 2. Set up a PrismaDroid local account

On first launch, follow the setup/welcome wizard.

### Step 1 --- Account information

Enter:

-   **Full name:** the display name for your user.
-   **Username:** 2--24 characters; English letters, numbers, dot (`.`),
    hyphen (`-`) or underscore (`_`) only.
-   **Password:** at least 4 characters.
-   **Confirm password:** enter the same password again.

If the username or password does not meet the requirements, the wizard
displays an error and asks you to correct it.

### Step 2 --- PIN (optional)

-   You may skip the PIN.
-   To use one, enter 4--8 digits and confirm it.
-   After five incorrect PIN attempts, the desktop applies a waiting
    period before another attempt.

### Step 3 --- Personalize

Choose the available theme, accent, language/region, keyboard, device
name, and preferences. These can be changed later in Settings.

### Step 4 --- Finish setup

Continue through the wizard until the preparation screen completes. Do
not close PrismaDroid while **Just a moment / setting things up** is
displayed.

PrismaDroid saves preferences, creates the local account, applies the
theme, and marks setup as complete. When **Everything is ready**
appears, tap **Enter Desktop**.

### Local account note

A PrismaDroid account is stored locally on the device; it is not a cloud
account. Passwords and PINs are processed as salted hashes. Do not share
your password or PIN.

## 3. Enable Android Developer options

Developer options are needed for Wireless debugging and Shizuku
activation.

1.  Open **Android Settings**.
2.  Go to **About phone**.
3.  Find **Build number**. On some devices it is under Software
    information.
4.  Tap **Build number** seven times.
5.  Enter your device PIN/pattern if prompted.
6.  Return to Settings and open **System** (if present), then
    **Developer options**.

If Developer options are already enabled, you do not need to tap Build
number again.

## 4. Enable Wireless debugging and start Shizuku

1.  Connect the phone to Wi-Fi.
2.  Open **Developer options**.
3.  Turn on **Wireless debugging**.
4.  Confirm the system prompt if shown.
5.  Open **Shizuku**.
6.  Select **Start via Wireless debugging**.
7.  If pairing is requested:
    -   On Android's Wireless debugging page, tap **Pair device with
        pairing code**.
    -   Note the pairing code shown by Android.
    -   Enter it in the Shizuku pairing notification/dialog.
8.  Return to Shizuku and wait for **Shizuku is running**.

**Important:** Wireless debugging is needed for activation. Turn it off
when not needed, especially on unfamiliar networks. Never share the
pairing code.

## 5. Activate floating windows in PrismaDroid

1.  Open PrismaDroid.
2.  Go to **Settings**.
3.  Open **Power** (or the floating windows settings page available in
    your build).
4.  Select **Floating windows** or open the **Activation Center**.
5.  Follow the activation wizard:
    -   Install/update Shizuku if prompted. PrismaDroid requires Shizuku
        version 11 or newer.
    -   Make sure Shizuku is running.
    -   When Shizuku asks to authorize PrismaDroid, tap **Allow**.
    -   Continue to **Turn on freeform windows**.
6.  If PrismaDroid provides the **Turn on freeform windows** button, tap
    it. PrismaDroid will attempt to set Android freeform support and
    force-resizable activities through Shizuku.
7.  When the wizard reports **Everything is ready / Floating windows are
    active**, tap **Finish**.
8.  **Restart the phone once** so Android applies the system settings.
9.  After reboot, start Shizuku again through Wireless debugging.
    Android normally stops Shizuku when the device reboots.
10. Open PrismaDroid and enable the floating windows toggle if it is not
    already enabled.

## 6. Developer options related to floating windows

PrismaDroid may attempt to configure freeform settings through Shizuku.
If automatic activation fails or apps still open fullscreen, check these
options manually in **Developer options**, if available:

-   **Enable freeform windows** --- turn it on.
-   **Force activities to be resizable** or a similarly named option ---
    turn it on if available.

Do not change unrelated Developer options unless you understand their
purpose. These options vary by device and ROM; some ROMs hide them or do
not support freeform windows.

## 7. Checks and troubleshooting

### Shizuku is not running

-   Make sure Wi-Fi is connected.
-   Make sure Wireless debugging is enabled.
-   Open Shizuku and select **Start via Wireless debugging** again.
-   Pair again if Android provides a new code.

### PrismaDroid does not appear in Shizuku or has no permission

-   Make sure the installed PrismaDroid build includes the Shizuku
    connector/provider.
-   In Shizuku → Authorized applications, allow PrismaDroid if it is
    listed.
-   Return to PrismaDroid Activation Center and select **Re-check**.
-   If an old connection is stuck, use **Reset connection** or restart
    PrismaDroid if available.

### Floating apps still open fullscreen

-   Confirm Android 10 or newer.
-   Confirm Shizuku is running and PrismaDroid is authorized.
-   Confirm freeform windows and resizable activities are enabled.
-   Restart the phone after changing system options.
-   Some apps or ROMs do not support freeform mode.

### Shizuku stops after reboot

This is normal when using Wireless debugging. Start Shizuku again after
each reboot.

## 8. Privacy and security

-   Do not share your local account password, PIN, pairing code, or
    screenshots containing sensitive codes.
-   Turn off Wireless debugging when it is not needed.
-   Use Shizuku only with apps you trust.
-   Developer options provide additional testing access; avoid enabling
    settings you do not need.

------------------------------------------------------------------------

**This document must be read before setting up a PrismaDroid local
account and using floating windows.**
