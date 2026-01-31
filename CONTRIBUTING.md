# Contributing to OpenALBA

Thank you for your interest in contributing to the OpenALBA specification! This document provides guidelines for contributing to the project.

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [How to Contribute](#how-to-contribute)
- [Specification Changes](#specification-changes)
- [Issue Guidelines](#issue-guidelines)
- [Pull Request Process](#pull-request-process)
- [Style Guidelines](#style-guidelines)
- [Community](#community)

## Code of Conduct

This project adheres to the [Contributor Covenant Code of Conduct](CODE_OF_CONDUCT.md). By participating, you are expected to uphold this code. Please report unacceptable behavior to [conduct@openalba.org](mailto:conduct@openalba.org).

## How to Contribute

There are many ways to contribute to OpenALBA:

### Report Issues

- **Specification inconsistencies**: Found something unclear or contradictory? [Open an issue](https://github.com/openalba/specification/issues/new?template=bug_report.md)
- **Feature requests**: Have an idea for improving the specification? [Submit a feature request](https://github.com/openalba/specification/issues/new?template=feature_request.md)

### Improve Documentation

- Fix typos or clarify language
- Add examples or diagrams
- Translate documentation

### Propose Specification Changes

- Discuss ideas in [GitHub Discussions](https://github.com/openalba/specification/discussions)
- Draft proposals for working group review
- Implement reference code demonstrating proposals

### Review Pull Requests

- Review open PRs and provide constructive feedback
- Test proposed changes against your implementation
- Help verify conformance requirements

## Specification Changes

Changes to the OpenALBA specification follow a structured process to ensure stability and backward compatibility.

### Change Categories

| Category | Process | Examples |
|----------|---------|----------|
| **Editorial** | PR review by maintainers | Typos, clarifications, formatting |
| **Minor** | Working group discussion + PR | New optional features, additional examples |
| **Major** | RFC process + working group vote | New required features, breaking changes |

### RFC Process for Major Changes

1. **Discuss**: Start a discussion in GitHub Discussions to gather initial feedback
2. **Draft RFC**: Create an RFC document following the template in `rfcs/template.md`
3. **Review Period**: 30-day public comment period
4. **Working Group Vote**: Requires 2/3 majority for approval
5. **Implementation**: Draft the specification changes
6. **Release**: Include in the next specification version

### Backward Compatibility

The specification follows semantic versioning:

- **Patch versions** (2.0.x): Editorial changes only
- **Minor versions** (2.x.0): Backward-compatible additions
- **Major versions** (x.0.0): Breaking changes (rare)

## Issue Guidelines

### Before Opening an Issue

1. Search existing issues to avoid duplicates
2. Check the [FAQ](https://openalba.org/docs/faq) for common questions
3. Review the specification to ensure the issue is valid

### Writing a Good Issue

- Use a clear, descriptive title
- Provide context and background
- Include specific examples or references to specification sections
- Explain the expected vs. actual behavior (for inconsistencies)
- Describe the use case (for feature requests)

## Pull Request Process

### Before Submitting

1. Fork the repository and create a branch from `main`
2. Make your changes following the [style guidelines](#style-guidelines)
3. Update any related documentation
4. Ensure all examples are valid and tested

### Submitting a PR

1. Fill out the PR template completely
2. Link to any related issues
3. Request review from relevant maintainers
4. Sign your commits (required for specification changes)

### Review Process

1. Automated checks must pass (linting, link validation)
2. At least one maintainer approval required
3. Major changes require working group review
4. Address all review feedback before merge

### Commit Messages

Follow the conventional commits format:

```
<type>(<scope>): <description>

[optional body]

[optional footer]
```

Types:
- `spec`: Specification content changes
- `docs`: Documentation changes
- `editorial`: Typos, formatting, clarifications
- `chore`: Build, tooling, or process changes

Examples:
```
spec(detection): add new credential stuffing pattern

Adds a new detection pattern for credential stuffing attacks,
mapped to MITRE ATT&CK T1110.004.

Closes #123
```

```
editorial(overview): fix typo in conformance requirements
```

## Style Guidelines

### Markdown

- Use ATX-style headers (`#`, `##`, etc.)
- Use fenced code blocks with language identifiers
- Wrap lines at 120 characters (prose only, not tables or code)
- Use reference-style links for repeated URLs

### Specification Language

- Use RFC 2119 keywords consistently (MUST, SHOULD, MAY, etc.)
- Be precise and unambiguous
- Provide rationale for requirements where helpful
- Include examples for complex concepts

### Code Examples

- Use YAML for configuration examples
- Use Python pseudocode for algorithms
- Include comments explaining non-obvious logic
- Test all examples for correctness

## Community

### Communication Channels

- **GitHub Discussions**: Technical discussions and proposals
- **Mailing List**: [openalba-dev@lists.openalba.org](mailto:openalba-dev@lists.openalba.org)
- **Slack**: [#openalba on CNCF Slack](https://slack.cncf.io)

### Working Group Meetings

The OpenALBA Working Group meets bi-weekly to discuss specification development:

- **When**: Alternating Tuesdays, 10:00 AM PT / 6:00 PM UTC
- **Where**: Zoom (link in mailing list)
- **Agenda**: Posted to GitHub Discussions before each meeting

### Recognition

Contributors are recognized in:

- Release notes for significant contributions
- The [CONTRIBUTORS](CONTRIBUTORS.md) file
- The OpenALBA website's community page

## Questions?

- Check the [documentation](https://openalba.org/docs)
- Ask in [GitHub Discussions](https://github.com/openalba/specification/discussions)
- Email the maintainers at [maintainers@openalba.org](mailto:maintainers@openalba.org)

Thank you for contributing to OpenALBA!
