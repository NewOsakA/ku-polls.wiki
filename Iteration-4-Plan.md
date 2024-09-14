## Goal
The objective of this iteration is to produce a high-quality app that others can install and run effortlessly.

## Milestone
1. Display all published polls, sorted by date.
2. Automate testing using GitHub Actions.
3. Generate a release candidate and request peer reviews.
4. Resolve peer-reviewed issues and prepare for a final release.
5. Review all choice and question.

## Features
* The app will list all published polls, sorted by date from newest to oldest.
* Unit tests will be automatically run via GitHub Actions using Python 3.11, with environment variables configured for testing.
* Poll questions and choices will undergo review to ensure clarity and completeness.
* The README.md will include updated installation instructions, with a detailed Installation.md file for setup guidance.
* Code quality will be maintained using flake8, with specified exceptions for certain files and line lengths.
* Data fixtures for polls, votes, and users will be created, with the option to load them individually or all at once.
* A release candidate will be tagged for peer review prior to final deployment.
* All issues will be addressed, and the final release (v1.0.0) will be tagged and published.

## Acceptance Criteria
* All published polls must be listed and correctly sorted by date, from newest to oldest.
* GitHub Actions must successfully automate the execution of unit tests.
* Poll questions and choices should be clear, well-constructed, and easy to understand.
* README.md and Installation.md must be updated, and the installation instructions should be tested for accuracy.
* Code must pass flake8 checks, adhering to defined exceptions for specific files and line lengths.
* Data fixtures must be created and loadable without errors.
* All issues identified during peer review must be resolved.
* The final release (v1.0.0) must be tagged and published on GitHub.