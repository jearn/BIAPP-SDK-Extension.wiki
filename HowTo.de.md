<H1>Entwickeln einer SAP-Design Studio SDK-Erweiterung</H1>

<H2>1. Vorbereitung der Entwicklungsumgebung</H2>
Dies ist der 1. Teil &quot;BIAPP-SDK-Extension&quot; der Reihe &quot;Entwickeln einer SAP-Design Studio SDK-Erweiterung&quot;.

<H3>1.1 Voraussetzungen, die hier nicht beschrieben sind</H3>
Voraussetzungen zur Verwendung von SAP Design Studio, die nicht Teil dieser Anleitung sind, sind (nicht ausschlie&szlig;lich) zum Beispiel:<br/>
- BIPLATFORM, HANA oder NETWEAVER zur Ausf&uuml;hrung einer Design-Studio-Anwendung<br/>
- ein Datenquelle &hellip;<br/>
- eine lokal installierte SAP GUI<br/>
- Hardware und ein Window Betriebssystem, die f&uuml;r die Entwicklung mit SAP Design Studio geeignet sind<br/>
- 7-Zip oder ein alternatives Tool zum entpacken von Zip-Dateien<br/>
Ist das alles vorhanden? Dann lasst uns beginnen.<br/>

<H3>1.2 Installation von SAP Design Studio 1.6 oder neuer</H3>
Installation vom SAP Medium f&uuml;r das entsprechende Windows Betriebssystem z.B. &quot;WINDOWS_X64\DS_CLIENT00_0.EXE&quot; starten und den Anweisungen folgen.<br/>
In dieser Anleitung wird Design Studio 1.6 (16.0.5) nach &quot;D:\eclipse\DesignStudio&quot; installiert.<br/>
Die Anleitung ist ebenso g&uuml;ltig für die Design Studio Versionen 1.6 SP 1 und SP2 (einschließlich 16.2.1).<br/>
Gemäß der SAP Design Studio Roadmap plant SAP eine große Produktänderung und ein Rebranding zu SAP Lumira Studio. Diese Anleitung wird so schnell wie möglich für SAP Lumira Studio aktualisiert.<br/>

<H3>1.3 Installation von Eclipse Mars oder neuer</H3>
Eclipse von eclipse.org f&uuml;r das entsprechende Windows Betriebssystem herunterladen. Ich bevorzuge die <a href="http://www.eclipse.org/downloads/">neueste</a> Eclipse IDE for Java EE Developers. Die heruntergeladene zip Datei einfach dort entpacken, wo Eclipse ausgef&uuml;hrt werden soll. In dieser Anleitung wird Eclipse Mars nach &quot;D:\eclipse\SAPBOAD16SDK&quot; entpackt. Alternative gibt es auch den Eclipse Installer.<br/>

<H3>1.4 Installation von Java 1.7 oder neuer</H3>
Das Java JDK von oracle.com herunterladen. Ben&ouml;tigt wird mindetsens Java 1.7. Ich bevorzuge die Offline Installation und die <a href="http://www.oracle.com/technetwork/java/javase/downloads/index.html">neueste verf&uuml;gbare Version</a> (derzeit Java Platform (JDK) 8u91 / 8u92).<br/>
Die heruntergeladene Datei ausf&uuml;hren und den Anweisungen folgen.<br/>
Danach das Java Installationsverzeichnis in das Eclipse Installationsverzeichnis kopieren und in jre umbennen. Nicht dar&uuml;ber wundern das es ein JDK und keine JRE ist.<br/>

<H3>1.5 Konfiguration von Eclipse</H3>
Eclipse starten. Um einen workspace anzugeben wird Eclipse mit dem zus&auml;tzlichen Kommande -data &quot;&lt;Eclipse for DesinStudio SDK Extension workspace folder&gt;&quot; z.B. -data &quot;E:\BOAD16\SDK&quot; gestartet.<br/>
Sofern SAP DesignStudio entweder mit den Standardeinstellungen oder mit den bislang hier beschriebenen Einstellungen installiert ist, kann die Konfiguration mit 1.5.1 beschleunigt werden.<br/>
Um zu wissen was Schritt f&uuml;r Schritt gemacht werden muss bei 1.5.2 weiterlesen.<br/>

