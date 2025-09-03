# Setting Up Git for PostQode Checkpoints

PostQode's checkpoint system relies on Git to automatically save snapshots of your project as you work. This powerful feature creates a safety net by tracking every modification PostQode makes to your codebase, giving you the ability to review changes and roll back if necessary. Here's how to get Git configured on your system.

## macOS Setup

**Option 1: Using Homebrew (Recommended)**
1. Install Homebrew if you haven't already by visiting [brew.sh](https://brew.sh/)
2. Open Terminal and run:
```bash
brew install git
```

**Option 2: Using Xcode Command Line Tools**
```bash
xcode-select --install
```

After installation, restart your code editor. PostQode will automatically recognize Git and activate the checkpoint feature.

## Windows Installation

1. Visit [git-scm.com](https://git-scm.com) and download the latest Git installer
2. Run the installer with these recommended settings:
   - Use Git from the command line and also from 3rd-party software
   - Use the OpenSSL library
   - Checkout Windows-style, commit Unix-style line endings
3. Complete the installation and restart VSCode/Cursor
4. PostQode will detect Git automatically and enable checkpoint functionality

## Linux Distributions

### Ubuntu/Debian Systems
```bash
# Update package repositories
sudo apt update

# Install Git
sudo apt install git-all

# Verify installation
git --version
```

### CentOS/RHEL/Fedora
```bash
# For CentOS/RHEL
sudo yum install git

# For Fedora
sudo dnf install git
```

### Arch Linux
```bash
sudo pacman -S git
```

After installation, restart your editor to allow PostQode to detect Git and enable checkpoints.

## Verifying Your Installation

Once Git is installed, you can verify it's working correctly:

1. Open a terminal/command prompt
2. Run: `git --version`
3. You should see output like: `git version 2.x.x`

## How PostQode Uses Git

PostQode integrates with Git in several ways:
- **Automatic Commits**: Every significant change is committed with descriptive messages
- **Branch Management**: PostQode can work with your existing Git workflow
- **Change Tracking**: View exactly what modifications were made during each task
- **Safe Rollbacks**: Easily revert to previous states if needed

## Troubleshooting

**Git not detected after installation?**
- Ensure you've restarted your code editor completely
- Check that Git is in your system PATH by running `git --version` in terminal
- On Windows, you may need to restart your computer

**Permission issues on macOS/Linux?**
- Avoid using `sudo` with Git commands in your projects
- Ensure your user has proper permissions to the project directory

**Corporate networks blocking Git?**
- Contact your IT department about Git access
- You may need to configure proxy settings

## Getting Help

If you encounter issues:

1. Search the [PostQode Community Issues](https://github.com/postqode/postqode-community/issues) for similar problems
2. Create a detailed issue report including:
   - Your operating system and version
   - Git version (`git --version`)
   - Code editor (VSCode/Cursor) version
   - Steps you've already tried
3. Join our [Discord community](# Setting Up Git for PostQode Checkpoints

PostQode's checkpoint system relies on Git to automatically save snapshots of your project as you work. This powerful feature creates a safety net by tracking every modification PostQode makes to your codebase, giving you the ability to review changes and roll back if necessary. Here's how to get Git configured on your system.

## macOS Setup

**Option 1: Using Homebrew (Recommended)**
1. Install Homebrew if you haven't already by visiting [brew.sh](https://brew.sh/)
2. Open Terminal and run:
```bash
brew install git
```

**Option 2: Using Xcode Command Line Tools**
```bash
xcode-select --install
```

After installation, restart your code editor. PostQode will automatically recognize Git and activate the checkpoint feature.

## Windows Installation

1. Visit [git-scm.com](https://git-scm.com) and download the latest Git installer
2. Run the installer with these recommended settings:
   - Use Git from the command line and also from 3rd-party software
   - Use the OpenSSL library
   - Checkout Windows-style, commit Unix-style line endings
3. Complete the installation and restart VSCode/Cursor
4. PostQode will detect Git automatically and enable checkpoint functionality

## Linux Distributions

### Ubuntu/Debian Systems
```bash
# Update package repositories
sudo apt update

# Install Git
sudo apt install git-all

# Verify installation
git --version
```

### CentOS/RHEL/Fedora
```bash
# For CentOS/RHEL
sudo yum install git

# For Fedora
sudo dnf install git
```

### Arch Linux
```bash
sudo pacman -S git
```

After installation, restart your editor to allow PostQode to detect Git and enable checkpoints.

## Verifying Your Installation

Once Git is installed, you can verify it's working correctly:

1. Open a terminal/command prompt
2. Run: `git --version`
3. You should see output like: `git version 2.x.x`

## How PostQode Uses Git

PostQode integrates with Git in several ways:
- **Automatic Commits**: Every significant change is committed with descriptive messages
- **Branch Management**: PostQode can work with your existing Git workflow
- **Change Tracking**: View exactly what modifications were made during each task
- **Safe Rollbacks**: Easily revert to previous states if needed

## Troubleshooting

**Git not detected after installation?**
- Ensure you've restarted your code editor completely
- Check that Git is in your system PATH by running `git --version` in terminal
- On Windows, you may need to restart your computer

**Permission issues on macOS/Linux?**
- Avoid using `sudo` with Git commands in your projects
- Ensure your user has proper permissions to the project directory

**Corporate networks blocking Git?**
- Contact your IT department about Git access
- You may need to configure proxy settings

## Getting Help

If you encounter issues:

1. Search the [PostQode Community Issues](https://github.com/postqode/postqode-community/issues) for similar problems
2. Create a detailed issue report including:
   - Your operating system and version
   - Git version (`git --version`)
   - Code editor (VSCode/Cursor) version
   - Steps you've already tried
3. Join our [Discord community](https://discord.gg/7wyy3tF2HT) for real-time assistance

## Next Steps

With Git installed, PostQode will automatically:
- Initialize repositories in new projects
- Create meaningful commit messages for each change
- Maintain a clean history of your development process

You're now ready to take full advantage of PostQode's checkpoint system!
) for real-time assistance

## Next Steps

With Git installed, PostQode will automatically:
- Initialize repositories in new projects
- Create meaningful commit messages for each change
- Maintain a clean history of your development process

You're now ready to take full advantage of PostQode's checkpoint system!
