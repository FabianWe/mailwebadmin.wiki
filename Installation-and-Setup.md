# Install Locally
The following commands should get all dependencies and install the executables:

```sh
go get -v -d github.com/FabianWe/mailwebadmin/...
go install -v github.com/FabianWe/mailwebadmin/...
```

However, installation via docker is the preferred way.

# Setup
To setup properly you need a mysql database containing your mail information. I followed the [ISPmail guide for Debian Jessie](https://workaround.org/ispmail/jessie) (I'm planning to write a docker image for this). But there is one big difference: Currently only SHA-512 is supported instead of SHA-256. But this should be easy to fix, contact me if you need that or write the code yourself and open a pull request.

The database with the given information must exist before you start the program, you can easily create the required database with docker yourself, I'll post the docker-compose file later. For now you can:

 1. Simply use your own already existing database
 2. Create a directory `docker-entrypoint-initdb.d` and in it a file `mail.sql`, I've uploaded this file in the repository: [docker-entrypoint-initdb.d/mail.sql](https://github.com/FabianWe/mailwebadmin/blob/master/docker-entrypoint-initdb.d/mail.sql).

This file will create the database and the tables required for storing the mail information.

## Config File
You have to create a directory containing all configuration stuff. By default the program will use the directory `config` in the current directory. However you can specify a different path for that.

The config file is a simple collection of name value pairs. The following options are allowed on the global level:
| Variable Name  | Explanation                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 | Example                              | Default            |
|----------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------|--------------------|
| port           | The port to run on                                                                                                                                                                                                                                                                                                                                                                                                                                                                          | port = 8080                          | 80                 |
| maildir        | The directory containing the mails. It must contain the placeholders %d that gets replaced by the domain and %n that gets replaced by the user name. If no username is given (i.e. we want the directory for a whole domain) %n gets replaced by the empty string, so this must return a valid path. I've never tested it with anything different than the default which stores mails in the format /var/vmail/DOMAIN/USER. Only important if you wish to delete directories automatically. | maildir = "/var/vmail/%d/%n"         | "/var/vmail/%d/%n" |
| delete         | If set to true after deleting an account the directory containing the user or domain gets deleted. The directory is constructed from maildir by replacing the appropriate parts. There is also an option to create backups first.                                                                                                                                                                                                                                                           | delete = true                        | false              |
| backup         | If set to a string that is not the empty string before deleting a directory a backup will be created. backup must then be the directory to contain those backups (as a zip file). If delete is set to false no backups will be created, so setting this to a path if delete is false does not make sense. If delete is true and this string is empty no backups will be created.                                                                                                            | delete = "/mail_backup/"             | ""                 |
| admin_user     | If set an admin user with this name is created on startup. In this case also admin_password must be set to a valid password (at least length 6).                                                                                                                                                                                                                                                                                                                                            | admin_user = "admin"                 | ""                 |
| admin_password | If set it is the password of the admin user specified by admin_user. If you set admin_user this must be set to a valid password (at least length 6).                                                                                                                                                                                                                                                                                                                                        | admin_password = "my-very-secure-pw" | ""                 |

Example:
```
port = 8080
admin_user = "admin"
admin_password = "my-very-secure-pw"
```
