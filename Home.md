Welcome to the superawesomeproject wiki!

Yeah this is a wiki! It's the first one so it's kinda lonely 

# Github Actions for versioning using semver

This repo uses Github actions to run [GitVersion](https://gitversion.net/docs/) to automate the versioning/tagging/releasing of our source code in Github. GitVersion is useful when we want to attach a semver versioning system (Major.Minor.Patch, e.g. 1.1.0) to our code. The mode of GitVersion we decided to use was Mainline (I think).

## File Setup
This repo was originally a react-native project I made so disregard almost every file you see. The important files are GitVersion.yml, .github/workflows/

## Merges from feature branches should produce a minor version

If you have not cloned the repository yet: 
* Start by cloning the repository using `git clone https://github.com/department-of-veterans-affairs/bip-tooling-version-poc.git`
If you have already cloned the repository before:
* Switch your branch to "master" by typing `git checkout master`

To use a feature branch and see the resulting version, follow this procedure:
1. Create and switch to a feature branch by typing `git checkout -b feature/[insert_branch_name_here]`, so a desired branch named "foo" would need the command `git checkout -b feature/foo`. 
    * **Branches must follow this convention of "feature/..."**
    * If a feature branch already exists, you can simply type `git checkout feature/[branch_name]`
2. Make any edit in the **bip-tooling** repository. 
3. Add these changes with `git add .` then commit them with `git commit -m "commit 1 to feature foo"`. In this case, you would see in the terminal output of this command "commit 1 to feature foo +semver: minor".
4. Push these changes to the repo with `git push --set-upstream origin feature/[branch_name]`. If the branch already exists in the repo (i.e. you did not create a branch at the beginning of this process) you can simply use `git push`
5. In GitHub, if you go to the [BIP Tooling Version Repo](https://github.com/department-of-veterans-affairs/bip-tooling-version-poc) then click the "Actions" tab you should see an action running/ just completed. This is a test action to ensure the version is being calculated. You can see the output by clicking on the most recently completed workflow (it should match your commit message but with "+semver: minor" appended). Then click on "Calculate Version" which is under "Jobs" on the left hand side. There, it will say "Run echo: " then the version of your build.
6. Create a pull request in GitHub, resolve any conflicts, then merge with the master branch. If you return to the "Actions" tab, you will see a new workflow running that calculates the version then uses that version to create a release. The calculated version will verify an increment has been made on the minor section (major.minor.patch) of the previous release's version. 

## Merges from a hotfix branch should produce a patch version

If you have not cloned the repository yet: 
* Start by cloning the repository using `git clone https://github.com/department-of-veterans-affairs/bip-tooling-version-poc.git`
If you have already cloned the repository before:
* Switch your branch to "master" by typing `git checkout master`

To use a hotfix branch and see the resulting version, follow this procedure:
1. Create and switch to a hotfix branch by typing `git checkout -b hotfix/[insert_branch_name_here]`, so a desired branch named "hoo" would need the command `git checkout -b hotfix/hoo`. 
    * **Branches must follow this convention of "hotfix/..."**
    * If a hotfix branch already exists, you can simply type `git checkout hotfix/[branch_name]`
2. Make any edit in the **bip-tooling** repository. 
3. Add these changes with `git add .` then commit them with `git commit -m "commit 1 to hotfix hoo"`. In this case, you would see in the terminal output of this command "commit 1 to hotfix hoo +semver: patch".
4. Push these changes to the repo with `git push --set-upstream origin hotifx/[branch_name]`. If the branch already exists in the repo (i.e. you did not create a branch at the beginning of this process) you can simply use `git push`
5. In GitHub, if you go to the [BIP Tooling Version Repo](https://github.com/department-of-veterans-affairs/bip-tooling-version-poc) then click the "Actions" tab you should see an action running/ just completed. This is a test action to ensure the version is being calculated. You can see the output by clicking on the most recently completed workflow (it should match your commit message but with "+semver: patch" appended). Then click on "Calculate Version" which is under "Jobs" on the left hand side. There, it will say "Run echo: " then the version of your build.
6. Create a pull request in GitHub, resolve any conflicts, then merge with the master branch. If you return to the "Actions" tab, you will see a new workflow running that calculates the version then uses that version to create a release. The calculated version will verify an increment has been made on the patch section (major.minor.patch) of the previous release's version. 
