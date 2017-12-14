# Firefly Investigation
<br>

Area of Investigation | Status | Description
:--- | :---: | :---
Setup the firefly development environment|Completed|Set up completed. Findings are documented [here](#setup-the-firefly-development-environment).
Xcompile the Firefly Code in ObjC and stetup project. This is to understand how firefly works|Completed|Firefly team has provided a copy of the Firefly framework. Download and include it [here](). Sample project is available [here]().
Xcompile Firefly in C++|Completed|C++ code is generated. Findings are documented [here]().
Create a  Firefly Client to consume the C++ version of firelfy|In Progress|
Determine the differences between firefly C++ and Java versions|Not Started|
Investigate Java version of firefly can be consumed by an Andriod client|In Progress| Livin is investigating


## Setup the Firefly development environment.

Brett has summarized the steps to setup the Firefly iOS project [here](https://github.wdf.sap.corp/I852948/firefly-xcode-demo).
The notes below agument Brett's notes to reflect updated links etc.

1. Install Eclipse.

2. Increase memory to 4GB. Refer Brett's notes from [here](https://github.wdf.sap.corp/I852948/firefly-xcode-demo).
	> 	You'll also need to increase the maximum amount of memory Eclipse is allowed to use, or the cross compilation process may fail.
	> Right click on the Eclipse app
	> Select "Show Package Contents"
	> Drill to Contents -> Eclipse
	> Open the eclipse.ini file
	> ~~ Change the -Xmx option to at least 2GB: -Xmx2048m.
	> Change the -Xmx option to at least 4GB: -Xmx4096m.

3. Download the Firefly Source code from [here](https://projectportal.int.sap.hana.ondemand.com/projects/firefly).

4. Install Firefly XCompiler Plugin and setup environment as described [here](https://wiki.wdf.sap.corp/wiki/display/firefly/Setup+Firefly+Development+Environment).

5. Right click on _32_olap-providers.tests and click on "All Targets"

6	 Once the cross compilation process is complete the source code for different target languages will be outputed to: firefly -> dev -> sdk -> targets.


##Xcompile the Firefly Code in ObjC and stetup project.

Objective :

Steps followed :

1. Tried running the project as per instructions [here](https://projectportal.int.sap.hana.ondemand.com/projects/firefly)
	2. Project does not compile as is. There are a changes to the structure of the firefly project.
2. Firefly team has setup a demo project for objective C. This can be found at *-> git -> firefly -> dev ->sdk -> production -> ios -> xcode -> testFF_showCase*
3. Dicussed with Firefly team and recevied a framework. This makes the project setup simple. The project is located here. <Prashanth> Add link to git hub project.
	
Findings/Outcome :
	Firefly Objective C project


<hr>


##Xcompile the Firefly Code to C++.
1. Right click on _32_olap-providers.tests and click on "All Targets"

2. C++ related files are located at firefly -> dev -> sdk -> targets -> cpp

3. More information on cpp build can be found [here.](https://wiki.wdf.sap.corp/wiki/pages/viewpage.action?pageId=1505736902) 


## Create a  Firefly Client to consume the C++ version of firelfy.

### Option 1 : Build an Objective C app to consume the C++ version of the Firefly SDK.

#### Steps Followed :

1. Created a Xcode project and tried to embed the C++ version of firefly.
2. Renamed the C++ files to .mm (Objective C++) and tried to build a sample project.
3. Build project with as 
	
#### Observations :
1) Unable to build the project due to multiple issues.

* Project has a reference to a module called ltt. Unable to locate that module.
* C++ project has certain flags that need to be set, need further investigation on how those flags work.
* The build fails while compiling the first set of cpp files. Since the objective is to determine if the firefly cpp sdk generated is useable, it might be more efficient to build a c++ client.				

### Option 2 : Build a C++ client to consume the C++ SDK

#### Steps Followed :
To be started.
	
#### Observations :
To be started.
<hr>


<br>
## Investigate Java version of firefly can be consumed by an Andriod client

Livin is investigating this.