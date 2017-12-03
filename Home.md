# StudentDao project

## Inleiding

Dit project gaat stap voor stap uitleggen hoe je goede DAO's maakt (Data Access Object). Uiteindelijk gaan deze DAO's gebruik maken van Hibernate om op een zeer soepele manier data is een database op te slaan en weer ophalen.

## Voorbereiding

Het project maakt gebruik van Maven 3. Download dit framework wanneer je hier nog geen gebruik van hebt maakt. In sommige IDE's is dit standaard opgenomen. Ik maak gebruik van Eclipse, hiervoor is een plugin beschikbaar.

## Git Clone

Clone het project naar je local repository en importeer het project in je favoriete IDE.

***
clone:

    git clone --branch step-1 https://github.com/tcif-v2pafr-10/studentDao.git

checkout in directory:

    git checkout step-1

## De initiële projectstructuur

Het project heeft een aantal bestanden in de "root":
* pom.xml (het Maven configuratie bestand)
* pafr_db.sql (initiëel databaseschema)

Daarnaast zijn er een aantal mappen, source/main/java is de belangrijkste. Hier staan de java class-files. Maven zet src/main/java standaard op het build path. Hier binnen zijn de packages met de class-files.

## Step 1

We stellen een zeer simpele applicatie voor met een domeinmodel met slecht één klasse.

## Class-files

### package nl.hu.pafr.model
In dit package staat de klasse:
* Student

De klasse is geïmplementeerd volgens onderstaand class diagram.

![Class Diagram](https://github.com/tcif-v2pafr-10/studentDao/blob/master/blob/domain_model_1.JPG)

Deze klasse is onderdeel van het domeinmodel.

### package nl.hu.pafr.dao
Dit package is onderdeel van de data access layer. Hier worden de Dao's gedefinieerd. In  eerste instantie werken we met in in memory datastore. Maar als eerste gaan we interfaces maken die op een abstract niveau de toegang tot de data definiëren. Dus je stelt je zelf de vraag welke opraties je met de data wilt uitvoeren. Meestal zijn dit de CRUD operaties plus wat extra zoekfuncties. Zie de class files voor de interfaces:
* StudentDao

### package nl.hu.pafr.dao.memory
Nu is gedefinieerd wat we met de data willen doen. In de implementatie van deze interfaces gaan we bepalen hoe we het gaan doen. In eerste instantie wordt dus gewerkt met een simpele in memory datastore. De implementaties hiervan zijn:
* StudentDaoImpl

![Class Diagram](https://github.com/tcif-v2pafr-10/studentDao/blob/master/blob/dao_model_1.JPG)

## Step 2



