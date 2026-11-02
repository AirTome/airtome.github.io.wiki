# Changelog

Release 560

- Dark mode support
- Photo view: Zoom with mouse wheel (20%–800%), drag to move, double-click to reset zoom, percentage display
- DHV-XC upload migrated to new API
- Migration to JDK 25
- Adaptation to install4j V13.1
- Universal DMG: Native support for Intel and Apple Silicon in a single file (without Rosetta)
- Libraries updated: JXMapViewer2 2.8.1, JFreeChart 1.5.6, Batik 1.13 → 1.20
- Look and feel updated to FlatLaf 3.7.2: Consistent, modern interface on Windows/Mac/Linux
- Log: uncaught exceptions (including those on the UI thread) now include a stack trace
- Increased contrast of map overlays
- Umlauts now display correctly in all languages
- IGC import: C-records with special characters, umlauts, or names longer than 32 characters were completely discarded
- Date selection calendar: Weekday headers, month names, and date formats now follow the program language
- Sorting in the flight log: if the destination file was already in use, MoveFile would abort; the flight would still receive a new flight number and thus point to another flight’s file
- XContest upload: previously reported “Your flight has been submitted” even in the event of a gate error
- OLC passwords: The key file is now moved along when the data directory is relocated
- Airspace import: Entries whose polyline could not be constructed no longer remain in the list
- Duplicating a flight omitted maxgforce (set only during IGC import): The copy permanently displayed 0.0 g; airspace data is now also copied
- Fixed a bug in PDF export
- The “Check Airspace Violation” feature now returns a result with a completion dialog
- Standardized English labels
- Updated the OLC settings dialog; password fields now display plain text when the button is clicked
- Normal saving no longer blocks the UI thread, ensuring the progress dialog actually renders
- Input is disabled while saving
- CSV export: split fields with special content, all tags are now in a single column, comma instead of period for German, month before day for English
- The “OLC Multipliers” menu had no effect


18.11.2025 Release 559
- Fixed map tile server

14.05.2024 Release 556
- AirTome crashed during start when invalid tileserver is configured

19.02.2024 Release 555
- Fixed map tile server

08.05.2023 Release 554
- Plots are now averaged using moving average function
- Bugfix: Removal of a bug that could cause the OLC upload to fail
- Bugfix: harness info wasnt transfered during copy flight function

25.01.2022 Release 551
- Default values harness and UTCCorrection not set
- Bugfix 1.1.2022 is not week 53/2022 
- Preventively update j4log to reload4j
- Update manufacturer ID for DHV XC

20.04.2021 AirTome R544
* When importing more than one flight IGC-files were not found always

17.02.2021 AirTome R543
* Harness entry added
* Bugfix concerning value change for multiple flights
* Bugfix Restore Icon

29.09.2020 AirTome R537
* Bugfix concerning editing multiple waypoints
* Bugfix PDF Export not working

02.09.2020 AirTome R533
* Switch to Airtome.github.io
* New Tag: Ski
* Flights without IGC: Correct Editor display
* Switch to skalable SVG Icons - sharper rendering with high resolution displays
* Enlarge icons size from 16 to 20 Pixels
* If flight area is completed, the combo box of start- and landing site is filled with 
   the fitting entrys from the waypoint database

24.01.2020 AirTome R521
* Switch from Java 8 to Java 11
* Added Java Runtime to Windows/MacOS/Linux installer
* All Map Tile Provider should work again
* Added Debug Log Messages
* Command Q should work now for newer MacOS
* chart legends can be hidden
* Increased Backup Size to 9
* Fixed: Standard settings could not be saved

24.05.2019 AirTome R503
 * Use md5 for duplication check during import
 * Speed Threshold to determine start/landing can be set manually
 * Flights can be uploaded to more than one olc at the same time
 * Calculation of height gain is done on averaged height values (5s)
 * new language ukraine
 * Added XCCup 
 * Min/MaxVario/MaxGForce from Skytraxx IGC will be extracted during import
 * New Column MaxGForce
 * AirTome will start now with maximum window size
 * Fixed: XContest OLC Upload
 * Fixed: Wrong year could make statistic window very slow
 * Fixed: Import IGC files with short HF entrys (HFFXA100)

