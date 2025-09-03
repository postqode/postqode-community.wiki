# PowerShell is not recognized as an internal or external command

This guide helps resolve the common Windows error where PowerShell commands fail to execute in PostQode.

## Understanding the Issue

This error typically occurs when:
- PowerShell is not installed or properly configured
- PowerShell is not in the system PATH
- VSCode is using Command Prompt instead of PowerShell
- PowerShell execution policy is too restrictive

## Quick Solutions

### Solution 1: Verify PowerShell Installation

1. Press `Win + R`, type `powershell`, and press Enter
2. If PowerShell opens, it's installed correctly
3. If not, install PowerShell from [Microsoft's official page](https://docs.microsoft.com/en-us/powershell/scripting/install/installing-powershell-on-windows)

### Solution 2: Set PowerShell as Default Terminal

1. Open VSCode Settings (`Ctrl + ,`)
2. Search for "terminal.integrated.defaultProfile.windows"
3. Set the value to "PowerShell" or "Windows PowerShell"
4. Restart VSCode

### Solution 3: Check System PATH

1. Open Command Prompt as Administrator
2. Run: `echo %PATH%`
3. Look for PowerShell paths like:
   - `C:\Windows\System32\WindowsPowerShell\v1.0\`
   - `C:\Program Files\PowerShell\7\` (for PowerShell 7+)

## Detailed Solutions

### Installing PowerShell

**Windows PowerShell (Built-in)**:
- Should be pre-installed on Windows 7+ 
- Located at: `C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe`

**PowerShell 7+ (Recommended)**:
1. Download from [GitHub Releases](https://github.com/PowerShell/PowerShell/releases)
2. Run the installer (.msi file)
3. Follow installation prompts
4. Restart your computer

**Using Windows Package Manager**:
```cmd
winget install Microsoft.PowerShell
```

**Using Chocolatey**:
```cmd
choco install powershell-core
```

### Configuring VSCode Terminal

**Method 1: VSCode Settings UI**
1. Open VSCode Settings (`Ctrl + ,`)
2. Search for "terminal integrated default profile windows"
3. Select "PowerShell" from the dropdown
4. Restart VSCode

**Method 2: Settings JSON**
1. Open VSCode Settings (`Ctrl + ,`)
2. Click the "Open Settings (JSON)" icon
3. Add or modify:
```json
{
  "terminal.integrated.defaultProfile.windows": "PowerShell",
  "terminal.integrated.profiles.windows": {
    "PowerShell": {
      "source": "PowerShell",
      "icon": "terminal-powershell"
    },
    "Command Prompt": {
      "path": [
        "${env:windir}\\Sysnative\\cmd.exe",
        "${env:windir}\\System32\\cmd.exe"
      ],
      "args": [],
      "icon": "terminal-cmd"
    }
  }
}
```

### Fixing PATH Issues

**Add PowerShell to PATH**:
1. Press `Win + X` and select "System"
2. Click "Advanced system settings"
3. Click "Environment Variables"
4. Under "System variables", find and select "Path"
5. Click "Edit" → "New"
6. Add PowerShell paths:
   - `C:\Windows\System32\WindowsPowerShell\v1.0\`
   - `C:\Program Files\PowerShell\7\` (if PowerShell 7+ is installed)
7. Click "OK" to save
8. Restart VSCode

### PowerShell Execution Policy

**Check Current Policy**:
```powershell
Get-ExecutionPolicy
```

**Set Appropriate Policy**:
```powershell
# For current user only (recommended)
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser

# For all users (requires admin)
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope LocalMachine
```

**Policy Options**:
- `Restricted`: No scripts allowed (default)
- `RemoteSigned`: Local scripts allowed, remote scripts need signature
- `Unrestricted`: All scripts allowed (not recommended)

## Advanced Configuration

### Custom PowerShell Profile

**Create PowerShell Profile**:
1. Open PowerShell
2. Check if profile exists: `Test-Path $PROFILE`
3. Create if needed: `New-Item -Path $PROFILE -Type File -Force`
4. Edit profile: `notepad $PROFILE`
5. Add useful configurations:
```powershell
# Set location to common development folder
Set-Location C:\Dev

# Import useful modules
Import-Module posh-git -ErrorAction SilentlyContinue

# Set aliases
Set-Alias ll Get-ChildItem
Set-Alias grep Select-String
```

### VSCode PowerShell Extension

1. Install the "PowerShell" extension by Microsoft
2. Provides syntax highlighting and IntelliSense
3. Enables integrated PowerShell console
4. Improves PostQode's PowerShell integration

### Windows Subsystem for Linux (WSL) Alternative

If PowerShell issues persist, consider using WSL:

1. Install WSL: `wsl --install`
2. Install Ubuntu or preferred Linux distribution
3. In VSCode, install the WSL extension
4. Set WSL as default terminal:
```json
{
  "terminal.integrated.defaultProfile.windows": "Ubuntu (WSL)"
}
```

## Testing Your Setup

### Verify PowerShell Works

1. Open VSCode terminal (`Ctrl + ``)
2. Should show PowerShell prompt (e.g., `PS C:\>`)
3. Test basic commands:
```powershell
Get-Location
Get-ChildItem
$PSVersionTable
```

### Test PostQode Integration

1. Ask PostQode to run a simple PowerShell command
2. Verify it can execute without errors
3. Test file operations and package installations

## Common Error Variations

**"'powershell' is not recognized..."**:
- PowerShell not in PATH
- Use full path: `C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe`

**"pwsh is not recognized..."**:
- PowerShell 7+ not installed or not in PATH
- Install PowerShell 7+ or use `powershell` instead of `pwsh`

**"Execution of scripts is disabled..."**:
- PowerShell execution policy is too restrictive
- Set execution policy as shown above

## Corporate Environment Issues

**Group Policy Restrictions**:
- Contact IT department about PowerShell policies
- May need admin approval to change execution policy
- Consider using WSL as alternative

**Antivirus Interference**:
- Some antivirus software blocks PowerShell
- Add PowerShell to antivirus exclusions
- Temporarily disable real-time protection for testing

## Troubleshooting Checklist

- [ ] PowerShell is installed and accessible
- [ ] PowerShell is in system PATH
- [ ] VSCode is configured to use PowerShell
- [ ] Execution policy allows script execution
- [ ] No antivirus interference
- [ ] PostQode can execute PowerShell commands

## Alternative Solutions

### Use Command Prompt Temporarily

If PowerShell issues persist:
1. Set Command Prompt as default terminal
2. Use `cmd` commands instead of PowerShell
3. Some PostQode features may be limited

### Use Git Bash

1. Install Git for Windows (includes Git Bash)
2. Set Git Bash as default terminal:
```json
{
  "terminal.integrated.defaultProfile.windows": "Git Bash"
}
```

## Getting Help

If you continue experiencing issues:

1. Check [PostQode GitHub Issues](https://github.com/postqode/postqode-community/issues)
2. Include in your issue report:
   - Windows version
   - PowerShell version (`$PSVersionTable`)
   - VSCode terminal settings
   - Exact error messages
3. Join our [Discord](https://discord.gg/7wyy3tF2HT) for community support

## Related Pages

- [Shell Integration Unavailable](Shell-Integration-Unavailable.md)
- [Troubleshooting](Troubleshooting.md)
- [Installing Git for Checkpoints](Installing-Git-for-Checkpoints.md)
