<H1>How To develop a SAP Design Studio SDK Extension</H1>

<H2>1. Preparing the development environment</H2>
&quot;BIAPP-SDK-Extension&quot; is part 1 of the &quot;How To develop a SAP Design Studio SDK Extension&quot;-series.

<H3>1.1 Requirements that are not described here</H3>
Conditions for use of SAP Design Studio that are not part of this manual, are (not exclusive) for example:<br/>
- BIPLATFORM, HANA, or NETWEAVER to execute a Design Studio Application<br/>
- A Data Source &hellip;<br/>
- A locally-installed SAP GUI<br/>
- Hardware and a Windows operating system, that are suitable for development with SAP Design Studio<br/>
- 7-Zip or an alternative tool to unpack zip files<br/>
<br/>
Is that all there? Then let's begin.<br/>

<H3>1.2 Install SAP Design Studio 1.6 or later</H3>
Start Installation from SAP media for the appropriate Windows operating system eg &quot;WINDOWS_X64\DS_CLIENT00_0.EXE&quot; and follow the instructions.<br/>
This Guide Design Studio 1.6 (16.0.5) is installed to location &quot;D:\eclipse\DesignStudio&quot;.<br/>
This Guide is also valid for the Design Studio Versions 1.6 SP 1 and SP2 (including 16.2.1).<br/>
According to the SAP Design Studio roadmap SAP plans a major product change and a rebranding to SAP Lumira Studio. This Guide will be updated as soon as possible for SAP Lumira Studio.<br/>

<H3>1.3 Install Eclipse Mars or later</H3>
Download Eclipse from eclipse.org for the appropriate Windows operating system. I prefer the <a href="http://www.eclipse.org/downloads/">latest</a> Eclipse IDE for Java EE Developers. Unzip the downloaded zip file just where Eclipse is to be executed. This guide Eclipse Mars is location &quot;D:\eclipse\SAPBOAD16SDK&quot; unpacked. Alternatively, there is also the Eclipse Installer.<br/>

<H3>1.4 Install Java 1.7 or later</H3>
Download the Java JDK from oracle.com. What is needed is at least Java 1.7. I prefer the Offline Installation and the
<a href="http://www.oracle.com/technetwork/java/javase/downloads/index.html">latest available version</a> (currently Java Platform (JDK) 8u91 / 8u92).<br/>
Execute the downloaded file and follow the instructions.<br/>
Then copy the Java installation directory in the Eclipse installation directory and rename in jre. Not surprised that it is a JDK and not JRE.<br/>

<H3>1.5 Configure Eclipse</H3>
Start Eclipse. To specify a workspace, run Eclipse with the extended command -data &quot;&lt;Eclipse for DesinStudio SDK Extension workspace folder&gt;&quot; e.g. -data &quot;E:\BOAD16\SDK&quot;.<br/>
If SAP Design Studio is installed with either the default settings or with the settings previously described herein, the configuration can be accelerated with 1.5.1.<br/>
To know what has to be done step by step more in 1.5.2.<br/>

<H4>1.5.1 Quick Setup</H4>
To speed up configuration settings download the content of this repository as zip file.<br/><img src="./images/turboConfiguration1.png" alt="turboConfiguration1.png"/><br/> and unzip in any directory.<br/><img src="./images/turboConfiguration2.png" alt="turboConfiguration2.png"/><br/>
In eclipse select Import->Import&hellip; .<br/><img src="./images/turboConfiguration3.png" alt="turboConfiguration3.png"/><br/> and General->Existings Projects into Workspace .<br/><img src="./images/turboConfiguration4.png" alt="turboConfiguration4.png"/><br/> and click next.<br/>
Select the directory where the contents of the zip file of the repository has been unpacked.<br/><img src="./images/turboConfiguration5.png" alt="turboConfiguration5.png"/><br/>
Select BIAPP-SDK-Extension and click finish.<br/>
DoubleClick on the project BIAPP-SDK-Extension to display the project content.<br/><img src="./images/turboConfiguration6.png" alt="turboConfiguration6.png"/><br/>
Open the &quot;Window\preferences&quot; dialog .<br/><img src="./images/Eclipse.preferences.png" alt="Eclipse.preferences.png"/><br/>
Enter in the search field &quot;target&quot; and then click Target Platform .<br/><img src="./images/TargetPlatform1.png" alt="TargetPlatform1.png"/><br/>
If SAP Design Studio was installed with the default settings, choose designstudio - /BIAPP-SDK-Extension/target.SAP/designstudio.target .<br/><img src="./images/turboConfiguration7a.png" alt="turboConfiguration7a.png"/><br/>
If SAP Design Studio is installed with the settings described here, choose designstudio - /BIAPP-SDK-Extension/target.Develop/designstudio.target .<br/><img src="./images/turboConfiguration7b.png" alt="turboConfiguration7b.png"/><br/>
Successful? Then click apply and (if no errors) with OK leave the preferences.<br/>
If target design studio is without error, continue with 1.5.4, otherwise delete the project BIAPP SDK Extension in Eclipse (including stored files) and more in 1.5.2.<br/>

