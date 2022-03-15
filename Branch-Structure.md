# Trunk Based Development

The group will adhere to the principles of trunk based development ([https://trunkbaseddevelopment.com/](https://trunkbaseddevelopment.com/)) where all team members collaborate on a single branch called “trunk” or “main”. Other branches should have a short lifespan and flow through a pull-request style code-review and build automation before merging into the “trunk”/main branch, ensuring a healthy “trunk”/main branch and avoiding significant merge conflicts. Team member contribution to the “trunk”/main branch should be frequent as to adhere to the principle of Continuous Integration (CI).

# Branching model

There are four types of branches with their explicit intention:

- `feature/<meaningful-name>-<issue-number>`: A supporting branch that exists to add additional functionality to the application
- `fix/<meaningful-name>-<issue-number>`: A supporting branch that exists to fix a bug that has been found in ‘production-ready’/delivered code
- `refactor/<meaningful-name>-<issue-number>`: A supporting branch where functionality does not change, but the code is transformed often with the intent of improving its quality
- `main`: The HEAD of the main branch is always in a ‘production-ready’ state. It should always compile and should reflect changes that are ready for the next release

Should the team utilize GitHub issues, these can be appended as shown above to the branch names, giving a better overview of the purpose of the branch. 

# GitHub Action

The team utilizes GitHub actions as a tool for Continuous Delivery (CD). The purpose of setting up this GitHub action is QA of code submitted to the “trunk”/main branch, ensuring that the “trunk”/main branch is free of bugs and always compiles.