Zielbestimmungen

Das Service Technician Support-System dient der einfachen Verwaltung von Maschinen, Service-Technikern und Trouble Tickets sowie deren Zusammenspiel. Es bietet Möglichkeiten zur Erstellung von Trouble Tickets, um so Probleme bei Maschinen zu dokumentieren und deren Behebung einzuleiten, und ermöglicht die Zuweisung von Trouble Tickets zu Service-Technikern. Damit dient das Tool als zentrale Schnittstelle zwischen Managern, welche für die Funktionsfähigkeit von Maschinen verantwortlich sind, und Technikern, welche Wartungs- und Reparaturarbeiten durchführen. Gleichzeitig unterstützt es die Service-Techniker bei ihrer Arbeit durch die Bereitstellung von Informationen zu den jeweiligen Maschinen.

Musskriterien

Die Anwendung muss aus zwei Komponenten bestehen: 
einer Admin-Anwendung um Trouble Tickets zu verwalten und diese den entsprechenden Technikern zuzuweisen. 
eine Web-Anwendung mit einer Management und Techniker Perspektive.
Die Admin-Anwendung muss
als Dynpro realisiert sein 
innerhalb der SAPGui laufen,
Maschinen verwalten, d.h. anlegen, editieren und löschen,
Trouble Tickets für Maschinen anlegen,
Trouble Tickets zu Technikern zuweisen,
Trouble Shooting Manuals verwalten,
verschiedene Übersichten unterstützen
Trouble Tickets für ausgewählte Techniker
Trouble Tickets für ausgewählte Maschinen
Trouble Tickets mit einem bestimmten Status
Die Web-Anwendung muss
als Web Dynpro ABAP, Business Server Pages UI oder SAPUI5 realisiert sein 
auf einem Web Browser laufen
eine Manager Perspektive besitzen, welche
eine Übersicht aller zu einem Techniker zugewiesenen Trouble Tickets vorweist
eine Übersicht aller Trouble Tickets mit einem festgelegten Status vorweist
eine Techniker Perspektive besitzen, welche
eine Übersicht aller Trouble Tickets vorweist
die Details einer ausgewählten Maschine anzeigt
alle verfügbaren Trouble Shooting Manuals anzeigt
den Status eines Trouble Tickets ändern kann
eine Kommentar-Funktion für Trouble Tickets beinhaltet.

Wunschkriterien

Benutzer der Web-Anwendung sehen jederzeit, in welcher Rolle (Techniker/Manager) sie sich aktuell befinden.
Techniker haben die Möglichkeit, zusätzliche Informationen zu bestimmten Maschinen abzulegen und können diese in der Web-Anwendung abrufen und bearbeiten.
Die Anwendung bietet Möglichkeiten zur Verwaltung von Kunden und deren Standorten und ermöglicht es, Maschinen diesen zuzuordnen.
Die Anwendung lässt sich sowohl auf Englisch als auch auf Deutsch bedienen.
Die Anwendung erlaubt eine automatisierte Zuordnung von Trouble Tickets zu Technikern, basierend auf den Kritieren Standort und Arbeitsbelastung.

Abgrenzungskriterien

Techniker haben keinen Zugriff auf die Admin-Anwendung.














Produkteinsatz

Anwendungsbereiche

Die Anwendung dient der Verwaltung von Maschinen, Trouble Tickets und deren Zuweisung zu Service-Technikern. Neben dem Management von Trouble Tickets ist auch die Dokumentation der Historie bestimmter Maschinen ein Anwendungsbereich der Anwendung.

Zielgruppen

Die Anwendung wird von zwei wesentlichen Benutzergruppen verwendet:

Manager sind für die Verwaltung von Maschinen verantwortlich und erstellen Trouble Tickets, wenn eine Maschine einen Defekt aufweist oder gewartet werden muss. Sie haben die Möglichkeit, die Trouble Tickets direkt an einen Service-Techniker zuzuweisen. Manager verwenden hauptsächlich die Admin-Anwendung zur Verwaltung von Trouble Tickets, können in der Web-Anwendung jedoch auch auf einige Informationen zugreifen und diese bearbeiten. In der Web-Anwendung haben sie Zugriff auf alle Trouble Tickets.

Techniker sind für die Umsetzung der in Trouble Tickets dokumentierten Reparaturen, Wartungen und Änderungen verantwortlich. Sie benutzen das System, um die ihnen zugewiesenen Aufträge zu verwalten. Weiterhin bietet ihnen die Anwendung eine Hilfestellung bei der Durchführung von Aufträgen, indem sie Trouble Shooting Manuals für die Maschinen zur Verfügung stellt. Techniker nutzen das System ausschließlich über die Web-Anwendung, kommen also mit der Admin-Anwendung i.d.R. nicht in Berührung. In der Web-Anwendung haben sie nur Zugriff auf die ihnen zugewiesenen Trouble Tickets.

