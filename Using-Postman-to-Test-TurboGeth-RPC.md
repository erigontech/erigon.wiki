## Introduction

In this article, we provide instructions for using [the PostMan](https://www.postman.com/) to test TurboGeth's RPC interfaces. We begin with a short set of instructions for how to get started, then we explain a few thoughts on why we wanted to use Postman, and finally we list a few other things we can do with the Postman collection file.

## Getting Started

We assume you have the latest version of Postman downloaded and installed on your computer. You may have to create a user account on their website in order to download the software. You do not need to create or join a team.

### Import Testing Collection

Once you have Postman installed and running click on the 'Import' button at the top left of the screen. This will open the Import dialog. From the `File` tab, click on the `Upload Files` button in the middle of the screen.

Navigate to the folder `./cmd/rpcdaemon/testdata` and select the file `RPC_Testing.json`. Confirm the import and you should have a testing collection ready for your use.

### Create Global and Environment Variables



### Running Tests

## Rationale for Using Postman

## Other Possible Uses for the Postman Collection

- Generate help documentation
- Verify RPC interfaces
- Use in CI (continuous integration) pipeline