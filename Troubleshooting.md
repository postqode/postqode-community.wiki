# Troubleshooting PostQode

This page contains solutions to common issues you might encounter while using PostQode.

## General Issues

### PostQode Extension Not Loading

**Symptoms**: PostQode sidebar doesn't appear or extension fails to activate.

**Solutions**:
1. Ensure you're using a supported version of VSCode (1.102.0 or higher)
2. Restart VSCode completely
3. Check the VSCode Developer Console (Help → Toggle Developer Tools) for error messages
4. Disable other AI assistant extensions that might conflict
5. Reinstall the PostQode extension

### API Connection Issues

**Symptoms**: "Failed to connect to API" or similar network errors.

**Solutions**:
1. Verify your API key is correctly configured in settings
2. Check your internet connection
3. If using a corporate network, ensure the API endpoints aren't blocked
4. Try switching to a different API provider temporarily
5. Check API provider status pages for outages

### Performance Issues

**Symptoms**: PostQode responses are slow or VSCode becomes unresponsive.

**Solutions**:
1. Close unnecessary files and tabs
2. Increase VSCode's memory limit in settings
3. Disable resource-intensive extensions temporarily
4. Clear PostQode's conversation history
5. Restart VSCode to free up memory

## Platform-Specific Issues

### Windows Issues

**File Permission Errors**:
- Run VSCode as Administrator (temporarily)
- Check Windows Defender exclusions
- Ensure PostQode has file system access permissions

**PowerShell Execution Policy**:
- Open PowerShell as Administrator
- Run: `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser`

### macOS Issues

**Security Warnings**:
- Go to System Preferences → Security & Privacy
- Allow PostQode extension if blocked
- Grant necessary permissions for file access

**Terminal Access**:
- Ensure VSCode has Full Disk Access in System Preferences
- Check Terminal app permissions

### Linux Issues

**Permission Denied Errors**:
- Check file ownership: `ls -la`
- Fix permissions: `chmod +x filename`
- Ensure user is in correct groups

**Package Manager Issues**:
- Update package lists: `sudo apt update` (Ubuntu/Debian)
- Install missing dependencies as needed

## Feature-Specific Issues

### Git Integration Problems

**Symptoms**: Checkpoints not working, Git errors in PostQode.

**Solutions**:
1. Verify Git is installed: `git --version`
2. Configure Git user: 
   ```bash
   git config --global user.name "Your Name"
   git config --global user.email "your.email@example.com"
   ```
3. Initialize repository if needed: `git init`
4. Check repository status: `git status`

### Code Execution Failures

**Symptoms**: PostQode can't run commands or execute code.

**Solutions**:
1. Verify required tools are installed (Node.js, Python, etc.)
2. Check PATH environment variable
3. Ensure terminal integration is enabled in VSCode
4. Try running commands manually in terminal first

### File Access Issues

**Symptoms**: PostQode can't read or write files.

**Solutions**:
1. Check file permissions
2. Ensure files aren't locked by other applications
3. Verify workspace folder permissions
4. Close files in other editors

## Advanced Troubleshooting

### Collecting Debug Information

When reporting issues, include:
1. PostQode extension version
2. VSCode version and OS
3. Error messages from Developer Console
4. Steps to reproduce the issue
5. Relevant log files

### Reset PostQode Settings

If all else fails:
1. Open VSCode Settings
2. Search for "PostQode"
3. Reset all PostQode settings to defaults
4. Restart VSCode
5. Reconfigure your API provider

### Clean Reinstall

For persistent issues:
1. Uninstall PostQode extension
2. Clear VSCode extension cache
3. Restart VSCode
4. Reinstall PostQode extension
5. Reconfigure settings

## Getting Help

If these solutions don't resolve your issue:

1. **Search Existing Issues**: Check [PostQode GitHub Issues](https://github.com/postqode/postqode-community/issues) for similar problems
2. **Create New Issue**: If your problem isn't covered, create a detailed issue report
3. **Join Discord**: Get real-time help in our [Discord community](https://discord.gg/7wyy3tF2HT)
4. **Documentation**: Visit [PostQode Docs](https://docs.postqode.com) for additional resources

## Frequently Asked Questions

**Q: Why is PostQode using so much memory?**
A: PostQode processes large language models and maintains conversation context. Try clearing history or restarting VSCode periodically.

**Q: Can I use PostQode offline?**
A: PostQode requires internet connection to communicate with AI providers. Local model support may be added in future versions.

**Q: How do I update PostQode?**
A: VSCode automatically updates extensions. You can also manually check for updates in the Extensions panel.

**Q: Is my code sent to external servers?**
A: Yes, code context is sent to your configured AI provider. Review their privacy policies and consider using local models for sensitive projects.
