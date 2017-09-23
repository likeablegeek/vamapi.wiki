VAMAPI is specifically designed to work two other external projects:

1. VAMWP: A Wordpress plugin which allows virtual airlines based on VAM to build their user-facing web site on top of Wordpress with all the content management and other extensibility options that platform offers. Using VAMWP, it will eventually be possible to only use the native VAM user interface for airline administration purposes. VAMWP is currently under development and depends on VAMAPI. VAMWP will be released as an open source project in due course.

2. DISCORDVA: A node.js application that allows a VAM-based virtual airline to be operated from the Discord social gaming platform through a Discord chat bot without. As with VAMWP, this ultimately means all airline operations for users and pilots is done via the chat bot and the native VAM user interface is only needed for airline administration purposes. DISCORD VA is currently under development and depends on VAMAPI. At this time, DISCORDVA is not an open source project.

To use VAMWP or DISCORDVA requires two steps:

1. Adding a table to your VAM MySQL database. The table create definition is available in `db/create_tables.mysql` and must be added to your database before using VAMAPI with VAMWP or DISCORDVA.

2. The VAMAPI_USER_MAP field in the VAMAPI `.env` file must be set to a value of `true`.