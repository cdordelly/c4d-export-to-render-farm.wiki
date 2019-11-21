### **Releases Notes**

**v0.9 wip 06**   

* Arnold Renderer render path: now support relative render paths for Arnold Drivers.
* Arnold Renderer safety checks: enable "Enable AOVs" and "Merge AOVs" functions for Arnold Drivers.
* Complement tool - ERT (export to render farm) Update Paths: now you can only update the relative render paths with this new script (useful with Octane scenes).

**ERT-v0.1 wip 02**

* Main script: initial release, need to be updated to work with Arnold Drivers.

----------------

**v0.9 wip 05**   

* Main script: now execute correctly the collect function.
* Main script: if the collected file has missing assets now appears a warning dialog with the missing assets.
* Main script: if the collected file has missing assets now you view which assets are missing in the log file.
* Main script: if the collect function has errors now appears a warning dialog.
* Main script: now you can cancel the collect function by pressing "esc" in the path dialog.
* Main script - Safety checks: now set enable the regular image and multi-pass output.
* Main script: now this script works only with C4D R15 and above.
* Main script: if you execute this script with C4D R14 (or lower version) a warning dialog appears.
* Octane Renderer: bug fix in safety checks.
* Octane Renderer log: now you can find the full render settings information in the log file.

----------------

**v0.9 wip 04**   

* Main script: now the script recognize the C4D version.
* Main script: if you work in R19 a new dialog reminder will appear to set the EXR compressions.
* Log: the Cinema 4D version appears in log.
* Arnold Renderer log: bug fix - if the driver was child from any object didn't appear in log.
* Octane Renderer: set the beauty format to PNG - 16bits with alpha.
* Octane Renderer: bug fix - enable the C4D multipass output.
* Octane Renderer: bug fix - Octane multipass output get the collect path because Octane doesn't support two $prj tokens.

----------------

**v0.9 wip 03**   

* New dialog appears to choose if you want to open or not the collected file.  
* Credits and disclaimer correct inside the script.  

----------------

**v0.9 wip 02**   

* Octane Renderer: change render path from c4d multipass output to octane render pass output. 
* Redshift Renderer safety check: enable alpha in c4d output to render multipass AOVs with alpha.    

----------------

**v0.9 wip 01**   

* Support for Redshift renderer.   
* Half support for Octane renderer.   
* Arnold Renderer log: support for Drivers and AOVs.   

----------------

**v0.8 and older versions**   

* Bitbucket initial release.   

----------------

[Back to home page](https://bitbucket.org/dynestudio/c4d-export-to-render-farm/wiki/Home)