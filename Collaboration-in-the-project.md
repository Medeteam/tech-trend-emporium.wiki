# Contributing
This is a private project in terms of contributing, which means that only team members are allowed to contribute to the project. If you want to use the project to make your own modifications, you can always make a Fork of the repository.

# Team member's contributions
Every team member can make contributions to the project following these guidelines:

## Branching and Pull Requests
* **Main Branch Protection:** Direct pushes to the `main` branch are not allowed. All changes must be made through pull requests (PRs).
* **Pull Request Approvals:** Each pull request must receive two approvals from project maintainers before it can be merged into the `main` branch.
* **Trunk-Based Development:** We follow a trunk-based development methodology, which means all feature branches should be short-lived and merged back into the main branch frequently.

## Continuous Integration and Testing
* **Pipeline with Tests:** Our project includes a continuous integration (CI) pipeline that runs automated tests on every pull request. Ensure your changes pass all tests before requesting a review.
* **Code Coverage:** We use SonarCloud to monitor code quality. Your changes must maintain or improve the code coverage, with a minimum requirement of **80% coverage**.

## Documentation
Update or add documentation as necessary to reflect your changes. This includes comments in the code, as well as any relevant sections in the project Wiki or README file.