<h1 align="center"># MUTHO</h1>
<h4 align="center">Reasoner to use: HermiT 1.4.3.456</h4>

[Italian] (https://github.com/pro-memoria/mutho/wiki) | English

Welcome to the official implementation of the mutho ontology (music and theater ontology) developed by Promemoria Group.
This ontology serves to collect information about the plays.
The information collected ranges from the composer of the work, the participating dancers, the geographical location where the work was held to the costume designers and much more.

# Index
- [Distinctive traits](#distinctive-traits)
- [Reasoner To Use](#reasoner-to-use)
- [Description Ontology and External Components](#description-ontology-and-external-components)
  - [Classes](#classes)
  - [Data Properties](#data-properties)
  - [Object Properties](#object-properties)

## Distinctive traits

Ontology has been developed through references to external ontologies.

It should be noted that the ontology from which we took our cue for development is Doremus Ontology (DOing REusable MUSical data).
This ontology is used to catalogue and record information regarding music (author, genre, duration, etc.).
Based on existing ontologies such as FRBR (Functional Requirements for Bibliographic Records) and CIDOC, an ontology that describes the domain of cultural heritage from a museum perspective.
As in the case of Doremus Ontology, references to external ontologies such as FRBR, schema.org, FOAF, lukeBlaney have been used.

## Reasoner To Use

Reasoner to use: HermiT 1.4.3.456

Automatic reasoning, integrated into ontology editors such as Protégé in the form of plugins, performs important functions for editing ontologies.
Not only does it allow the user to check for possible inferences on ontology, and in particular on the individuals that make up its A-Box, but it also supports the design and editing of ontology itself as a set of classes and properties (T-Box).
As far as the automatic reasoning on the classes is concerned, the reasoner is able to make inferences on the hierarchy of the classes and to identify and signal possible inconsistencies.
In the context of individuals, automatic reasoning is used to automatically place an individual in the class implied by its characteristics.
Also in this case the reasoner is able to recognize eventual inconsistencies as for instance that concerning the impossibility for an individual to belong to two classes declared as disjointed.

## Description Ontology and External Components

The macro-entities (classes of ontology) identified are: Creative Work, Endeavour, Agent, Interpretation, Place, Responsible Entity, Season, Subject.

FRBR is an ontology useful to give a semi-formal representation of bibliographic information.
Some classes and relationships have been imported from this ontology, such as the Endeavour class (which represents any product of artistic or creative enterprise).

External ontology FOAF (acronym for friend of a friend) is mainly used to describe people, their activities and relationships with other people and objects.
Some classes and relationships have been imported from this ontology, such as the Organization class.

The external ontology schema.org is a structured data markup scheme supported by search engines, born from Google, Yahoo! and Microsoft. Thanks to this scheme, search engines will be able to better understand the information on web pages.
Schema.org has therefore been used to facilitate the availability of ontology data from the main search engines.
From this ontology some classes and relationships have been imported, such as the Organization class (set as equivalent to the Organization class of the external FOAF ontology).

We also imported some classes and relationships from the external ontology provided by the author Luke Blaney used to describe and organize data about the plays.
Some classes and relationships have been imported from this ontology, such as the Season class (which describes the concept of season in the production of plays).

### Classes
- [Creative Work](#creative-work)
- [Endeavour](#endeavour)
- [Agent](#agent)
- [Interpretation](#interpretation)
- [Place](#place)
- [Responsible Entity](#responsible-entity)
- [Season](#season)
- [Subject](#subject)

### Creative Work : 
Concept imported from schema.org and represents the most general type of creative work, including books, films, photographs, software programs. This concept has been set as equivalent to Work imported from the ontology frbr.

### Endeavour : 
![Endeavour](https://github.com/pro-memoria/mutho/blob/master/img/Endeavour.PNG)
Concept imported from the ontology frbr and serves to describe the different aspects of artistic works that might interest the user.
It presents as subclasses Expression, Item, Manifestation and Work, also imported from the ontology frbr.
We focus for a few moments on the 4 listed subclasses, which are of fundamental importance for the modeling enclosed in the ontology. As we can see from the related image, different equivalence constraints are expressed that define more precisely the 4 subclasses.
The constraints specified for the Expression class indicate that an expression is the specific intellectual or artistic form that a work assumes each time it is "realized". The expression includes, for example, the specific words, phrases, paragraphs, paragraphs, etc. resulting from the creation of a work in the form of text, or the particular sounds, phrases, etc. resulting from the creation of a musical work.
The constraints specified for the Item class, on the other hand, indicate that an Item may represent a single specimen of an event. The entity defined as an element is a concrete entity. In many cases it is a single physical object (e.g., a copy of a monograph in a volume, a single audio cassette, etc.). However, there are cases where the entity defined as a physical object comprises more than one physical object (e.g., a monograph published as two separately bound volumes, a recording on three separate compact discs, etc.).
The Manifestation class, on the other hand, is represented as the physical incarnation of an expression of a work. The entity defined as manifestation includes a wide range of materials and formats. As an entity, the manifestation represents all physical objects that have the same characteristics, both in terms of intellectual content and physical form.
Finally, the Work class represents, through equivalence constraints, the corresponding concept as a distinct intellectual or artistic creation. A work is an abstract entity; there is no single material object that can be indicated as a work. We recognize the work through the individual realizations or expressions of the work, but the work itself exists only in the commonality of contents between the various expressions of the work. For example, when we speak of Homer's Iliad as a work, our point of reference is not a particular acting or text of the work, but the intellectual creation behind all the various expressions of the work.
These subclasses in turn present other Production subclasses imported from the ontology lukeBlaney, Performance, Act, Part, Track.

### Agent:
![Agent](https://github.com/pro-memoria/mutho/blob/master/img/Agent.PNG)
Concept imported from foaf Ontology and represents the concept of agent, moreover, as we can see from the related image, two subclasses have been introduced, Person (equivalent to the classes Person of w3.org and Person of schema.org) and Organization (equivalent to the classes Orgnization of schema.org and Corporate Body of frbr), both imported from the ontology foaf.


### Interpretation: 
![Interpretation](https://github.com/pro-memoria/mutho/blob/master/img/Interpretation.PNG)
It represents the concept of interpretation and has been extended through the subclasses Instrument, Role and Character Portrayal (it represents the character interpreted in the work).
The Character Portrayal class also has two equivalence constraints: one obliges the individual to play at most one character in that work and the second requires that the performance be included in at least one endeavour.

### Place : 
![Place](https://github.com/pro-memoria/mutho/blob/master/img/Place.PNG)
Class used to represent the concept of place, has as subclass the Building class that represents the concept of building.

### Responsible Entity : 
![Responsible Entity](https://github.com/pro-memoria/mutho/blob/master/img/ResponsibleEntity.PNG)
Concept imported from the ontology frbr and represents those responsible for the intellectual or artistic content, production and physical dissemination or custody of any enterprise. The concept presents the CorporateBody class of the ontology frbr and Person of the ontology w3.org as subclasses and the same equivalence relationships represented in the subclasses of the Agent concept.

### Season : 
Concept that serves to represent the seasons of the works.

### Subject : 
![Subject](https://github.com/pro-memoria/mutho/blob/master/img/Subject.PNG)
Concept imported by frbr and serves to represent an additional set of entities that act as subjects of works. It has as subclasses concepts and objects also imported as frbr.


## Data Properties

In the image on the right we can see the data properties chosen to best describe the domain.
As usual, some of these data properties have been imported from external ontologies.
From schema.org we imported :
* additional name
* birthDatedeathDate
* dateCreated
* datePublished
* description 	
* FamilyName
* Genre
* givenName
* birthPlace
* deathPlace
* sameAs


From WikiData instead we imported :
* catalogCode
* Instrumentation
* Tonality	
* Voice type

## Object Properties
We show in the following images the list of object properties included in the ontology.

![OBJProp1](https://github.com/pro-memoria/mutho/blob/master/img/objprop1.PNG)
![OBJProp2](https://github.com/pro-memoria/mutho/blob/master/img/objprop2-1.PNG)
![OBJProp2](https://github.com/pro-memoria/mutho/blob/master/img/objprop2-2.PNG)
![OBJProp3](https://github.com/pro-memoria/mutho/blob/master/img/objprop3.PNG)
