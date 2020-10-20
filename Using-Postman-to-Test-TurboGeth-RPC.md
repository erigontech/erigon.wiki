# Introduction

In this article, we provide instructions for using [PostMan](https://www.postman.com/) to test TurboGeth's RPC interfaces. We begin with instructions for how to get started, we then explain a few thoughts on why we use Postman, and finally we list a few other things we can do with the collection file in the future.

# Getting Started

We assume you have Postman installed on your local computer and are logged in. You may have to create a user account on their website in order to download the software. You do not need to create or join a team.

## Import the RPC Testing Collection

Once you have Postman installed and running, click on the 'Import' button at the top left of the screen. This will open the Import dialog.

From the import dialog, click on the `File` tab and then the `Upload Files` button in the middle of the screen.

Navigate to the folder `$TURBOGETH/cmd/rpcdaemon/testdata` and select the file `RPC_Testing.json`. Confirm the import and you should be ready to go. If not, please let us know by creating an issue.

## Create Global and Environment Variables

Postman allows you to specify multiple levels of `variables.` One use for this feature might be to run the same test cases against different versions of the API you're testing. We will use this in the following. We will create two sets of `variables`: Global and Enviornment

### Globals

### Environments


### Running Tests

# Discussion

# Other Possible Uses for the Collection

- Test against other RPC endpoints (including other nodes types)
- Generate help documentation
- Verify RPC interfaces
- Use in CI (continuous integration) pipeline