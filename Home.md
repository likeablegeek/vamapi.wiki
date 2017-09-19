VAMAPI provides a RESTful API to access and work with a virtual airline built on Virtual
Airlines Manager, or VAM (http://virtualairlinesmanager.net/).

The API provides a range of capabilities:

- Access data about an airline's fleet, hubs, ranks and routes
- Access data about a pilot -- including completed and booked flights
- Access NOTAMs
- Access data about completed flights
- Book and cancel flights for a pilot
- Provide filing of manual PIREPs

VAMAPI also is used as the backend for VAMWP (URL) -- a Wordpress plugin for building a
front-end VAM web site entirely in Wordpress. 

VAMAPI is built on the PHP Lumen framework -- a lightweight Laravel-based framework for creating microservice APIs. The current version of VAMAPI is based on Lumen 5.5. See the readme file.

The initial release of VAMAPI -- version 0.1-2.6.2 -- is a pre-alpha version designed for use with VAM 2.6.2. There is no explicit documentation available yet -- this will come. If you want to try the API, install it following the instructions (currently in the readme file) and look at routes/web.php to understand the various API calls available and just experiment. With the exception of a couple of API calls (for booking and cancelling flights and filing a PIREP, all API calls read data but do not alter the VAM database so are non-destructive).