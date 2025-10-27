# 🤖 Agent Guide: Creating and Using Claude Skills

> **Learn from our mistakes!** This guide documents the common pitfalls and correct procedures for creating Claude Skills, based on real troubleshooting experience.

---

## 📋 Table of Contents

1. [Critical Requirements](#critical-requirements)
2. [Common Errors and Solutions](#common-errors-and-solutions)
3. [Step-by-Step Skill Creation](#step-by-step-skill-creation)
4. [Known Bugs and Workarounds](#known-bugs-and-workarounds)
5. [Testing Your Skill](#testing-your-skill)
6. [Troubleshooting Guide](#troubleshooting-guide)
7. [Best Practices](#best-practices)

---

## 🚨 Critical Requirements

### 1. **Filename MUST Be SKILL.md (All Caps)**

❌ **WRONG:**
- `Skill.md` (capital S, lowercase rest)
- `skill.md` (all lowercase)
- `Skills.md` (plural)

✅ **CORRECT:**
- `SKILL.md` (all uppercase)

**Why it matters:** Claude Desktop looks for a file named exactly `SKILL.md`. Any other capitalization will cause the skill to fail silently or produce "access denied" errors.

---

### 2. **YAML Frontmatter Requirements**

Your `SKILL.md` file MUST start with valid YAML frontmatter:

```yaml
---
name: your-skill-name
description: Clear description of what the skill does and when to use it
---
```

#### Name Field Rules:
- ✅ Maximum 64 characters
- ✅ Lowercase letters, numbers, and hyphens only
- ✅ Example: `apify-data-extraction-expert`
- ❌ No spaces: `my skill name`
- ❌ No uppercase: `MySkillName`
- ❌ No underscores: `my_skill_name`
- ❌ No reserved words: `anthropic-helper`, `claude-tools`

#### Description Field Rules:
- ✅ Maximum 1024 characters
- ✅ Must be non-empty
- ✅ No XML tags
- ✅ Should describe BOTH what it does AND when to use it
- ✅ Written in **third person** (not "I" or "You")

**Good Example:**
```yaml
description: Scrape and extract data from websites, social media, and online platforms using Apify actors for lead generation, competitor research, brand monitoring, sentiment analysis, and market intelligence. Requires Apify MCP Server.
```

**Bad Example:**
```yaml
description: I can help you scrape data
```

---

### 3. **ZIP File Structure**

Your ZIP file MUST have the skill folder at the root:

✅ **CORRECT Structure:**
```
apify-data-extraction-skill.zip
└── apify-data-extraction-skill/
    ├── SKILL.md              ← All caps!
    ├── README.md             ← Optional
    ├── REFERENCE.md          ← Optional
    └── resources/            ← Optional
        └── data.csv
```

❌ **INCORRECT Structure:**
```
apify-data-extraction-skill.zip
├── SKILL.md              ← Files directly in ZIP root (wrong!)
├── README.md
└── resources/
```

---

## 🐛 Common Errors and Solutions

### Error 1: "Access Denied" When Reading Skill File

**Error Message:**
```
Hmm, I got an access denied error trying to read the skill file.
This is unusual - the skill is listed in my available skills, 
but the path isn't accessible through the filesystem tools I have.
```

**Root Cause:** This is a [known bug in Claude Desktop (Issue #10001)](https://github.com/anthropics/claude-code/issues/10001). The system instructs Claude to use a `file_read` tool that doesn't exist, causing it to try `filesystem:read_text_file` which can't access `/mnt/skills/` paths.

**Solutions:**

1. **Guide Claude to use bash_tool:**
   ```
   Please use bash_tool to read the SKILL.md file:
   cat /mnt/skills/your-skill-name/SKILL.md
   ```

2. **Guide Claude to use view tool:**
   ```
   Please use the view tool to read:
   /mnt/skills/your-skill-name/SKILL.md
   ```

3. **Let Claude figure it out:**
   ```
   The filesystem tools won't work for skill files. 
   Try using bash_tool or view instead to access the skill.
   ```

**Important:** This usually only happens on the first invocation. After Claude successfully reads the file once, it remembers the correct approach.

---

### Error 2: Skill Not Appearing in Available Skills

**Symptoms:**
- You uploaded the skill successfully
- But Claude doesn't recognize it or invoke it

**Possible Causes:**

1. **Wrong filename:** Check that it's `SKILL.md` (all caps)
2. **Invalid YAML:** Validate your frontmatter syntax
3. **Skill not enabled:** Go to Settings → Capabilities → Skills and toggle it ON
4. **Invalid name field:** Check for spaces, uppercase, or special characters
5. **Description too vague:** Make it more specific about when to use the skill

**How to Fix:**
```bash
# 1. Extract your ZIP and check the structure
unzip -l your-skill.zip

# 2. Verify the filename
ls your-skill-folder/
# Should show: SKILL.md (all caps)

# 3. Check YAML frontmatter
head -10 your-skill-folder/SKILL.md
# Should start with ---

# 4. Re-package correctly
zip -r your-skill-fixed.zip your-skill-folder/

# 5. Re-upload to Claude Desktop
```

---

### Error 3: Skill Invoked at Wrong Times

**Symptoms:**
- Skill triggers when it shouldn't
- Skill doesn't trigger when it should

**Root Cause:** Poor description field in YAML frontmatter.

**Fix:** Rewrite your description to be more specific:

❌ **Too vague:**
```yaml
description: Helps with data extraction
```

✅ **Specific and clear:**
```yaml
description: Scrape data from Google Maps, Facebook, Instagram, TikTok, YouTube using Apify actors. Use when user needs lead generation, competitor research, brand monitoring, sentiment analysis, or market intelligence from online platforms.
```

**Key Elements:**
1. **What it does:** "Scrape data from [specific platforms]"
2. **How it works:** "using Apify actors"
3. **When to use:** "Use when user needs [specific use cases]"
4. **Key trigger words:** Include terms users might mention

---

## 📝 Step-by-Step Skill Creation

### Step 1: Create the Skill Directory

```bash
mkdir my-skill-name
cd my-skill-name
```

### Step 2: Create SKILL.md with Proper Structure

```bash
cat > SKILL.md << 'EOF'
---
name: my-skill-name
description: Clear description of what the skill does and when to use it. Include key terms users might mention.
---

# My Skill Name

## Overview

Brief overview of the skill's purpose and capabilities.

## When to Use This Skill

- User needs to [specific use case 1]
- User wants to [specific use case 2]
- User requires [specific use case 3]

## Instructions

### Task 1: How to Do Something

Step-by-step instructions...

### Task 2: How to Do Another Thing

More instructions...

## Examples

Provide concrete examples of how to use the skill.

## Resources

Link to any reference files:
- See [REFERENCE.md](REFERENCE.md) for detailed examples
- See [resources/data.csv](resources/data.csv) for sample data

EOF
```

### Step 3: Add Optional Files

```bash
# Create optional README
touch README.md

# Create optional reference file
touch REFERENCE.md

# Create optional resources directory
mkdir resources
```

### Step 4: Validate YAML Frontmatter

```bash
# Extract just the frontmatter
sed -n '/^---$/,/^---$/p' SKILL.md

# Check it's valid YAML (requires Python)
python3 << 'PYTHON'
import yaml
with open('SKILL.md', 'r') as f:
    content = f.read()
    frontmatter = content.split('---')[1]
    try:
        data = yaml.safe_load(frontmatter)
        print("✅ Valid YAML")
        print(f"Name: {data.get('name')}")
        print(f"Description: {data.get('description')}")
    except yaml.YAMLError as e:
        print(f"❌ Invalid YAML: {e}")
PYTHON
```

### Step 5: Package as ZIP

```bash
# Go up one directory
cd ..

# Create ZIP with skill folder at root
zip -r my-skill-name.zip my-skill-name/

# Verify structure
unzip -l my-skill-name.zip

# Should show:
#   my-skill-name/
#   my-skill-name/SKILL.md
#   my-skill-name/README.md
#   etc.
```

### Step 6: Upload to Claude Desktop

1. Open Claude Desktop
2. Go to **Settings** → **Capabilities** → **Skills**
3. Click **"Upload Skill"** or **"Add Skill"**
4. Select your `my-skill-name.zip` file
5. Wait for upload to complete
6. **Toggle the skill ON** to enable it

### Step 7: Test the Skill

```
"[Ask a question that should trigger your skill]"
```

Watch Claude's thinking process to see if:
- ✅ The skill is recognized
- ✅ The skill is loaded
- ✅ The instructions are followed

---

## 🐛 Known Bugs and Workarounds

### Bug #1: file_read Tool Reference

**Status:** [Reported on GitHub (Issue #10001)](https://github.com/anthropics/claude-code/issues/10001)

**Description:** The Claude Desktop skills system references a non-existent `file_read` tool, causing skills to fail when trying to read their own SKILL.md files.

**Technical Details:**
- Skills are mounted at: `/mnt/skills/<skill-name>/`
- System tells Claude to use: `file_read` (doesn't exist)
- Claude tries: `filesystem:read_text_file`
- But: `filesystem:*` tools can't access `/mnt/skills/`
- Tools that DO work: `bash_tool` and `view`

**Workaround:**
When you see "access denied" errors, tell Claude:
```
Use bash_tool to cat /mnt/skills/[your-skill-name]/SKILL.md
```

**Expected Fix:** Anthropic needs to update the system prompt to reference `bash_tool` or `view` instead of the non-existent `file_read`.

---

### Bug #2: Case-Sensitive Filename Issues

**Status:** Not officially documented, but confirmed through testing

**Description:** The system looks for exactly `SKILL.md` (all caps). Other capitalizations fail silently.

**Workaround:** Always use `SKILL.md` in all caps.

---

## 🧪 Testing Your Skill

### Test 1: Verify Upload

```bash
# After uploading, check if it appears in Settings
# Settings → Capabilities → Skills
# You should see your skill with the name from YAML frontmatter
```

### Test 2: Trigger Detection

Ask a question that should trigger your skill:

```
"[Question that matches your skill's description]"
```

**What to look for:**
1. Does Claude's thinking mention your skill?
2. Does Claude attempt to load the SKILL.md file?
3. If there's an access error, does Claude recover using bash_tool?

### Test 3: Instruction Following

Once the skill is loaded, verify:

1. ✅ Claude follows the instructions in SKILL.md
2. ✅ Claude uses the correct terminology from your skill
3. ✅ Claude references any linked files (REFERENCE.md, etc.)
4. ✅ Claude applies the workflows you defined

### Test 4: Progressive Disclosure

If you have multiple reference files:

```
"[Ask a question that should only require one reference file]"
```

**Expected:** Claude should:
- ✅ Read SKILL.md
- ✅ Read ONLY the relevant reference file
- ❌ NOT read all reference files

---

## 🔧 Troubleshooting Guide

### Issue: Skill doesn't trigger when expected

**Diagnosis Steps:**

1. **Check the description:**
   ```bash
   head -10 SKILL.md | grep "description:"
   ```
   - Is it specific enough?
   - Does it include key terms users might say?
   - Is it written in third person?

2. **Test with explicit mention:**
   ```
   "Using the [skill-name] skill, help me with [task]"
   ```

3. **Rebuild and re-upload:**
   ```bash
   # Update description
   vi SKILL.md
   
   # Re-package
   zip -r skill-fixed.zip skill-folder/
   
   # Re-upload to Claude Desktop
   ```

---

### Issue: "Access denied" persists

**Diagnosis Steps:**

1. **Verify it's the known bug:**
   - Error mentions filesystem tools
   - Error says "path isn't accessible"
   - Skill is listed in available skills

2. **Apply workaround immediately:**
   ```
   Use bash_tool: cat /mnt/skills/[skill-name]/SKILL.md
   ```

3. **Check Claude Desktop version:**
   - Go to Settings → About
   - Make sure you're on the latest version
   - Check if Issue #10001 has been fixed

---

### Issue: Skill loads but doesn't follow instructions

**Diagnosis Steps:**

1. **Check SKILL.md content:**
   ```bash
   cat SKILL.md
   ```
   - Is the markdown well-formed?
   - Are instructions clear and specific?
   - Are there any typos or unclear sections?

2. **Review best practices:**
   - Keep SKILL.md under 500 lines
   - Use progressive disclosure (separate files)
   - Write concisely (Claude already knows a lot)
   - Use specific examples

3. **Test instruction clarity:**
   Ask Claude in a regular conversation (without the skill):
   ```
   "Here are some instructions: [paste your SKILL.md content]
   
   Now do [task]. Did you understand the instructions?"
   ```

---

### Issue: ZIP upload fails

**Diagnosis Steps:**

1. **Check ZIP structure:**
   ```bash
   unzip -l your-skill.zip | head -20
   ```
   
   Should show:
   ```
   skill-name/
   skill-name/SKILL.md
   skill-name/...
   ```
   
   NOT:
   ```
   SKILL.md
   README.md
   ...
   ```

2. **Rebuild correctly:**
   ```bash
   # Make sure you're in parent directory
   cd /path/to/parent
   
   # Skill folder should be here
   ls skill-name/
   
   # Create ZIP with folder at root
   zip -r skill-name.zip skill-name/
   
   # Verify
   unzip -l skill-name.zip | head
   ```

---

## ✅ Best Practices

### 1. **Naming Conventions**

Use gerund form (verb + -ing) for consistency:

✅ **Good:**
- `processing-pdfs`
- `analyzing-spreadsheets`
- `managing-databases`
- `scraping-social-media`

❌ **Avoid:**
- `helper`, `utils`, `tools` (too vague)
- `documents`, `data`, `files` (too generic)
- `anthropic-helper`, `claude-tools` (reserved words)

---

### 2. **Description Writing**

Include these elements:

1. **What:** What the skill does
2. **How:** The method or tools used
3. **When:** Trigger conditions
4. **Key terms:** Words users might mention

**Template:**
```yaml
description: [Action] [specific targets] using [method/tools]. Use when user needs [use case 1], [use case 2], or mentions [key terms].
```

**Example:**
```yaml
description: Scrape and extract data from Google Maps, Facebook, Instagram, TikTok, YouTube using Apify actors. Use when user needs lead generation, competitor research, brand monitoring, sentiment analysis, or market intelligence. Triggers on mentions of scraping, data extraction, social media monitoring, or specific platform names.
```

---

### 3. **Progressive Disclosure**

Don't put everything in SKILL.md. Split content:

**SKILL.md** (< 500 lines):
- Overview
- When to use
- Basic instructions
- Links to detailed files

**REFERENCE.md**:
- Detailed examples
- API references
- Complex workflows

**resources/**:
- Data files
- Templates
- Scripts

**Example structure:**
```
my-skill/
├── SKILL.md          # Overview and navigation (300 lines)
├── REFERENCE.md      # Detailed examples (1000 lines)
├── README.md         # User documentation
└── resources/
    ├── examples.csv  # Sample data
    └── template.json # Template file
```

---

### 4. **Write Concisely**

❌ **Too verbose:**
```markdown
PDF (Portable Document Format) files are a common file format that contains
text, images, and other content. To extract text from a PDF, you'll need to
use a library. There are many libraries available for PDF processing, but we
recommend pdfplumber because it's easy to use and handles most cases well.
First, you'll need to install it using pip. Then you can use the code below...
```

✅ **Concise:**
```markdown
## Extract PDF text

Use pdfplumber for text extraction:

\`\`\`python
import pdfplumber

with pdfplumber.open("file.pdf") as pdf:
    text = pdf.pages[0].extract_text()
\`\`\`
```

**Remember:** Claude already knows what PDFs are and how libraries work. Only add context Claude doesn't have.

---

### 5. **Use Examples**

Include concrete examples, not abstract descriptions:

❌ **Abstract:**
```markdown
The skill processes data and generates outputs.
```

✅ **Concrete:**
```markdown
## Example: Lead Generation

**Input:**
"Find coffee shops in Austin with contact details"

**Process:**
1. Use Google Maps Scraper: `compass/crawler-google-places`
2. Extract emails with: `lukaskrivka/google-maps-with-contact-details`
3. Export to CSV format

**Output:**
- Business name, address, phone, email, website, rating
- Saved to: leads_austin_coffee.csv
```

---

### 6. **Version Your Skills**

Track changes with version numbers:

```yaml
---
name: my-skill
description: My skill description
metadata:
  version: 1.0.0
---
```

Update versions when you:
- Fix bugs: 1.0.0 → 1.0.1
- Add features: 1.0.1 → 1.1.0
- Breaking changes: 1.1.0 → 2.0.0

---

### 7. **Test with All Models**

If using the skill via API, test with:

- **Claude Haiku:** Fast, economical (needs more guidance)
- **Claude Sonnet:** Balanced performance (moderate guidance)
- **Claude Opus:** Most capable (can handle less detail)

Adjust your instructions based on which models you'll use.

---

## 📚 Official Resources

### Documentation
- [Anthropic Skills Announcement](https://www.anthropic.com/news/skills)
- [How to Create Custom Skills](https://support.claude.com/en/articles/12512198-how-to-create-custom-skills)
- [Skill Authoring Best Practices](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/best-practices)
- [Using Skills in Claude](https://support.claude.com/en/articles/12512180-using-skills-in-claude)

### Examples
- [Official Skills Repository](https://github.com/anthropics/skills)
- [Claude Skills Blog Post](https://www.anthropic.com/news/skills)

### Known Issues
- [Issue #10001: file_read Tool Bug](https://github.com/anthropics/claude-code/issues/10001)

---

## 🎯 Quick Checklist

Before uploading your skill, verify:

### Core Requirements
- [ ] Filename is `SKILL.md` (all caps)
- [ ] YAML frontmatter is valid
- [ ] `name` field: lowercase, hyphens only, < 64 chars
- [ ] `description` field: specific, < 1024 chars, third person
- [ ] ZIP has skill folder at root
- [ ] No Windows-style paths (use forward slashes)

### Content Quality
- [ ] SKILL.md is under 500 lines
- [ ] Instructions are clear and concise
- [ ] Examples are concrete, not abstract
- [ ] Unnecessary context removed
- [ ] Additional details in separate files
- [ ] References are one level deep

### Testing
- [ ] Uploaded to Claude Desktop
- [ ] Skill toggle is ON
- [ ] Triggers on expected prompts
- [ ] Follows instructions correctly
- [ ] Handles known bugs gracefully
- [ ] Works with target Claude model(s)

---

## 🚀 You're Ready!

This guide covers all the lessons learned from troubleshooting real skill creation issues. Follow these instructions and you'll avoid the common pitfalls!

**Key Takeaways:**
1. ✅ Always use `SKILL.md` (all caps)
2. ✅ Write specific, trigger-rich descriptions
3. ✅ Be aware of the file_read bug
4. ✅ Test thoroughly before deploying
5. ✅ Keep it concise and well-structured

Happy skill building! 🎉

---

**Version:** 1.0.0  
**Last Updated:** October 26, 2025  
**Based on:** Real troubleshooting experience with Claude Desktop Skills

