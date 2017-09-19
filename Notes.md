Depending on the owner and permissions on your VAMAPI directory, you may experience errors
when accessing the API. A key requirement is that the storage subdirectory is writeable
by the web server user. In an Ubuntu or Debian environment running Apache, this is
typically the `www-data` user, for example. In this case, you would change the owner of the
directory to `www-data`:

    chown -R www-data storage

This is just an example and you will need to use the appropriate command for your
environment.