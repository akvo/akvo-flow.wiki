Follow these steps to create a new Dashboard instance:

### Create the application on Google App Engine
1. Login to the Google App Engine console (https://appengine.google.com) with our GAE account (to ensure we use the Premier billing account).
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

### Create config files
1. [TBD]


### Build and deploy the dashboard code
1. Switch to the **GAE/scripts** directory
1. Run the **deploy_dashboard.sh** script, e.g.
   * `deploy_dashboard.sh /path/to/gae_password.txt instance_name`

### Create the initial admin users
To create the initial admin users we upload a CSV file with the user details directly to the instance.

#### Prerequisites
* [Python SDK](https://www.python.org/downloads) >= 2.7
* Python [GAE SDK](https://developers.google.com/appengine/downloads)
* A local clone of the [akvo-flow-data-config](https://github.com/akvo/akvo-flow-server-config) repository

#### Setup instructions
##### Linux
* Download and extract the Python GAE SDK
* Copy the <code>csv_fix.py</code> to the main folder of SDK
* Use the <code>appcfg.py</code> script to perform actions

##### Mac OS X
* Download and extract the Python GAE SDK
* This will put a GoogleAppEngineLauncher.app in your Applications folder
* Copy the <code>csv_fix.py</code> to the main folder of the SDK 
  To go to this folder, you will need to right-click on the GoogleAppEngineLauncher.app and select _"Show Package Contents"_

#### Upload the user details
The required files live in akvo-flow-server-config/createInstance/firstUser
Open a bash shell in this directory, and run:

````bash
$ /path/to/google_appengine/appcfg.py upload_data --kind=User --file=User.csv \
  --url=http://akvoflow-nn.appspot.com/remote_api --email=your-email@gmail.com --config_file=config.yml 
````
Where:
* <code>/google_appengine/appcfg.py</code> is the path to the appcfg.py file in the SDK on your computer. For example on OS X this could be here: <code>/Applications/GoogleAppEngineLauncher.app/Contents/Resources/GoogleAppEngine-default.bundle/Contents/Resources/google_appengine/appcfg.py</code>
* <code>your-email@gmail.com</code> is the email address that is registered as a developer on the instance you have created
* <code>--url=http://akvoflow-nn</code> is the URL where the FLOW instance is running

This will upload the super users described in the user.csv file to the instance. You will be prompted for the password of the email address provided.

The process will create 'bulkuploader' files, which can be removed after the process is over.

### Populate the country data
#### Getting country data

The country data comes from http://www.gadm.org/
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

### Reporting and file upload services
1. Login to the **services.akvoflow.org** server
1. Check that the server config repo in **/opt/akvo/flow/repo** has the latest instance config files
1. Update the config repo if needed
1. Restart the services with: **sudo service flow-services restart**