# Contributing Guidelines

Thank you for your interest in contributing to this project!

## Getting Started

1. Fork the repository
2. Clone your fork locally
3. Create a new branch for your feature or fix
4. Make your changes
5. Test your changes thoroughly
6. Commit your changes with clear, descriptive messages
7. Push to your fork
8. Submit a pull request

## Code Style

- Follow the existing code style in the project
- Write clear, self-documenting code
- Add comments for complex logic
- Keep functions small and focused

## Commit Messages

We follow the [Conventional Commits](https://www.conventionalcommits.org/) specification.

### Format

```
<type>(<scope>): <subject>

<body>

<footer>
```

### Types

- `feat`: A new feature
- `fix`: A bug fix
- `docs`: Documentation only changes
- `style`: Code style changes (formatting, missing semi-colons, etc.)
- `refactor`: Code changes that neither fix a bug nor add a feature
- `perf`: Performance improvements
- `test`: Adding or updating tests
- `chore`: Changes to build process or auxiliary tools
- `ci`: CI/CD configuration changes

### Examples

```
feat: add user authentication module

fix: resolve memory leak in data processing

docs: update README with installation instructions

refactor(api): simplify error handling logic
```

### Breaking Changes

For breaking changes, add `BREAKING CHANGE:` in the footer or append `!` after the type:

```
feat!: remove deprecated API endpoints

BREAKING CHANGE: The /v1/users endpoint has been removed
```

## Pull Requests

- Provide a clear description of the changes
- Reference any related issues
- Ensure all tests pass
- Keep PRs focused on a single feature or fix

## Reporting Issues

- Check if the issue already exists
- Provide clear reproduction steps
- Include relevant environment details
- Add screenshots or code samples when helpful

## Questions?

Feel free to open an issue for any questions or concerns.
