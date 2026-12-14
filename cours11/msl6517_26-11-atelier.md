<style display="none">
.flex-1 {
  flex: 1;
}
.flex-1-5 {
  flex: 1.5;
}
#ouvroir {
  position: relative;
  right: 10%;
}
#cieco {
  max-width: 50%;
  position: relative;
  left: 5%;
}
#udem {
  margin-top: 0;
  position: relative;
  bottom: 15%;
}
.reveal h3 {
  margin-top: 1em;  
  }
.reveal .logos {
  margin-top: 2em;
}
</style>

# Inventaire et traitement des données

### MSL6517 – automne 2026

Zoë Renaudie

https://studium.umontreal.ca/course/view.php?id=351279

/** Notes **/
Contenu vient en partie du cours d'Emmanuel Château-Dutier

===vvvvvv===

<!-- .slide: class="text-small" -->
| Semaine  | Séance      | Thème                                                        | TP rendu                    |
| -------- | ----------- | ------------------------------------------------------------ | --------------------------- |
|          |             | ~~Introduction~~                                             | ~~Présentation → 14 sept.~~ |
| 14 sept. | S1          | ~~Présentation générale des enjeux numériques dans les musées~~ | ~~TP1 → 21 sept.~~          |
| 21 sept. | S2          | ~~La documentation muséale~~                                 | ~~TP2 → 28 sept.~~          |
| 28 sept. | S3          | ~~La gestion de collection : inventaire, normes, modèles métiers~~ | ~~TP3 → 05 oct.~~               |
| 05 oct.  | S4 (async.) | ~~Les interfaces publiques et catalogues en ligne~~              | ~~TP4 → 12 oct.~~               |
| 12 oct.  | S5 (async.) | ~~La notion de métadonnées~~                                     | ~~TP5 → 26 oct.­­~~               |
| 19 oct.  |             | ~~Semaine de lecture~~                                       |                             |
| 26 oct.  | S6          | ~~Données structurées, langages documentaires et thesaurus~~     | ~~TP6 → 02 nov.~~               |
| 02 nov.  | S7          | ~~Open GLAM : Open data et Open Content~~                        | ~~TP7 → 09 nov.~~              |
| 09 nov.  | S8          | ~~Modélisation de données~~                                      | ~~TP8 → 16 nov.~~               |
| 16 nov.  | S9          | ~~Le modèle relationnel~~                                        | ~~TP9 → 23 nov.~~               |
| 23 nov.  | S10         | ~~Les ontologies dans le domaine patrimonial~~                   | ~~TP10 → 30 nov.~~              |
| 30 nov.  | S11         | Éthique des données et pérennisation                         |                             |
| 07 déc.  | S12         | L'intelligence artificielle et les enjeux du traitement des données |                             |
| 21 déc.  |             | **Rendu du travail final**                                   |                             |

===vvvvvv===

???
Présentation du débat et trigger warning

---


## Déroulement

- 16h00-16h15 Phase de préparation 

- 16h15-16h45 Cas 1 : Numérisation d'objets sacrés

- 16h45-17h15 Cas 2 : Cartels controversés

- 17h30-18h00 Cas 3 : Plateforme collaborative

- 18h00-18h20 Synthèse collaborative

- 18h20-18h50 Retour réflexif

???
(5 min pres + 5 min de prépa + 15 min de débat + 5 min de synthèse)

---
### CAS 1

Institution : Musée d'anthropologie régional (financé par des fonds publics)

Collection : 340 objets cérémoniels de la Nation Anishinaabe, collectés entre 1880 et 1920 par des anthropologues et des missionnaires. La collection comprend :

- 85 objets liés à des cérémonies d'initiation (certains réservés aux hommes, d'autres aux femmes)  
- 52 objets de la Société Midewiwin (médecine traditionnelle)
- 120 objets d'usage quotidien mais décorés de symboles spirituels
- 83 autres objets (outils, vêtements, contenants)

Projet actuel : Le musée a obtenu une subvention de 250 000$ pour numériser l'ensemble de la collection en haute résolution (images 3D, multispectral). Le directeur souhaite publier toutes les images sous licence CC0 (domaine public) sur une plateforme internationale accessible mondialement.

Développement récent : Le conseil de bande de la communauté Anishinaabe locale a appris le projet via les médias sociaux et demande une rencontre urgente. Plusieurs aînés ont exprimé leur malaise face à la diffusion publique d'objets sacrés.

---
### CAS 2

Institution : Musée des Beaux-Arts et d'Histoire (fondé en 1892)

