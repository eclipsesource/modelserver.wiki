### Checkstyle configuration

Window > Preferences > Checkstyle > Global Check Configurations > New

* Type: Project Relative Configuration
* Name: modelserver-checkstyle
* Location: /com.eclipsesource.modelserver.parent/.checkstyle/checkstyle-checker.xml

Set as Default > Apply and Close

### Formatter configurations

Window > Preferences > Java > Code Style >

* Formatter > Import .checkstyle/checkstyle-formatter.xml > Apply and Close
* Organize Imports > Import .checkstyle/codestyle.importorder > Apply and Close

### Autoformatting [Optional]

Window > Preferences > Java > Editor > Save Actions:
* [x] Perform selected actions on save
* [x] Format source code - Format all lines
* [x] Organize imports