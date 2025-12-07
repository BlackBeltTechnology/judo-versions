# Development version and branch handling

## Table of Contents
- [Branches](#branches)
- [Version numbers](#version-numbers)
- [How to develop](#how-to-develop)

## Branches

Versioning policy of JUDO NG modules are based on GitFlow: https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow.

Branches:

* **develop**: development branch contains latest development sources of the last active version
* **feature/JNG-NUMBER_short_summary**: feature branches are based on **develop** and contains sources of new features that will be included in last active version
* **(release/)1_0_beta1**: release branches of 1.0-beta1 (release/ prefix is still reserved for CI)
* **bugfix/JNG-NUMBER_short_summary**, **support/JNG-NUMBER_short_summary**: bugfix and support branches are based on release branches and must be applied to release and development branches of newer versions too
* **master**: contains latest released sources of the last active version

![branches](branches.png)

```mermaid
gitGraph
    commit id: "init" tag: "master"
    branch develop
    checkout develop
    commit id: "d1"
    branch feature/JNG-2
    checkout feature/JNG-2
    commit id: "f2-1"
    commit id: "f2-2"
    checkout develop
    merge feature/JNG-2 id: "merge-f2"
    branch feature/JNG-1
    checkout feature/JNG-1
    commit id: "f1-1"
    commit id: "f1-2"
    commit id: "f1-3"
    checkout develop
    merge feature/JNG-1 id: "merge-f1"
    branch feature/JNG-3
    checkout feature/JNG-3
    commit id: "f3-1"
    commit id: "f3-2"
    checkout develop
    merge feature/JNG-3 id: "merge-f3"
    branch release/1.0-beta1
    checkout release/1.0-beta1
    commit id: "r1-1"
    branch bugfix/JNG-4
    checkout bugfix/JNG-4
    commit id: "bf-1"
    commit id: "bf-2"
    checkout release/1.0-beta1
    merge bugfix/JNG-4 id: "merge-bf"
    checkout develop
    merge release/1.0-beta1 id: "merge-r1"
    branch release/1.0-beta2
    checkout release/1.0-beta2
    branch support/JNG-5
    checkout support/JNG-5
    commit id: "sup-1"
    commit id: "sup-2"
    checkout release/1.0-beta2
    merge support/JNG-5 id: "merge-sup"
    checkout master
    merge release/1.0-beta2 id: "release-1.0" tag: "v1.0"
    branch hotfix/JNG-6
    checkout hotfix/JNG-6
    commit id: "hf-1"
    checkout master
    merge hotfix/JNG-6 id: "merge-hf" tag: "v1.0.1"
    checkout develop
    merge master id: "sync-hf"
    branch release/1.1-beta1
    checkout release/1.1-beta1
    commit id: "r2-1"
    commit id: "r2-2"
    commit id: "r2-3"
    checkout master
    merge release/1.1-beta1 id: "release-1.1" tag: "v1.1"
```

## Version numbers

Version numbers are increased using semantic versioning:

* do not change version numbers on starting feature/ branches
* 2nd number in version of **develop** branch is increased when a release branch started
* do not change version numbers on bugfix/ branches - that are applied on release branches during testing before releasing it (merging to master)
* 3rd number in version of support/ branches is increased when started - it is used to support a previous release including new (minor) changes; support/ branches are merged back to release branch when update is released (without merging changes to master)
* 4th number in version of hotfix/ branches is increased when started (that are applied on both release and master branches)

### GitHub action flows

#### build.yml

![build](build.png)

```mermaid
flowchart TD
    A["`**when**
    push on **develop** branch
    or
    pull request on **develop**, **master**, **increment/***, **release/*** branch`"]
    
    A --> B{Commit or Pull request's base branch?}
    B -->|master, release/*| C["`set **version**
    from project **pom.xml** (version without '-SNAPSHOT')`"]
    B -->|develop, increment/*| D["`set version **major.minor.qualifier.date_commitId_branchName**
    from project **pom.xml** (version without '-SNAPSHOT')`"]
    
    C --> E[build and deploy to nexus]
    D --> E
    
    E --> F["`create git tag **v<version>**`"]
    
    F --> G{Pull request or commit base branch?}
    G -->|increment/*, release/*| H["`create tag **merge-pr/<version>**`"]
    H --> I["`**trigger merge-pr-tagged.yml**`"]
    
    G -->|develop| J[build change log]
    J --> K["`create **github release** (prerelease) with change log`"]
    
    G -->|other| L[end]
    I --> L
    K --> L
```

#### merge-pr-tagged.yml

![merge-pr-tagged](merge-pr-tagged.png)

```mermaid
flowchart TD
    A["`**when**
    push on **merge-pr/*** tag`"]
    
    A --> B["`get <version> from tag name`"]
    
    B --> C{"`check <version> format`"}
    C -->|major.minor.qualifier| D[merge pull request to master]
    D --> E["`**trigger create-release-on-master.yml**`"]
    
    C -->|other| F[squash pull request to develop]
    F --> G["`**trigger build.yml**`"]
    
    E --> H["`delete tag **merge-pr/<version>**`"]
    G --> H
    
    H --> I[end]
```

#### create-release-on-master.yml

![create-release-on-master](create-release-on-master.png)

```mermaid
flowchart TD
    A["`**when**
    push on **master** branch`"]
    
    A --> B["`get <version> from tag name`"]
    
    B --> C[build change log]
    
    C --> D["`create **github release** (last) with change log`"]
    
    D --> E[end]
```

#### release.yml

![release](release.png)

```mermaid
flowchart TD
    A["`**when**
    manually triggered with **given version**
    which is **'auto'** or any other in **major.minor.qualifier** form`"]
    
    A --> B{"`given version is`"}
    B -->|'auto'| C["`set **release version**
    from project **pom.xml** (version without '-SNAPSHOT')`"]
    B -->|other| D["`set **release version** to given **version**`"]
    
    C --> E["`set **next version** to **release version**'s qualifier + 1`"]
    D --> E
    
    E --> F["`create pull request on **master** with **release version**`"]
    F --> G["`**trigger build.yml**`"]
    
    E --> H["`create pull request on **develop** with **next version**`"]
    H --> I["`**trigger build.yml**`"]
    
    G --> J[end]
    I --> J
```

## How to develop

For issue tracking we are using [JIRA](https://blackbelt.atlassian.net/jira/dashboards). Golden rule:

> **IMPORTANT:** *There is no commit without ticket number*

So for pull request or commit `JNG-xxx` have to be presented in the commit.