Betriebsbedingungen

Die Anwendung soll sich bezüglich der Betriebsbedingungen nicht wesentlich von anderen Internetdiensten bzw. -anwendungen unterscheiden, d.h.
Betriebsdauer: 24/7 
Wartungsfrei






Produktumgebung

Software

Admin-Anwendung
Client: SAPGui
Server: SAP Application Server, SAP Database Server
Web-Anwendung
Client: Web Browser
Server: SAP Application Server, SAP Database Server

Hardware

Admin-Anwendung
Client: Internetfähiger Rechner, unterstützt SAPGui
Server: Internetfähiger Server
Web-Anwendung
Client: Internetfähiger Rechner
Server: Internetfähiger Server



















Produktfunktionen

Admin-Anwendung

/F0010/ Anlegen von Maschinen: Der Administrator kann neu aufgebaute Maschinen mit den zugehörigen Informationen in das System einpflegen.

/F0020/ Editieren von Maschinen: Der Administrator kann Informationen zu den Maschinen, z.B. das Datum der letzten Wartung, aktualisieren.

/F0030/ Löschen von Maschinen: Über die Admin-Anwendung können abgebaute Maschinen aus dem System entfernt werden.

/F0040/ Anlegen von Trouble Tickets: Über die Admin-Anwendung können Trouble Tickets für Maschinen angelegt werden, welche Anfragen zu Wartungen, Reparaturen und Anpassungen an Maschinen beinhalten können.

/F0050/ Status ändern von Trouble Tickets: Der Administrator kann den Status eines Trouble Tickets ändern (bspw. neu, in Bearbeitung, abgeschlossen, ...).

/F0060/ Zuweisen von Trouble Tickets zu Technikern:  Über die Admin-Anwendung kann ein Trouble Ticket einem Techniker zugewiesen werden. Dieser ist daraufhin für die Umsetzung des Trouble Tickets verantwortlich.

/F0070/ Anlegen von Trouble Shooting Manuals: Zur Maschine gehörende Handbücher, welche den Techniker bei der Lösung von Trouble Tickets unterstützen, können mittels der Admin-Anwendung eingepflegt werden. Dies geschieht in der Regel durch den Upload eines entsprechenden PDF-Dokuments.

/F0080/ Editieren von Trouble Shooting Manuals: Der Administrator kann existierende Trouble Shooting Manuals ändern, indem ein neues PDF-Dokument hochgeladen wird.

/F0090/ Löschen von Trouble Shooting Manuals: Der Administrator kann existierende Trouble Shooting Manuals aus dem System entfernen.

/F0100/ Registrieren von Managern/Technikern: Neue Benutzer (Techniker oder Manager) werden über die Admin-Anwendung angelegt. Dazu müssen der Benutzername und das Passwort des Nutzers eingegeben werden.

/F0110/ Editieren von Managern/Technikern: Benutzerinformationen können über die Admin-Anwendung bearbeitet werden, z.B. zur Änderung des Passworts.

/F0120/ Löschen von Managern/Technikern: Benutzer können über die Admin-Anwendung auch wieder aus dem System entfernt werden.

Web-Anwendung

Allgemein

/F0130/ Anmelden: Über die Anmeldemaske können sich Techniker und Manager im System anmelden.

/F0140/ Abmelden: Der Benutzer kann sich durch den Klick auf die entsprechende Schaltfläche auch wieder vom System abmelden.

/F0150/ Anzeigen von Maschinendaten: Zu jeder im System registrierten Maschine lassen sich sämtlich Daten über die Web-Anwendung ausgeben.

Manager-Perspektive

/F0160/ Anzeigen von Trouble Tickets: Der Manager kann sich in der Web-Anwendung sämtliche im System vorhandenen Trouble Tickets anzeigen lassen.

/F0170/ Filtern von Trouble Tickets: Trouble Tickets können vom Manager nach verschiedenen Kriterien (z.B. Status oder zugewiesener Techniker) gefiltert werden.

/F0180/ Ändern von Trouble Tickets Status: Der Status von Trouble Tickets kann durch den Manager in der Web-Anwendung geändert werden.


Techniker-Perspektive

/F0190/ Anzeigen von zugewiesenen Trouble Tickets: Der Techniker kann sich sämtliche an ihn zugewiesenen Trouble Tickets durch die Web-Anwendung ausgeben lassen.