<H4>1.5.2 Create a General Project BIAPP-SDK-Extension</H4>
Open in the &quot;Project Explorer&ldquo; view of Eclipse the Dialog New-&gt;Project .<br/><img src="./images/CreateNewProject1.png" alt="CreateNewProject1.png"/><br/> Select General-&gt;Project .<br/><img src="./images/CreateNewProject2.png" alt="CreateNewProject2.png"/><br/> and click Next. Enter the project name BIAPP-SDK-Extension and click finish.<br/>
Change in the Explorer and open the installation directory of Design Studio and open its subfolder plugins for example &quot;D:\eclipse\DesignStudio\plugins&quot;.
Use 7-Zip or an alternative tool to open the file com.sap.ip.bi.zen.rt.components.sdk_16.0.5.jar (16.0.5 depends on the design studio version used, or search after com.sap. ip.bi.zen.rt.components.sdk * .jar). 
Open the doc directory and copy the file sdk.xsd .<br/><img src="./images/7-zip.sdk.xsd.png" alt="7-zip.sdk.xsd.png"/><br/> in the project directory e.g. &quot;E:\BOAD16\SDK\BIAPP-SDK-Extension&quot;.<br/>
In Eclipse update project BIAPP-SDK-Extension with option refresh .<br/><img src="./images/Eclipse.refresh.png" alt="Eclipse.refresh.png"/><br/> and doubleclick on project BIAPP-SDK-Extension to show project content .<br/><img src="./images/Eclipse.sdk.xsd.png" alt="Eclipse.sdk.xsd.png"/><br/>

<H4>1.5.3 Target platform</H4>
Open in Eclipse the &quot;Window\preferences&quot; .<br/><img src="./images/Eclipse.preferences.png" alt="Eclipse.preferences.png"/><br/>
Enter in the search field &quot;target&quot; and then click Target Platform .<br/><img src="./images/TargetPlatform1.png" alt="TargetPlatform1.png"/><br/>
Click on &quot;Add&hellip;&quot; to add new Target .<br/><img src="./images/TargetPlatform2.png" alt="TargetPlatform2.png"/><br/>
Choose empty target definition .<br/><img src="./images/TargetPlatform3.png" alt="TargetPlatform3.png"/><br/>
Change &quot;New Target&quot; in &quot;designstudio&quot;.<br/>
In Locations Tab click on &quot;Add&hellip;&quot;.<br/>
Select Directory .<br/><img src="./images/TargetPlatform4.png" alt="TargetPlatform4.png"/><br/> and click on next. 
Input or selection of the installation directory of Design Studio eg &quot;D:\eclipse\DesignStudio&quot; .<br/><img src="./images/TargetPlatform5.png" alt="TargetPlatform5.png"/><br/> and click finish. Click finish again to exit the dialog and with OK leave the preferences.<br/>
In the project directory BIAPP SDK Extension create a new folder, .<br/><img src="./images/TargetPlatform6Opt.png" alt="TargetPlatform6Opt.png"/><br/> enter the name target.Develop .<br/><img src="./images/TargetPlatform7Opt.png" alt="TargetPlatform7Opt.png"/><br/> and click finish.<br/>
The file of the target platform is created in the &lt;Eclipse workspace folder&gt;\.metadata\.plugins\org.eclipse.pde.core\.local_targets<br/>, eg &quot;E:\BOAD16\SDK\.metadata\.plugins\org.eclipse.pde.core\.local_targets&quot;.<br/>
Move the latest created file * .TARGET eg 1464541740919.target to folder target.Develop the project BIAPP-SDK-Extension eg &quot;E:\BOAD16\SDK\BIAPP-SDK-Extension\target.Develop&quot; and rename the file to designstudio.target. Update in Eclipse the Project BIAPP-SDK-Extension with option refresh and doubleclick on target.Develop to display its content.<br/><img src="./images/TargetPlatform9Opt.png" alt="TargetPlatform9Opt.png"/><br/>
Now again open the &quot;Window\preferences&quot;. Target platform should now be preselected, otherwise open target platform.<br/>
Choose designstudio - /BIAPP-SDK-Extension/target.Develop .<br/><img src="./images/TargetPlatform10.png" alt="TargetPlatform10.png"/><br/> and leave with OK the preferences.<br/>

