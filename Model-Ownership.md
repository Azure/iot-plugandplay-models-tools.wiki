The PR validation checks honor the GitHub PR workflow by looking at the new files and requesting approval from existing code owners as specified in the CODEOWNERS file. [GH CODEOWNERS docs](https://docs.github.com/en/free-pro-team@latest/github/creating-cloning-and-archiving-repositories/about-code-owners#about-code-owners)

# Model Ownership

- The `CODEOWNERS` file is located in the repo root folder
- Users can opt-in and add owners to the CODEOWNERS file along with the new files to be added
- [auto] PRs to the `main` branch will enforce the existing CODEOWNERS approve the PR
- [manual] The PR approver will check the CODEOWNERS edits are reasonable and do not try to hijack other paths
- If the submitter does not include any entry in the CODEOWNERS the new models will inherit the ownership from the root

## Example CODEOWNERS file

```
# Global code owners
* @ridomin 
/dtmi/azure @montgomp
/dtmi/azureiot @digimaun
/dtmi/com/example @ridomin
/dtmi/com/demo @ridomin
```

