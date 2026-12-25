# Overview

Info on the underlying mechanics of how Git and GitHub work

---

# Git and GitHub Mechanics

## Renaming/Moving Files & Folders

### Google AI Mode Response

Question: With Git and GitHub, when you rename or move folders, does it duplicate the prior data or simply establish a new pointer or link to it within the repository? I ask because it always indicates it deletes the original as one operation, along with showing the moved or renamed file or folder as being a new entry?

Git and GitHub do not duplicate your file data when you rename or move files and folders; instead, Git creates a new pointer to the exact same existing data object.

Why Git Shows a "Delete" and a "New File"

Git does not natively track file renames, moves, or folders at all—it only tracks content snapshots.
• Content-addressable storage: Git stores the contents of every file as a compressed "blob" (binary large object) identified by a unique SHA-1 hash calculated from its contents.
• Directory trees: Separate "tree" objects act like folders by mapping filenames and paths to those blob hashes.
• What happens on a move/rename: When you move a file without changing its contents, Git updates the tree object by removing the old path entry and adding a new path entry pointing to the exact same blob hash. Because the old path disappeared from the tree and a new path appeared, GitHub's diff interface initially displays this as deleting the old path and adding a new one.

How Git Detects Renames Later

Because Git doesn't record a "rename" action when you commit, it reconstructs renames dynamically whenever you view history or diffs:
• Similarity index: When you run git log --follow or view a commit on GitHub, Git compares deleted paths against newly added paths in the same commit.
• Matching hashes: If the blob hashes are identical (a pure move or rename with zero edits), Git flags it as a 100% rename (R100) instead of a deletion and addition, preserving your file history across the move without taking up extra repository storage.