<H4>1.5.4 XML Configuration</H4>
Open in Eclipse the &quot;Window\preferences&quot; .<br/><img src="./images/Eclipse.preferences.png" alt="Eclipse.preferences.png"/><br/>
In the search box enter &quot;xml&quot;, then click XML Catalog and click &quot;User Specified Entries&quot;.<br/><img src="./images/xmlConfiguration1.png" alt="xmlConfiguration1.png"/><br/>
Click on &quot;Add&hellip;&quot; to create a new Entry. Either click on &quot;Workspace&hellip;&quot;,<br/><img src="./images/xmlConfiguration2.png" alt="xmlConfiguration2.png"/><br/>
select the sdk.xsd file from project BIAPP-SDK-Extension and click OK.<br/><img src="./images/xmlConfiguration3.png" alt="xmlConfiguration3.png"/><br/>
Or enter BIAPP-SDK-Extension/sdk.xsd in location. Next select Namespace Name as &quot;Key type&quot;. In &quot;Key&quot; field should now be automatically http://www.sap.com/bi/zen/sdk, otherwise enter it.<br/><img src="./images/xmlConfiguration4.png" alt="xmlConfiguration4.png"/><br/>
Click OK. Below &quot;User Specified Entries&quot; is now a new Entry http://www.sap.com/bi/zen/sdk included.<br/><img src="./images/xmlConfiguration5.png" alt="xmlConfiguration5.png"/><br/>
Leave with OK the preferences.<br/>

<H4>1.5.5 User Libraries Configuration</H4>
Open in Eclipse the &quot;Window\preferences&quot; .<br/><img src="./images/Eclipse.preferences.png" alt="Eclipse.preferences.png"/><br/>
In the search box enter &quot;User&quot;, then click User Libraries below Java Build path.<br/><img src="./images/UserLibraryDesignStudio1.png" alt="UserLibraryDesignStudio1.png"/><br/>
Click on &quot;New&hellip;&quot; to create a new Entry. Enter DesignStudio into Dialog.<br/><img src="./images/UserLibraryDesignStudio2.png" alt="UserLibraryDesignStudio2.png"/><br/>
Click OK.<br/>
Click &quot;Add External JARs&hellip;&quot;.<br/><img src="./images/UserLibraryDesignStudio3.png" alt="UserLibraryDesignStudio3.png"/><br/>
Plugins directory from Design Studio should be opened, otherwise open it eg &quot;D:\eclipse\DesignStudio\plugins&quot;.
Select all files.<br/><img src="./images/UserLibraryDesignStudio4.png" alt="UserLibraryDesignStudio4.png"/><br/>
Click Open.<br/><img src="./images/UserLibraryDesignStudio5.png" alt="UserLibraryDesignStudio5.png"/><br/>
Leave with OK the preferences.<br/>

<H4>1.5.6 InstalledJRE Configuration</H4>
Open in Eclipse the &quot;Window\preferences&quot; .<br/><img src="./images/Eclipse.preferences.png" alt="Eclipse.preferences.png"/><br/>
In the search box enter &quot;Installed&quot;, then click Installed JREs below Java.<br/><img src="./images/InstalledJRE1.png" alt="InstalledJRE1.png"/><br/>
Click on &quot;Add&hellip;&quot; to create a new Entry. Select Standard VM and click Next.<br/><img src="./images/InstalledJRE2.png" alt="InstalledJRE2.png"/><br/>
Click on &quot;Directory&hellip;&quot;.<br/><img src="./images/InstalledJRE3.png" alt="InstalledJRE3.png"/><br/>
Browse to the installation directory of Design Studio eg &quot;D:\eclipse\DesignStudio&quot;. Select its subfolder jre and click OK.<br/><img src="./images/InstalledJRE4.png" alt="InstalledJRE4.png"/><br/>
Enter DesignStudio as JRE name.<br/><img src="./images/InstalledJRE5.png" alt="InstalledJRE5.png"/><br/>
Click Finish.<br/>
Leave with OK the preferences.<br/>

