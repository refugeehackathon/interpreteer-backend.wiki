This page contains a write up of our investigation towards using Sahana Eden

Resources from the [Eden documentation](https://flossmanuals.net/sahana-eden/):

[Technical Overview](https://flossmanuals.net/sahana-eden/technical-overview/):

| Component | Technology | Notes |
| ------------- | ------------- | ------------- | 
| Web Server | Apache | Other web servers can also be used, such as Cherokee. |
| Web Application Framework | Web2Py |  |
| Programming Language | Python & Java Script |  |
| Database | MySQL, PostgreSQL, or SQLite | MySQL, PostgreSQL, and SQLite are supported. Other databases should be usable without major additional work since Web2Py supplies many connectors. |
| Operating System | Linux (Debian recommended) | Windows and Mac OS X are possible, but only recommended for single-user environments. |

UNFORMATTED INFO FOLLOWS...

Application 	Sahana Eden 	
Web Application Framework 	Web2Py 	
Programming Language 	Python & Java Script 	
Database 	MySQL, PostgreSQL, or SQLite 	

MySQL, PostgreSQL, and SQLite are supported.

Other databases should be usable without major additional work since Web2Py supplies many connectors.
Operating System 	Linux (Debian recommended) 	Windows and Mac OS X are possible, but only recommended for single-user environments.


Deployment questions

    Is it going to be accessible to the public? Is ALL of the data accessible?

    How many users will be accessing the system at once?

    Will it be used only internally within a single organization or across multiple organisations?

    Will there be different types of users? What different data will they be able to access and modify?

    Will new users need to be approved? By who? 

    What languages will your users need to access Sahana Eden in? 

    Will users need training to effectively use Sahana Eden?

    What support will your users need? How will this support be provided?



interessante Features (infos hier: http://sahanafoundation.org/products/eden/):
    Organization Registry
    Project Tracking
    Human Resources
    Mapping
    Messaging


API
https://flossmanuals.net/sahana-eden/web-sevices/ 
"Web Services in Sahana Eden are implemented as a RESTful API"
data delivered in S3XML or JSON

Custom modules
https://flossmanuals.net/sahana-eden/building-a-new-application/



Questions and Answers:
    Q: Wie können wir Eden in unserer App nutzen?
    A: 

    Unser Backend wegwerfen und auf Eden als Backend umsteigen

    Unser Backend behalten und von dort aus auf Eden Funktionalität zugreifen

    
    Q: Welche Vorteile brächte uns die Nutzung von Eden als Backend?
    A: 

    Umfangreiches Messaging Modul

    eingebaute Nutzerverwaltung (verschiedene Nutzergruppen)

    Evtl leichtere Integrierbarkeit mit anderen Projekten

    
    Q: Was ist notwendig um unser Backend durch Eden zu ersetzen?
    A:

    Abbildung unserer Modelle nach Eden (sollte eigentlich schon da sein)

    Frontend auf REST API von Eden umstellen


    Q: Wie gestalten wir unsere Demo für Montag?

    A: Frontend tweaken und nichts umstellen.