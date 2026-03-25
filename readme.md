🛠️ Phase 1: Installing Git
First, we need to get the software onto your machine.

Download the Installer: Visit the Official Git Downloads page and select the Windows version.

Run the Setup: Open the downloaded .exe file.

Pro-Tip: For beginners, simply click "Next" through all prompts. The default settings are optimized for most users.

Verify the Installation: * Search your Start Menu for Git Bash and open it.

Type the following command and press Enter:

Bash
git --version
If you see a version number, you’re ready to move on!

👤 Phase 2: Basic Configuration
Git needs to know who is making changes to the code. You only need to do this once.

Set Your Name: In Git Bash, run:

Bash
git config --global user.name "Your Name"
Set Your Email: (Use the same email as your GitHub account):

Bash
git config --global user.email "your-email@example.com"
Link VS Code: To make VS Code your default editor for Git, run:

Bash
git config --global core.editor "code --wait"
🔑 Phase 3: Setting Up SSH Keys
GitHub no longer accepts simple passwords for security reasons. We use SSH Keys to securely "shake hands" between your computer and GitHub.

1. Generate the Key
In Git Bash, run this command (replace the email with your own):

Bash
ssh-keygen -t ed25519 -C "your-email@example.com"
Save Location: Press Enter to accept the default file location.

Passphrase: Press Enter twice to leave it blank (recommended for beginners) or enter a password for extra security.

2. Add Key to the Agent
Run these two commands to make sure your computer "remembers" the key:

Bash
eval $(ssh-agent -s)
ssh-add ~/.ssh/id_ed25519
3. Add Key to GitHub
Copy the key: Run this command to copy the code to your clipboard:

Bash
clip < ~/.ssh/id_ed25519.pub
Paste on GitHub: Go to GitHub Settings > SSH and GPG keys > New SSH key.

Give it a title (e.g., "Windows Laptop") and paste the key into the box.

🔗 Phase 4: Connecting GitHub to VS Code
Let’s make things easy by linking your editor directly to your account.

Open VS Code.

Locate Accounts: Click the Profile icon (bottom-left corner) or the Source Control icon (Ctrl + Shift + G).

Sign In: Select Sign in to Sync Settings or Sign in with GitHub.

Authorize: A browser window will open. Click Authorize Visual Studio Code, then return to VS Code.

✅ You're All Set!
You can now manage your code using the VS Code Interface (buttons) or the Integrated Terminal (press Ctrl + `).