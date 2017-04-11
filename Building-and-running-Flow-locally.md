This is how to build and run a test Flow server on your Linux machine, after installing the tools and cloning the code repository.

inside akvo-flow/GAE
use build.properties.template to create build.properties with the correct values.

* deploy to localhost

`./start.sh`

If you want to manually test the local dashboard you will need an admin user.
Create one with this command:
`java -cp bin:"lib/*" org.akvo.gae.remoteapi.RemoteAPI org.akvo.gae.remoteapi.AddUsers localhost /path/to/users.csv`
Here is an example of usrs.csv https://github.com/akvo/akvo-flow-server-config/blob/master/0_instanceCreation/firstUser/super_admins.csv

* deploy to live instance

You need to configure GAE/war/WEB-INF/appengine-web.xml with all the configuration for the instance you want to use, see https://github.com/akvo/akvo-flow-server-config.

`cd GAE`

`ant update -Dpwd pwd=/path/to/password/file/GAE/pwd.txt`

The password is the one for your admin account. 