Situation : Lors d'une visite scolaire, des élèves autochtones et leur enseignante remarquent plusieurs cartels et notices en ligne contenant des termes qu'ils jugent offensants :

- Tableau "Portrait d'Indien" (1885) : Le terme "Indien" est jugé désuet et offensant
- Sculpture "Squaw et son enfant" (1910) : Le terme "squaw" est considéré comme une insulte misogyne
- Photographie "Sauvages en costume traditionnel" (1923) : Le terme "sauvages" est explicitement raciste
- Collection "Arts primitifs" : Cette catégorisation perpétue une hiérarchie coloniale

Base de données : Sur 45 000 notices, environ 380 contiennent une terminologie problématique. Ces notices ont été créées entre 1892 et 2010, par différents conservateurs.

Controverse : L'enseignante publie un article sur les réseaux sociaux dénonçant le musée. Des médias reprennent l'histoire. Le conseil d'administration demande une action immédiate.

---

### CAS 3
Institution : Réseau de 8 musées régionaux collaborant avec 12 communautés autochtones

Projet : Création d'une plateforme numérique collaborative inspirée du RRN, permettant :

- L'annotation des notices par les membres des communautés
-  L'ajout de contenus multimédias (vidéos d'aînés, enregistrements audio de langues, récits oraux)
-  La correction d'erreurs dans les métadonnées existantes
-  L'application de TK Labels pour signaler les restrictions d'accès

Collections concernées : 12 000 objets, dont 40% contiennent des informations sensibles ou incomplètes

Désaccords émergents :
- Les musées veulent conserver un contrôle éditorial final
- Les communautés demandent un droit de modification directe et la possibilité de restreindre l'accès
- Certains chercheurs craignent que les restrictions limitent la recherche
- L'équipe technique propose une blockchain pour tracer toutes les modifications
- Un organisme de financement exige que les données restent ouvertes (pas de restrictions)

---
## Synthèse

???
Cas 1 :

Autochtone : surpris et decu : Vous avez des objets collectés sans consentement, et vous voulez les diffuser librement ? C’est un manque de respect envers nos traditions et nos aînés. Suvention = projet a ete monté donc, mais vous n’avez pas consulté la communauté à ce moment.

Musée : Excuses. Aurais du fait une demarche de participation. Trouver compromis et travialler ensemble. Nous voulons rendre ces objets accessibles à tous pour l’éducation et la recherche. Nous ne cherchons pas à offenser, mais à partager le patrimoine. 
Patrimoine culturel vs 
1ere suggestion : mettre la collection en ligne. pour que tout le monde puisse y acceder. PAs de photos ? Mais devraient au moins le noms pour savoir ou sont les objets. 

Open GLAM : on a bcp d'argent public, donc on doit rendre accessible. rituels : sont la moitié de la communauté. 

DROIT : Legalement le droit de mettre en photo. 

Communauté : Opposition. Exige droit de veto. 
Diffusion : Argent public pour la numerisation, mais pas pour la diffusion. comment elle va etre formulée. engager un consultant avec cet argent. Poste fréquentation régulier. Consultations rémunérées.  

DROIT : principes ethiques. 

Commuauté : inventaire des objets de la collection. Consultations. Information. 

OpenGLAM : impact culturel. Chercheurs. 

Chercherus : derrogation pour certains chercheurs. 


CONCLU : Niveaux de collaboration. 


COLLECTIONS VOLÉS


Cas 2 :
Public : demande la correction immédiate des termes offensants dans les cartels et notices. Et tout ce qui se passe. 

Autochtone : ces termes sont offensants et doivent être corrigés immédiatement. Ils perpétuent des stéréotypes nuisibles et montrent un manque de respect envers nos cultures.

Musée : excuses. Nous n’avions pas l’intention d’offenser. Nous allons réviser les cartels et notices concernés en collaboration avec des représentants autochtones pour garantir un langage respectueux et approprié. Retirer temporairement des exposition en attendant la révision. 

Autochtone : veut participer a la revision.

Juridique : Pas d'obligation légale de changer les termes historiques, mais recommande de le faire pour des raisons éthiques et de relations publiques. 

Public : Contre les woke et le revisionisme autochtone. 

Autochtone : Ne veut pas effacer ces termes coloniaux mais recontextualiser ces termes ! Education importante. Appel creation de nouveau poste.

Musée : propose de mettre code qr sur cartel avec changement de titre. Avoir de l'info sur l'ancien titre. 

Publi : critique du code qr. 

Chercheurs : importance de documenter l'évolution du langage et des perceptions culturelles.


