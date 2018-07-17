![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)

# New features and Improvements
### version 1.2.5 (BETA)
* New fixed minimum size for the search panel in the main page.
* Added dynamic focus between the tree section and the search results, just move the mouse on the specific section and scroll.
* Added forced focus on the search field so to don't loose it when moving the mouse through the various sections.
* Added the auto-selection ability with a single click (or ctrl+a) for the text fields present under the term definition panel and the search field.
* Added Interpreting and checking tool functions under the tools drop down item in the main menu:
  * Install ICT: automatically download, if not present, or install the Interpreting and checking tool
  * Update ICT db: extract the MTX catalogue and manage it in a custom way for the ICT. The result is a lighter (because it cuts off useless data) and update excel file (because it use the catalogue used by the Catalogue browser) in compare with the previous version. 
  * Launch ICT: launch the Interpreting and checking tool directly from the Catalogue browser without needed to open it from the specific installation path.
* Added the ability to directly open the descriptive window for a specific term in the tree panel by simply duble clicking on it.
* Modified some behaviors following the common standard (such as, "x" to close the window and "ok" to continue the operation).
* Ability to remove parent terms if adding facet terms which are child of them (when describing a term).
* Solved UI inconsistency:
  * New reorganized descriptive window
    * New composite for the buttons
    * Removed useless code and the close button
  * New background color
  * Used a standard window information for all the voices under the about main menu drop down list.
* New "View EFSA browser release notes" voice under the about main menu. It is useful to know everytime what is new with the latest version.
* Auto update the version number of the release notes based on the configuration file.
* Fixed the recreation of a parent term if adding a facet inside another group of facet (descriptive window).
* Fixed a bug which causes the program to crash if a user tries to close it before the catalogue was completely loaded.
* Fixed a bug which was permitting to continue the export operation (from main menu) even if the close button was pressed.
* Removed different bugs and warnings from the source code.

### version 1.2.4
* New release notes window when an update occurs
* Ability to surf the main page even if other pages are opened (useful especially from the descriptive window).
_Note that in some particular windows the user is not able to surf the main one._
* New back and forward buttons (removed)
* New goto voice from the term information panel (removed)