11.01.2019 AirTome R490
* BUG: No map position marker was shown in highest zoom level
* BUG: Airspaces will be shown again in height diagramm if you start manually the airspace violation test
* Added: The airspace violation tag can be set manual in the editor pane
* Added: Parse and View Skytraxx G-Acceleration Data
* Added: New PDF Layout ww-A4-UTC (Wolfgang Wiesebrock)
* Added: Landingtime and Heightdifference added to CSV export
* Added: Export IGC can now export a cutted version of the flight

27.04.2018 AirTome R485
 * Added Difference Height Start/Landing in Flightlist, FlightEditor and PDF-Export
 * Added LandingTime UTC in FlightList and PDF-Export
 * Airspace Detection during import and over manually activation (not anymore during loading flights)
 * Fixed Tileserver address
 * Fixed Show Task Marker
 * BUG: language couldn't be set manually anymore
 * BUG: Fixed Error when loading flightbook with different flight number 
 * BUG: Fixed Error when moving data directory

17.08.2017 AirTome R479
* Airspace Visualisation Height Diagramm 
* Detection of Airspace Violation 
* Symbol for Airspace Violation in Flightlist

18.04.17 AirTome R469
* BUG: OLC Settings not always saved
* BUG: DHV XC Upload fixed 
* Added landing time UTC 
* fixed OpenTopoMap 
* Increased minimal Java Version to 8

17.10.16 AirTome R465
* Change DHV XC Upload to UTF-8 coding
* Show pdf layout filename in layout selection dialog
* New PDF Layout (Martin Piehslinger)
* BUG: Autocorrect would not allow to change capital and small initial letters
* BUG: Failed IGC import with empty lines
* IGC import with UTF-8 coding (instead ISO-8859-1)
* Change AirTome website from http://airtome.bitbucket.org to https://airtome.bitbucket.io 

05.07.16 AirTome R463

* New Airspace Overlay powered by www.openaip.net
* New Tag Checkflight
* New IGC HFDTEDATE format supported
* Waypoints defined in the map view get height value from ARCINFO heigh data (if installed)
* Waypoint height can also be retrieved from the waypoint database view via rightclick menu
* Thermal/Skyways Overlay fixed 
* HikeBike TileServer adress fixed

12.04.16 AirTome R460

* New OLC Server: XCAustralia, Paraglidingforum
* Data directory can be moved
* Directoy chooser adapts to screen size
* Added country to waypointlist
* Fontsize can be changed
* Updated brandnames for xc server
* Bugfixes


4.01.16 AirTome R454

* New weather tags
* BUG: compatible with year 2016


10.11.15 AirTome R452

* Groundhandling can now be entered with a leading G as flightnumber: for example G1, G102, ...
* Groundhandling added in statistic
* Search Box now hides not matching flights in list. Is is now a real filter box and not a selection box.
* It is now possible to add pictures via weblink
* CSV export shows leading zeros
* Add echo class as start type
* UTC correction can set as standard (if no internet connection is available)
* BUG: Flighteditor: MinVario field minimumwidth 
* BUG: PDF export shows flighnumber with three digits
* BUG: PDF export shows text again
* BUG: wrong month UTC correction
* BUG: Chronological resort - consider start time 


30.6.15 AirTome R441

* Added OpenTopoMap (thanks to Tobias)
* PDF Export works now with kyrillic letters
* Waypoint Import/Export
* Multiwaypoint edit 
* Bugfix: import wrong airspace format
* Bugfix: transmit XContest wrong glidertype


27.02.15 AirTome R434