Cas 3 : Trouver solutions de compromis.
Autochtone : Collaboration egalitaire : Fondé un comité de gouvernance mixte avec des représentants des musées et des communautés autochtones. Parité 12 personnes communauté/12 autres partis. 
Pour gérer les connaissances. Les TK labels. Pour superviser la plateforme. 

Musee : communauté bonne idée mais 24 personnes pour prendre des decisions peut etre problematiques. Votes donnés à moins de personnes. 
Decider sur un vocabulaire, une ontologie commune. Créer une ontologie pour tout.s. 

Chercheurs : representants des musées devraient etre les intervenant premier sur les bases de données pas les directeurs. 

OpenGLAM : Plusieurs niveaux de securité : Musées aurait plus de controle sur certaines données. Les communauté et chercheurs pour modifier et ajouter de info. 

Musée : Communauté qui decide de l'officiel. Musées propriétaires des collections. Il faut que le musée est le dernier mot ?

---

## Compte rendu – Études de cas

**Thème : diffusion, description et gouvernance des collections autochtones**

### Contexte général

La discussion porte sur les enjeux éthiques, juridiques et politiques liés à la diffusion numérique, à la description et à la gouvernance des collections autochtones conservées dans les musées, notamment dans un contexte de financement public et de démarches Open GLAM. Trois cas ont été examinés afin d’identifier les conflits, les positions des parties prenantes et les pistes de compromis.

---

## Cas 1 – Diffusion en ligne de collections autochtones collectées sans consentement

### Positions exprimées

**Communauté autochtone**

* Exprime une forte surprise et une déception face à la volonté du musée de diffuser librement des objets collectés sans consentement.
* Considère cette diffusion comme un manque de respect envers les traditions, les aînés et les protocoles culturels.
* Souligne que la consultation aurait dû avoir lieu dès le montage du projet financé par des subventions.
* Exige un droit de veto sur la diffusion et demande un inventaire complet des objets concernés.
* Revendique des consultations formelles, régulières et rémunérées, ainsi que l’embauche d’un consultant issu de la communauté.

**Musée**

* Présente des excuses et reconnaît l’absence de démarche participative en amont.
* Affirme la volonté de trouver des compromis et de travailler conjointement avec la communauté.
* Met de l’avant les objectifs d’accessibilité, d’éducation et de recherche.
* Propose une première solution : mise en ligne de la collection avec un accès minimal (noms des objets et localisation), sans images.

**Open GLAM**

* Rappelle que les collections ont bénéficié de financements publics, ce qui implique une responsabilité d’accessibilité.
* Souligne l’impact culturel et scientifique de l’ouverture des données pour les chercheurs et le public.
* Reconnaît toutefois que certains objets, notamment rituels, concernent directement une partie de la communauté.

**Cadre juridique**

* Indique que, légalement, le musée a le droit de diffuser des images.
* Souligne cependant l’importance croissante des principes éthiques et de la responsabilité institutionnelle.

**Chercheurs**

* Demandent la possibilité de dérogations ou d’accès restreints pour la recherche, même si la diffusion publique est limitée.

### Conclusion – Cas 1

Un consensus émerge sur la nécessité de **niveaux différenciés de collaboration et d’accès**, combinant inventaire partagé, consultation structurée, reconnaissance du droit de regard des communautés et modulation de la diffusion selon les usages (public, recherche, communauté).

---

## Cas 2 – Termes offensants dans les cartels et notices

### Positions exprimées

**Public**

* Demande la correction immédiate des termes jugés offensants dans les cartels, notices et dispositifs de médiation.

**Communauté autochtone**

* Dénonce des termes hérités du vocabulaire colonial, perçus comme offensants et porteurs de stéréotypes.
* Insiste sur une correction immédiate, tout en précisant qu’il ne s’agit pas d’effacer l’histoire mais de **recontextualiser** ces termes.
* Souligne l’importance de l’éducation et propose la création d’un poste dédié à ces enjeux.

**Musée**

* Présente des excuses et reconnaît le problème.
* Propose de réviser les cartels et notices en collaboration avec des représentants autochtones.
* Envisage le retrait temporaire des objets de l’exposition le temps de la révision.
* Suggère l’ajout de codes QR permettant d’afficher à la fois le nouveau titre et l’ancien, accompagné d’une contextualisation.

**Cadre juridique**

* Précise qu’il n’existe pas d’obligation légale de modifier les termes historiques.
* Recommande néanmoins ces changements pour des raisons éthiques et de relations publiques.

**Autre partie du public**

* Exprime une opposition à ce qu’elle perçoit comme du « révisionnisme » ou une approche « woke ».
* Critique notamment l’usage des codes QR comme solution de médiation.

