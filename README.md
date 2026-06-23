# Inleiding tot het Struts 2-framework aan de hand van voorbeelden (2012)

🔗 **Online cursus:**
[https://stahe.github.io/nl-struts2-janv-2012/](https://stahe.github.io/nl-struts2-janv-2012/)

---

## Overzicht

Dit document biedt een **inleiding tot het Struts 2-framework** aan de hand van een stapsgewijze aanpak op basis van voorbeelden.

Struts 2 is een Java-webframework dat het volgende biedt:

* een reeks bibliotheken die worden gedistribueerd in de vorm van **JAR**-bestanden
* een ontwikkelingsraamwerk dat structuur biedt bij het ontwerpen van een webapplicatie

Het doel is om de basisbegrippen van Struts 2 in de praktijk te begrijpen.

---

## Vereisten

Om de voorbeelden te kunnen volgen, is het volgende vereist:

* basiskennis van **Java**
* basiskennis van **webontwikkeling**, met name **HTML**

Aanvullende bronnen zijn beschikbaar op:

* [http://developpez.com](http://developpez.com)

---

## Referenties voor verdere verdieping

Voor meer informatie:

* **[ref1]** Officiële documentatie van Struts 2 (officiële website van het project)
* **[ref2]** *Struts 2 in Action*
  Donald Brown – Chad Michael Davis – Scott Stanlick
  Manning Publishing

In dit document wordt af en toe verwezen naar *Struts 2 in Action* om bepaalde technische aspecten nader toe te lichten.

---

## Leerdoel

Het document is zo opgesteld dat het zonder computer kan worden gelezen.
Er zijn talrijke schermafbeeldingen opgenomen om het begrip te vergemakkelijken.

---

## De rol van Struts 2 in een webapplicatie

Struts 2 komt **uitsluitend in de weblaag** van een typische meerlaagse architectuur voor.

### Algemene architectuur

Een klassieke webapplicatie kan als volgt worden gestructureerd:

### 1️⃣ Weblaag

* Interface met de gebruiker (browser)
* Verwerking van HTTP-verzoeken
* Genereren van antwoorden
* **Struts 2 bevindt zich uitsluitend in deze laag**

### 2️⃣ Bedrijfslaag

* Implementeert de bedrijfsregels
* Voorbeeld: berekening van een salaris, genereren van een factuur
* Maakt gebruik van:

  * gegevens uit de weblaag
  * gegevens uit de database via de DAO-laag

### 3️⃣ DAO-/JPA-/JDBC-laag

* Beheer van de toegang tot gegevens
* DAO: Data Access Objects
* JPA: Java Persistence API
* JDBC: laag niveau toegang tot de database
* JPA fungeert als ORM (Object Relational Mapper)

### 4️⃣ Integratie van de lagen

Kan worden verzorgd door:

* **Spring**
* **EJB3 (Enterprise Java Bean)**

---

## Opbouw van de voorbeelden

De meeste voorbeelden in dit document maken **uitsluitend gebruik van de weblaag** om de nadruk te leggen op Struts 2.

Aan het einde van het document wordt een **volledige meerlaagse webapplicatie** opgebouwd:

* Weblaag
* Bedrijfslaag
* DAO-laag
* JPA-/Hibernate-laag
* Toegang tot de database via JDBC

De bedrijfs- en persistentielagen worden geleverd in de vorm van een JAR-archief, zodat de lezer zich voornamelijk op de weblaag kan concentreren.

---

## Doelgroep

* Java-ontwikkelaars die Struts 2 willen ontdekken
* Studenten in Java-webontwikkeling
* Iedereen die de integratie van Struts 2 in een meerlaagse architectuur wil begrijpen

---

## Auteur

Serge Tahé, Versie 2012

---
