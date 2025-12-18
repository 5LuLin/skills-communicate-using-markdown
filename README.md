<header>

<!--
  <<< Author notes: Course header >>>
  Include a 1280×640 image, course title in sentence case, and a concise description in emphasis.
  In your repository settings: enable template repository, add your 1280×640 social image, auto delete head branches.
  Add your open source license, GitHub uses MIT license.
-->

# Communicate using Markdown

_Organize ideas and collaborate using Markdown, a lightweight language for text formatting._

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![GitHub Actions](https://img.shields.io/badge/GitHub-Actions-2088FF?logo=github-actions&logoColor=white)](https://github.com/features/actions)

</header>

---

## 📚 Table of Contents

- [About This Project](#-about-this-project)
- [Course Overview](#-course-overview)
- [What You'll Learn](#-what-youll-learn)
- [Course Structure](#-course-structure)
- [Getting Started](#-getting-started)
- [Technical Architecture](#-technical-architecture)
- [For Maintainers](#-for-maintainers)
- [Contributing](#-contributing)
- [License](#-license)
- [Resources](#-resources)

---

## 🎯 About This Project

This is an interactive GitHub Skills course that teaches developers how to effectively communicate using Markdown. It's designed as a hands-on learning experience where GitHub Actions automatically guide learners through exercises, validate their work, and provide real-time feedback.

**Target Audience:**
- New developers learning to document their code
- New GitHub users wanting to master platform communication
- Students learning collaborative development practices
- Anyone wanting to improve their technical writing skills

**Key Features:**
- 🤖 Automated workflow validation using GitHub Actions
- 📝 Step-by-step guided learning experience
- ✅ Real-time feedback on exercises
- 🚀 Production-ready Markdown skills
- 🌐 GitHub Pages integration ready

---

## 📖 Course Overview

**Duration:** Less than 1 hour  
**Difficulty:** Beginner  
**Prerequisites:** Basic familiarity with GitHub (recommended: [Introduction to GitHub](https://github.com/skills/introduction-to-github) course)

<!--
  <<< Author notes: Course start >>>
  Include start button, a note about Actions minutes,
  and tell the learner why they should take the course.
-->

## Welcome

GitHub is about more than code. It’s a platform for software collaboration, and Markdown is one of the most important ways developers can make their communication clear and organized in issues and pull requests. This course will walk you through creating and using headings more effectively, organizing thoughts in bulleted lists, and showing how much work you’ve completed with checklists. You can even use Markdown to add some depth to your work with the help of emoji, images, and links.

---

## 🎓 What You'll Learn

In this hands-on course, you will master essential Markdown skills:

- **Headers & Document Structure**: Create well-organized documents with proper heading hierarchy
- **Visual Content**: Embed images with accessibility-friendly alt text
- **Code Formatting**: Display code snippets with syntax highlighting
- **Task Lists**: Create interactive checklists for tracking progress
- **Pull Request Workflow**: Practice collaborative development on GitHub

**Practical Applications:**
- Writing clear README files for your projects
- Creating detailed issue descriptions and bug reports
- Formatting pull request descriptions
- Contributing to documentation
- Building personal GitHub Pages sites

---

## 📋 Course Structure

The course consists of 5 progressive steps:

1. **Add Headers** - Learn to structure documents with heading levels (H1-H6)
2. **Add an Image** - Embed images with proper alt text for accessibility
3. **Add a Code Example** - Format code blocks with language-specific syntax highlighting
4. **Make a Task List** - Create interactive checkboxes for tracking progress
5. **Merge Your Pull Request** - Complete the workflow and finalize your work

Each step is automatically validated by GitHub Actions, which provides immediate feedback and advances you to the next step when you complete the current one successfully.

---

## 🚀 Getting Started

### How to start this course

<!-- For start course, run in JavaScript:
'https://github.com/new?' + new URLSearchParams({
  template_owner: 'skills',
  template_name: 'communicate-using-markdown',
  owner: '@me',
  name: 'skills-communicate-using-markdown',
  description: 'My clone repository',
  visibility: 'public',
}).toString()
-->

[![start-course](https://user-images.githubusercontent.com/1221423/235727646-4a590299-ffe5-480d-8cd5-8194ea184546.svg)](https://github.com/new?template_owner=skills&template_name=communicate-using-markdown&owner=%40me&name=skills-communicate-using-markdown&description=My+clone+repository&visibility=public)

1. Right-click **Start course** and open the link in a new tab.
2. In the new tab, most of the prompts will automatically fill in for you.
   - For owner, choose your personal account or an organization to host the repository.
   - We recommend creating a public repository, as private repositories will [use Actions minutes](https://docs.github.com/en/billing/managing-billing-for-github-actions/about-billing-for-github-actions).
   - Scroll down and click the **Create repository** button at the bottom of the form.
3. After your new repository is created, wait about 20 seconds, then refresh the page. Follow the step-by-step instructions in the new repository's README.

---

## 🏗️ Technical Architecture

This course leverages several GitHub features to create an automated learning experience:

### Workflow Automation

The course uses **GitHub Actions** workflows to:
- Detect when learners complete each step
- Validate Markdown syntax and formatting
- Automatically create branches and pull requests
- Update course instructions dynamically
- Progress learners through the course

**Key Workflows:**
- `0-welcome.yml` - Initializes the course and creates the first branch
- `1-add-headers.yml` - Validates header syntax in the Markdown file
- `2-add-an-image.yml` - Checks for properly formatted images
- `3-add-a-code-example.yml` - Verifies code block formatting
- `4-make-a-task-list.yml` - Validates task list syntax
- `5-merge-your-pull-request.yml` - Completes the course upon PR merge

### Repository Structure

```
.
├── .github/
│   ├── workflows/          # GitHub Actions workflow definitions
│   │   ├── 0-welcome.yml
│   │   ├── 1-add-headers.yml
│   │   ├── 2-add-an-image.yml
│   │   ├── 3-add-a-code-example.yml
│   │   ├── 4-make-a-task-list.yml
│   │   └── 5-merge-your-pull-request.yml
│   ├── steps/              # Step-by-step instructions
│   │   ├── 0-welcome.md
│   │   ├── 1-add-headers.md
│   │   ├── 2-add-an-image.md
│   │   ├── 3-add-a-code-example.md
│   │   ├── 4-make-a-task-list.md
│   │   ├── 5-merge-your-pull-request.md
│   │   └── X-finish.md
│   └── dependabot.yml      # Dependency update configuration
├── LICENSE                  # MIT License
├── .gitignore              # Git ignore patterns
└── README.md               # This file (course instructions)
```

### Step Tracking

The current step is tracked in `.github/steps/-step.txt`, which workflows read to determine which instructions to display and which validations to run.

---

## 👨‍💻 For Maintainers

### Customizing the Course

To modify course content:

1. **Edit step instructions**: Update files in `.github/steps/`
2. **Modify workflows**: Edit YAML files in `.github/workflows/`
3. **Change validation logic**: Update the `action-check-file` parameters in workflow files

### Testing Changes

Before deploying changes:

1. Create a test repository from the template
2. Run through all course steps
3. Verify workflows trigger correctly
4. Check that validations work as expected

### Troubleshooting

Common issues and solutions:

- **Workflow not triggering**: Ensure the branch names match workflow triggers
- **Step not advancing**: Check `.github/steps/-step.txt` contains the correct step number
- **Validation failing**: Review the regex patterns in workflow validation steps

---

## 🤝 Contributing

We welcome contributions to improve this course! Here's how you can help:

### Ways to Contribute

- 🐛 Report bugs or issues in the learning experience
- 💡 Suggest new Markdown features to teach
- 📝 Improve documentation and instructions
- 🔧 Fix workflow automation issues
- 🌍 Translate course content

### Contribution Guidelines

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/improvement`)
3. Make your changes
4. Test thoroughly using a template instance
5. Commit your changes (`git commit -m 'Add some improvement'`)
6. Push to the branch (`git push origin feature/improvement`)
7. Open a Pull Request

### Code of Conduct

This project follows the [Contributor Covenant Code of Conduct](https://www.contributor-covenant.org/version/2/1/code_of_conduct/code_of_conduct.md). By participating, you agree to uphold this code.

---

## 📜 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

Copyright (c) GitHub, Inc.

---

## 📚 Resources

### Learn More About Markdown

- [GitHub Markdown Documentation](https://docs.github.com/github/writing-on-github)
- [Markdown Guide](https://www.markdownguide.org/)
- [GitHub Flavored Markdown Spec](https://github.github.com/gfm/)

### Related GitHub Skills Courses

- [Introduction to GitHub](https://github.com/skills/introduction-to-github)
- [Review Pull Requests](https://github.com/skills/review-pull-requests)
- [Resolve Merge Conflicts](https://github.com/skills/resolve-merge-conflicts)

### GitHub Pages

After completing this course, you can publish your Markdown file as a website:
1. Go to repository **Settings** > **Pages**
2. Select source: **Deploy from a branch**
3. Select branch: **main**
4. Click **Save**
5. Your site will be published at `https://<username>.github.io/<repository-name>`

---

<footer>

<!--
  <<< Author notes: Footer >>>
  Add a link to get support, GitHub status page, code of conduct, license link.
-->

---

Get help: [Post in our discussion board](https://github.com/orgs/skills/discussions/categories/communicate-using-markdown) &bull; [Review the GitHub status page](https://www.githubstatus.com/)

&copy; 2023 GitHub &bull; [Code of Conduct](https://www.contributor-covenant.org/version/2/1/code_of_conduct/code_of_conduct.md) &bull; [MIT License](https://gh.io/mit)

</footer>
