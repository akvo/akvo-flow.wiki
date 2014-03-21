Follow these steps to create a new Dashboard instance:

### Create the application on Google App Engine
1. Login to the Google App Engine console (https://appengine.google.com) with our **admin@akvo.org** GAE account (to ensure we use the Premier billing account).
1. Click the **Create Application** button at the bottom of the list of existing application instances.
1. Provide an **Application Identifier**. For Akvo, we use consecutive numbers: akvoflow-1, akvoflow-2, etc.
1. Provide an **Application Title**, e.g. **SNV Mali - Akvo FLOW** (usually the partner organisation's aid project name with ** - Akvo FLOW** at the end)
1. In the **Location Options** section click the **Edit** link and select **European Union** to ensure our instances meet Akvo's data privacy requirements.
1. In the **Authentication Options** section select the default **Open to all Google Accounts users** option. We apply additional security internally.
1. In the **Storage Options** section select the default **High replication** datastore.
1. Click the **Create Premier Application** button. (If the button doesn't mention **Premier** then you'll need to login again with the **admin@akvo.org** GAE billing account and start the process again)

### Verify billing status
Once the GAE application has been created:

1. Select the new application from the application list at https://appengine.google.com to view the application settings
1. Select **Billing > Billing Status**, which should mention **Premier Account Billing**

### Application permissions
1. Select **Administration > Permissions** from the GAE application settings
1. Invite additional users to collaborate on this application.  Select the **Developer** role for any users who need to deploy or run the application.
1. Add the following admin accounts with the **Developer** role:
    - **admin@akvoflow.org**
    - **reports@akvoflow.org**

### Set a custom domain
Most partner organisations will want to use a custom subdomain for their dashboards.  For example, we might wish to redirect **gnwp.akvoflow.org** to the underlying **akvoflow-nn.appspot.com** GAE location

This can be setup as follows:

1. Add the following DNS entry on our **akvoflow.org** domain: (in both Loopia and PointHQ for now)
    - **Record type**: CNAME
    - **Subdomain name**: some_partner_project.akvoflow.org (e.g. gnwp.akvoflow.org)
    - **Host name**: ghs.googlehosted.com. (note the period at the end!)
    - **TTL**: 3600
1. Return to GAE and select **Administration > Application Settings** for the new application instance.
1. Select **Domain Setup > Add Domain** (about 2/3 of the way down the **Application Settings** page).
1. For the **Domain Name** entry, use **akvoflow.org** and click the **Add Domain** button.
1. You will be redirected to the Google Apps portal -- login with the **akvo.billing@akvoflow.org** account.
1. Accept the terms & conditions.
1. In the **Web address** section check that the expected **akvoflow-nn.appspot.com** domain is displayed.
1. Click the **Add new URL** link to add the custom subdomain.
1. Enter the subdomain (e.g. gnwp), select **akvoflow.org** and click the **Add button**.
1. You'll be presented with steps for adding the CNAME record, which we've already done.
1. Click the **I've completed these steps** button.
1. The **Web address** section should now list the new akvoflow.org subdomain.

More details about creating and using a custom application domain: https://developers.google.com/appengine/docs/domain

### Set a Google Maps API key
1. Go to the Google Developer Console at https://cloud.google.com/console/project and log in with your Google Account (e.g. akvo.billing@gmail.com).
1. Select **Projects** from the left sidebar menu.
1. Scroll down and select **API Project** from the project list
    - Note that this is a shared project for all the Dashboard instances so the Google Maps settings below should be set here and **not** on the individual instance project, i.e. not on the akvoflow-nn projects
1. Select the **APIs & auth** > **APIs** link from the left sidebar menu.
1. Ensure the **Google Maps API v3** service is activated.
1. Now select the **APIs & auth** > **Credentials** link from the left sidebar menu.
1. Select the **Key for browser applications** ending in **...YProuQ**
1. To specify which Dashboard domains may use this API key:
    - Click the **Edit allowed referers** button
    - Add the instance name to the end of the list of referers, e.g. **akvoflow-1**


### Getting the Amazon S3 keys
1. Go to the Amazon [AWS Console for S3](https://console.aws.amazon.com/s3).
1. Login with the Akvo Foundation account (akvo.billing@gmail.com).
1. Click on your user name in the top right, and select **Security Credentials**.
1. Copy the value for **Access Key ID**, which will become the **awsIdentifier** below.
1. Copy the value for **Secret Access Key**, which will become the **awsSecretKey** below. You need to click "Show" for the key to be displayed.

### Setting up the S3 directory structure
1. Go to the Amazon [AWS Console for S3](https://console.aws.amazon.com/s3).
1. Create a new bucket with the instance name as above, e.g. akvoflow-1
1. Select **Ireland** for the bucket **Region**.
1. In the bucket, create 7 new folders: **bootstrap, devicezip, helpcontent, images, log, reports, surveys**
1. **NB** Grant public access to the **images** and **reports** folders:
   - right-click on the folder and select **Make Public**


### Create config files
1. In Eclipse, navigate to src/com/gallatinsystems/instancecreator/app/InstanceConfigurator.java. To use this utility, you must supply all of following values on the command line in order:

* **awsSecretKey** - secret key used when connecting to Amazon S3 (for file uploads)
* **awsIdentifier**  - the Amazon account identifier for S3
* **instanceName**  - the name for this flow Instance. This will be used in url formation (so if the value supplied here is "akvoflow-1" then the instance url would be akvoflow-1.appspot.com
* **directories** - pipe (|) delimited list of S3 sub-directories (within the s3Bucket) for which upload keys should be generated. Usually this is the string `bootstrap|devicezip|helpcontent|images|log|reports|surveys`
* **s3policyFileTemplateName** - name of the template file to use for the s3 policy file generation. Usually this is s3policy.vm
* **signingKey** - the secret key used to sign submissions from the Handheld. This can be any unique string though for best results, a large prime number is prefered
* **storepass** - password for the keystore used to sign the applet jar
* **keypass** - password for the certificate key in the keystore for signing the applet jar
* **alias** - certificate alias in the keystore for signing the applet jar
* **reportsEmailAddress** - email address the system should use as the "from" address when sending notifications. NOTE: this address must be a gmail account that has been set up as an instance developer in the appengine console)
* **scoreAPFlag** - either true or false (depending on whether the instance should use the scoring module or not)
* **organization** - name to use for the organization (this will be auto populated on some fields and can show up on the public map)
* **localLocation** - directory on the local file system to store the files generated from this utility, usually the configuration repository path, which must end in a '/'
* **keystore** - full path to a java keystore that contains a certificate that will be used to sign the applet jar
* **mapsApiKey** - a Google Maps API key that has been registered for the new instance's domain
* **restApiKey** - go to http://randomkeygen.com and select one of the generated **CodeIgniter** encryption keys
 
Derived values are: 
* **s3bucket** - the root directory on S3 for this instance - assumed to be same as instance name
* **dataUploadUrl** - URL used for data uploads (assumed to be the root of the S3 account ... http://instanceName.s3.amazonaws.com/)
* **serverBase** - base URL for the instance (assumed to be http://instanceName.appspot.com)

For a typical installation this looks like this:

awsSecretKey awsIdentifier instanceName bootstrap|devicezip|helpcontent|images|log|reports|surveys war/s3policy.vm signingKey storepass keypass alias your_flow_reports@gmail.com true "Your Organization Name" /path/to/config/repo/ /path/to/keystore/your_keystore.keystore mapsApiKey test

2. Right-click on the InstanceConfigurator file and select **Run As**, and then **Run Configurations**
3. Select the **Java Application** section and create a new configuration
4. Select the **Main** tab and set the **Main class** to `com.gallatinsystems.instancecreator.app.InstanceConfigurator`
5. Select the **Arguments** tab and provide the values above.
6. Click **Run**.
7. In the console, the utility will output information on the policy files created. You don't need this information.
8. In the config directory you provided above, there should be 5 files now that contain the settings, keys and other values needed by both the GAE code and the mobile app code:
    - appengine-web.xml
    - portal.gwt.xml
    - survey.properties
    - surveyEntry.gwt.xml
    - UploadConstants.properties
9. Copy the **images** folder with the default wsp_logo image files from one of the other instance config directories into the new config directory.
10. **Commit the above config files** to the server config repository as they will be used later on for the APK build and by the reporting and file upload services.

### Compiling and uploading the code
1. Switch to the GAE directory
1. Run `ant copyconfig -Dconfig=/path/to/ConfigDirectory`. This will take the configuration files and insert them in the proper locations in the source code. The ant task copyconfig is defined in build.xml
1. Run `ant compile GWTcompile`, which will compile all the code. Leave out GWTcompile if you don't want the old dashboard.
1. Run `ant update -Dpwd=/path/to/your/gae_password.txt`. This contains the password for the GAE account used to update the code. It should be linked to the app as a developer, see above. The email address used should be provided in your build.properties.

If you want to have minified code, you'll have to set the `RAKEP_MODE` environmental variable as follows: `$export RAKEP_MODE='production'`. When running `rake watch`, just export the variable there and run `rake watch` again 

### Creating the first user
To create the first user, we upload a csv file with the user description directly to the instance.

####System requirements
* Python >= 2.5
* Python GAE SDK
* A clone of [akvo-flow-data-config](https://github.com/akvo/akvo-flow-server-config) repo

#### Instructions
##### Linux
* Download and extract the Python GAE SDK
* Copy the <code>csv_fix.py</code> to the main folder of SDK
* Use the <code>appcfg.py</code> script to perform actions

##### Mac OS X
* Download and extract the Python GAE SDK
* This will put a GoogleAppEngineLauncher.app in your Applications folder
* Copy the <code>csv_fix.py</code> to the main folder of the SDK 
  To go to this folder, you will need to right-click on the GoogleAppEngineLauncher.app and select _"Show Package Contents"_:

####Uploading the user
The required files live in akvo-flow-server-config/createInstance/firstUser
Open a bash shell in this directory, and run:

````bash
$ ../google_appengine/appcfg.py upload_data \
  --kind=User --file=User.csv \
  --url=http://akvoflow-XXX/remote_api
  --email=your-email@gmail.com --config_file=config.yml 
````
Where:
* <code>/google_appengine/appcfg.py</code> is the path to the appcfg.py file in the SDK on your computer. For example on a mac this could be here: <code>/Applications/GoogleAppEngineLauncher.app/Contents/Resources/GoogleAppEngine-default.bundle/Contents/Resources/google_appengine/appcfg.py</code>
* <code>..your-email@gmail.com</code> is the email address that is registered as a developer on the instance you have created
* <code>--url=http://akvoflow-XXX</code> is the URL where the FLOW instance is running

This will upload the super users described in the user.csv file to the instance. You will be prompted for the password of the email address provided.

The process will create 'bulkuploader' files, which can be removed after the process is over.

### Populating the countries
#### Getting the country data

the country data comes from http://www.gadm.org/
You can get data for the whole world there, or per country.
I have also placed the world data in dropbox, at: akvo / Internal_IT / FLOW country data

#### Getting the software
- In the akvo-flow-data-config repo, there is a pacakge called 'Geotools'. Create an eclipse project out of this. 


#### Running the software
- In Eclipse, right-click on the GeometryLoader.java file, and select 'Run as', 'Run configurations'
- click 'java application', and create new configuration by clicking the 'new' icon
- go to the arguments tab
- for world borders, enter this in the Program arguments:

http://akvoflow-XXXX.appspot.com/ /Users/markwestra/1_Akvo/Software/1.FLOW/OGR/data/TM_WORLD_BORDERS-0.3/TM_WORLD_BORDERS-0.3.shp|LATLONG|29|0.0|null|COUNTRY

where akvoflow-XXXX in the first argument is the name of the instance, and the second argument is the path to the shapefile, plus some other stuff.

- click 'run'
- The program will make rest calls to the instance, delivering the content. It will upload about 267 countries.
- In the backend, it will populate three things: the OGRFeatures kind, the Country kind, and the Geometry kind.

If you want to load specific country information (which we don't do at the moment), run this instead:
http://akvoflows-XXXX.appspot.com/ /Users/markwestra/1_Akvo/Software/1.FLOW/OGR/data/IDN_adm/IDN_adm2.shp|LATLONG|29|0.0|ID|SUB_COUNTRY_OTHER

where in this case the path leads to the shapefile info for Indonesia, and the two-letter code ('ID') is placed before 'SUB_COUNTRY_OTHER'

### Setting the country for an instance
1. Open the **Datastore Viewer** in GAE
1. Select a specific country entity, e.g. `SELECT * FROM Country WHERE displayName='Liberia'`
1. Set the **includeInExternal** property to **True** and save the entity

### Updating the Reporting and other services
1. Login to the **services.akvoflow.org** server
1. Check that the server config repo in **/opt/akvo/flow/repo** has the latest instance config files
1. Update the config repo if needed
1. Restart the services with: **sudo service flow-services restart**