<H4>1.5.1 Schnellkonfiguration</H4>
Um Konfigurationseinstellungen zu beschleunigen, den Inhalt dieses Repositories als Zip - Datei herunterladen.<br/><img src="./images/turboConfiguration1.png" alt="turboConfiguration1.png"/><br/> and in ein Verzeichnis entpacken.<br/><img src="./images/turboConfiguration2.png" alt="turboConfiguration2.png"/><br/>
In Eclipse Import->Import&hellip; ausw&auml;hlen.<br/><img src="./images/turboConfiguration3.png" alt="turboConfiguration3.png"/><br/> General->Existings Projects into Workspace ausw&auml;hlen .<br/><img src="./images/turboConfiguration4.png" alt="turboConfiguration4.png"/><br/> und auf next klicken.<br/>
Das Verzeichnis ausw&auml;hlen, indem der Inhalt der zip Datei des Repositories entpackt wurde.<br/><img src="./images/turboConfiguration5.png" alt="turboConfiguration5.png"/><br/> 
BIAPP-SDK-Extension ausw&auml;hlen und auf finish klicken. Doppleklick auf das Projekt BIAPP-SDK-Extension um den Projekt Inhalt anzuzeigen.<br/><img src="./images/turboConfiguration6.png" alt="turboConfiguration6.png"/><br/>
&Ouml;ffnen der &quot;Window\preferences&quot; .<br/><img src="./images/Eclipse.preferences.png" alt="Eclipse.preferences.png"/><br/>
Im Suchfeld &quot;target&quot; eingeben und danach auf Target Platform klicken .<br/><img src="./images/TargetPlatform1.png" alt="TargetPlatform1.png"/><br/>
Sofern SAP DesignStudio mit den Standardeinstellungen installiert wurde, w&auml;hle designstudio - /BIAPP-SDK-Extension/target.SAP/designstudio.target .<br/><img src="./images/turboConfiguration7a.png" alt="turboConfiguration7a.png"/><br/>
Sofern SAP DesignStudio mit den hier beschriebenen Einstellungen installiert ist, w&auml;hle designstudio - /BIAPP-SDK-Extension/target.Develop/designstudio.target .<br/><img src="./images/turboConfiguration7b.png" alt="turboConfiguration7b.png"/><br/>
Erfolgreich? Dann auf apply klicken und (sofern keine Fehler auftreten) mit OK die preferences verlassen.<br/>
Sofern target designstudio fehlerfrei ist, mit 1.5.4 weitermachen, andernfalls das Projekt BIAPP-SDK-Extension in Eclipse l&ouml;schen (inklusive gespeicherter Dateien) und bei 1.5.2 weiterlesen.<br/>

<H4>1.5.2 Erstellung des generellen Projekts BIAPP-SDK-Extension</H4>
In der View &quot;Project Explorer&ldquo; von Eclipse den Dialog New-&gt;Project &ouml;ffnen .<br/><img src="./images/CreateNewProject1.png" alt="CreateNewProject1.png"/><br/>
General-&gt;Project ausw&auml;hlen.<br/><img src="./images/CreateNewProject2.png" alt="CreateNewProject2.png"/><br/> und auf Next klicken. Den Projektnamen BIAPP-SDK-Extension eingeben und auf finish klicken.<br/>
Wechsle in den Explorer und &ouml;ffne das Installationsverzeichnis von Design Studio. &Ouml;ffne das Unterverzeichnis plugins &ouml;ffnen z.B. &quot;D:\eclipse\DesignStudio\plugins&quot;. 7-Zip oder ein alternatives Tool benutzen um die Datei com.sap.ip.bi.zen.rt.components.sdk_16.0.5.jar (16.0.5 h&auml;ngt von der verwendeten Design Studio Version ab, ggf. nach com.sap.ip.bi.zen.rt.components.sdk*.jar suchen) zu &ouml;ffnen. Das Verzeichnis doc &ouml;ffnen und die Datei sdk.xsd .<br/><img src="./images/7-zip.sdk.xsd.png" alt="7-zip.sdk.xsd.png"/><br/> in das Projektverzeichnis z.B. &quot;E:\BOAD16\SDK\BIAPP-SDK-Extension&quot; kopieren.<br/>
In Eclipse das Projekt BIAPP-SDK-Extension mit refresh aktualisieren .<br/><img src="./images/Eclipse.refresh.png" alt="Eclipse.refresh.png"/><br/> und auf das Projekt BIAPP-SDK-Extension doppelklicken um den Projekt Inhalt anzuzeigen .<br/><img src="./images/Eclipse.sdk.xsd.png" alt="Eclipse.sdk.xsd.png"/><br/>

