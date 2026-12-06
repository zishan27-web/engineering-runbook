# Git Production Runbook

## 0. Team Conventions (Fill in Week 1)
- **Branching model:** [GitHub Flow / Trunk-Based / GitFlow]
- **Branch naming:** [e.g., `feat/ticket-id-short-desc`, `fix/...`]
- **PR merge strategy:** [Squash & Merge / Rebase / Merge Commit]
- **Protected branches:** [`main`, `staging`]

---

## 1. Core Mental Models
- A snapshot is the current condition of a folder or it is a state of thing at a point in time
- In git the history is a Directed Acyclic Graph of snapshots 
- In git each snapshot refers to a set of parents 
- A tree can have multiple tree in it
- A file is called a blob
- A folder is called a tree
- All the snapshots points to the previous snapshot and wach of this snapshots in the data structure is immutable so we cant actually change a commit we can only append new snapshots but there are some step by which we can do undo a commit without interfering with the immutable data structure
- Snapshot is the top level tree that we want to look up into
- Commit means node in the history grap
- History is made up by multiple commits 

```
 type blob = array<string>
  type tree = map<string, tree* / blob*>

type commit = struct{
    snapshot tree*  // These are not contained inside commit instead they are pointed to by commit 
    parents array<commit*>
    author string
    message string
}
-- type object = blob / tree / commit

```

- Git stores your data in object store where th data is content addressed by it SHA-1 Hash
- objects = map<string, object> where string is the SHA-1 hash
- to store an object psedo code
```
def store(obj)
    id = SHA1(obj)
    object[id] = obj

def load(id)
    return object[id]
```
- Every thing in Git including the tree, coommit, blob, all can be aidentified by their SHA-1 hash and this Hash is the hash calculated over all the content of the tree or blob or commit and this will also include the metadata 
- For naming Git introduces: references = map<string, string> whihc maps human readable names with SHA-1 hash
- References are mutable
- Git has a special named reference called HEAD which can be think of as refering at the thing we are currently looking at
- A git repo is just a set of Objects and References
- Git is a free and open sources Version Control tool and GitHub is a SaaS that lets you host your git repo and collaborate with others
- Git has an staging area that describes git what do we want to include in the next commit that we create
- A **branch** is just a movable pointer to a commit hash. Deleting a branch doesn't immediately delete the commits.
- **HEAD** is a pointer to your current branch (or directly to a commit if in "detached HEAD" state).
- If work was **committed**, Git keeps it for ~30 days even after a hard reset. `git reflog` can almost always recover it.
- If commit is made then whichever branch you are on that brranch will be updated
- Commits are immuatable branches are mutable since they are references.
- if a node or commut is not rechable from a from any reference then git will automatically garbage collect it

---


## 2. Top 10 Startup Scenarios

### 1. Start a new feature cleanly
- **Commands:**
  ```bash
  git switch main
  git pull origin main
  git switch -c feat/short-description

### 2. When to use branches - The workflow may be 
- Lets say we ahve a code base and we keep the main core code in the main branch of the github abd we want to add soem feature then we can create some feature branches and make changes inn those feature branches and then merge them back into main
- Another workflow can be as, lets say we are maintaining a website and we have the prodution version of code or the live version of the code in the which can be on main brannch and we can have a staging branch which have the staging version whihc is used for testing or something we might also have a bunch of feature branches and bug fix branches for other stuff thats in development and may be we merge those things into the staging first, test them out and stging looks like its in god shape we might merge that into main 