Follow these steps to create a new Dashboard instance:

### Instance naming conventions (from 2017)
* Live instances for partner organisations: **akvoflow-1..n**
* Dev Team instances: **akvoflow-dev1..n**, **akvoflow-uat1..n**, **akvoflow-beta1..n**
* Partner team instances for hubs: **akvoflow-hub1..n**
* Other instances for internal use: **akvoflow-internal1..n** (e.g. for Pilots, Trial, Training, etc.)

**Notes:**

1. This naming scheme takes into account a character limit on the **service account names**, since we use **sa-akvoflow-x** for the service account associated with a given instance named **akvoflow-x**.  The aim is to have a naming scheme that's compact but still sufficiently descriptive to reduce any confusion for Support and DevOps work.
1. When convenient, any of the **older internal instances** that still use to general akvoflow-1..n name format should be renamed accordingly when they're upgraded or rebuilt please.

### Create the new project on Google Cloud Console
1. Open https://console.cloud.google.com/projectselector/appengine/ and login using the credentials for instance administration `ad***@akvo.org`.
1. This should take you to the **App Engine > Dashboard** page.
1. Click the **Create a project** button.
1. Enter the **Project name**, e.g. **akvoflow-x** (see naming conventions above) and click the **CREATE** button, which will create the project after a short wait.  Note that this is only a project folder and the App Engine app will need to be created separately as below (as of 1 Dec 2016 Google separated the App Engine app setup from the project folder creation).  You can see the progress by clicking the **Notifications** icon (the bell) in the top right part of the blue header banner.
1. You should then see a **Welcome to App Engine** page.
1. In the **Your first app** panel expand the **Select a language** section and click **Java**.
1. The application **Location** selection page is then displayed -- select **europe-west** from the list and click the **Next** button.
1. You should now see a **Preparing your App Engine services...** message and you can view progress in the **Notifications** section as before.
1. When this is done, the **Notifications** list should have a step for the project creation with the selected **akvoflow-x** name and another step for the App Engine app creation with the selected location.
1. The setup process will now display a tutorial for deploying App Engine apps but this can be cancelled as we'll deploy via a scripted GAE deployment process below.

### Ensure GAE admin users are configured
* Global admin user permissions are now set at the organisation level as below.
* These steps only need to be followed when Flow developers join or leave the team.

1. Click the organisation list in the blue header bar and hover over **Akvo Foundation** then click the **gear icon** to the right of Akvo Foundation and select **IAM/Permissions**.
1. Ensure that the `rep****@akvoflow.org` account, which is used by the reporting services component, is listed and has these permissions:
   * **Other > Editor**
   * **Other > Viewer**
   * **Other > App Engine Admin**
1. Ensure any regular Support and Dev team admins are listed and have appropriate permissions.
1. The permissions list is constantly being updated but the following permissions are usually sufficient:
   * For support tasks, select the **Other > Editor** permission
   * For app deployers, select the following:
      * **Other > Editor**
      * **Other > App Engine Admin**
      * **IAM > Security Reviewer**
      * **Service Management > Quota Administrator**
      * **Storage > Storage Admin**

### Create the Service Account
1. Select the **IAM & Admin > Service accounts** section from the Products & Services side menu.
1. If needed, first select the previously created project (akvoflow-x**)
1. Click the **CREATE SERVICE ACCOUNT** button and enter a service account name in the format of **sa-akvoflow-x** (where x is the same instance number you used when creating the project).
1. For the **Role** select **Project > Editor**.
1. Select the **Furnish a new private key** option and choose **P12** as the **Key type** then click the **CREATE** button.
1. Ensure that the generated **P12** file is **saved** to a local folder.  Rename the file to match the project name (i.e. **akvoflow-x.p12**)
1. Create a new project folder in your local copy of the **akvo-flow-server-config** repository and name the folder **akvoflow-x** to match the project name.
1. Move the P12 file to this new project folder.  More dashboard config files will be added in further steps below.

