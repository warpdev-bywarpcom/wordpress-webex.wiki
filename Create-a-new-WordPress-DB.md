1. **Log in to the MySQL root (administrative) account**. The MySQL is configured to use the auth_socket authentication plugin (which is the default), so you can use the MySQL administrative account using sudo:

```shell
sudo mysql
```

2. **Create a separate database that WordPress can control**. You can call this whatever you would like, but we will be using ``wordpress`` and ``wordpressuser`` in this guide to keep it simple:

```sql
CREATE USER 'wordpressuser'@'localhost' IDENTIFIED BY 'password';
GRANT ALL ON wordpress.* TO 'wordpressuser'@'localhost';
EXIT;
```

This quick guide was based on [How to Install WordPress with LEMP on Ubuntu 20.04](https://www.digitalocean.com/community/tutorials/how-to-install-wordpress-with-lemp-on-ubuntu-20-04) from DigitalOcean.

