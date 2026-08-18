# Kill any remaining VS Code processes
pkill -f "Visual Studio Code" 2>/dev/null || true
pkill -f "Code Helper" 2>/dev/null || true

# Application
sudo rm -rf "/Applications/Visual Studio Code.app"
rm -rf "$HOME/Applications/Visual Studio Code.app"

# VS Code user data: settings, workspace state, Copilot extension state, etc.
rm -rf "$HOME/Library/Application Support/Code"

# Extensions + VS Code CLI/user directory
rm -rf "$HOME/.vscode"

# Caches
rm -rf "$HOME/Library/Caches/com.microsoft.VSCode"
rm -rf "$HOME/Library/Caches/com.microsoft.VSCode.ShipIt"
rm -rf "$HOME/Library/Caches/Code"

# Preferences
rm -f "$HOME/Library/Preferences/com.microsoft.VSCode.plist"
rm -f "$HOME/Library/Preferences/com.microsoft.VSCode.helper.plist"

# Saved state
rm -rf "$HOME/Library/Saved Application State/com.microsoft.VSCode.savedState"

# Logs
rm -rf "$HOME/Library/Logs/Code"
rm -rf "$HOME/Library/Logs/Visual Studio Code"

# Crash reports
rm -rf "$HOME/Library/Application Support/CrashReporter/"*VSCode* 2>/dev/null || true
rm -rf "$HOME/Library/Application Support/CrashReporter/"*Code* 2>/dev/null || true

# Remove VS Code CLI symlink if installed
sudo rm -f /usr/local/bin/code
sudo rm -f /opt/homebrew/bin/code

# Clear VS Code preference cache
killall cfprefsd 2>/dev/null || true
