# Shell Integration Unavailable

This guide helps resolve issues when PostQode cannot access or integrate with your system's shell/terminal.

## Understanding Shell Integration

PostQode relies on shell integration to:
- Execute commands in your terminal
- Access environment variables
- Run build scripts and development tools
- Interact with version control systems
- Install packages and dependencies

## Common Causes

### VSCode Terminal Integration Disabled

**Check Terminal Integration**:
1. Open VSCode Settings (Cmd/Ctrl + ,)
2. Search for "terminal.integrated.shellIntegration.enabled"
3. Ensure it's set to `true`
4. Restart VSCode

### Incorrect Shell Configuration

**Verify Default Shell**:
1. Check your default shell: `echo $SHELL` (macOS/Linux) or `echo $0` (Windows)
2. In VSCode Settings, search for "terminal.integrated.defaultProfile"
3. Ensure it matches your system's default shell

### Permission Issues

**macOS/Linux**:
- Check shell executable permissions: `ls -la /bin/bash` or `/bin/zsh`
- Ensure your user has execute permissions
- Try: `chmod +x ~/.bashrc` or `chmod +x ~/.zshrc`

**Windows**:
- Run VSCode as Administrator (temporarily)
- Check PowerShell execution policy: `Get-ExecutionPolicy`
- Set appropriate policy: `Set-ExecutionPolicy RemoteSigned -Scope CurrentUser`

## Platform-Specific Solutions

### macOS

**Terminal Access Issues**:
1. Go to System Preferences → Security & Privacy → Privacy
2. Select "Full Disk Access" from the left sidebar
3. Add VSCode to the list of allowed applications
4. Restart VSCode

**Shell Profile Not Loading**:
1. Check if your shell profile exists:
   ```bash
   ls -la ~/.bashrc ~/.bash_profile ~/.zshrc ~/.zprofile
   ```
2. Source your profile manually:
   ```bash
   source ~/.bashrc  # or ~/.zshrc for zsh
   ```
3. Add to VSCode settings:
   ```json
   "terminal.integrated.shellArgs.osx": ["-l"]
   ```

### Windows

**PowerShell Issues**:
1. Open PowerShell as Administrator
2. Check execution policy: `Get-ExecutionPolicy`
3. Set policy if needed: `Set-ExecutionPolicy RemoteSigned -Scope CurrentUser`
4. Restart VSCode

**Command Prompt vs PowerShell**:
- In VSCode Settings, search for "terminal.integrated.defaultProfile.windows"
- Choose between "Command Prompt", "PowerShell", or "Git Bash"
- PostQode works best with PowerShell or Git Bash

**Windows Subsystem for Linux (WSL)**:
1. Install WSL if not already installed
2. In VSCode, install the WSL extension
3. Set WSL as default terminal:
   ```json
   "terminal.integrated.defaultProfile.windows": "Ubuntu (WSL)"
   ```

### Linux

**Shell Not Found**:
1. Verify shell installation: `which bash` or `which zsh`
2. Install if missing:
   ```bash
   # Ubuntu/Debian
   sudo apt install bash zsh
   
   # CentOS/RHEL
   sudo yum install bash zsh
   
   # Arch Linux
   sudo pacman -S bash zsh
   ```

**Environment Variables**:
1. Check if variables are loaded: `env | grep PATH`
2. Source your profile: `source ~/.bashrc`
3. Add to shell profile if needed:
   ```bash
   export PATH=$PATH:/usr/local/bin
   ```

## Advanced Configuration

### Custom Shell Setup

**Configure Specific Shell**:
```json
{
  "terminal.integrated.profiles.osx": {
    "zsh": {
      "path": "/bin/zsh",
      "args": ["-l"]
    }
  },
  "terminal.integrated.profiles.linux": {
    "bash": {
      "path": "/bin/bash",
      "args": ["-l"]
    }
  },
  "terminal.integrated.profiles.windows": {
    "PowerShell": {
      "source": "PowerShell",
      "args": ["-NoExit", "-Command", "& {Import-Module posh-git}"]
    }
  }
}
```

### Environment Variable Loading

**Ensure Variables Are Available**:
1. Add to your shell profile (`~/.bashrc`, `~/.zshrc`, etc.):
   ```bash
   # Load environment variables
   export NODE_PATH=/usr/local/lib/node_modules
   export PATH=$PATH:$HOME/.local/bin
   ```
2. In VSCode Settings:
   ```json
   "terminal.integrated.env.osx": {
     "NODE_PATH": "/usr/local/lib/node_modules"
   }
   ```

## Testing Shell Integration

### Verify Integration Works

1. Open VSCode terminal (Ctrl/Cmd + `)
2. Test basic commands:
   ```bash
   echo $PATH
   which node
   git --version
   ```
3. Check if PostQode can execute commands
4. Try running a simple script

### Debug Shell Issues

**Enable Terminal Logging**:
1. Open VSCode Settings
2. Search for "terminal.integrated.logLevel"
3. Set to "debug"
4. Check Output panel → Terminal for logs

## Troubleshooting Steps

### Step 1: Basic Verification
- [ ] VSCode terminal opens successfully
- [ ] Can execute basic commands (`ls`, `pwd`, `echo`)
- [ ] Environment variables are loaded (`echo $PATH`)

### Step 2: PostQode Integration
- [ ] PostQode can execute simple commands
- [ ] PostQode can access installed tools (git, node, python)
- [ ] PostQode can run scripts and build commands

### Step 3: Advanced Features
- [ ] Package installation works
- [ ] Git operations function correctly
- [ ] Development servers can be started

## Common Error Messages

**"Shell integration unavailable"**:
- Enable terminal integration in VSCode settings
- Restart VSCode after changes

**"Command not found"**:
- Check if tool is installed: `which command`
- Verify PATH includes tool location
- Source shell profile: `source ~/.bashrc`

**"Permission denied"**:
- Check file permissions: `ls -la filename`
- Fix permissions: `chmod +x filename`
- Run with appropriate privileges

## Getting Help

If shell integration issues persist:

1. Check [PostQode GitHub Issues](https://github.com/postqode/postqode-community/issues) for similar problems
2. Include in your issue report:
   - Operating system and version
   - Default shell (`echo $SHELL`)
   - VSCode version
   - Terminal integration settings
   - Error messages from VSCode Output panel
3. Join our [Discord](https://discord.gg/7wyy3tF2HT) for real-time assistance

## Related Pages

- [Installing Git for Checkpoints](Installing-Git-for-Checkpoints.md)
- [PowerShell is not recognized as an internal or external command](PowerShell-is-not-recognized-as-an-internal-or-external-command.md)
- [Troubleshooting](Troubleshooting.md)
