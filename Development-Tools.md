### Tools for development on Mac OS X:
1. Install [Xcode](https://developer.apple.com/xcode/) from the Mac App Store
1. Open Xcode and
   * Allow any further system library updates to be completed
   * Go to Preferences > Downloads > Components and ensure the Command Line Tools are installed
      * this will install compilation tools like gcc and system level development libraries such as libxml2, libxslt, etc.
1. [Setup an Android mobile phone emulator](Akvo-FLOW-emulator-setup) (to test the FLOW app against Android versions and screen sizes you don't have access to)


### Tools for development on Linux:
1. If running on a virtual machine, make sure it has at least 4GB of RAM.
1. Install a Java 7 runtime, such as OpenJDK or Oracle
1. Download Eclipse Luna, 
"Eclipse IDE for Java EE Developers"  from http://www.eclipse.org/downloads/packages/release/luna/sr2 and install it. Later versions should work but has not been tested.
1. Run Eclipse to install the Google Plugin and GAE SDK:
   1. Help->Install software...
   1. Add the repository "https://dl.google.com/eclipse/plugin/4.4"
   1. Select "Google Plugin for Eclipse 4.4/4.5" and "Google App Engine Java SDK" (1.9.34 or later)
   1. Press finish
1. Download Google Web Toolkit SDK version 2.5.1 (not 2.7) from http://www.gwtproject.org/versions.html
1. Install bundler
1. Download and run the leiningen install script as described here: https://github.com/technomancy/leiningen#installation (version 2.6.1 or later)

### Git configuration 
1. Whitespace detection
   
### IntelliJ
For using intelliJ instead of eclipse, please follow [these instructions](https://github.com/akvo/akvo-flow/wiki/Setup-your-development-environment-with-IntelliJ-IDEA).


**Next:** [2. Setup a local development repository](Local-Development-Repository-Setup)