* Installer works with OSX Yosemite (Oracle Java 7 or higher)
* Reorganisation of site database, therefore much faster import of igc files for large databases
* DHV site database moved to waypoint database (therefore you have to reimport the database)
* Function to add an launch/landing site from flight editor to waypoint database
* Database filter field
* Multi-waypoint edit in database window
* New function to show selected waypoints in map view
* Read Waypoints in CUP format
* Export selected or all waypoints in WPT format
* BUG: GPX Import
* BUG: Hillshade tileserver works again


9.12.14 AirTome R425

* Waypoint window and elementary administration
* Waypoints are shown in map
* Waypoints can be created in map (right mouse button)
* Start- and Landingtime can be assigned from diagram view
* Flight without IGC can now have a distance
* Flight without IGC are assigned start height/landing heights from dhv database 
* Vario Min/Max can be edited with comma
* "+" button to open new views
* Airspaces are shown in height diagramm
* Autocompletion Combobox
* Correction in airspace drawings
* Added start type Trike
* BUG: Empty messagebox if flightbook is write protected
* BUG: Numberformatexception
* BUG: Correct codepage for dhv xc
* BUG: Sorting/Hiding rows in flightlist
 
22.6.14 AirTome R406

* DHV-XC and XContest support
* Thermal and skyways overlays by thermal.kk7.ch in map view (only for available zoom steps)
* Possibility to renumber flights chronologically
* Added simple gps point filter for outliers
* BUG: Wrong week calculation
* BUG: Change of start time now changes min/max vario

30.4.14 AirTome R392

* Ability do define default values
* Option to import new IGC files/flights only
* Function to import IGC files from folder recursive
* Function to export IGC file(s)
* Flights without IGC files can have a flight distance
* Flights without IGC files can have start coordinates: Breitenberg (47.546915 10.558988) and are shown in map window
* Flights without IGC files: Start coordinates can be assigned in map window
* Flight number is shown in map window
* New Foldechooser dialog
* Comments in CSV export are surrounded with "", line breaks are removed
* If there is no settings.xml, the default window configuration is saved as quick window layout
* BUG: IGC files with one data point

11.02.14 AirTome R380

* CSV Export
* Possibility to Hide/unhide columns in flightbook table
* flight copy function

11.12.13 AirTome R375

* BUG: Error when adding a new flight when a flight without IGC file in flightbook exists

17.11.13 AirTome R371

* Show Task Info in IGC-Files (CRecords)
* Use existing start/landing place info for new flights
* BUGs: Concerning flights with start UTC <0.00 and landing >0.00

16.10.13 AirTome R363

* Dutch language file (Thanks to Maarten Swart)
* BUG: OpenAir format
* Internal code restructuring

29.04.13 AirTome R356

* Charset detector for airspace files
* Automatic UTC is now working again
* Copy Flightbook function added
* Possibility to add PNG and GIF images to flights
* BUG: Fix for some minor problems concerning airspace files
* BUG: Strange vario values if height values was zero


01.02.13 AirTome R349

* Airspace export in openair format 
* BUG: Changing an entry for more than one flight could remove flight tags
* BUG: After import of DHV gelaendedatenbank, the corresponding menu wasn't enabled


18.01.13 AirTome R336

* DA Records in openair files are now supported
* Bug: Using more than one flightbook could damage flightbook


14.11.12 AirTome R332

* Check for Updates at Startup
* New Installer
* PDF layout: simple list
* PDF files are now much smaller
* Statistic: New field: "Total" 
* BUG: Layoutfiles are now correctly loaded


19.10.12 AirTome R312

* PDF-Export with various layouts
* All additional data files (openair files, dhv database, pdf layout, height data) are now located in airtome.userdir
* Additional data files (openair files, dhv database, height data) can be imported via menu
* Last selected flight will be selected at next start
* New data fields: Height over start, min vario, max vario
* Automatic timezone via AskGeo is working again
* Tabs with Icons
* IP V4 as default
* New log format (switchable debug info)
* Window for log messages
* Automatic calculation of olc data during igc import
* Airspace parser is more error robust
* IGC file import is more error robust
* Various smaller bug fixes


