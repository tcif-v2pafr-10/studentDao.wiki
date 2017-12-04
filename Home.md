# StudentDao project

## Inleiding

Dit project gaat stap voor stap uitleggen hoe je goede DAO's maakt (Data Access Object). Uiteindelijk gaan deze DAO's gebruik maken van Hibernate om op een zeer soepele manier data in een database op te slaan en weer ophalen.

## Voorbereiding

Het project maakt gebruik van Maven 3. Download dit framework wanneer je hier nog geen gebruik van hebt maakt. In sommige IDE's is dit standaard opgenomen. Ik maak gebruik van Eclipse, hiervoor is een plugin beschikbaar. Daarnaast heb je relationele database nodig die een JDBC koppeling ondersteund. Ik maak gebruik van MySQL.

## Git Clone

Clone het project naar je local repository en importeer het project in je favoriete IDE. Zorg dat het een Maven project is of wordt. De dependencies worden automatisch opgehaald.

***
clone:

    git clone https://github.com/tcif-v2pafr-10/studentDao.git

checkout in directory:

    git checkout tags/step-1

Zorg dat het een Maven project is of wordt. De dependencies worden automatisch opgehaald.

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

De client is in ons programma `nl.hu.pafr.Main`. Hier zit een simpele main methode in die puur voor testdoeleinden gebruikt wordt. Het is een representant van een hoger gelegen business of service laag (zie software architectuur).

## Step 2

In step-1 hebben we een DAO implementatie gemaakt wat enkel werkt met een lijst in het geheugen. We gaan nu een andere implementatie maken. De interface blijft het zelfde, maar we gaan nu een JDBC implementatie maken van de DAO interface.

We hebben natuurlijk een database nodig om de data in op te slaan en terug te halen. Ik gebruik een MySQL database, de pom.xml is ook op die wijze geconfigureerd. In de root van het project staat een stukje SQL code om de database met twee tabellen te vullen. Het databaseschema in GIT is niet compleet, hieronder de complete versie:

    CREATE TABLE IF NOT EXISTS `student_group` (
        `id` int(11) NOT NULL,
        `code` varchar(20) NOT NULL,
        PRIMARY KEY (`id`)
    ) ENGINE=InnoDB DEFAULT CHARSET=latin1;

    CREATE TABLE IF NOT EXISTS `student` (
        `id` int(11) NOT NULL,
        `number` varchar(10) NOT NULL,
        `name` varchar(40) NOT NULL,
        `email` varchar(40) NOT NULL,
        `student_group_id` int(11) NOT NULL,
        PRIMARY KEY (`id`),
        CONSTRAINT FK_student_group FOREIGN KEY (student_group_id)
        REFERENCES student_group(id)
    ) ENGINE=InnoDB DEFAULT CHARSET=latin1;

Zorg dat je in je RDBMS een database aanmaakt met de naam `pafr`.