<H4>1.5.7 Create Run Application &quot;SAP Design Studio&quot;</H4>
Open the Run configurations&hellip; .<br/><img src="./images/RunConfigurations1.png" alt="RunConfigurations1.png"/><br/>
Select Eclipse application and New .<br/><img src="./images/RunConfigurations2.png" alt="RunConfigurations2.png"/><br/>
Change New_configuration in Design Studio SDK LOCAL mode.<br/><img src="./images/RunConfigurations3.png" alt="RunConfigurations3.png"/><br/>
Change Location ${workspace_loc}/../runtime-DesignStudioSDKLOCALmode in ${workspace_loc}/../runtime-SDK .<br/><img src="./images/RunConfigurations4.png" alt="RunConfigurations4.png"/><br/>
Select com.sap.ip.bi.zen as &quot;run a product&quot; .<br/><img src="./images/RunConfigurations5.png" alt="RunConfigurations5.png"/><br/>
As execution Environment choose minimum JavaSE-1.7 or eg JavaSE-1.8 as in Figure RunConfigurations4.png.<br/>
The Program Argument on Tab Arguments can be extended. The Design Studio workspace is passed with -data &quot;&lt;DesignStudio local mode workspace folder&gt;&quot; e.g. -data &quot;E:\BOAD16\LOCAL&quot; .<br/><img src="./images/RunConfigurations6.png" alt="RunConfigurations6.png"/><br/> Now click on Apply.<br/>
LOCAL mode is for development good. BIPLATFORM, HANA, or NETWEAVER will be served as target platform. To support them, the entry Design Studio SDK LOCAL mode is simply multiplied with duplicate. Replace LOCAL for example to BIPLATFORM  in name and the Program Arguments.<br/><img src="./images/RunConfigurations7Opt.png" alt="RunConfigurations7Opt.png"/><br/> Now click Apply and repeat as often as for HANA and / or NETWEAVER is required.<br/>
Currently, SAP has announced to develop new features only for BIPLATFORM. Substance is that 90% would use only the BIPLATFORM. HANA and NETWEAVER will therefore only be supported in the maintenance. This guide will cover only the local mode or as a side note, the BIPLATFORM.<br/>
If all needed run configurations are created .<br/><img src="./images/RunConfigurations8Opt.png" alt="RunConfigurations8Opt.png"/><br/> click close.<br/>
Create a new folder launch.Develop in project folder .<br/><img src="./images/RunConfigurations9Opt.png" alt="RunConfigurations9Opt.png"/><br/> and click finish.<br/>
The file of Run configuraton is in Directory &lt;Eclipse workspace folder&gt;\.metadata\.plugins\org.eclipse.debug.core\.launches<br/>
eg &quot;E:\BOAD16\SDK\.metadata\.plugins\org.eclipse.debug.core\.launches&quot;<br/>
Move the file(s) &quot;Design Studio SDK * mode.launch&quot; e.g. Design Studio SDK LOCAL mode.launch and Design Studio SDK BIPLATFORM mode.launch to folder launch.Develop in the project BIAPP-SDK-Extension eg &quot;E:\BOAD16\SDK\BIAPP-SDK-Extension\launch.Develop&quot;.<br/>
In Eclipse update the Project BIAPP-SDK-Extension with option refresh and doubleclick on launch.Develop to display its content.<br/><img src="./images/RunConfigurations10.png" alt="RunConfigurations10.png"/><br/>
To organize the favorites select Organize Favorites on the Run icon.<br/><img src="./images/RunConfigurations11.png" alt="RunConfigurations11.png"/><br/>
Select Add.<br/><img src="./images/RunConfigurations12.png" alt="RunConfigurations12.png"/><br/>
and click on the entry design Studio SDK LOCAL mode and more, or click &quot;select all&quot;, as needed.<br/><img src="./images/RunConfigurations13.png" alt="RunConfigurations13.png"/><br/>
Click OK. If more than one entry was selected, move the entry design Studio SDK LOCAL mode with up to the first position.<img src="./images/RunConfigurations14.png" alt="RunConfigurations14.png"/><br/>
Click OK.<br/>

<H4>1.5.8 Test Run Application &quot;SAP Design Studio&quot;</H4>
Click the Run symbol to launch Design Studio SDK LOCAL mode now .<br/><img src="./images/RunConfigurations15.png" alt="RunConfigurations15.png"/><br/> and see that it works.<br/>
If Design Studio is started, this is enough.<br/>
Congratulations. Preparations for the development environment are finished, Eclipse and Design Studio work together.<br/>
