# Migrate database to Azure - 20 Minutes

## Create MariaDB
1. Navigate to the Azure portal at
   [portal.azure.com/](https://portal.azure.com/)
1. Authenticate with your supplied credentials
1. If you see a *Welcome to Microsoft Azure* dialog box, dismiss it
1. Choose [+ Create a Resource] in the upper left hand corner of the screen

    ![Create Resource](./images/create-resource.png)

1. Type **MariaDB** in the [Search the Marketplace] text box
1. Select [Azure Database for MaraiDB] from the drop down list

    ![Maria Search](./images/maria-search.png)

1. Click the [Create] button

    ![Create](./images/create-maria.png)

1. Azure requires a unique name for each Database. Choose any name you wish and
   use it for the rest of the workshop (your team name with spaces removed
   should work nicely)

1. Fill out the *Create Maria DB Server* form
    - *Resource group*: **scss-demo**
    - *Server name*: **{YOUR UNIQUE SQL NAME}**
    - *Admin username*: **scssuser1**
    - *Password*: **scsspassword!1**
    - *Location*: **(US) East US**
    - *Version*: **10.3**

    ![Maria Form](./images/maria-form.png)

1. Click [Review + create] button
1. Click [Create] button
1. Wait for the *Your deployment is underway* message to go away...

    ![Deployment Underway](./images/underway.png)

1. Click the [Go to resource] button

    ![Deployment Complete](./images/deploy-complete.png)


## Configure security to allow connection from local PI network
1. Click on the [Connection Security] link on the left hand side of the screen

    ![Connection Security](./images/connection-security.png)

1. Click the [+ Add client IP] button near the top of the screen

    ![Add Client IP](./images/add-client-ip.png)

1. Change *Enforce SSL connection* to **Disabled**

    ![Enforce SSL](./images/enforce-ssl.png)

1. Click the [Save] button near the top of the screen

    ![IP Save](./images/ip-save.png)


## Create database and transfer data
1. Obtain login information from the Azure portal
    - From the Azure portal, select the [All resources] link on the left hand
        side of the screen

        ![All Resources](./images/all-resources.png)

    - Click on the MariaDB Icon

        ![scss-demo-sql](./images/scss-demo-sql.png)

    - Notice the *Server Name* and *Server admin login name* values. You will
        need these for future exercises.

        ![Maria Creds](./images/maria-creds.png)

    - Create Environment Variables in the WSL shell for later use
        ```bash
        MARIA_SERVER={Server name}
        MARIA_USER={Server admin login name}
        ```
        * Pro Tip: You can click on the copy icon next to the server name and
            login name to copy them to your clipboard

            ![Copy Pro Tip](./images/copy-pro-tip.png)

1. Connect to the database and create resources
    ``` bash
    cd ~/cloud-migration-for-managers/punny-db/
    mysql -h $MARIA_SERVER -u $MARIA_USER --password='scsspassword!1'

    # Inside SQL Shell
    source ./cloud_setup.sql;
    exit
    ```
	<details><summary>Supplemental Details</summary>
	<p>

    The ./cloud_setup.sql file is running the following SQL commands to create
    the database, create the tables, and load the data.

    
    ``` sql
    CREATE DATABASE IF NOT EXISTS scss_punny_db;
    CREATE USER IF NOT EXISTS 'scss-user'@'%' IDENTIFIED BY 'scss-password';
    GRANT SELECT, INSERT, DELETE, UPDATE ON scss_punny_db.* TO 'scss-user'@'%';
    FLUSH PRIVILEGES;

    USE scss_punny_db;

    CREATE TABLE IF NOT EXISTS puns (
        pun_id INT AUTO_INCREMENT,
        pun TEXT NOT NULL,
        created TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
        lastupdated TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
        PRIMARY KEY(pun_id)
    );

    TRUNCATE TABLE puns;
    LOAD
    DATA LOCAL INFILE 'scripts/data.txt' INTO
    TABLE puns
    (pun);
    ```

    </p>
    </details>
Congratulate yourself! You have successfully migrated a database to the cloud.

[[<- Back|Phase 2]]