<H4>1.5.3 Target platform</H4>
In Eclipse die &quot;Window\preferences&quot; &ouml;ffnen .<br/><img src="./images/Eclipse.preferences.png" alt="Eclipse.preferences.png"/><br/>
Im Suchfeld &quot;target&quot; eingeben und danach auf Target Platform klicken .<br/><img src="./images/TargetPlatform1.png" alt="TargetPlatform1.png"/><br/>
Auf &quot;Add&hellip;&quot; klicken um ein neues Ziel anzulegen .<br/><img src="./images/TargetPlatform2.png" alt="TargetPlatform2.png"/><br/>
W&auml;hle eine leere Ziel Definition erstellen aus .<br/><img src="./images/TargetPlatform3.png" alt="TargetPlatform3.png"/><br/>
&Auml;ndere &quot;New Target&quot; in &quot;designstudio&quot;.<br/>
Im Reiter Locations auf &quot;Add&hellip;&quot; klicken, Directory ausw&auml;hlen .<br/><img src="./images/TargetPlatform4.png" alt="TargetPlatform4.png"/><br/> und auf next klicken. Eingabe oder Auswahl des Installationsverzeichnis von Design Studio z.B. &quot;D:\eclipse\DesignStudio&quot; .<br/><img src="./images/TargetPlatform5.png" alt="TargetPlatform5.png"/><br/> und finish klicken. Nochmals finish klicken um den Dialog zu verlassen und mit OK die preferences verlassen.<br/>
Im Projektverzeichnis BIAPP-SDK-Extension einen neuen Ordner erstellen.<br/><img src="./images/TargetPlatform6Opt.png" alt="TargetPlatform6Opt.png"/><br/>, den Namen target.Develop eintragen .<br/><img src="./images/TargetPlatform7Opt.png" alt="TargetPlatform7Opt.png"/><br/> und finish klicken.<br/>
Die Datei der Zielplattform wird im Verzeichnis &lt;Eclipse workspace folder&gt;\.metadata\.plugins\org.eclipse.pde.core\.local_targets<br/> erstellt, z.B. &quot;E:\BOAD16\SDK\.metadata\.plugins\org.eclipse.pde.core\.local_targets&quot;.<br/>
Verschiebe die letzte Datei *.target z.B. 1464541740919.target ins Verzeichnis target.Develop vom Projekt BIAPP-SDK-Extension z.B. &quot;E:\BOAD16\SDK\BIAPP-SDK-Extension\target.Develop&quot; und benenne die Datei in designstudio.target um .<br/><img src="./images/TargetPlatform8Opt.png" alt="TargetPlatform8Opt.png"/><br/>
In Eclipse das Project BIAPP-SDK-Extension mit refresh aktualisieren und auf target.Develop doppelklicken um den Inhalt anzuzeigen .<br/><img src="./images/TargetPlatform9Opt.png" alt="TargetPlatform9Opt.png"/><br/>
Nun erneut die &quot;Window\preferences&quot; &ouml;ffnen.<br/>
Target platform sollte nun vorselektiert sein, andernfalls Target platform &ouml;ffnen.<br/>
W&auml;hle designstudio - /BIAPP-SDK-Extension/target.Develop/designstudio.target .<br/><img src="./images/TargetPlatform10.png" alt="TargetPlatform10.png"/><br/> und mit OK die preferences verlassen.<br/>

<H4>1.5.4 XML Konfiguration</H4>
In Eclipse die &quot;Window\preferences&quot; &ouml;ffnen .<br/><img src="./images/Eclipse.preferences.png" alt="Eclipse.preferences.png"/><br/>
Im Suchfeld &quot;xml&quot; eingeben, dann auf XML Catalog klicken und &quot;User Specified Entries&quot; klicken.<br/><img src="./images/xmlConfiguration1.png" alt="xmlConfiguration1.png"/><br/>
Auf &quot;Add&hellip;&quot; klicken um einen neuen Eintrag anzulegen. Entweder auf &quot;Workspace&hellip;&quot; klicken<br/>,<img src="./images/xmlConfiguration2.png" alt="xmlConfiguration2.png"/><br/>
im Projekt BIAPP-SDK-Extension die sdk.xsd ausw&auml;hlen und mit OK best&auml;tigen.<br/><img src="./images/xmlConfiguration3.png" alt="xmlConfiguration3.png"/><br/>
Oder im Feld &quot;Location&quot; BIAPP-SDK-Extension/sdk.xsd eingeben. Danach unter &quot;Key type&quot; Namespace Name ausw&auml;hlen. Unter Key sollte nun automatisch http://www.sap.com/bi/zen/sdk stehen, andernfalls eingeben.<br/><img src="./images/xmlConfiguration4.png" alt="xmlConfiguration4.png"/><br/>
OK klicken. Unter &quot;User Specified Entries&quot; ist nun der neue Eintrag http://www.sap.com/bi/zen/sdk enthalten.<br/><img src="./images/xmlConfiguration5.png" alt="xmlConfiguration5.png"/><br/>
Mit OK die preferences verlassen.<br/>

