* How to turn off Fiddler breakpoints:

http://stackoverflow.com/questions/12965744/how-to-turn-off-fiddler-breakpoints

* .NET Web.config (caution http://127.0.0.1:8888 will not work when fiddler is turned off, so all .NET application API calls will silently fail):

http://docs.telerik.com/fiddler/Configure-Fiddler/Tasks/ConfigureDotNETApp

<!-- The following section is to force use of Fiddler for all applications, including those running in service accounts -->  <system.net>
 <defaultProxy>
  <proxy autoDetect="false" bypassonlocal="false" proxyaddress="http://127.0.0.1:8888" usesystemdefault="false" />
 </defaultProxy>
</system.net>

* Decryption?