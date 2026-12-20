# Overview

GetHub Desktop specific info

# GitHub Desktop 

## Failure to Push Commit to GitHub

### Google AI

When GitHub Desktop fails to push, read the exact error message in the pop-up dialog first, as most failures come down to an out-of-date branch, an expired login, a private email restriction, or a file size limit.
Here is how to fix the most common causes:

1. Remote Changes Are Blocking Your Push ("Fetch" / Rejected)

If someone else pushed to the branch—or you edited a file directly on GitHub—your local branch is behind.
* Pull first. Click Fetch origin at the top of GitHub Desktop, then click Pull origin to bring down the remote changes.
* Resolve conflicts. If GitHub Desktop warns you about merge conflicts, open the affected files in your editor, choose which changes to keep, save, and commit the merge before clicking Push origin again.

2. "Authentication Failed" or Permission Errors

Your session token may have expired, or you may be signed into the wrong account.
* Re-authenticate your account. Go to File > Options (Windows) or GitHub Desktop > Settings (Mac), open the Accounts tab, sign out, and sign back in through your browser.
* Check repository permissions. Confirm that the account signed into GitHub Desktop has write access to that specific repository.
* Verify the remote URL. Go to Repository > Repository Settings > Remote and make sure the URL uses https://github.com/username/repo.git (without www. or http://).

3. Private Email Address Error

If you enabled GitHub's email privacy feature, GitHub blocks pushes containing your personal email address in the commit metadata.
* Switch to your GitHub noreply email. In GitHub Desktop, open Options/Settings > Git, select the @users.noreply.github.com address from the dropdown, and save.
* Redo the blocked commit. Click Undo at the bottom-left of GitHub Desktop to unstage your last commit without losing your file changes, then commit and push again using the updated email.

4. Files Over 100 MB or Network Timeouts

GitHub rejects standard pushes containing single files larger than 100 MB, and large commits can time out.
* Remove large files from the commit. If you accidentally committed a large video, archive, or build folder, click Undo on the commit, add the file or folder to your .gitignore, and recommit (or set up Git LFS if you actually need to track large files).
* Test via the terminal. Go to Repository > Open in Command Prompt / Terminal and run git push. Sometimes the terminal outputs a clearer error message or bypasses a temporary UI glitch in Desktop