<H4>1.5.5 User Libraries Konfiguration</H4>
In Eclipse die &quot;Window\preferences&quot; &ouml;ffnen .<br/><img src="./images/Eclipse.preferences.png" alt="Eclipse.preferences.png"/><br/>
Im Suchfeld &quot;User&quot; eingeben, dann auf User Libraries unterhalb Java Build path klicken.<br/><img src="./images/UserLibraryDesignStudio1.png" alt="UserLibraryDesignStudio1.png"/><br/>
Auf &quot;New&hellip;&quot; klicken um einen neuen Eintrag anzulegen. Im Dialog DesignStudio eingeben.<br/><img src="./images/UserLibraryDesignStudio2.png" alt="UserLibraryDesignStudio2.png"/><br/>
OK klicken.<br/>
Auf &quot;Add External JARs&hellip;&quot; klicken.<br/><img src="./images/UserLibraryDesignStudio3.png" alt="UserLibraryDesignStudio3.png"/><br/>
Das plugins-Verzeichnis von Design Studio sollte angezeigt werden, andernfalls &ouml;ffnen z.B. &quot;D:\eclipse\DesignStudio\plugins&quot;.
Alle Dateien selektieren.<br/><img src="./images/UserLibraryDesignStudio4.png" alt="UserLibraryDesignStudio4.png"/><br/>
OK klicken.<br/><img src="./images/UserLibraryDesignStudio5.png" alt="UserLibraryDesignStudio5.png"/><br/>
Mit OK die preferences verlassen.<br/>

<H4>1.5.6 InstalledJRE Konfiguration</H4>
In Eclipse die &quot;Window\preferences&quot; &ouml;ffnen .<br/><img src="./images/Eclipse.preferences.png" alt="Eclipse.preferences.png"/><br/>
Im Suchfeld &quot;Installed&quot; eingeben, dann auf Installed JREs unterhalb Java klicken.<br/><img src="./images/InstalledJRE1.png" alt="InstalledJRE1.png"/><br/>
Auf &quot;Add&hellip;&quot; klicken um einen neuen Eintrag anzulegen. Standard VM selektieren und Next klicken.<br/><img src="./images/InstalledJRE2.png" alt="InstalledJRE2.png"/><br/>
Auf &quot;Directory&hellip;&quot; klicken.<br/><img src="./images/InstalledJRE3.png" alt="InstalledJRE3.png"/><br/>
In das Installationsverzeichnis von Design Studio z.B. &quot;D:\eclipse\DesignStudio&quot; navigieren.
Den Unterordner jre selektieren und OK klicken.<br/><img src="./images/InstalledJRE4.png" alt="InstalledJRE4.png"/><br/>
Als JRE name DesignStudio eingeben.<br/><img src="./images/InstalledJRE5.png" alt="InstalledJRE5.png"/><br/>
Finish klicken.<br/>
Mit OK die preferences verlassen.<br/>

