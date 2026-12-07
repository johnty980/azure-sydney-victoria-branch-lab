# Upload the Azure lab to GitHub

Prepared 2 December 2026. Use a desktop browser for the folder upload. This guide prepares the owner to upload; no account, repository or publication has been created by this documentation task.

## 1. Create your account

Open https://github.com and choose Sign up. Complete the requested account details, verification and email verification. If you already have an account, sign in to that account. Choose the personal account you want to use for your portfolio. GitHub Free is sufficient for this documentation repository.

Source: [GitHub account creation](https://docs.github.com/en/account-and-profile/how-tos/account-management/creating-an-account-on-github).

## 2. Prepare the correct folder

Download and extract the final private documentation ZIP. Open its repository folder. The items inside this folder are the upload set: README.md, .gitignore and docs. Upload these contents at the GitHub repository root, preserving all folders.

Keep owner-documents, PRIVATE_REVIEW.md, private-source-manifest.json, CV_PROJECT_NOTES.md and the private evidence archive on your own computer. The original planning image is in owner-documents/historical-plan and includes unexecuted options; the completed-results diagrams are in repository/docs/diagrams.

Do not upload the wrapper ZIP. The folder named repository should not become an extra folder inside GitHub. .gitignore does not protect files you manually select in a browser; select only the prepared upload contents. No private setup files, cloud-init, keys, signed URLs or raw personal screenshots belong in this repository.

## 3. Create a private repository

On GitHub, select the plus menu, then New repository. Use your personal account as Owner. Enter azure-sydney-victoria-branch-lab as the repository name. Suggested description: Two-region Azure administration lab covering private networking, scoped RBAC, governance, storage, file recovery and Sydney P2S VPN.

Choose Private for the first review. Turn Add README on to create the initial branch, then select Create repository. Leave the license choice for a deliberate owner decision; this prepared documentation does not assign a license for you.

Source: [GitHub repository quickstart](https://docs.github.com/en/repositories/creating-and-managing-repositories/quickstart-for-repositories).

## 4. Upload on a review branch

In the new repository, choose Add file, then Upload files. Drag the contents of the extracted repository folder into the upload area, including docs and .gitignore. The prepared README replaces the starter README. Check the preview paths: README.md should be at the root and diagrams/screenshots should remain under docs.

Enter the commit message Add completed Azure branch lab documentation. Choose the option to create a new branch and name it add-lab-docs, then select Propose changes. Browser uploads accept up to 100 files per batch and 25 MiB per file. This prepared tree is below those limits.

Source: [GitHub browser uploads](https://docs.github.com/en/repositories/working-with-files/managing-files/adding-a-file-to-a-repository).

## 5. Review and merge

Use Compare & pull request if it appears, or Pull requests, New pull request. Set base to main and compare to add-lab-docs. Title: Document completed Sydney and Victoria Azure lab. Describe the completed modules and evidence, then create the pull request.

Open Files changed and review the actual contents. Check the README, initial diagram, extension diagram, report PDF, all linked result pages and ten screenshots. Confirm that no account IDs, email addresses, keys, tokens, raw personal captures or unsuccessful troubleshooting history slipped into the selection. Check that Backup claims file recovery, Service Health claims saved configuration and receiver verification, and the VPN scope is Sydney.

When satisfied, use Merge pull request and Confirm merge if offered. The default branch should then show the completed README. If any private item was accidentally uploaded, keep the repository private and resolve that exposure before publication.

Source: [GitHub pull requests](https://docs.github.com/en/pull-requests/how-tos/create-pull-requests/creating-a-pull-request).

## 6. Choose visibility and add the real CV link

You may keep the repository private. If you want a public portfolio after your review, open Settings, General, scroll to Danger Zone and use Change repository visibility. Read the consequences and complete the owner confirmation. Public contents and history become accessible to other people.

Open the final repository page and copy its actual URL. Add that URL beside the personal-project title on your CV only after the repository exists and you have reviewed it. There is no need to redeploy Azure resources to publish the historical evidence.

Source: [GitHub repository visibility](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/managing-repository-settings/setting-repository-visibility).

## Common upload problems

| Observation | What to do |
|---|---|
| Only a ZIP appears on GitHub | Extract it locally and upload the prepared repository contents instead. |
| README is under a repository subfolder | Upload the contents at the repository root so the front page can show it. |
| Images are missing | Restore the supplied relative folder structure and exact filename capitalization. |
| .gitignore is missing | On Windows enable View, Show, Hidden items if needed; upload the prepared file. |
| Upload selection is too large | Use batches on the same review branch, keeping each below the current browser limits. |
| No Compare & pull request banner | Open Pull requests, New pull request and select the two branches manually. |

Later edits can use a new branch and pull request. Keep future app/container projects in their own repositories. The project result reports are the evidence record; the private guides remain your historical operating reference.
