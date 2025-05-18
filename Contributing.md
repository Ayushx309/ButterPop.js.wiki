# Contributing to ButterPop.js

Thank you for your interest in contributing to ButterPop.js! This guide will help you get started with contributing to the project.

## Ways to Contribute

There are many ways to contribute to ButterPop.js:

- **Reporting Bugs**: If you find a bug, please report it by creating a new issue on GitHub.
- **Suggesting Features**: Have an idea for a new feature? Share it by creating a new issue.
- **Improving Documentation**: Help improve the documentation by fixing typos, clarifying explanations, or adding examples.
- **Writing Code**: Contribute code by fixing bugs, adding features, or improving existing code.
- **Creating Themes**: Design new themes and share them with the community.
- **Sharing Examples**: Create examples of how to use ButterPop.js in different scenarios.

## Getting Started

### Setting Up the Development Environment

1. **Fork the Repository**:
   - Visit the [ButterPop.js repository](https://github.com/Ayushx309/ButterPop.js) on GitHub.
   - Click the "Fork" button in the top right corner to create your own copy of the repository.

2. **Clone Your Fork**:
   ```bash
   git clone https://github.com/YOUR_USERNAME/ButterPop.js.git
   cd ButterPop.js
   ```

3. **Install Dependencies**:
   ```bash
   npm install
   ```

4. **Create a Branch**:
   ```bash
   git checkout -b feature/your-feature-name
   ```

### Making Changes

1. **Make Your Changes**: Implement your feature or fix the bug.
2. **Test Your Changes**: Make sure your changes work as expected and don't break existing functionality.
3. **Commit Your Changes**:
   ```bash
   git add .
   git commit -m "Add feature: your feature description"
   ```
4. **Push to Your Fork**:
   ```bash
   git push origin feature/your-feature-name
   ```

### Submitting a Pull Request

1. Go to the [ButterPop.js repository](https://github.com/Ayushx309/ButterPop.js) on GitHub.
2. Click the "Pull Requests" tab.
3. Click the "New Pull Request" button.
4. Click "compare across forks" and select your fork and branch.
5. Review your changes and click "Create Pull Request".
6. Fill out the pull request template with details about your changes.

## Code Style Guidelines

- Follow the existing code style in the project.
- Use meaningful variable and function names.
- Write clear comments for complex code.
- Keep functions small and focused on a single task.
- Use ES6+ features where appropriate.

## Building and Testing

### Building the Project

```bash
npm run build
```

This will generate the following files in the `dist` directory:
- `butterpop.js` - Unminified version
- `butterpop.min.js` - Minified version
- `butterpop.esm.js` - ES module version
- `butterpop.css` - Unminified CSS
- `butterpop.min.css` - Minified CSS

### Running Tests

```bash
npm test
```

## Creating Themes

If you're contributing a new theme:

1. Add your theme CSS to `src/themes/` directory.
2. Import and register your theme in `src/themes/index.js`.
3. Update the themes documentation to include your new theme.
4. Create an example that showcases your theme.

## Documentation

If you're improving the documentation:

1. Make sure your explanations are clear and concise.
2. Include code examples where appropriate.
3. Check for typos and grammatical errors.
4. Ensure your changes are consistent with the rest of the documentation.

## Issue and Pull Request Templates

When creating an issue or pull request, please use the provided templates. This helps maintain consistency and ensures that all necessary information is included.

## Code of Conduct

By participating in this project, you agree to abide by the [Code of Conduct](https://github.com/Ayushx309/ButterPop.js/blob/main/CODE_OF_CONDUCT.md). Please report any unacceptable behavior to the project maintainers.

## License

By contributing to ButterPop.js, you agree that your contributions will be licensed under the project's [MIT License](https://github.com/Ayushx309/ButterPop.js/blob/main/LICENSE).

## Questions?

If you have any questions about contributing, feel free to create an issue or contact the project maintainers.

Thank you for contributing to ButterPop.js! 🧈✨ 