![Class Diagram](https://github.com/tcif-v2pafr-10/studentDao/blob/master/blob/dao_model_2.JPG)

Volgens bovenstaande class diagram wordt een tweede implementatie van de DAO interface gemaakt.

Bovenstaande verwerkt in:

    git checkout tags/step-2

## Step 3

In deze stap wordt het domeinmodel met een klasse uitgebreid. We introduceren de klasse `StudentGroup`. Er is een één op ster relatie tussen `Student` en `StudentGroup`. Deze relatie wordt geregeld door een `java.util.ArrayList`.

![Class Diagram](https://github.com/tcif-v2pafr-10/studentDao/blob/master/blob/domain_model_2.JPG)

![Class Diagram](https://github.com/tcif-v2pafr-10/studentDao/blob/master/blob/dao_model_3.JPG)


Bovenstaande verwerkt in:

    git checkout tags/step-3

Op dit punt moeten goed voor ogen houden wie verantwoordelijk is voor de persistentie van de studenten binnen een groep. Stel ik wil een groep opslaan in de database, moet de dao dan ook de geassocieerde studenten in de database opslaan? Er zijn geen eenduidige strategieën voor.

## Step 4

In de DAO implementatie klassen zit veel redundante code om een connectie te maken met een database. Deze code gaan we nu opnemen in een abstracte dao implementatie (`AbstractDaoImpl`).

![Class Diagram](https://github.com/tcif-v2pafr-10/studentDao/blob/master/blob/dao_model_4.JPG)

Bovenstaande verwerkt in:

    git checkout tags/step-4

## Step 5

We gaan nu Jpa en Hibernate introduceren. Hibernate is een implementatie van een ORM framework. ORM staat voor Object Relational Mapping en maakt het werken met objecten i.c.m. een database mogelijk. Queries in HQL zijn object queries en geen database SQL queries. Het lijkt dus als of je met een object georiënteerde database praat. De mapping tussen je domeinmodel klassen en de tabellen in de database wordt geregeld door annotaties binnen je domeinklasse.

We gaan de Dao's volgens de Jpa/Hibernate stijl implementeren. We hebben nu geen JDBC connectie maar een Jpa `EntityManager`.  Dit is een behoorlijk zwaar onderdeel van de Jpa implementatie. De controle over de sessies en transacties vindt in de aanroepende laag plaats. In ons geval in dat de Main klasse (`nl.hu.pafr.client.Main`). In een back-end applicatie wordt dit geregeld binnen de business laag, deze kent de granulariteit van de objecten.

De connectie met de database wordt in een configuratie bestand geregeld. In de source folder `/src/main/resources/` staat 
 het bestand `META-INF/persistence.xml`, hierin is de configuratie voor Hibernate beschreven.

![Class Diagram](https://github.com/tcif-v2pafr-10/studentDao/blob/master/blob/dao_model_5.JPG)

Het spannendste deel van Jpa bevindt zich in de domeinklassen. Hier worden de domeinklasse geannoteerd met Jpa annotaties. De annotatie `@Entity` is de belangrijkste. Deze geeft aan dat objecten van deze klasse door Hibernate behandeld kunnen worden.

In eerdere versies van Hibernate werd de mapping tussen de objecten en de tabellen door xml-bestanden gefaciliteerd. Dit was zeer foutgevoeling, omdat de xml pas runtime geparsed wordt en dus dan ook dan pas de eventuele fouten aan het licht komen. Er is nog wel een xml bestand (`persistence.xml`) nodig om de basale configuratie in op te nemen. Dit bestand staat op het class-path (`src/main/resources/META-INF/persistence.xml`). Naast de standaard JDBC connection strings staat er iets opvallends:

    <property name="hibernate.hbm2ddl.auto" value="create" />

De property geeft Hibernate de opdracht om de tabellen in de database aan te maken, ddl staat voor Data Definition Language. Zie de hibernate documentatie voor andere opties.

Bovenstaande verwerkt in:

    git checkout tags/step-5

## Step 6

Wanneer een domeinmodel uitgebreid wordt moet veel code gekopieerd worden. Voor elke klasse in het domeinmodel moet een interface en implementatie gemaakt worden. Met name voor de implementatie moet veel code gekopieerd worden en aangepast voor de des betreffende klasse. Dus als je goed kijkt is alleen de domeinklasse steeds anders. De rest van de code is exact het zelfde. Dus als je weet om welke klasse het gaat kan je de code volledig hergebruiken. Java generics bieden hier een oplossing voor.

We definiëren een algemene CRUD dao interface, `GenericDao`. In deze interface worden de standaard crud operaties gedeclareerd met een generic parameter `<T>` op interface niveau. De interface declareert alle standaard Dao-operaties op een domeinklasse.

public interface GenericDao<T> {
	T findById(int id);
	void update(T entity);
	void delete(T entity);
	List<T> getAll();
	void insert(T entity);
}

Voor elke domeinklasse gaan we de `GenericDao` extenden en krijgen dan een interface met een type zoals onderstaand voorbeeld van de StudentDao. De declaratie van een Dao specifieke methode moet wel gedaan worden. zoals `getByNumber` specifiek is voor de StudentDao.

public interface StudentDao extends GenericDao<Student> {
	public Student getByNumber(String string);
}

Uiteindelijk wordt de `StudentDao` ook geïmplementeerd, maar niet de standaard methode die gedeclareerd zijn in de `GenericDao`. Deze laatsten worden geïmplementeerd in de `AbstractDaoJpaImpl`.

Alle crud operaties worden in de `AbstractDaoJpaImpl` geïmplementeerd op de Hibernate wijze. Sommige methoden zijn zeer simpel zoals het opslaan van een object:

	public void create(T entity) {
		em.persist(entity);
	}

Het stukje code in de constructor van de AbstractDaoJpaImpl wordt de naam van de Generic `<T>` op gehaald.

	Type t = getClass().getGenericSuperclass();
	ParameterizedType pt = (ParameterizedType) t;
	type = (Class<T>) pt.getActualTypeArguments()[0];

De variabele `type` bevat de naam van de klasse, hiermee kunnen nu ook HQL queries uitgevoerd worden. De `getAll` methode  geeft hier een voorbeeld van:

	public List<T> getAll() {
		List<T> entities = (List<T>) em.createQuery("from "+type.getName()).getResultList();
		return entities;
	}

We hebben nu een abstracte klasse en een interface. Beide gaan we gebruiken (`extends` en `implementends`) in de `StudentDaoJpaImpl`. 

	public class StudentDaoJpaImpl extends AbstractDaoJpaImpl<Student> implements StudentDao {

De generieke methoden zijn al geïmplementeerd wat overblijft is de specifieke methode `getByNumber`. Deze kan als volgt geïmplementeerd worden.

	public Student getByNumber(String number) {
		@SuppressWarnings("unchecked")
		List<Student> students = (List<Student>) em.createQuery("from Student where number=" + number).getResultList();
		if (!students.isEmpty()) {
			return students.get(0);
		}
		return null;
	}

![Class Diagram](https://github.com/tcif-v2pafr-10/studentDao/blob/master/blob/dao_model_6.JPG)

Bovenstaande verwerkt in:

    git checkout tags/step-6

## Step 7

Het domeinmodel wordt verder uitgebreid, wordt vervolgd!