/F0200/ Filtern von zugewiesenen Trouble Tickets: Trouble Tickets können vom Techniker nach verschiedenen Kriterien (z.B. Status) gefiltert werden.

/F0210/ Ändern von Trouble Tickets Status: Der Status von Trouble Tickets kann durch den Techniker in der Web-Anwendung geändert werden.

/F0220/ Kommentieren von Trouble Tickets: Techniker haben die Möglichkeit, Kommentare zu Trouble Tickets zu verfassen.

/F0230/ Ändern von Maschinendaten: Maschinendaten können in der Web-Anwendung durch den Techniker geändert werden, z.B. nach dem Einbau eines Ersatzteils.

/F0240/ Anzeigen von Trouble Shooting Manuals: Über die Web-Anwendung können benötigte Trouble Shooting Manuals gesucht und detailliert an den Techniker ausgegeben werden.

/F0250/ Editieren von Trouble Shooting Manuals: Der Techniker kann existierende Trouble Shooting Manuals über die Web-Anwendung ändern (z.B. über den Upload eines neuen PDFs). 






























Produktdaten

/D010/ Maschine: Details einer Maschine
ID (eindeutig)
Name
Typ
Baujahr
Installationsdatum
Wartungsdatum
Kunde
Standort
Ansprechpartner
Verantwortlicher Manager
Technische Details
Trouble Shooting Manual

/D020/ Techniker: Benutzerdaten von Technikern
ID (eindeutig)
Vorname
Name
Einsatzort
Qualifikation (Lehrling, Geselle, Meister)

/D030/ Manager: Benutzerdaten von Managern
ID (eindeutig)
Vorname
Name

/D040/ Trouble Tickets: Status und Detail eines Trouble Tickets
ID (eindeutig)
Status (neu, in Bearbeitung, abgelehnt, abgeschlossen, wiedereröffnet)
Erstellungsdatum
Priorität (gering, mittel, hoch, kritisch)
Maschine
Ersteller
Bearbeiter
Fehlerbeschreibung
Kommentare






Produktleistungen

/L010/ Toleranz: Bei fehlerhaften Eingaben kann der Benutzer eine Korrektur der Eingabedaten vornehmen, ohne alle Eingaben wiederholt eingeben zu müssen.

/L020/ Rollen-Rechte-System: Benutzer können nur auf die für sie vorgesehenen Rollen-Rechte-Funktionen zugreifen.

Qualitätsanforderungen



sehr wichtig
wichtig
eher unwichtig
unwichtig
Robustheit
x






Zuverlässigkeit
x






Korrektheit
x






Benutzerfreundlichkeit


x




Portierbarkeit






x
Kompatibilität






x

















Glossar

Manager repräsentieren eine Benutzergruppe des Service Technician Support-System. Sie können Trouble Tickets erstellen und diese Technikern zuweisen. 

Manager-Perspektive ist eine Perspektive innerhalb der Web-Anwendung des Service Technician Support-Systems. Innerhalb dieser können Manager den Fortschritt eines Trouble Tickets überwachen.

Maschine ist ein technisches Gerät, welches für die Durchführung einer bestimmten Aufgabe eingesetzt wird. Maschinen benötigen Wartungen, Reparaturen und Anpassungen, um ihre durchgängige Funktionalität zu gewährleisten.

Rollen-Rechte-System definiert Aufgaben, Eigenschaften und vor allem Rechte eines Benutzers innerhalb des Anwendungssystems.

Service Technician Support-System ist das System zur Unterstützung von Managern und Technikern bei der Verwaltung von Trouble Tickets und der Durchführung von Reparatur-, Wartungs- und Anpassungsaufträgen.

Techniker repräsentieren eine Benutzergruppe des Service Technician Support-Systems. Sie bearbeiten die Trouble Tickets, die sie von Managern zugewiesen bekommen. 

Techniker-Perspektive ist eine Perspektive innerhalb der Web-Anwendung des Service Technician Support-Systems. Innerhalb dieser können Techniker den Status eines Trouble Tickets bearbeiten. 
 
Trouble Shooting Manual beschreibt ein geliefertes Handbuch, welches Informationen zu bestimmten Maschinen enthält und Techniker bei der Wartung und Reparatur von Maschinen unterstützt. Es beinhaltet i.d.R. Informationen zum Aufbau der Maschine oder gängigen Fehlercodes.

Trouble Tickets werden von Managern erstellt und beschreiben Aufträge zur Reparatur, Wartung oder Anpassung von Maschinen. Die Durchführung von Trouble Tickets obliegt den Technikern.



