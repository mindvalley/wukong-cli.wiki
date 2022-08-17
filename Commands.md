# pipeline

## init 

**NAME**

wukong init - Prepare the CLI before using it. 

**SYNOPSIS**

wukong init

**DESCRIPTION**

Start the initialization process. This step will ask user to authenticate with a new credentials or keep their current credentials (if any). It also will ask user to select a default application to work with.

## login

**NAME**

wukong login - Login the CLI with Okta credentials. 

**SYNOPSYS**

wukong login

**DESCRIPTION**

Command to force re-login to Okta. Normally the `wukong init` already includes the login process, however there are certain cases that user will need to re-login, or using a different credentials. 

## list

**NAME**

wukong pipeline list -  List the current available pipelines of an application. 

**SYNOPSIS**

wukong pipeline list

**DESCRIPTION**

List the current pipelines of the application. 

## describe

**NAME**

wukong pipeline describe - Show the details of a pipeline. 

**SYNOPSIS**

wukong pipeline describe NAME 

**DESCRIPTION**

Show the details of a pipeline. If a pipeline is a multi-branch, show the current status of the branch/PRs.

## ci-status 

**NAME**

wukong pipeline ci-status -  Show the build status and (possible) errors on branch ci pipeline. 

**SYNOPSIS**

wukong pipeline ci-status

**DESCRIPTION**

Show the ci status (status of the latest build) of your current branch’s PR.This command requires your current path is inside a supported Mindvalley application. IT WILL NOT WORK otherwise. Branches (other than master/main/staging) that do not have an open PR will return an error stating that there are no builds associated with the branch. 