# B2B Transporter [![GitHub issues](https://img.shields.io/github/release/conuti-das/b2btransporter.svg)](https://github.com/conuti-das/b2btransporter/issues)

Informationen zum Transport System für die B2B by Practice entwickelt von [ConUti](http://conuti.de) 

## Allgemeines 

Der Transport ist eine Webapplikation, die es ermöglicht ausgewähltest B2BbP Customizing zwischen B2BbP Landschaften zu transportieren. Die Landschaften werden 

![](https://github.com/conuti-das/b2btransporter/blob/master/CBTS1.png)
![](https://github.com/conuti-das/b2btransporter/blob/master/CBTS2.png)

Sowohl Slave, als auch Master sind eine identische eigenständige Webapplikation, die auf dem Play Framework 1.4.x basiert und als Exploded WAR ausgeliefert wird. Der Transporter persistiert mit den JPA und HIBERNATE Funktionen, die das Framework liefert. Damit ist die Datenbank die Schnittstelle zur B2BbP, die durch das B2B Datenbankschema vorgegeben ist. Änderungen am Schema sind mit minimalem Aufwand umsetzbar. Diese Architektur ermöglicht ein einfaches, B2B unabhängiges Deployment der Anwendung

![](https://github.com/conuti-das/b2btransporter/blob/master/CBTS3.png)

## Übersicht Entwicklungsstand

Die aktuellen Entwicklungen sind hier zu finden : (https://huboard.com/conuti-das/b2btransporter#/)

[![GitHub issues](https://img.shields.io/github/issues/conuti-das/b2btransporter.svg)](https://github.com/conuti-das/b2btransporter/issues)[![GitHub issues](https://img.shields.io/github/issues-closed/conuti-das/b2btransporter.svg)](https://github.com/conuti-das/b2btransporter/issues)

[![Stories in Ready](https://badge.waffle.io/conuti-das/b2btransporter.svg?label=bug&title=bug)](https://huboard.com/conuti-das/b2btransporter#/) [![Stories in Ready](https://badge.waffle.io/conuti-das/b2btransporter.svg?label=enhancement&title=Enhancment)](https://huboard.com/conuti-das/b2btransporter#/)

## Update auf Version 1.40 von Version 1.3x 

Vor dem Update sollten alle Tabellen gelöscht werden und der Installer erneut ausgeführt werden (siehe Installation)

## Installation

### Datenbankverbindung einrichten

Tomcat stoppen. Kopieren der b2bbp-engine.xml im Verzeichnis Tomcat/conf/Catalina/localhost/ und speichern unter cbts.xml. Anpassung des Pfades in der Datei von b2bbp-engine auf cbts.Falls der ctbs Master in einer separaten Datenbank arbeiten soll, müssen beim CBTS Master hier entsprechend die Zugangsdaten zu dieser DB angegeben werden.

Beispiel cbts.xml : 

```
<Context path="/cbts" reloadable="true" crossContext="true">
    <Resources
        cachingAllowed="true"
        cacheMaxSize="100000"
    />
		  <Resource name="jdbc/b2bbp"
						auth="Container"
						type="javax.sql.DataSource"
						factory="org.apache.tomcat.jdbc.pool.DataSourceFactory"
						driverClassName="org.postgresql.Driver"
						url="jdbc:postgresql://localhost:5432/b2b"
						username="admin"
						password="***"					 
						maxActive="100" 
						maxIdle="10" 
						maxWait="-1"
						 />
				  
						
</Context>
```

## Versionen

# 1.40 (24.05.2017)

*  


# 1.39 (19.05.2017)

#3 Fehler beim Löschen von Transportaufträge _bug_ 

#2 Transportitem Editor _enhancement_ 

#1 Detail Ansicht verschlanken _enhancement_ 
