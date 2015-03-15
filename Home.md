###**EmScript: the Eclipse plugin for BMC Control-M 8**  

![](https://cloud.githubusercontent.com/assets/7884375/6657737/a51f1e76-cb54-11e4-9613-d76bad9bce7b.png)

EmScript is the Eclipse plugin for BMC Control-M(/Enterprise Manager) 8. Currently it is at the (very) early version but can be useful if you need to (re-)edit Control-M XML files. Due to limitations of the Control-M/EM's official API for Java (and Web Service Interface also), the plugin uses Control-M/EM utilities (which usually reside in the bin folder of the Control-M/EM). The utilities are required for the XML Import/Export.

After the plugin installation of this version you can make Eclipse projects of the new kind. You have a few new wizards:
- EmScript Control-M Project
- (EmScript) Control-M Job Folders from Control-M/EM (XML "importer")
- (EmScript) Control-M Job Folders to Control-M/EM (XML "exporter")

The EmScript-type projects have the additional set of settings (Properties -> Control-M Settings).

Please test the plugin, send me any issues and proposals, but please be lenient. Thank you.

The plugin is available from the [GitHub](https://github.com/thomeo/emscript/releases).

TODO:

- A lot of stuff can be made (and be expected/needed), but before that  
**some donations would be very welcome ;-) :-)**