### App Engine application settings
1. After adding the admin user and service accounts, click the menu icon in the top left corner and select the **App Engine** section then select the **Settings** subsection.
1. In the **Application settings** tab click the **Edit** button and set a **Daily spending limit** of **USD $10** to ensure no massive overspending for new dashboard instances.  Click the **Save** button.
1. To set the **Email API authorized senders** we need to login as the user being added due to GAE security restrictions.
1. Click the user account icon in the top right part of the blue header bar and sign in with `rep****@akvoflow.org` account or click the **Add account** button if it's not listed.
1. The **Dashboard Home** page will be displayed for the last viewed project with the `rep****@akvoflow.org` account.  Select the newly created **akvoflow-x** project from the project selector next to the **Google Cloud Platform** heading.
1. Navigate to the **App Engine > Settings** section again.
1. Click the **Edit** button in the **Application settings** tab as before.
1. Enter the `rep****@akvoflow.org` account in the **Email API authorized senders** list and press the **Enter key** and then also the **Save** button. (The UI can sometimes not save the sender email if the Enter key isn't pressed...)  You should see a **Saving settings** alert in the botton left.
1. Ensure that the `rep****@akvoflow.org` account is now listed -- if not, the Flow report generation and processing will not function!
1. Close that browser tab and return to the tab signed-in as the `ad***@akvo.org` account or select that account from the user account icon in the top right of the blue header banner again.

### Setup the custom subdomain and enable SSL
1. As part of the new dashboard request there should be a custom domain specified, e.g. **organisation.akvoflow.org**.
1. Navigate to the **App Engine > Settings** section again.
1. Select the **Custom domains** tab and click the **Add a custom domain** button.
1. Select **akvoflow.org** from the list of domains and click the **Continue** button.
1. Next, delete both the automatically generated mappings for `www.akvoflow.org` and `akvoflow.org` (click the X next to each of them).  These **must not be used** as we already have them configured elsewhere in our DNS records with Loopia and PointHQ.
1. Enter the domain from the setup request in the subdomain mapping text field, e.g. **organisation.akvoflow.org** and click the **Save mappings** button.
1. Only that subdomain mapping should now be listed along with a green tick in the **Status** column.
1. Click the **Continue** button and some sample DNS record details will then be displayed.
1. Click the **Done** button at the end of that section to complete the subdomain configuration.
1. You should then be returned to the **Custom domains** list and the subdomain should be listed with the **Data** field having **ghs.googlehosted.com** if correctly configured.
1. Select the **SSL Certificates** tab and click on the **2018.akvoflow.org** link.
1. Tick the custom subdomain you just configured above click the **Save** button.
1. Select the **Custom domains** tab again and ensure that the **SSL support** field displays the configured **2018.akvoflow.org** certificate as expected.

### Add subdomain DNS records
We now need to direct our DNS providers to Google's App Engine infrastructure with the following configuration:

1. Login at https://pointhq.com/login/ (contact Lynn or another administrator to request an account if necessary).
1. Select **akvoflow.org** from the list of Akvo domains.
1. Click the **Add record** button just below the chart.
1. Set the following DNS values:
   * Record type: **CNAME**
   * Name: the custom subdomain configured in the previous section (e.g. **organisation.akvoflow.org**)
   * Hostname: **ghs.googlehosted.com.** (note the period at the end!)
   * TTL: **3600**
1. Click the **Add record** button and check that the new subdomain is now displayed in the list.
1. Login at https://www.loopia.com/login/ (contact Lynn for the account details).
1. Under the list of **Domain names** click **Show all** and select the **akvoflow.org** domain.
1. Scroll down the page to the **Additional settings for akvoflow.org** and click the **DNS editor** button.
1. Click the **Add subdomain** button below the warning box.
1. Set the DNS values as above:
   * Subdomain: e.g. **organisation.akvoflow.org**
   * Type: **CNAME**
   * TTL: **3600**
   * Data: **ghs.googlehosted.com.** (note the period at the end!)
1. Click the **Add** button and check that the new subdomain is now displayed in the list.

### Generate instance config files
1. Navigate to the `akvo-flow` repo and check out the master branch:
    * `git checkout master && git pull && git remote update`
1. Change to the `Config/instanceConfigurator` directory.
1. Build the latest configurator by executing: `ant`
1. Switch to the `akvo-flow-server-config` repo and change to the `0_instanceCreation/scripts` directory.
1. Run the `create_config.sh` script with the given instance configuration parameters
   * e.g. `create_config.sh "akvoflow-999" "partner_domain_alias" "Partner Name"`
1. The script will use the previously created .p12 file to create the AWS S3 storage bucket for the instance as well as the GAE configuration files and place these in an **akvoflow-x** directory in the config repo.
1. Ensure the .p12 file created earlier is in the new configuration directory.
1. Commit all three configuration files (`appengine-web.xml`, `survey.properties` and the .p12 file) to the `akvo-flow-server-config` repo.

More info at: [Instance Configurator README](https://github.com/akvo/akvo-flow/blob/master/Config/instanceConfigurator/README.md)

### Deploy the dashboard
1. Navigate to the `akvo-flow` repo again and switch to the **master branch** (or a particular release branch if necessary).
1. Change to the `GAE/scripts` directory and run the `deploy_dash.sh` script.  The script parameters are (a) the path to a plain text file on your local file system that contains your GAE account password and (b) the instance name
    * e.g. `deploy_dash.sh /full/path/to/gae_password_file "akvoflow-999"`
1. The script uses the instance config files created above to build and deploy the dashboard application to GAE.

### Create the initial admin users
1. Once the deployment has completed, navigate to `scripts/data` in your akvo-flow Checkout
1. To create the initial admin users we can make use of AddUsers data script and a csv file containing the users to be added
1. The command should look something like `java -cp bin:"lib/*" org.akvo.gae.remoteapi.RemoteAPI AddUsers <instance-id> "<instance-service-account-address>" "<instance-service-account-p12-file-location" "csv file containing users to be added"`
1. Currently I am using an edited version of the csv file found [here](https://github.com/akvo/akvo-flow-server-config/blob/master/0_instanceCreation/firstUser/User.csv) to populate this

### (This might no longer be required? Check with MTW) Populate the country data
I have also placed the world data in dropbox, at: akvo / Internal_IT / FLOW country data
- In the akvo-flow-data-config repo, there is a pacakge called 'Geotools'. Create an eclipse project out of this.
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

### Create APK
After finishing all of the dashboard specific set up we will need to create and deploy an apk version for the new instance. See the [akvo-flow-mobile](https://github.com/akvo/akvo-flow-mobile) repo for a guide for details.

### Configuring the GPS app link
1. Open the GAE Console > Datastore > Entities (or https://console.cloud.google.com/datastore/entities/query?project=akvoflow-nnn&ns=&kind=DeviceApplication&pli=1 with the appropriate instance number)
1. Select the **DeviceApplication** kind.
1. If the **satStat** entity does not yet exist click the **Create Entity** button.
1. Enter the following properties:
    * appCode: satStat
    * deviceType: androidPhone
    * fileName: https://s3-eu-west-1.amazonaws.com/akvoflow/gps/gpsstatus.apk
    * version: 1.0
1. Click the **Create** button at the end of the property list to save the new entity.

### Set up partner admin roles
1. As part of the dashboard set up request there are usually people in the partner organisations who should be added as administrator
1. Load the dashboard you have just set up (<custom-domain>.akvoflow.org/admin)
1. Click on the Users tab, then select "Roles & permissions", select "Add new role", then create a role called "Admin" which has every permission selected
1. Navigate back to the "Dashboard users" tab and add click "Add new user"
1. Enter the relevant details and click the Admin checkbox
1. Once the user has been added, go back into their information and add the "Admin" role for all folders

### Troubleshooting
Problems I occasionally see:

* Initial deployment fails due to index creation errors - attempting to redeploy will fix this
* Bucket policy not added correctly which causes the backup task to fail - log in to aws and check it is configured correctly 
* Config file not correct - compare with older versions to make sure all elements are present
* Bootstrap files no longer sending - check that the `rep****@akvoflow.org` has been adding as an "Email API authorized sender" on the App Engine > Settings screen
* The services reload events can be checked at https://github.com/akvo/akvo-flow-server-config/settings/hooks

