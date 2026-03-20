

## Feature Branching workflow

Click to navigate ...
<details>
<summary>   Terminal </summary>

<details>
<summary> ... ↳ bash (Mac) </summary>

  
💡tip: you can go to the terminal with following shortcuts: 
- IntelliJ: `Option` + `F12` 
- VS Code: `Ctrl` + `` ` `` 

#### Create and go to feature branch
```bash
git checkout -b feature_taskName
```
#### Add
```bash
git add .
```
#### Commit 
```bash
git commit -m "feature_taskName"
```
#### Push
```bash
git commit -m feature_taskName
```
#### Create pull request and connect pull request to task
Make sure you have Github Client installed (with homebrew) and configured. 
```bash
gh pr create
```  
...and navigate, or alternatively use ...
```bash
gh pr create --base main --head feature/your-branch --title "Your title" --body "Closes #123"
```

#### Review pull request 

```bash
gh pr view 123
```
you can also add `--web` to open in GitHub

#### Request changes to pull request

```bash
gh pr review 123 --request-changes -b "Needs more tests"
```

#### Approve pull request 

```bash
gh pr view 123 --approve
```

### and merge pull request with main

```bash
gh pr merge 123
```
Here you can add `--merge` `--squash` or `--rebase`  

#### Go to main branch
```bash
git checkout main
```


</details>
<details>

<summary> ... ↳ Windows</summary>


#### Create and go to feature branch
#### Add
#### Commit 
#### Push
#### Create pull request
#### Add pull request to task
#### Review and merge pull request with main
#### Go to main branch



</details>
</details>

<details>
<summary>IDE </summary>
<details>
<summary>... ↳ IntelliJ</summary>

<details>
<summary>... ... ↳ shortcuts</summary>

<details>
<summary>... ... ... ↳ Mac</summary>

#### Create and go to feature branch
`⌘` + `Shift` + `A` → type “New Branch”
you can also try a shortcut mapped to the Git widget navigation
#### Add
`⌘` + `Opt` + `A` (you can skip this)
#### Commit 
`⌘`+`K`
#### Push
`⌘`+`Opt`+`K`
#### Create pull request and add it to task
`⌘` + `Shift` + `A` → type “Create Pull Request”. Type "Closes #123" in the pull request description
#### Review and merge pull request with main
`⌘` + `Shift` + `A` → type “Pull Requests”. Continue through the GUI, you are on your own here. You might have to configure before doing this. 
#### Go to main branch
`⌘` + `Shift` + `A` → type “git branches”. Select `main`

</details>
<details>

<summary> ... ... ... ↳ Windows</summary>

#### Create and go to feature branch
`Ctrl` + `Shift` + `A` → type “New Branch”
you can also try a shortcut mapped to the Git widget navigation
#### Add
`Ctrl` + `Alt` + `A`  (you can skip this)
#### Commit 
`Ctr`+`K`
#### Push
`Ctr`+`Shift`+`K`
#### Create pull request and add it to task
`Ctrl` + `Shift` + `A` → type “Create Pull Request”. Type "Closes #123" in the pull request description
#### Review and merge pull request with main
`Ctrl` + `Shift` + `A` → type “Pull Requests”. Continue through the GUI, you are on your own here. You might have to configure before doing this. 
#### Go to main branch
`Ctrl` + `Shift` + `A` → type “git branches”. Select `main`

</details>
</details>
<details>
 <summary> ... ... ↳ GUI navigation </summary>

#### Create and go to feature branch
#### Add
#### Commit 
#### Push
#### Create pull request
#### Add pull request to task
#### Review and merge pull request with main
#### Go to main branch
</details>
</details>
</details>

## Cowboy workflow using stashing
<details>
<summary>   Terminal </summary>

First make sure your code runs without errors. 

Save a "draft" of your recent work, and remove it from your view so you see the last commit instead.
```bash
git stash
```
Fetch the most recently pushed commit.
```bash
git pull
```

If there is nothing in the cloud to pull, just run step (A) else move to step (B). In either case continue step (C)

(A) get your most recent "draft" back from the top of the stack
```bash
git stash apply
```

(B) else from IntelliJ navigate to...

-> Commit (in left panel)

-> Stash (up left corner)

-> select the top stash, the first in the list

-> Click apply (there should now be a notification in the left bottom corner)
    (and if there is a merge conflict, you have to navigate through that as well)

(C)
Make sure you are in the root directory.
Stage all changes to be included in the commit.
```bash
git add .
```
Then you initiate a new commit
```bash
git commit -m "Describe your changes"
```
Upload the commit to the shared Github Repository
```bash
git push
```

</details>




