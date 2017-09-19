Authentication in VAMAPI uses two components:

1. A unique authentication token specified in the `AUTH_TOKEN` configuration value; this
can be any unique string of character although a long, random string is advised. This
authentication token must be passed to the API on every HTTP GET request using the
`Api-Token` HTTP header.

2. VAMAPI restricts access to the clients coming from a specified list of IP addresses
defined as a comma-delimited list of IP addresses in the `AUTH_IP` configuration value.

The concept behind the VAMAPI architecture is that it would not be used as an API for
end-user applications -- but rather for access by other applications running as part of
a virtual airline toolset. As such, a single shared key and small list of IP addresses
provides a simple, functional and secure access-control methodology.

In principle, a more complex authentication and access control mechanism could be
implemented as well as -- in theory -- authentication of individual users against the
VAM user database. This is not currently on the VAMAPI roadmap -- but could be
contributed.

To extend the authentication and authorisation mechanism, look at the
`AuthServiceProvider.php` file in the VAMAPI source code.