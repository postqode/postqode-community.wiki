# PostQode Deleting Code with "//rest of code here" Comments

This guide addresses the issue where PostQode truncates code and adds placeholder comments like `//rest of code here`, potentially causing code loss.

## Understanding the Issue

PostQode may truncate code when:
- Response length limits are reached
- Context window is approaching capacity
- Large files are being processed
- Complex refactoring operations are performed

This can result in incomplete code with placeholder comments that, if applied, would delete existing functionality.

## Why This Happens

### Context Window Limitations
- AI models have token limits for input and output
- Large files may exceed these limits
- PostQode tries to provide complete responses within constraints

### Response Length Optimization
- PostQode attempts to be concise in responses
- May truncate repetitive or lengthy code sections
- Uses placeholders to indicate omitted content

### File Size Considerations
- Very large files (>1000 lines) are more prone to truncation
- Complex nested structures increase token usage
- Multiple file operations compound the issue

## Prevention Strategies

### 1. Work with Smaller Code Sections

**Break Down Large Tasks**:
- Focus on specific functions or classes
- Make incremental changes rather than large refactors
- Process files in logical chunks

**Example Approach**:
```
Instead of: "Refactor this entire 500-line file"
Try: "Refactor the UserService class in lines 50-120"
```

### 2. Be Specific About Code Preservation

**Explicit Instructions**:
- "Preserve all existing functionality"
- "Don't truncate any code"
- "Show the complete implementation"
- "Include all methods and properties"

### 3. Use Targeted Requests

**Focus on Specific Changes**:
```
Good: "Add error handling to the login function"
Avoid: "Improve this entire authentication system"
```

### 4. Request Partial Updates

**Incremental Modifications**:
- Ask for changes to specific methods
- Request additions rather than complete rewrites
- Use replace_in_file for targeted edits

## Detection and Recovery

### Identifying Truncated Code

**Warning Signs**:
- Comments like `//rest of code here`
- `// ... existing code ...`
- `/* ... other methods ... */`
- Incomplete function implementations
- Missing closing braces or brackets

### Before Applying Changes

**Always Review**:
1. Check for placeholder comments
2. Verify all functions are complete
3. Ensure no functionality is missing
4. Compare with original file if unsure

### Recovery Methods

**If Code Was Truncated**:
1. **Don't apply the changes immediately**
2. Ask PostQode to "show the complete implementation"
3. Request specific sections that were truncated
4. Use version control to compare changes

## Best Practices

### 1. Incremental Development

**Small, Focused Changes**:
```
✅ Good: "Add input validation to the email field"
❌ Avoid: "Rewrite the entire form validation system"
```

### 2. Explicit Preservation Requests

**Clear Instructions**:
```
✅ "Add this new method while keeping all existing methods intact"
❌ "Update this class" (too vague)
```

### 3. File Size Management

**For Large Files**:
- Split into smaller modules
- Focus on specific sections
- Use multiple smaller requests

### 4. Version Control Usage

**Safety Measures**:
- Commit before major changes
- Review diffs carefully
- Use branches for experimental changes

## Working with Large Files

### Chunking Strategy

**Divide and Conquer**:
1. Identify logical sections (classes, modules, functions)
2. Work on one section at a time
3. Test each change before proceeding
4. Combine changes incrementally

### Context Management

**Provide Relevant Context**:
- Share only the relevant code section
- Include necessary imports and dependencies
- Mention relationships to other parts

## Advanced Techniques

### 1. Scaffolding Approach

**Build Incrementally**:
1. Start with basic structure
2. Add functionality piece by piece
3. Test at each step
4. Expand gradually

### 2. Template-Based Development

**Use Code Templates**:
1. Create basic templates
2. Ask PostQode to fill in specific parts
3. Maintain overall structure
4. Add features incrementally

### 3. Diff-Based Updates

**Request Specific Changes**:
```
"Show me only the changes needed for the User class,
not the entire file"
```

## Troubleshooting Truncated Code

### Immediate Actions

**When You See Truncation**:
1. **Stop** - Don't apply the changes
2. **Ask** - Request the complete implementation
3. **Verify** - Check all functionality is present
4. **Test** - Ensure nothing is broken

### Recovery Commands

**Useful Prompts**:
```
"Please show the complete implementation without any truncation"
"Include all methods and properties in the response"
"Don't use any placeholder comments like '//rest of code here'"
"Show the full code for the [specific class/function]"
```

### Verification Checklist

- [ ] All functions have complete implementations
- [ ] No placeholder comments present
- [ ] All imports and dependencies included
- [ ] Proper opening/closing braces
- [ ] No missing functionality

## Configuration Tips

### VSCode Settings

**Optimize for PostQode**:
```json
{
  "editor.wordWrap": "on",
  "editor.minimap.enabled": false,
  "files.trimTrailingWhitespace": true
}
```

### File Organization

**Structure for Success**:
- Keep files under 500 lines when possible
- Use clear, descriptive function names
- Separate concerns into different files
- Document complex logic

## Common Scenarios and Solutions

### Scenario 1: Large Class Refactoring

**Problem**: PostQode truncates when refactoring a large class
**Solution**: 
1. Refactor methods individually
2. Focus on one responsibility at a time
3. Test each method separately

### Scenario 2: Adding Features to Existing Code

**Problem**: New features cause existing code to be truncated
**Solution**:
1. Add features incrementally
2. Specify preservation of existing functionality
3. Use targeted insertion points

### Scenario 3: Code Review and Optimization

**Problem**: Optimization requests result in incomplete code
**Solution**:
1. Optimize specific functions
2. Request performance improvements for targeted areas
3. Maintain existing functionality explicitly

## Getting Help

If you continue experiencing code truncation:

1. **Report the Issue**: Create a detailed report in [PostQode GitHub Issues](https://github.com/postqode/postqode-community/issues)
2. **Include Context**: 
   - File size and complexity
   - Specific request that caused truncation
   - Expected vs actual behavior
3. **Community Support**: Join our [Discord](https://discord.gg/7wyy3tF2HT) for tips from other users

## Related Pages

- [Troubleshooting](Troubleshooting.md)
- [Shell Integration Unavailable](Shell-Integration-Unavailable.md)
- [Installing Git for Checkpoints](Installing-Git-for-Checkpoints.md)

## Prevention Summary

**Key Takeaways**:
- Work with smaller code sections
- Be explicit about preserving existing code
- Always review changes before applying
- Use version control for safety
- Request complete implementations when needed

Remember: It's better to make several small, safe changes than one large, risky change that might truncate your code.
