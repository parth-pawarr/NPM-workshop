# 📦 Creating and Publishing Your First npm Package - Workshop Guide

Welcome to the hands-on workshop on creating and publishing npm packages! This guide will walk you through the entire process step by step.

## 📋 Prerequisites

Before we begin, make sure you have the following installed:

- **Node.js** (version 14 or higher) - [Download here](https://nodejs.org/)
- **npm** (comes with Node.js)
- A **GitHub account** (for hosting your code)
- An **npm account** (we'll create this during the workshop)

## 🎯 What You'll Learn

By the end of this workshop, you will:
- ✅ Create your own npm package
- ✅ Write and structure your package code
- ✅ Test your package locally
- ✅ Publish your package to npm
- ✅ Use your published package in other projects

---

## 📝 Step 1: Create Your Project Directory

First, let's create a folder for your package:

```bash
mkdir my-first-package
cd my-first-package
```

---

## 📝 Step 2: Initialize Your npm Package

Initialize your package with npm. This will create a `package.json` file:

```bash
npm init
```

You'll be prompted to answer some questions. Here's what to enter:

- **package name**: `your-username-package-name` (e.g., `john-greeting`)
- **version**: `1.0.0` (press Enter for default)
- **description**: A brief description of your package
- **entry point**: `index.js` (press Enter for default)
- **test command**: Press Enter (we'll skip this for now)
- **git repository**: Your GitHub repo URL (optional)
- **keywords**: Words that describe your package (comma-separated)
- **author**: Your name
- **license**: `ISC` (press Enter for default)

**Tip**: You can also use `npm init -y` to skip all questions and use defaults (you can edit `package.json` later).

---

## 📝 Step 3: Create Your Package Code

Create the main file for your package. This is the file that will be used when someone installs your package:

```bash
touch index.js
```

Now, let's write some code! Open `index.js` in your editor and add your package functionality.

### Example 1: Simple Greeting Package

```javascript
function greet(name) {
    return `Hello ${name}! Welcome to npm packages!`;
}

module.exports = greet;
```

### Example 2: Calculator Package

```javascript
const add = (a, b) => a + b;
const subtract = (a, b) => a - b;
const multiply = (a, b) => a * b;
const divide = (a, b) => {
    if (b === 0) throw new Error('Cannot divide by zero');
    return a / b;
};

module.exports = {
    add,
    subtract,
    multiply,
    divide
};
```

**Important**: Always use `module.exports` to export your functions so others can use them!

---

## 📝 Step 4: Test Your Package Locally

Before publishing, let's test your package to make sure it works!

### Option A: Test with Node.js directly

Create a test file:

```bash
mkdir test
cd test
touch test.js
```

In `test.js`, write:

```javascript
const greet = require('../index.js');
console.log(greet('Student'));
```

Run it:

```bash
node test.js
```

### Option B: Use npm link (Recommended)

This method allows you to test your package as if it were installed from npm:

1. **In your package directory**, run:

```bash
npm link
```

2. **Create a test project** (in a different folder):

```bash
cd ..
mkdir test-project
cd test-project
npm init -y
npm link your-package-name
```

3. **Create a test file** in `test-project`:

```javascript
const myPackage = require('your-package-name');
console.log(myPackage('Test'));
```

4. **Run your test**:

```bash
node test.js
```

5. **Unlink when done** (in your package directory):

```bash
npm unlink
```

---

## 📝 Step 5: Prepare Your Package for Publishing

### 5.1 Update package.json

Make sure your `package.json` looks good. Here's a sample:

```json
{
  "name": "your-username-package-name",
  "version": "1.0.0",
  "description": "A simple greeting package",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "keywords": [
    "greeting",
    "hello",
    "npm"
  ],
  "author": "Your Name",
  "license": "ISC"
}
```

**Important Notes:**
- Package name must be **unique** on npm (check availability on [npmjs.com](https://www.npmjs.com))
- Package name should be **lowercase** and can contain hyphens
- The `main` field points to your entry file (usually `index.js`)

### 5.2 Create a README.md (Optional but Recommended)

Create a README file to help others understand your package:

```bash
touch README.md
```

Add content like:

```markdown
# Your Package Name

A simple description of what your package does.

## Installation

```bash
npm install your-package-name
```

## Usage

```javascript
const greet = require('your-package-name');
console.log(greet('World'));
```

## License

ISC
```

---

## 📝 Step 6: Create an npm Account

If you don't have an npm account yet:

1. Go to [npmjs.com](https://www.npmjs.com)
2. Click **Sign Up**
3. Fill in your details and verify your email

---

## 📝 Step 7: Login to npm from Terminal

Open your terminal and login:

```bash
npm login
```

Enter your:
- Username
- Password
- Email address
- One-time password (if you have 2FA enabled)

**Verify you're logged in:**

```bash
npm whoami
```

This should display your npm username.

---

## 📝 Step 8: Publish Your Package

**Before publishing, make sure:**

1. ✅ Your package name is unique (check on npmjs.com)
2. ✅ Your code works and is tested
3. ✅ Your `package.json` is correct
4. ✅ You're logged in to npm

**Now publish:**

```bash
npm publish
```

**Congratulations! 🎉** Your package is now live on npm!

**Note**: If your package name includes a scope (like `@username/package-name`), use:

```bash
npm publish --access public
```

---

## 📝 Step 9: Install and Use Your Published Package

Now let's use your published package in a new project:

```bash
cd ..
mkdir use-my-package
cd use-my-package
npm init -y
npm install your-package-name
```

Create a file to use it:

```javascript
const myPackage = require('your-package-name');
console.log(myPackage('Friend'));
```

Run it:

```bash
node index.js
```

---

## 📝 Step 10: Updating Your Package

When you want to update your package:

1. **Make your changes** to the code
2. **Update the version** in `package.json`:
   - Patch: `1.0.0` → `1.0.1` (bug fixes)
   - Minor: `1.0.0` → `1.1.0` (new features, backward compatible)
   - Major: `1.0.0` → `2.0.0` (breaking changes)

3. **Publish again**:

```bash
npm publish
```

**Tip**: You can use `npm version patch/minor/major` to automatically update the version:

```bash
npm version patch
npm publish
```

---

## 🚨 Common Issues and Solutions

### Issue: Package name already taken
**Solution**: Choose a different name or add your username as a prefix

### Issue: "You do not have permission to publish"
**Solution**: Make sure you're logged in with `npm login`

### Issue: "Package name too similar to existing package"
**Solution**: Choose a more unique name

### Issue: Can't find package after publishing
**Solution**: Wait a few minutes - npm needs time to index new packages

---

## 📚 Quick Reference Commands

```bash
# Initialize package
npm init

# Login to npm
npm login

# Check if logged in
npm whoami

# Publish package
npm publish

# Test package locally
npm link

# Update version
npm version patch

# Install your published package
npm install your-package-name
```

---

## 🎓 Next Steps

Now that you've published your first package:

1. **Add more features** to your package
2. **Add tests** using frameworks like Jest
3. **Add documentation** with examples
4. **Share your package** with others!
5. **Explore other packages** on [npmjs.com](https://www.npmjs.com)

---

## 📖 Additional Resources

- [npm Documentation](https://docs.npmjs.com/)
- [package.json Guide](https://docs.npmjs.com/cli/v8/configuring-npm/package-json)
- [npm Best Practices](https://docs.npmjs.com/packages-and-modules/contributing-packages-to-the-registry)

---

## 💡 Tips for Success

- ✅ Start simple - you can always add features later
- ✅ Test your package before publishing
- ✅ Use descriptive names and descriptions
- ✅ Keep your code clean and well-commented
- ✅ Update your package regularly
- ✅ Read the documentation of packages you use

---

## 🎉 Congratulations!

You've successfully created and published your first npm package! Share it with the world and keep building amazing things!

**Happy Coding! 🚀**
