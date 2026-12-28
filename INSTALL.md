# Installing Margin

Margin is a slim dock on the edge of your screen. It needs macOS 27 or later and works on Apple silicon and Intel Macs.

## 1. Get Margin.dmg and move Margin into Applications

Download **Margin.dmg** (recommended; **Margin.zip** works too). Whichever you downloaded, move Margin into your **Applications** folder before you open it. Running it from Downloads or from inside the disk image stops it updating itself.

1. Open **Margin.dmg**.
2. macOS may stop you here with the warning described in step 2. Follow it, then open the disk image again.
3. Drag **Margin** onto the **Applications** folder in the same window.
4. Close the window, and eject the Margin disk from the Finder sidebar.

**Using the zip?** Double-click **Margin.zip** to unpack it, then drag **Margin** into **Applications**.

## 2. Open it the first time

Margin is signed with a personal developer certificate. It is not notarized by Apple, which is why macOS stops you. This is expected. The same warning can appear twice, once for the disk image and once for Margin, and you do the same thing each time. You only do it once.

The warning has only two buttons, **Move to Trash** and **Done**.

1. Click **Done**. Don't click **Move to Trash**.
2. Open **System Settings** and choose **Privacy & Security** in the sidebar.
3. Scroll down to **Security**. You'll see a message that Margin was blocked. Click **Open Anyway**.
4. Confirm with Touch ID or your password.
5. After you have dragged Margin into Applications, open **Margin** from the **Applications** folder. If the warning comes back, repeat steps 1 to 4.

Margin opens and walks you through a short setup.

## 3. Find Margin

Margin has no icon in the Dock. Look for its mark, a small upright capsule, in the **menu bar** at the top right of the screen. Click it for profiles, Settings, Check for Updates and Send Feedback. The dock itself sits on the right edge of your screen.

## Updates

Margin checks for updates once a day and installs them for you, so there is nothing to repeat. To check right now, choose **Check for Updates…** from the menu-bar mark. You can turn automatic updates off in **Settings › General**.

## If something doesn't work

- **Open Anyway isn't in Privacy & Security.** Open the disk image, or Margin in Applications, once more, then reopen Privacy & Security. The button shows up for about an hour after a blocked attempt.
- **Claude usage says "Claude's sign-in needs a quick refresh".** The sign-in Claude Code keeps has run out; only Claude Code in Terminal renews it (the desktop app doesn't). Open the Claude card, click **Open Terminal**, choose **Yes** if it asks about trusting the folder, type **hi** and press Return. Usage comes back by itself. Margin only reads the sign-in and never changes it. If macOS asks about a Keychain item, choose **Deny**, then tell us.
- **A feature asks for a permission.** Margin asks only when you add the widget that needs it, for example Accessibility for the play/pause router. You can change these in **System Settings › Privacy & Security**.
- **Send Feedback** in the menu-bar mark opens an email with your Margin and macOS versions filled in. **Copy diagnostics** puts the same details on your clipboard. Neither includes names, files or links.
