To configure your VAMAPI installation, you need to edit the .env file in your VAMAPI
directory. The values you need to consider are:

- `APP_KEY`: Lumen requires a unique 32-character encryption key -- create one using any
method you prefer

- `AUTH_TOKEN`: VAMAPI uses a simple authentication scheme as outlined below; this requires
a unique key of any length -- create one using any method you prefer; it is recommended
this be at least 32 characters but preferably longer

- `AUTH_IP`: VAMAPI authentication can restrict access to a defined list of IP addresses
which are specified in this value as a comma-delimited list of IP addresses

- `VAMAPI_USER_MAP`: Set this value to `false` unless you plan to use VAMAPI with VAMWP or DISCORDVA (See [[Other Projects|Other-Projects]])

In addition, you should use the standard Lumen configuration fields to configure connection to your VAM MySQL database.