### **Attention:** We have migrated our documentation to our new platform, Ant Media Resources. Please follow <a href="https://antmedia.io/docs/guides/developer-sdk-and-api/rest-api-guide/Management-Panel-REST-APIs-for-dashboard-REST-services/?utm_source=github&utm_medium=wiki">this link</a> for the latest and up-to-date documentation.
Some REST commands which are not Application-specific, such as creating and deleting an app, creating a new user, etc, require an Authentication Filter by logging in to the Web Management Panel. This creates some limitations for people who don't want to use the web panel every time and want access to all of the REST commands. We have created a new JWT filter for those commands which will make you have access to all REST commands without logging on to the management panel.

## Enable JWT Filter for  Web Panel REST API

1. Open the file `/webapps/root/WEB-INF/web.xml`

   Find and replace the Authentication Filter lines
   ```xml
    <filter>
      <filter-name>AuthenticationFilter</filter-name>
      <filter-class>io.antmedia.console.rest.AuthenticationFilter</filter-class>
    </filter>

    <filter-mapping>
      <filter-name>AuthenticationFilter</filter-name>
      <url-pattern>/rest/*</url-pattern>
    </filter-mapping>
   ```

   with the lines below 

   ```xml
    <filter>
      <filter-name>JWTServerFilter</filter-name>
      <filter-class>io.antmedia.console.rest.JWTServerFilter</filter-class>
    </filter>

    <filter-mapping>
      <filter-name>JWTServerFilter</filter-name>
      <url-pattern>/rest/*</url-pattern>
    </filter-mapping>
   ```

   Be aware that this disables username-password Authentication filter and the web panel will not be accessible from the web browser.

2. Open the `conf/red5.properties`

   Find and replace the following lines 
 
   ```
   server.jwtServerControlEnabled=false
   server.jwtServerSecretKey=
   ```

   with these ones 
   ```
   server.jwtServerControlEnabled=true
   server.jwtServerSecretKey=your-secret-key-at-least-32-character
   ```

3. Restart the Ant Media Server
   ```
   sudo service antmedia restart
   ```

REST API for the web panel is listed [Management REST Service](https://antmedia.io/rest/#/ManagementRestService). Web Panel REST methods are binded below https://SERVER_FQDN:PORT/rest/

## Sample

Let's assume that we've entered this key (`cizvvh7f6ys0w3x0s1gzg6c2qzpk0gb9`) as `server.jwtServerSecretKey`

1. Generate the JWT Token at (JWT Debugger)[https://jwt.io/#debugger-io]. 
   We've entered the Secret key and remove the data field because we don't send payload as shown below. So JWT Token that we can use is `eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.e30.tA6sZwz_MvD9Nocf3Xv_DXhJaeTNgfsHPlg3RHEoZRk`

   ![JWT Debugger for Web Panel ](images/JWT_debugger_sample_for_web_panel_ant_media_server.png)
  

2. Let's get the list of [Applications](https://antmedia.io/rest/#/ManagementRestService/getApplications) from the Server 
   ```
   curl -X GET -H "Content-Type: application/json" -H "Authorization: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.e30.tA6sZwz_MvD9Nocf3Xv_DXhJaeTNgfsHPlg3RHEoZRk" "https://SERVER_FQDN:5443/rest/v2/applications"
   ```

   The response should be something like
   ```
   {"applications":["LiveApp","WebRTCAppEE"]} 
   ```


Then, you can use all [Web panel REST methods](https://antmedia.io/rest/#/ManagementRestService) using the header as shown in the sample above.
