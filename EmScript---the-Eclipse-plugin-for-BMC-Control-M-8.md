![GeoAgents & GeoServer](https://lh5.ggpht.com/XqNaqX8BSqsDUe3HmnOzp0RUxJoKhxuOI_x5ULMMfgBtHH9sCVqWSTaS8VeWeEen02k=h310)

GeoServer and GeoAgent is a software to monitor current location of company mobiles and tablets. The intention of the project was to bring the new feature to a scheduling software - a geoscheduling, but 
of course you can find out also other use cases for the tools.

The GeoServer (for Linux/UNIX and Windows, written in Java) can start processes (including the tasks in the scheduling software like BMC Control-M) on a basis of the current position of the GeoAgent(s) (the mobile part for Android, written in C++ and Java).

It's first beta of the GeoServer 1.0. Please test it with the GeoAgents, send me any issues and proposals, but please be lenient. Thank you.

The GeoServer 1.0 Beta1 for Windows and Linux/UNIX is available from the [GitHub](https://github.com/thomeo/geoserver/releases).

The GeoAgent 1.0 Beta1 for Android is available from the [Google Play](https://play.google.com/store/apps/details?id=org.qtproject.geoagent).

TODO:
- Testing with multiple GeoAgents (the concurrency has not been much tested, the emulators are slow and I don't have more devices yet)
- Better security (encrypted passwords, integration with external user databases)
- Support for non-encrypted connections (only SSL mode is supported now, but SSL could not be necessary, e.g. if you use VPN connections between the server and agents).