6.7.12 AirTome R281

* !!! New fileformatversion=1.3: Data loss if an flightbook is opened in a previous AirTome release
* Parsing I-Records in IGC
* Speed panel shows wind speed, indicated air speed, true air speed (if available in igc file)
* New panel 'heading' shows flight heading (plus wind direction and magnetic heading if available)
* New tags: Rigid and flexible Wing
* IGC files with fractional time logpoints (<1s) are now supported
* Save button can now save external on disc
* Changing flight date by UTC is now supported
* During opening a flightbook or importing igc, the last directory is opened first
* Added check for consistent olc data
* Changed mouse wheel zooming in diagramms (only zoom time) for faster navigation
* BUG: Saving images into datacontainer did not call a gui refresh
* BUG: Fixed GoogleEarth numeration


9.05.12 AirTome R273

* Generate map tiles from srtm data for offline use
* Revised maptile engine
* Missing tiles will be marked with a red cross
* AirTome will close correctly when exiting with Command-Q (OSX)
* New Openair files for 2012: germany and france
* BUG: Statistic window was not shown when year<1900 or >9999
* BUG: Paths with blanks should work now


21.03.12 AirTome R254

* Color coded flighttrack: Speed, Height, Vario, Distance
* Offline Maps via Tile Caching
* AirTome moved from Origo to BitBucket
* Tablesort with two keys possible (for example: date and starttime)
* Bugfixes (Google Earth, Redraw, Missed saving, ...)


28.01.12 AirTome R235

* Filterbox for Flight selection
* Change of saving model: Not every change will be saved immediately. This makes AirTome much faster with large flightbooks.
* JPEGS are not stored zip-compressed in flightbook. This saves time.
* Flightbooks can be 'backuped' at loading if function is enabled
* Several bugfixes


25.11.11 AirTome R222

* Implementation of Tags
* Added country and landing place
* UTC and OLC calculation now possible for multiselected flights
* Added warning when loading a flightbook with an older version of airtome
* BUG: statistic calculation was wrong
* BUG: multiselected flights can now be assigned an empty field
* BUG: error in GoogleEarth Export when a flight without IGC file is selected
* BUG: error in GoogleEarth Export when using special characters
* BUG: some translation fixes \\


03.11.11 AirTome R214

* GoogleEarth Implementation
* Possibility to use Quick Layout Buttons (or Shortcuts Alt1 - Alt4)
* Labels in the statistic diagramm are now sorted
* Combobox in editor view shows now left part of line (if the line is too long)
* Statistics for „Site+Launch site“ added
* UTC Settings can now be changed when more than one flight is selected
* AirTome „Update Reminder“ is now on May 2012
* BUG: Changes in editorpanel weren't immediately saved
* BUG: First flight did not change when editing multiple flights in editor
* BUG: JComboBox needs two clicks when editorwindow was not active
* BUG: Click on X in the infowindow closed AirTome \\


19.10.11 AirTome R204

* Spanish Language added (Thanks to Wolfgang and Martha Gilits)
* Different Tileserver for map display added
* Zoom by doubleclick with left and right mousebutton (for laptop user)
* Size of fileselectorbox with preview corrected
* When selecting large amounts of flight, airtome only draws flights when confirming a button
* BUG: language switching was buggy
* BUG: In some cases AirTome couldn't find dhvgelaende.gpx under Linux
* BUG: Photo was not shown always when switching to map display
* BUG: Airspace could disappear from map


22.8.11 AirTome R195

