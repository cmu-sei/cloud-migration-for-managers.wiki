# Migrate git code repository to Azure - 12 minutes

## Pull existing repository
1. Launch the WSL Ubuntu command line application
1. Clone the existing code repository to your local machine
    ``` bash
    git clone pi@192.168.1.3:/home/pi/cloud-migration-for-managers.git

    # If prompted, answer yes to the ECDSA host authenticity question
    # When prompted for password, type IShouldBeInTheCloud
    ```
1. Verify that the code was cloned successfully
    ``` bash
    cd cloud-migration-for-managers
    ll
    ```
    If the repo was cloned successfully, you should see a directory listing
    containing punny-api, punny-db, and punny-ui directories as well as a few
    others

1. Disconnect from the git server running on the pi
    ``` bash
    git remote remove origin
    ```

## Create a new project
1. Navigate to
   [azure.microsoft.com/en-us/services/devops/repos/](https://azure.microsoft.com/en-us/services/devops/repos/)
1. Click the [Start Free >] Button
1. Sign in with your supplied Azure credentials
1. Fill out the *Get started with Azure DevOps* form
    - *Project name*: **cloud-migration-for-managers**
    - *Visibility*: **Private**

    ![DevOps form](./images/devops-form.png)

1. Click the [+ Create project] button

## Create a personal access token
1. Click on your identity icon in the upper right hand corner of the screen and
   click the *Azure DevOps profile* link

    ![identity icon](./images/identity-icon-security.png)

1. Click the [Personal access tokens] link on the left hand side of the screen

    ![Personal access token](./images/personal-access-token-link.png)

1. Click the [+ New Token] button

    ![New Token](./images/new-token.png)

1. Fill out the *Create a new personal access token* form
    - *Name*: **scss-demo**
    - *Scopes*: **Full access**
    - Leave remaining values as default

    ![Create Token](./images/create-token.png)

1. Click the [Create] button at the bottom of the screen

1. Click the copy icon to copy the token to your clipboard

    ![Copy Token](./images/copy-token.png)

1. Paste the *token* into notepad for later use

## Push the code to the new project
1. Click the [Azure DevOps] link in the upper left hand corner

    ![Azure DevOps](./images/azure-devops.png)

1. Click the [cloud-migration-for-managers] project to open it

    ![Project Link](./images/project-link.png)

1. Click the [Repos] link on the left hand side of the screen

    ![Repos Link](./images/repos.png)

1. Copy the copy icon code from [or push an existing repository from command
   line] section to copy code snippet to your clipboard

    ![Push existing code](./images/push-existing.png)

1. Paste the code into your Ubuntu shell
1. When prompted for a password, supply the temporary token created in the
   previous section.
   - When you paste the password, it will not appear on the screen. Ubuntu hides
       passwords from prying eyes..
1. Click the [Files] Icon under [Repos] on the left hand side of the screen and
   take a few minutes to peruse the code base

    ![Files link](./images/files.png)

1. Take a few minutes to explore Azure DevOps

Congratulate yourself! You have successfully migrated a git repository to the
cloud

 [[<- Back|Phase 1]]
