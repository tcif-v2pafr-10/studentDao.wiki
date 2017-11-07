# StudentDao project

## Inleiding

Dit project gaat stap voor stap uitleggen hoe je goede DAO's maakt (Data Access Object). Uiteindelijk gaan deze DAO's gebruikmaken van Hibernate om op een zeer soepele manier data is een database op te slaan en weer ophalen.

## Voorbereiding

Het project maakt gebruik van Maven 3. Download dit framework wanneer je hier nog geen gebruik van hebt maakt. In sommige IDE's is dit standaard opgenomen. Ik maak gebruik van Eclipse, hiervoor is een plugin beschikbaar.

## Git Clone

Clone het project naar je local repository en importeer het project in je favoriete IDE.

## De initiële projectstructuur

Het project heeft een aantal bestanden in de "root":
* pom.xml (het Maven configuratie bestand)
* pafr_db.sql (initiëel databaseschema)

Daarnaast zijn er een aantal mappen, source/main/java is de belangrijkste. Hier staan de java class-files. Maven zet source/main/java standaard op het build path. Hier binnen zijn de packages met de class-files.

## Class-files

### package pafr.model
In dit package staan de klassen:
* Student
* StudentGroup

De classes zijn geïmplementeerd volgens onderstaand class diagram.

![Class Diagram](https://github.com/tcif-v2pafr-10/studentDao/blob/master/blob/Class_Diagram_Pafr_01.jpg)

Deze twee klassen zijn onderdeel van het domeinmodel.
