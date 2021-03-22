# Create Application on the fly in Cluster Mode

Ant Media Server supports application deployment on the fly in cluster mode as well. This feature actually resolves the multi-tenancy problem for online video platforms. The correct method for creating the application is using REST method of the web panel.  We’re going to make the web panel REST methods developer friendly and provide documentation for all of them in the web panel. By doing that, just use the following methods.

### Create Application
Web panel has the following REST method to create application.
```
@POST
@Path("/applications")
@Produces(MediaType.APPLICATION_JSON)
public Result createApplication(@QueryParam("appName") String appName) {
```

It means that you can call the following method to create an application with curl. Please take a look at the [answer here to learn how to access web panel REST methods ](https://stackoverflow.com/questions/64444673/ant-media-dashboard-settings-through-rest-api/64458222#64458222) programmatically
```
curl -X POST -H "Content-Type: application/json" "https://{YOUR_SERVER_ADDRESS}:5443/rest/applications?appName=apptest"
```
Here is an another workaround solution. After you login to the web panel, the following command on web browser console(Developer tools) creates the application .
```
fetch("https://{YOUR_SERVER_ADDRESS}:5443/rest/applications?appName=apptest", {method: 'POST'})
  .then(function(response) { return response.text() })
  .then(function(text) { console.log(text); });
```
### Delete Application

Web panel has the following REST Method to delete the application.
```
@DELETE
@Path("/applications/{appName}")
@Produces(MediaType.APPLICATION_JSON)
public Result deleteApplication(@PathParam("appName") String appName) 
```
Call the following method to delete an application(apptest) with curl.
```
curl -X DELETE -H "https://{YOUR_SERVER_ADDRESS}:5443/rest/applications/apptest"
```