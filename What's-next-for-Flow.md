_Last updated:_ Monday 21 June 2016 

## Next release 
* _Name:_ v.1.9.9 
* _Planned for:_ week of 27 June 2016 

### Overview of issues: 
[GitHub milestone overview] (https://github.com/akvo/akvo-flow/milestones/1.9.9)

* Options in option questions are now split in separate columns in raw data reports. With raw data reports, which are not used for data cleaning and thus downloaded via the Advanced settings option, we have changed the structure of how option questions are rendered in the reports. Now each option will be shown in a separate column with the indication 1=selected and 0=not selected. A general summary column holding all selected answers is still part of this report as well. [#1605] (https://github.com/akvo/akvo-flow/issues/1605)
* Fixed the order of questions when previewing a submission on CartoDB maps. [#1593] (https://github.com/akvo/akvo-flow/issues/1593)
* Enabled to render multiple geoshapes on CartoDB maps. If the user had a form with more that one geographic shape question, on the CartoDB maps, only one of the answers would be shown. With this fix all answers holding the geoshapes will be shown as expected. [#1694] (https://github.com/akvo/akvo-flow/issues/1694)
* Fix a bug related to copying a monitoring survey (survey holding more than one form). When you copy a monitoring survey the registration form is not set up correctly in the copied survey. From now on, the form set to act as the registration form in the original survey will be copied and set as the registration form for the new survey as well. [#1279] (https://github.com/akvo/akvo-flow/issues/1279)

**_Notes:_** 
* This list of issues will be updated if more fixes and changes are added to the release.  
* Issues for the [Flow mobile app] (https://github.com/akvo/akvo-flow-mobile) and for [Flow services] (https://github.com/akvo/akvo-flow-services) are listed in their own repositories

---

## Later release
* _Name:_ v.1.9.8 Grappling Garanuug
* _Deployed:_ 8 June 2016

### Overview of issues: 
[GitHub milestone overview] (https://github.com/akvo/akvo-flow/issues?q=milestone%3A1.9.8)

* Start using android Id for identification of devices internally in the dashboard. This should improve on the stability of data transfers to and from the devices [#998] (https://github.com/akvo/akvo-flow/issues/998)
* Video responses not shown as an url when previewing data on CartoDB maps. The video url on CartoDB maps pointed to the collecting device's internal storage. Now the user sees the link with which he/she can access the video [#1674] (https://github.com/akvo/akvo-flow/issues/1674)
* Fixed the bug due to which on CartoDB maps the user could still see deleted surveys in their dropdown selection by changing forms endpoint on CartoDB maps from CartoDB storage to dashboard storage [#1655] (https://github.com/akvo/akvo-flow/issues/1655)
* Improve speed of dashboard when loading all the surveys on the dashboard [#987] (https://github.com/akvo/akvo-flow/issues/987)