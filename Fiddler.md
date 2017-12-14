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
* Fiddler: 
     * replay request button;
     * xml mode (does not show the whole line, but has tree structure);
     * raw mode (can scroll the whole line, but still inconvenient => better to copy to notepad which new lines break turned on);
     * breakpoints;
     * capturing all event (**on|off by pressing F12**);
     * Highlight requests (**ctrl+1, ctrl+2, ..., ctrl+6**);
     * **Important:** Using K3Diff from fiddler to compare requests;
     * Export requests/responses as *.saz;

Known issues: fiddler may contain extra characters in requests/responses, this happens because requests is too large and it is split into sequential chunks of data (these connection characters are displayed in fiddler);


***

### FIDDLER ENABLE REQUEST AUTHENTICATION
https://stackoverflow.com/a/16350063