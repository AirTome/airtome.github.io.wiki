# Kurzanleitung

AirTome ist ein elektronisches Flugbuch für Gleitschirm- und Hängegleiterpiloten. Da ich unter den bereits existierenden Lösungen nicht das finden konnte, was ich suchte, habe ich kurzerhand mein eigenes Flugbuch geschrieben. Vielleicht findet jemand „meine“ Flugbuchlösung ebenfalls interessant. AirTome stelle ich kostenlos zur Verfügung.

## Features 
* Portabilität
* Alle Daten aller Flüge in einer Datei zusammengefasst - einfaches Backup
* Kein proprietäres Datenbankformat, alle Daten sind auch ohne Programm lesbar
* Einfache Bedienung
* Flexibles Fenstersystem
* Betriebssystemunabhängig (Java Runtime 11 oder höher nötig)
* Flüge können aus IGC-Dateien oder per Hand angelegt werden
* Task-Darstellung (wenn Daten als CRecord im IGC-File vorliegen)
* Kartendarstellung (online und offline per Cache)
* GoogleEarth Anbindung
* Luftraumdarstellung mit Hilfe von OpenAir Dateien
* Diagramme wie Entfernung,Höhe,Vario,Geschwindigkeit,Flugrichtung, Windrichtung, Windgeschwindigkeit, ...
* Statistikmodul
* OLC-Berechnung
* Unterstützung von Höhendaten im ARCInfo Format (Zusatzdownload erforderlich, siehe [FAQ](https://github.com/AirTome/airtome.github.io/wiki/FAQ_german) )
* Unterstützung der DHV Geländedatenbank (Zusatzdownload erforderlich, siehe [FAQ](https://github.com/AirTome/airtome.github.io/wiki/FAQ_german) )
* Wegpunkte-Datenbank
* Hinzufügen von Bildern zu jedem Flug (werden über die Aufnahmezeit oder ein vorhandenes Geotagging ortskodiert)
* Auswahl und Vergleich von mehreren Flügen
* Multilingual (momentan deutsch, englisch, spanisch, ukrainisch und holländisch)
* Drag&Drop Unterstützung
* Automatische und manuelle Schnittfunktion
* PDF, IGC und CSV Export
* Luftraum Export
* IGC Upload für DHV-XC, XContest, XCAustralia, XCCup und Paraglidingforum

## Screenshots 
Bilder finden sich [hier](https://github.com/AirTome/airtome.github.io/wiki/screenshots)

## Anleitung bzw. FAQ 
Für AirTome gibt es (noch) keine echte Anleitung. Wichtige Informationen, die nicht selbsterklärend sind, finden sich in der [FAQ](https://github.com/AirTome/airtome.github.io/wiki/FAQ_german).

## Fehler und Verbesserungsvorschläge
Fehler, Verbesserungsvorschläge und Wünsche bitte über den [IssueTracker](https://github.com/AirTome/airtome.github.io/issues) oder per Mail melden.

## Download 
AirTome benötigt Java Runtime Version 11 oder höher. Erhältlich [(hier)](https://adoptopenjdk.net/index.html?variant=openjdk11&jvmVariant=hotspot) oder 
[(hier)](https://www.azul.com/downloads/zulu-community/?version=java-11-lts)).  

AirTome kann auch über die Kommandozeile gestartet werden: java -jar airtome.jar

Der Download zur aktuellen Version findet sich [hier](https://github.com/AirTome/airtome.github.io/releases).

## Lizenz und Spenden 
AirTome ist Freeware und steht kostenlos zur Verfügung. Wem AirTome gefällt und mir ein Landebier ausgeben möchte, kann das in Form einer PayPal Spende über diesen Link tun: [Donation](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=J999BR66JGTE4). Jeder Supporter wird namentlich erwähnt. Ich freue mich über jede Art der Anerkennung.


AirTome darf nur auf dieser [Webseite](https://airtome.github.io) zum Download angeboten werden. Bitte gegebenenfalls einen Link setzen. Eine Verbreitung gegen Entgelt ist untersagt. Ich übernehme keine Haftung für Schäden, die durch die Benutzung von AirTome entstehen.

## Danksagung 
Vielen Dank an Uli Straßer für die freundliche Bereitstellung seiner IGC-Dateien und Photos für das Beispiel Flugbuch `flightbook example.fb.zip`.

Vielen Dank an den DHV für die Erlaubnis die Geländedatenbank in AirTome einzubinden.

Spanische Übersetzung von Wolfgang Gilits.

Holländische Übersetzung von Maarten Swart.

Ohne die folgenden Bibliotheken wäre Airtome nicht möglich geworden:  
**JfreeChart** / Copyright 2000-2009, by Object Refinery Limited and Contributors / Licensed under LGPL  
**Docking Frames** / Copyright 2010 Benjamin Sigg / Licensed under LGPL 2.1 / Source code available [here](http://dock.javaforge.com)
**Simple XML Serilization** / Copyright 2020 Niall Gallagher niallg@users.sf.net / Licensed under the Apache License, Version 2.0  
**TrueZIP Virtual File System Library** / Copyright 2009 Christian Schlichtherle / Licensed under the Apache License, Version 2.0  
**FileDrop** / Copyright by Robert Harder / Released as Public Domain  
**Swingx 1.6.1 und Swingx-ws 1.0** / Copyright© 2005-200? Sun Microsystems / Licensed under LGPL 2.1 / Source code available [here](http://swinglabs.org/)    
**Apache Commons IO** / Copyright 2002-2010 The Apache Software Foundation / Licensed under the Apache License, Version 2.0  
**Metadata Extractor** / Copyright Drew Noakes / Licensed under the Apache License, Version 2.0  
**Openstreetmaps** / Copyright © OpenStreetMap Contributors / Lizenz: Creative Commons BY-SA 2.0  
**KML Framework** / Copyright © Eivind Bøhn / Licence: New BSD License  
**PDF Clown** / Copyright © Stefano Chizzolini / Licensed under LGPL / [Link](http://clown.stefanochizzolini.it)  
**Apache log4j** / Copyright The Apache Software Foundation / Licensed under the Apache License, Version 2.0  
**Install4j** / Copyright ©  ej-technologies GmbH / [Link](http://www.ej-technologies.com/products/install4j/overview.html)  
**juniversalchardet** / Copyright ©  Mozilla / Licensed under LGPL / [Link](http://http://code.google.com/p/juniversalchardet)  
**jmovie-db** / Copyright © Lars Albrecht / Licence: New BSD License  
**DirChooser** / Copyright © Rana Bhattacharyya / Licensed under the Apache License, Version 2.0  
**HTTP Components** / Copyright © The Apache Software Foundation / Licensed under the Apache License, Version 2.0  
**GSon** / Copyright © Google Inc. / Licensed under the Apache License, Version 2.0  
**Jasypt** / Copyright © Daniel Fernández / Licensed under the Apache License, Version 2.0  
**Batik** /  Copyright The Apache Software Foundation / Licensed under the Apache License, Version 2.0 

New BSD License can be obtained [here](http://www.opensource.org/licenses/bsd-license.php)  
LGPL License can be obtained [here](http://www.gnu.org/copyleft/lgpl.html)  
Apache 2.0 License can be obtained [here](http://www.apache.org/licenses/LICENSE-2.0)  

