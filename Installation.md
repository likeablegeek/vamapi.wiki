# First steps

VAMAPI must be installed on the same server as your VAM installation. Typically you will
install it as a separate site -- for instance a separate virtual host in Apache or Nginx.
Configuring Apache or Nginx to work with VAMAPI is not covered here.

Prior to installing VAMAPI, you will need to install the Composer dependency manager
for PHP if you don't have it installed:

    https://getcomposer.org/

Lumen depends on Composer so VAMAPI does as well.

Once Composer is installed, you will need to install the Lumen installer using Composer
per the Lumen documentation here:

    https://lumen.laravel.com/docs/5.5

To install the Lumen installer, use this command:

    composer global require "laravel/lumen-installer"

Once this is done, make sure the Composer bin directory is in your PATH. In a Linux or
Unix environment this will typically be:

    ~/.composer/vendor/bin

Once this is done, you can install using the installation script provided in the VAMAPI
installation directory or manually install VAMAPI.

Finally, download the VAMAPI installer ZIP from URL and unzip this in a a directory. This
is the VAMAPI installer directory -- and not the final directory where your VAMAPI API
will be installed and run.

# Installing with the installation script

To install with the installation script, decided where you want to install VAMAPI. The
installation script will create a child directory in this location and install in that
child directory.

Assuming you want to install VAMAPI in a child directory called "myvamapi" in a new child
directory of the current directory, run this command:

    /path/to/vamapi/installer/directory/install.sh myvamapi

The installer will:

1. Use Composer to create a new myvamapi directory and install a Lumen project in that
directory with the Lumen dependencies required by VAMAPI

2. Copy the VAMAPI source files from the sources subdirectory in the VAMAPI installer
directory to the appropriate locations in the myvamapi directory

# Manual installation

To install manually, use the following steps:

1. In the location where you want to create the VAMAPI directory, create a Lumen project
for your installation. If you want to call this "myvamapi", use this command:

        lumen new myvamapi

2. Copy the VAMAPI source files from the VAMAPI installer directory to your myvamapi Lumen
project as follows:

    - Copy all files in source/controllers/ to myvamapi/app/Http/Controllers
    - Copy all files in source/middleware/ to myvamapi/app/Http/Middleware/
    - Copy all files in source/providers/ to myvamapi/app/Providers/
    - Copy all files in source/bootstrap/ to myvamapi/bootstrap/
    - Copy all files in source/routes/ to myvamapi/routes/
    - Copy source/.env.example to myvamapi/.env
    - Copy source/Composer.json to myvamapi/

    In all cases, replace existing files in the myvamapi Lumen project with the these files
from the source/ directory in the VAMAPI installer directory.

3. Update and install Lumen and its dependencies using Composer. First, change your
current directory to the vamapi directory then use this command:

        composer update --no-scripts