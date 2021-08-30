To enable Jwt Filter for  web management panel REST commands, first change the file at 

ant-media-server-directory/webapps/root/WEB-INF/web.xml

Find and replace the Authentication Filter lines
```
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

```
<filter>
    	<filter-name>JWTServerFilter</filter-name>
   		<filter-class>io.antmedia.console.rest.JWTServerFilter</filter-class>
  	</filter>

  	<filter-mapping>
  		<filter-name>JWTServerFilter</filter-name>
		<url-pattern>/rest/*</url-pattern>
  	</filter-mapping>
```

Be aware that this disables Authentication filter and management web panel will not be accessible from the browser.

Second, find and change the file

ant-media-server-directory/conf/red5.properties

The default lines are 
```
server.jwtServerControlEnabled=false
server.jwtServerSecretKey=
```
Change the lines as 

```
server.jwtServerControlEnabled=true
server.jwtServerSecretKey= your-secret-key-at-least-32-character
```


Then, you can use all management panel REST commands using a header same as the normal REST API commands as in the link below.
More information about JWT Filter can be found here https://github.com/ant-media/Ant-Media-Server/wiki/JWT-REST-API-Filter
