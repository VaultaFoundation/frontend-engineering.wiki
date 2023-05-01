# Team Norms

## Issues
### Issue Title
* Short description of the problem

### Issue Template
* Description, reproduction steps, expected behavior, actual behavior (screenshots video)

## Branch Naming
* <your initials>/GH-<issue number>-<a few words mirroring the issue title>

## Ownership
* You own the issue. Keep at it until its done. Don't jump around to other stories while you are working on something. You are responsible for any breakages your changes may cause when it is deployed. 

## Common Branch
* master/main unless otherwise specified

##Squash Merge
* On every PR approval
* No need to do it locally
* Should not need to rebase

## PRs

### PR name
* GH-<issue number>|<issue title>|<who worked on it if more than 1>

### PR review and approval
*At least one person who is not listed in the PR name (didn't work on it directly)

### PR template
*Short description, testing steps

### PR reviews
* You are responsible for thoroughly checking the code and functionality. No rubber stamping

## Releases

### Cutting a release
*Tag upstream, remote machine should ```git fetch```, ```git merge <tag>```, then build the artifact from there

### Release notes
* Write up large changes folled by ``` git log --one-line```

### Deprecation notes
*Write up, not automated, provide alternatives

### Release Ownership
*Write the release notes in a professional manner. 