**Chercheurs**

* Soulignent l’importance de documenter l’évolution du langage, des catégories et des perceptions culturelles dans le temps.

### Conclusion – Cas 2

La solution privilégiée repose sur une **recontextualisation critique** des termes coloniaux, combinant correction visible, conservation des titres historiques à des fins de recherche et médiation explicative, en étroite collaboration avec les communautés concernées.

---

## Cas 3 – Gouvernance et recherche de compromis

### Propositions et débats

**Communauté autochtone**

* Propose une collaboration égalitaire à travers la création d’un comité de gouvernance mixte.
* Suggestion d’une parité stricte (12 représentants des communautés / 12 autres parties prenantes).
* Recommande l’usage de dispositifs comme les **Traditional Knowledge (TK) Labels** pour encadrer l’accès et l’usage des connaissances.
* Souhaite superviser la plateforme de diffusion.

**Musée**

* Accueille favorablement l’idée d’un comité, mais exprime des réserves quant à l’efficacité d’un groupe trop large.
* Propose un nombre réduit de décideurs et un système de votes.
* Souhaite définir un vocabulaire commun et une ontologie partagée pour la gestion des données.
* Affirme que le musée reste juridiquement propriétaire des collections et s’interroge sur le dernier mot décisionnel.

**Chercheurs**

* Estiment que les principaux interlocuteurs pour les bases de données devraient être les professionnels de terrain (conservateurs, documentalistes), plutôt que les directions.

**Open GLAM**

* Propose une architecture à plusieurs niveaux de sécurité et de droits.
* Le musée conserverait un contrôle sur certaines données sensibles, tandis que les communautés et les chercheurs pourraient enrichir, corriger ou annoter les informations.

### Conclusion – Cas 3

Les discussions mettent en évidence la nécessité d’un **modèle de gouvernance partagée**, articulant :

* reconnaissance de l’autorité culturelle des communautés,
* responsabilités juridiques des musées,
* participation active des chercheurs et professionnels,
* et dispositifs techniques permettant une gestion différenciée des droits et des accès.

---

## Conclusion générale

L’ensemble des cas souligne que les enjeux liés aux collections autochtones ne peuvent être résolus par des solutions uniquement juridiques ou techniques. Ils appellent des **formes graduées de collaboration**, fondées sur la consultation rémunérée, la transparence, la recontextualisation critique, et la co-gouvernance des données, dans une logique de respect, de justice culturelle et de responsabilité publique.




===vvvvvv===

### Ressources 

[Palestinian Museum Digital Archive (PMDA)](https://palmuseum.org/en/collections/collections)  
[Tirazain (broderie palestinienne)](https://tirazain.com/initiative)  
[Palestinian Oral History Archive (POHA)](https://libraries.aub.edu.lb/poha/?_ga=2.129384591.2024270424.1755188625-488549029.1723185992)  
[Virtual Museum of Archaeological Objects (UNESCO/Palestine)](https://virtualmuseum.tourism.ps/en)   
[Khalidi Library](https://www.khalidilibrary.org/en)  

Les projets palestiniens de numérisation et d’archives sont des actes de résistance culturelle et politique face à l’effacement, la dispersion, la dépossession patrimoniale.

voir Joan Schwartz et Terry Cook sur les archives comme “lieux de pouvoir”, ou Michelle Caswell sur les archives communautaires et post-coloniales. 

/** Notes **/


Informatique documentaire ≠ neutre : montrer que les choix de modélisation reflètent des visions du monde.

[Palestinian Museum Digital Archive (PMDA)](https://palmuseum.org/en/collections/collections) : très riche pour réfléchir aux enjeux de langues (arabe/anglais), de normalisation, et de “visibilité” dans un environnement numérique mondialisé.

[Tirazain (broderie palestinienne)](https://tirazain.com/initiative) : exemple parfait de la documentation d’un patrimoine immatériel.

[Palestinian Oral History Archive (POHA)](https://libraries.aub.edu.lb/poha/?_ga=2.129384591.2024270424.1755188625-488549029.1723185992) : excellent pour parler de la difficulté à modéliser l’oralité et des choix d’indexation sémantique. Idéal pour un atelier critique.

[Virtual Museum of Archaeological Objects (UNESCO/Palestine)](https://virtualmuseum.tourism.ps/en) : permet d’interroger les métadonnées pour la 3D, et les enjeux de médiation numérique.

[Khalidi Library](https://www.khalidilibrary.org/en) : corpus manuscrits → ouvre sur la philologie numérique, l’encodage XML/TEI.

