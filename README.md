# Deployment

## Scenario

> You're a system admin preping a shared project workspace on a Linux server.
>
> There are **two** users & **one** group involved:
>
> Users:
>
> 1. Koda
> 2. Dako
>
> Group: devteam (both users are here)
>
> Project dir is `/srv/projectX`

## Answers

### Initial setup

1. Creating both users

    ```sh
    $ sudo useradd koda
    $ sudo useradd dako
    ```

    ![1.1](/img/q1/1-1.png)

2. Setting passwords for both

    ```sh
    $ sudo passwd koda
    $ sudo passwd dako
    ```

    ![1.2](/img/q1/1-2.png)

3. Creating devteam group and assign both users there

    ```sh
    $ sudo groupadd devteam
    $ sudo usermod -aG devteam koda
    $ sudo usermod -aG devteam dako
    ```

    ![1.3](/img/q1/1-3.png)

4. Creating shared project directory

    ```sh
    $ sudo mkdir /srv/projectX
    ```

    ![1.4](/img/q1/1-4.png)

### Changing project directory ownership

1. Modifying ownership

    ```sh
    $ sudo chown koda:devteam /srv/projectX
    ```

    ![2.1](/img/q2/2-1.png)

### Changing project directory permissions

1. Modifying directory permission

    ```sh
    $ sudo chmod 750 /srv/projectX
    ```

    ![3.1](/img/q3/3-1.png)

### User koda operations

1. Logging in manually as user **koda**

    ```sh
    $ su koda
    ```

    ![4.1](/img/q4/4-1.png)

2. Making /srv/projectX as working dir

    ```sh
    $ cd /srv/projectX
    ```

    ![4.2](/img/q4/4-2.png)

3. Creating multiple directory and files

    ```sh
    mkdir src data
    touch README.md src/app.sh data/input.txt
    ```

    ![4.3](/img/q4/4-3.png)

### Fixing app.sh permissions

1. Ensuring app.sh execute permission for both user and group, not others

    ```sh
    $ chmod ug+x,o-x src/app.sh
    ```

    ![5-1](/img/q5/5-1.png)

### Updating input.txt permissions

1. Setting up input.txt permissions so only user can read and write

    ```sh
    $ chmod 600 data/input.txt
    ```

    ![6-1](/img/q6/6-1.png)

### Allowing group collab

1. Ensuring group can read and write files in src

   ```sh
   $ chmod g+rwx src -R
   ```

   ![7-1](/img/q7/7-1.png)

### Group ownership for any files in projectX dir

1. Ensuring **koda** as user and **devteam** as group

    ```sh
    $ chown koda:devteam ./ -R
    ```

    ![8-1](/img/q8/8-1.png)

### Preventing accidental deletions on any file on projectX dir

1. Ensuring **other** to not have write permission

    ```sh
    $ chmod o-w ./ -R
    ```

    ![9-1](/img/q9/9-1.png)

### Making README.md read-only

1. Ensuring only **user** can only write

    ```sh
    $ chmod 744 README.md
    ```

    ![10-1](/img/q10/10-1.png)

### Handing-over project

1. Logging in as ADMIN

   ```sh
   $ su ADMIN
   ```

   ![11-1](/img/q11/11-1.png)

2. Setting up **dako** as **user** for anything inside projectX dir

    ```sh
    $ sudo chown dako ./ -R
    ```

    ![11-2](/img/q11/11-2.png)