<H4>1.5.7 Erstellen der Run Application &quot;SAP Design Studio&quot;</H4>
Die Run configurations&hellip; &ouml;ffnen .<br/><img src="./images/RunConfigurations1.png" alt="RunConfigurations1.png"/><br/>
Auswahl von Eclipse application und New .<br/><img src="./images/RunConfigurations2.png" alt="RunConfigurations2.png"/><br/>
&Auml;ndern von New_configuration in Design Studio SDK LOCAL mode .<br/><img src="./images/RunConfigurations3.png" alt="RunConfigurations3.png"/><br/>
&Auml;ndern der Location ${workspace_loc}/../runtime-DesignStudioSDKLOCALmode in ${workspace_loc}/../runtime-SDK .<br/><img src="./images/RunConfigurations4.png" alt="RunConfigurations4.png"/><br/>
Auswahl von com.sap.ip.bi.zen als &quot;run a product&quot; .<br/><img src="./images/RunConfigurations5.png" alt="RunConfigurations5.png"/><br/>
Als execution Environment muss mindestens JavaSE-1.7 ausgew&auml;hlt werden oder z.B. JavaSE-1.8 wie in Abbild RunConfigurations4.png.<br/>
Das Program Argument im Reiter Arguments kann erweitert werden. Der Design Studio workspace wird mit -data &quot;&lt;DesignStudio local mode workspace folder&gt;&quot; z.B. -data &quot;E:\BOAD16\LOCAL&quot; .<br/><img src="./images/RunConfigurations6.png" alt="RunConfigurations6.png"/><br/> &uuml;bergeben. Nun auf Apply klicken.<br/>
F&uuml;r die Entwicklung ist der LOCAL mode gut. Als Zielplattform dienen allerdings die BIPLATFORM, HANA, oder NETWEAVER. Um diese zu unterst&uuml;tzen, wird der Eintrag Design Studio SDK LOCAL mode einfach mit duplicate vervielfacht und LOCAL durch z.B. BIPLATFORM .<br/><img src="./images/RunConfigurations7Opt.png" alt="RunConfigurations7Opt.png"/><br/> im Name und den Program Arguments ersetzt. Nun Apply klicken und sooft wiederholen, wie f&uuml;r HANA und/oder NETWEAVER ben&ouml;tigt wird.<br/>
Derzeit hat die SAP angek&uuml;ndigt nur noch f&uuml;r die BIPLATFORM neue Features zu entwicklen. Begr&uuml;ndet wird diese mit der Aussage, dass 90% die BIPLATFORM nutzen w&uuml;rden. HANA und NETWEAVER werden deshalb nur noch in der maintenance unterst&uuml;tzt. Diese Anleitung behandelt aber nur den LOCAL mode bzw. als Randnotiz auch die BIPLATFORM.<br/>
Wenn alle Run configurations erstellt wurden .<br/><img src="./images/RunConfigurations8Opt.png" alt="RunConfigurations8Opt.png"/><br/> close klicken.<br/>
Im Projektverzeichnis BIAPP-SDK-Extension einen neuen Ordner launch.Develop erstellen.<br/><img src="./images/RunConfigurations9Opt.png" alt="RunConfigurations9Opt.png"/><br/> und finish klicken.<br/>
Die Datei der Run configuraton wird im Verzeichnis &lt;Eclipse workspace folder&gt;\.metadata\.plugins\org.eclipse.debug.core\.launches<br/> erstellt, z.B. &quot;E:\BOAD16\SDK\.metadata\.plugins\org.eclipse.debug.core\.launches&quot;.<br/>
Verschiebe die Datei(en) &quot;Design Studio SDK * mode.launch&quot; z.B. Design Studio SDK LOCAL mode.launch und Design Studio SDK BIPLATFORM mode.launch ins Verzeichnis launch.Develop vom Projekt BIAPP-SDK-Extension z.B. &quot;E:\BOAD16\SDK\BIAPP-SDK-Extension\launch.Develop&quot;.<br/>
In Eclipse das Project BIAPP-SDK-Extension mit refresh aktualisieren und auf launch.Develop doppelklicken um den Inhalt anzuzeigen .<br/><img src="./images/RunConfigurations10.png" alt="RunConfigurations10.png"/><br/>
Um die Favoriten zu organisieren auf dem Run symbol die Option Organize Favorites w&auml;hlen .<br/><img src="./images/RunConfigurations11.png" alt="RunConfigurations11.png"/><br/>
W&auml;hle Add .<br/><img src="./images/RunConfigurations12.png" alt="RunConfigurations12.png"/><br/> und klicke auf den Eintrag Design Studio SDK LOCAL mode und mehr, oder Select all klicken, wie es ben&ouml;tigt wird.<br/><img src="./images/RunConfigurations13.png" alt="RunConfigurations13.png"/><br/>
OK klicken.<br/>
Wenn mehr als ein Eintrag gew&auml;hlt wurde, den Eintrag Design Studio SDK LOCAL mode mit up auf die 1. Position verschieben.<br/><img src="./images/RunConfigurations14.png" alt="RunConfigurations14.png"/><br/>
OK klicken.<br/>

<H4>1.5.8 Test Run Application &quot;SAP Design Studio&quot;</H4>
Klicke auf das Run Symbol um Design Studio SDK LOCAL mode jetzt zu starten .<br/><img src="./images/RunConfigurations15.png" alt="RunConfigurations15.png"/><br/> und um zu sehen das es funktioniert.<br/>
Wenn Design Studio gestartet ist, reicht das schon.<br/>
Herzliche Gl&uuml;ckw&uuml;nsche. Die Vorbereitungen der Entwicklungsumgebung sind beendet, Eclipse und Design Studio arbeiten zusammen.<br/>
