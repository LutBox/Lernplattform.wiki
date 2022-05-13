Welcome to the Lernplattform wiki!

# Namensgebung

- Leerzeichen in den Namen von Ordnern oder Dateien sind mit einem "_" zu ersetzen. **Keine Leerzeilen in den Namen verwenden!** `demo_Datei.txt` `demo_ordner` 

## Java
- Variablennamen sind in **sprechendem deutsch** zu wählen `variablenname`
- Variablennamen sind mit **Kleinbuchstaben** zu beginnen `meinVariablenname`
- JavaBeans und Servlets sind nach den Java Konventionen mit **Großbuchstaben** zu beginnen `DemoJavaBohne.java` `DemoServlet.java`

## HTML
- Seitentitel sind **am Anfang groß** zu schreiben `<title>Seitenname</title>`
- HTML-Dateien sind mit **Kleinbuchstaben** zu beginnen `demo_HTML_Seite.html`

## Dateien

## Ordnerstruktur
- Ordnernamen sind mit **Kleinbuchstaben** zu beginnen `demo_ordner`

# Code-Styles

![Git-Ablauf](https://media.discordapp.net/attachments/812291671303127101/969211692716290098/unknown.png)

# Datenbankschema

## Nutzer

`
/*
 * @author Merlin
 * Tabelle, in der Nutzer mit ihren Daten abgelegt werden koennen.
 */
use thidb;
create table nutzer (
    name varchar(64) primary key,
    email varchar(64) not null,
	punkte int default 0,
    passwort varchar(128) not null,
    admin tinyint(1) not null default 0,
    dateiname varchar(64),
    bild blob);`

### Beladung mit Nutzern
`
/*
 * @author Merlin
 * Beladung der Nutzertabelle mit 3 Administratoren und 3 Demo-Nutzern.
 */    
insert into nutzer (name,email,punkte,passwort,admin,dateiname,bild) values
('admin','-',0,'apw',1,null,null),
('admin2','-',0,'apw',1,null,null),
('admin3','-',0,'apw',1,null,null),
('Kermit','kermit@sesamstrasse.de',0,'npw',0,null,null),
('Susi','susi@sorglos-gmbh.de',0,'npw',0,null,null),
('Hugo','hugo@demo-domain.com',0,'npw',0,null,null);`