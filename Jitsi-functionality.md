# Presentation

The jitsi functionality allow people to create a new type of resource in OAE : meetings. A meeting is an object representing a room in which people can connect and make a videoconference. To do so, it uses a Jitsi server. You can find more information on Jitsi [here](https://jitsi.org/).

# Widgets

To integrate this functionality in OAE, 5 widgets were developed, on the folder [oae-jitsi-widgets](https://github.com/Orodan/3akai-ux/tree/jitsi/node_modules/oae-jitsi-widgets).
* [aboutmeeting-jitsi](https://github.com/Orodan/3akai-ux/tree/jitsi/node_modules/oae-jitsi-widgets/aboutmeeting-jitsi). Allow the access to the meeting's metadata.
* [createmeeting](https://github.com/Orodan/3akai-ux/tree/jitsi/node_modules/oae-jitsi-widgets/createmeeting). Allow the creation of a meeting.
* [editmeeting-jitsi](https://github.com/Orodan/3akai-ux/tree/jitsi/node_modules/oae-jitsi-widgets/editmeeting-jitsi). Allow the management of meeting's metadata and access.
* [meeting-jitsi](https://github.com/Orodan/3akai-ux/tree/jitsi/node_modules/oae-jitsi-widgets/meeting-jitsi). Allow the display of a meeting.
* [meetings-jitsi-library](https://github.com/Orodan/3akai-ux/tree/jitsi/node_modules/oae-jitsi-widgets/meetings-jitsi-library). Allow the meetings library.

All of these widgets respect the structure defined [here](https://github.com/oaeproject/3akai-ux/wiki/Widget-Development-%5BWIP%5D).

# Nginx configuration

You have to launch your OAE instance in https mode due to a restriction in web navigators like Google chrome to access the camera and microphone of the client. You can do it in the [nginx.conf](https://github.com/Orodan/3akai-ux/blob/jitsi/nginx/nginx.conf) file. (The nginx.conf file is not configured by default for this because this file has to be the more generic possible).

To launch an OAE instance in https, follow these instructions :
* Make sure you build your nginx server with ssl active.
* Look for the server configuration (for global admin) on line 70. Replace 

   ```
    server {
           listen       80;
           server_name  <%= nginxConf.NGINX_HOSTNAME %>;
   ```
   by 

   ```
   server {
           listen                  <%= SERVER_ADDRESS %> 443 default_server ssl;
           ssl on;
           ssl_certificate         <%= SERVER_CERTIFICATE %>;
           ssl_certificate_key     <%= SERVER_KEY %>;
           server_name  _;
   ```
* Look for the server configuration (for tenant server) on line 271. Replace

   ```
   server {
           listen   80 default_server;
   ```
   by 
   ```
   server {
           listen      <%= TENANT_SERVER_ADDRESS %>:443;
           server_name <%= TENANT_SERVER_NAME %>;
   ```