* editor: first lines in commentary field is shown when selecting a flight
* rearranged menu
* drag and drop for all windows
* current flightbookname is now shown in frame window
* heightgain is calculated on flight part between start and landing
* photo preview window (unfortunately no access to windows native fileselector)
* photos: external link now possible
* photos: timeshift during add function now possible
* photos: look for photos for all flights in a selected folder (slow)
* diagram: cut flight with mouse from diagram
* diagram: relative/absolute time switch for diagrams
* diagram: save button for statistics window
* map and diagram: unicolor line when selecting more flights
* map: ruler
* map: set zoom and position on flight part between start and landing
* map: olc-data can be switched on and offflightlist: new formatting in flightlist for decimal numbers
* flightlist: column with row number (you need to delete tsettings.xml)
* flightlist: colored
* BUG: extern programs could block access to flightbook
* BUG: no reset for maximal flightnumber
* BUG: empty flightbook could not be opened
* BUG: could not sort by „photo“ in flightbook list
* BUG: no directories were shown in save/restore layout
* BUG: access problems for temporary file during photo adding
* BUG: exception during wrong date in IGC-file
* BUG: no fallback to english for unknown locale  \\


5.8.11 AirTome R173

* statistic modul
* language can be selected manual
* diagrams can be moved and zoomed like the map, selection is still available while pressing the CTRL (Mac:ALT) Button
* olc multiplier can now be edited
* outlier in igc-data is fixed when igc-data with baro and gps data is available
* comment-field in editorpanel is now always visible
* progressbar will not appear anymore continously on top of all windows
* progressbar is shown during olc calculation and selection of many flights
* display supporter
* translation errors corrected
* donate link

23.7.11 AirTome R156

* BUGFIX: IGC-File Import bei Compeo+ klappt nun
* Im Editorpanel werden Änderungen nun mit Return oder bei Fokuswechsel übernommen
* ToolTips in Diagrammen hinzugefügt
* Wird nur ein Flug ausgewählt, so wird auf der Zeitachse die Lokal angezeigt (nicht die Flugzeit)
* Einblendungen von Bilder, Luftraumdaten und der Gelaendedatenbank im Kartenfenster werden nicht mehr außerhalb des Kartenfensters gezeichnet
* Luftraumdaten für Zylinder (Kreise) werden auch eingeblendet, wenn die Maus über dem Rand positioniert wird
* Durchschnittsgeschwindigkeit wird aus OLC-Strecke und Flugzeit berechnet
* Diagramme werden schön „resized“
* Start und Landung werden automatisch erkannt und können manuell über Startzeit und Flugzeit angepasst werden. Der Flugbereich des Tracks wird in den Diagrammen farbig hinterlegt.
* OLC-Berechnung erfolgt nur noch auf dem Flugbereich des Tracks
* Motorschirm, E-Start und Groundhandling als Startart hinzugefügt
* Steuerzeichen in IGC-Files werden ausgefiltert
* OLC-Berechnung optimiert und fehlerbereinigt \\


9.7.11 AirTome R144

* BUGFIX: AirTome sollte nun auch ohne Administratorrechte laufen

8.7.11 AirTome R143

* Filterung von Ausreißern in den IGC-Daten
* Unterstützung von ARCinfo ASCII Höhendaten
* OLC Berechnung und Darstellung
* Unterstützung von geogetaggten Photos
* Geotagging von Photos über Exif-Zeit und Korrektur über Zeit-Shift
* Diverse Geschwindigkeitsoptimierungen
* Antialiasing als Option abschaltbar (Geschwindigkeit)
* AirTome Daten werden nun in ein gemeinsames Verzeichnis airtome.userdir abgelegt
* OpenAir Luftraum Parser stabiler
* Reduzierte Logpunktanzahl als Option (Geschwindigkeit)
* Einbindung der DHV-Geländedatenbank

3.6.11 AirTome R87M

* Installationsprogramm
* Mehrere Flüge können gleichzeitig ausgewählt und verglichen werden
* "Floating" Luftraumanzeige an den Eckpunkten eines Luftraums
* Umlaute in Airspace-Dateien ermöglicht
* Maus muss im Diagramm nicht mehr genau auf der Kurve positioniert werden um die Position in der Kartenansicht zu zeigen
* Auch ohne setting.xml und tsetting.xml vernünftiges Startlayout
* Diverse Bugfixes

23.5.11 AirTome R65M

* Erste (halb)öffentliche Betaversion
