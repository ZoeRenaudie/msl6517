<style display="none">
.flex-1 {
  flex: 1;
}
.flex-1-5 {
  flex: 1.5;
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
| 30 nov.  | S11         | ~~Éthique des données et pérennisation~~                         |                             |
| 07 déc.  | S12         | L'intelligence artificielle et les enjeux du traitement des données |   
| 14 déc.  | S13         | Cours de rédaction et relecture |                                |
| 21 déc.  |             | **Rendu du travail final**                                   |                             |

===vvvvvv===

Commencer avec les resultats de l'enquete : 

UNESCO- ICOM Global Survey finds museums embracing AI, but governance and capacity lag behind

Findings of the first UNESCO– International Council of Museums (ICOM) Global Survey on the Use of Artificial Intelligence (AI) in Museums

https://www.unesco.org/en/articles/unesco-icom-global-survey-finds-museums-embracing-ai-governance-and-capacity-lag-behind






L’intelligence artificielle intègre progressivement tous les secteurs du musée, que ce soit la gestion des collections, la documentation, la mise en exposition, ou encore la médiation. Ces développements offrent de nombreux champs d’application tout en soulevant de vifs questionnements quant à leur impact sur les pratiques muséales, leurs enjeux juridiques, éthiques et déontologiques. 
Comment les musées s’emparent-ils de l’intelligence artificielle ? Comment participe-t-elle à la transformation des pratiques muséales ? Quels bénéfices pouvons-nous attendre de son utilisation ? Quelles en sont les limites ?  Comment les musées doivent-ils se positionner face à ces technologies ? 

deux exemples paradigmatiques d’utilisation de l’IA dans le catalogage dans le domaine patrimonial. D’une part, le Musée national de Norvège (Oslo), engagé des expérimentations avec l’IA depuis 2015, et d’autre part, le projet HikarIA (2023-26) qui vise à l’étude et à la valorisation d’un corpus de photographies anciennes du Japon, conservées au musée national des arts asiatiques - Guimet, à Paris, en collaboration avec la société TEKLIA.

Musée national de Norvège
Conscient de l’importance de métadonnées riches et cohérentes pour faciliter l’utilisation et l'accès aux collections, le Musée national de Norvège a mené en 2015 et 2017, le projet pionnier Principal Components, inscrit dans la continuité des réflexions menées lors d’un projet antérieur, RepCol, qui visait à produire une visualisation tridimensionnelle navigable de la collection à partir de métadonnées de base : numéro d’inventaire, date de production et d’acquisition, données biographiques des artistes. Ce projet a permis, entre autres, d'amorcer une réflexion sur les possibles manquements et incohérences dans les métadonnées de la collection. 

C’est donc à la suite de ce projet qu’à été initié Principal Components. Le projet visait à explorer l’application d’un ensemble diversifié de technologies d’apprentissage automatique à la collection du musée. Plus spécifiquement, il explorait comment l'apprentissage automatique (réseaux neuronaux et algorithmes) pouvait faciliter l'accès aux collections grâce à des métadonnées enrichies et des interfaces exploratoires.

Le projet s'est intéressé, entre autres, à l’utilisation de la classification pour regrouper les œuvres par similarité, ainsi que l'étiquetage automatique des œuvres en fonction de leur sujet, de leur iconographie ect. 

Le projet visait à répondre aux questions suivantes : 

    • Est-il possible d’apprendre à des algorithmes informatiques à reconnaître et à identifier des motifs, des techniques et des périodes dans les œuvres d’art ?
    • Est-ce que le musée est en mesure de produire des classifications réutilisables ? 



Vues par similarité

La première phase a consisté à entraîner d’un algorithme pour analyser les images de la collection, dans le but d’explorer les possibilités de quantification automatisée de l’information.

https://cidoc.mini.icom.museum/wp-content/uploads/sites/6/2018/12/2015_Cidoc_Paper__Mr_Bognerud_and_Mrs_Pedersen_with_figs_authors.pdf

La seconde phase a consisté en l’application d’un réseau neuronal préentraîné sur l’ensemble de données ImageNet de Google (développé par le Autonomous Perception Research Lab à Berkeley). Le modèle a ensuite été réentrainé sur un ensemble d’images issues de The Wikiart Collection (Wikimedia Commons/Art), afin de classer les étiquettes, ainsi que les composantes stylistiques et visuelles. Enfin, le modèle a été utilisé pour détecter et annoter automatiquement des motifs dans la collection du musée. 

Voici quelques exemples de visualisation de la collection où les œuvres visuellement similaires sont regroupées les unes à côté des autres.

    • Paintings, by motif: http://vy.nasjonalmuseet.no/?collection=painting_subject
    • Paintings, by style: http://vy.nasjonalmuseet.no/?collection=painting_style
    • Prints: http://vy.nasjonalmuseet.no/?collection=printmaking
    • Drawings: http://vy.nasjonalmuseet.no/?collection=drawings
    • Design: http://vy.nasjonalmuseet.no/?collection=design

[En général, les utilisateurs disposent d’une fonction de recherche et de listes visuelles d’œuvres similaires. Cette mesure de la « similarité » est généralement fondée sur des métadonnées faisant autorité ou sur des folksonomies définies par les utilisateurs].

Classification automatisée 

Un autre volet du projet portait sur la capacité des machines à effectuer des tâches de classification générale, habituellement réalisées par les équipes de catalogage. En entraînant le modèle, il a été possible d’enrichir le catalogue avec des classifications conventionnelles issues de l’histoire de l’art, comme celles du système de classification iconographique Iconclass. 

L’algorithme a donc été entraîné, comme je viens de le mentionner à détecter et annoter automatiquement des motifs dans la collection du musée, selon le système Iconclass. Grâce à la base de données Arkyves, regroupant des collections patrimoniales utilisant également Iconclass, comme le Rijksmuseum ou encore les bibliothèques universitaires de Milan, Utrecht et Glasgow, l’accès à de vastes ensembles de données provenant de collections similaires à celle du Musée national de Norvège a été possible. 
Sans entrer dans les détails, cette méthodologie s’est révélée moins efficace pour les catégories spécifiques d’Iconclass, mais efficace pour les grandes catégories. Ainsi, le musée a pu intégrer des métadonnées descriptives manquantes dans les notices des œuvres. 

Recherche sémantique 

Plus récemment, en 2023, le musée a lancé un nouveau prototype fondé sur plusieurs technologies d’IA dont la vision par ordinateur et le traitement du langage naturel (NLP), avec l’ajout d’une recherche sémantique pour sa collection en ligne.

lien : https://beta.nasjonalmuseet.no/collection/
Cette méthode se concentre sur le contexte et la signification des images, offrant  une alternative aux méthodes conventionnelles sur la correspondance entre la requête de l’utilisateur·rice et les métadonnées présentes dans le système de gestion de collection du musée.
Actuellement, la recherche sémantique est appliquée à un échantillon d’environ 10.000 objets et œuvres d’art sur un total de plus de 56 000. 
Le musée utilise l’API GPT-4 Vision d’OpenAI pour générer des descriptions textuelles détaillées à partir des images des œuvres. Ces descriptions sont souvent plus riches que les métadonnées existantes, car elles permettent notamment d’identifier le contenu iconographique et les motifs visuels présents dans les œuvres.
Sur le plan technique, une fois les images analysées par l’API GPT-4 Vision, les descriptions générées sont transformées en  vecteurs (embeddings) à l’aide  de l’API d’embeddings d’OpenAI. Un vecteur est une représentation numérique d’un texte (ou d’une image, d’un son ect) dans un espace vectoriel à plusieurs dimensions. 
exemple : word-embedding-768x384-1.png
Ces vecteurs sont ensuite stockés dans la base de données MongoDB Atlas, qui propose une fonction de recherche vectorielle. Celle-ci permet, entre autres, d’interroger efficacement ces représentations de données complexes.  
https://beta.nasjonalmuseet.no/collection/
Les utilisateur·rice·s peuvent formuler des requêtes textuelles via un champ de recherche. Ces requêtes sont elles aussi converties en vecteurs. Les vecteurs associés aux œuvres d’art sont alors comparés à ceux issus des requêtes à l’aide d’un algorithme, qui identifie les vecteurs les plus proches, c’est-à-dire les œuvres les plus sémantiquement similaires à la requête.
Un des défis majeurs rencontrés par le musée concerne l’analyse des figures humaines (corps, nus). L’API d’OpenAI peut en effet classer certaines images comme du contenu sexuel ou explicite, en raison de ses politiques. Cela met en lumière une limite importante de l’usage de solutions d’intelligence artificielle commerciales dans un contexte patrimonial. Ces technologies ne s’alignent pas toujours avec les besoins spécifiques du patrimoine culturel.
Projet HikarIA (2023-26)
Le second projet que je vous présente rapidement est le projet HikarIA, lancé en 2023 par le Musée Guimet, à Paris. Il vise à mieux étudier et valoriser les collections de photographies anciennes du Japon, en s’appuyant sur les outils de l’intelligence artificielle.
Le projet est dirigé par Édouard de Saint-Ours, conservateur des collections photographiques du musée, en partenariat avec la société TEKLIA, spécialisée dans l’analyse de documents numérisés (classification, reconnaissance d’écriture et extraction d’informations). 
Le corpus couvre la période allant du milieu du XIXe siècle au début du XXe siècle, et comprend notamment la collection Dubois, constituée d’environ 19 000 photographies réparties dans environ 300 albums. Ces vues offrent ainsi un large panorama de la production photographique commerciale à la fin du XIXe siècle au Japon.

La première phase du projet, menée entre 2023 et 2024, a consisté à constituer le corpus : numériser les vues. Celles-ci servent ensuite lors de la deuxième phase (2024-2025) à entraîner des modèles d’apprentissage profond capables de reconnaître automatiquement les éléments iconographiques présents dans les images : monuments, paysages, architectures, etc.


Pour être capable au bout du compte de :
        ◦ identifier des photographies récurrentes ou des compositions similaires 
        ◦ cartographier les couleurs appliquées au tirages colorisées
        ◦ détecter des séquences d’images et des motifs récurrents

Plusieurs modèles ont été explorés : 
    • les modèles de description comme ChatGPT (comme pour API GPT-4 Vision, le musée national de Norvège) 
    • des modèles de détection d’objets, comme YOLO ou SAM, qui localisent les éléments visuels sur les images
    • des outils de recherche sémantique, qui encodent les images et permettent d’identifier des motifs similaires comme CLIP

Ce que je voulais vous montrer surtout c’est la plateforme d’exploration en ligne, disponible depuis novembre 2024 : hikaria.org. 

Cette plateforme permet notamment : 
    • Rechercher des images par mots-clés ou tags (générés par l’IA ou par des annotateurs humains). 
    • Explorer la collection  : classement par album 
    • Carte :  l'affichage des lieux présents sur les photographies. Les tags représentant des lieux ont été géocodés, afin de pouvoir être affichés sur une carte.

La troisième phase du projet, prévue pour cette année 2025-2026, est dédiée à la recherche photo-historique. Les données collectées seront mobilisées pour enrichir l’histoire de la photographie commerciale au Japon avant 1912.

Enfin, parmi les défis méthodologiques soulevés, il y a l'importance d’avoir un corpus élargi pour avoir des résultats plus fiables. Possibilité d’enrichir le corpus avec des collections similaires via le protocole IIIF. Ensuite, l'accessibilité sémantique, en effet,  les modèles d’IA utilisés sont souvent entraînés à partir de vocabulaires contrôlés peu adaptés aux spécificités des images historiques d’Asie de l’Est, ce qui limite leur efficacité.



2017 : Agent conversationnel développé par Ask MONA. Recommandations. Permet la préparation d’une visite dans un musée (répondre aux questions des publics, aider à la réservation). Intégration sur le site internet des institutions. 
Médiation culturelle 
2017 : agent conversationnel comme outil de médiation :
    • mars 2017 : Musée d”art moderne de Buenos Aires
    • avril 2017 : Pinacothèque de Sao Paulo, The Voice of Art (subventionné par IBM) 
    • Recherches entamées en  2022 : Agent conversationnel du MNBAQ (Ask MONA)

    • Dali Lives, Musée Dali Museum de Saint-Pétersbourg, Floride 2019, société Goodby Silverstein & Partners basée à San Francisco. Apprentissage automatique. Deep-fake. Collecte de centaines d’entrevues, de citations et séquences d’archives de l'artiste. À l'occasion du 115e anniversaire de la naissance de l’artiste. 2024 : Ask Dali. alimentée par plusieurs modèles d’apprentissage automatique GPT-4 d’OpenAI et Eleven V2 ElevenLabs. + entrevues, séquences d’archives ect. Société Goodby Silverstein & Partners.
    • Interactive Holograms: Survivor Stories Experience. Illinois Holocaust Museum and Education Center, Illinois. Reconnaissance vocale. Possibilité de poser des questions personnalités et individuelles aux hologrammes des survivant·e·s de l’Holocauste. Corpus d'entraînement ? // médiation in situ (depuis 2021) 
    • From Enslavement to Mass Incarceration. The Legacy Museum, Alabama. Utilise les hologrammes d’acteur·rices incarnant des esclaves, en utilisant leurs mots à partir d’écrits ou de témoignages dans des histoires orales. Pas de possibilité de poser des questions. // médiation in situ (date ?)
    • Bonjour Vincent, Musée d’Orsay : projet IA générative lié aux comportements humains et au langage. Entraîné à partir d’un corpus de lettres rédigées de l’artiste en français et numérisées. En parallèle de l’exposition Van Gogh à Auvers (3 octobre 2023 - 4 février 2024). Développé par la start-up Jumbo Mana. 
    • 2024 : Voices from the Front, The National WWIII Museum, New Orleans. 
Valorisation des collections 
    • 2020 : MET x Rijksmuseum, Algorithme MosAIC (Microsoft x MIT) qui compare et trouve des similitudes entre des œuvres de deux musées à première vue rien à voir. (machine vision)
    • juin 2023 : Magnet connecté,  Ask Mona 
    • 2024 : Anna, agent conversationnel du Musée de Reims. Il se concentre sur les œuvres d’art. Développée par la société DAVI The Humanizers. Financement par la DRAC dans le cadre du programme Numérisation et Valorisation du patrimoine. 
Gestion des collections 
    • 2018 : Musée d’Auckland, NZ : catalogage grâce à la vision par ordinateur + biais de représentation inhérents aux systèmes 
    • av. 2020. The Met. ajout de tags aux œuvres numérisées de la collection à la fois manuellement et aussi grâce à la vision par ordinateur. 
“Les objectifs de l'ajout de tags à la collection du musée sont d'augmenter l'engagement des utilisateurs, d'améliorer la recherche et la découverte de la collection, de rendre celle-ci accessible au public le plus large possible, et d'explorer l'utilisation des tags comme données d'entraînement pour les modèles d'intelligence artificielle”. (Murphy et Villaespesa, 2020)

Curation numérique 
    • 2022 : Curatorial A(i)gent,  MetaLab, Harvard  Art Museums 
        ◦ 2019-2022 : A Flitting Atlas of the Human Gaze (Kevin Brewster, Todd Linkner, Dietmar Offenhuber, Jeffrey Schnapp) 
        ◦ 2020-2022 : Choregraphic Interface (Lins Derry, Jordan Kruguer, Maximilian Mueller, and Pablo Castillo) 
    • 2023-2024 : “Act as if you are a curator: an AI-generated exhibition”, Nasher Museum of Art 
Analyse de données visiteurs 
    • av. 2020 : American Museum of Natural History, US 
Analyse des reviews de visiteur·ses à partir d’un NLP et d’analyse de sentiments, IBM Watson. Analyse des commentaires sur Tripadvisor avec Google’s Cloud Natural Language Processing API. 
“Un service cloud prêt à l'emploi tel qu'IBM Watson ou Google Cloud Natural Language Processing peut être une solution rentable pour analyser de grandes quantités de données qualitatives et extraire des informations ciblées sur le sentiment des visiteurs et les aspects de leur expérience”. (Murphy et Villaespesa, 2020)

Modèles de prévision 
    • av. 2020 : The National Gallery (UK) (Machine Learning) 
Bibliographie 
    • Murphy, Oonagh, et Elena Villaespesa. 2020. « The Museums + AI Network ». https://themuseumsai.network/toolkit/.

Vision par ordinateur 
    • Impett, Leonardo. 2024. « Digital Art History as Critical AI ». The Art Bulletin 106 (2): 11‑14. https://doi.org/10.1080/00043079.2024.2296270.
Compétences culturelles  : étude sur l’utilisation de l’IA dans les musées 



## Intelligence artificielle

/** Notes **/

### Révolution ou évolution ?


A quoi ca peut faire reference dans notre cours d'aujourd'hui d'après vous ? 

===vvvvvv===

## Exemples

/** Notes **/

**Google Arts & Culture** utilise l’IA pour proposer des parcours thématiques.

**Musées de Reims - Anna, l'agent conversationnel** 
Dans le cas d'une recherche d'œuvre plus ou moins précise comme « montre-moi une peinture avec la mer », le système cherche des œuvres dont les données retenues pour l'indexation (titre, commentaires, sujets/thèmes, auteur, notice biographique, etc.) comportent des mots du même champ sémantique que "mer".

**Catalogage assisté par IA** : AureXus utilise l'Intelligence Artificielle dans sa chaîne de catalogage MEDUSA CATALOGUE. Les pages titres et quelques autres pages de l'ouvrage sont prises en photos par la bibliothèque elle-même ou par AureXus sur place. Les images sont ensuite traitées par OCR, et même HTR pour les éventuelles mentions manuscrites des ex libris par exemple, et les données extraites sont soumises à des moteurs de recherches pour trouver les éventuelles notices existantes.
On peut imaginer la même chose pour les collections archeologiques ou artistiques.

Le **Musée d’Orsay** utilise l’IA pour générer des audioguides personnalisés.
Création de descriptions audio, de légendes ou de fiches pédagogiques à partir des métadonnées, adaptées à différents publics (enfants, malvoyants, etc.).

### À la BnF : exploration de fonds inexploités

Les outils reposant sur la fouille de textes, tels ceux au cœur du projet NewsEye, ou sur la fouille d'images, comme le moteur d'indexation GallicaSnoop, permettent d'explorer avec une finesse et une précision nouvelles des corpus de presse ancienne ou des collections iconographiques dont les descriptions sont insuffisantes pour accéder aux trésors qu'elles recèlent. L'IA permet d'envisager des recherches sur des fonds jusqu'alors inexploités et de faire émerger de nouveaux champs d'étude en humanités numériques.

===vvvvvv===

### Limites et enjeux éthiques

- **Qualité des données** :  
  L’IA dépend de la qualité des métadonnées initiales ; un SOC mal structuré donnera des résultats médiocres.
- **Éthique et biais** :  
  Risque de reproduire des biais culturels ou historiques présents dans les données d’entraînement.
- **Coût et expertise** :  
  Nécessite des compétences en IA, en gestion de SOC et en médiation culturelle.


/** Notes **/
Il n'y a pas de miracle avec l'intelligence artificielle qui ferait soudainement tout. L'intervention humaine est encore nécessaire, pour programmer les modèles bien sûr, pour fournir les données.

L'autonomie apparente des outils ne doit pas masquer l'implication réelle de l'humain dans tous les processus. Car ces outils sont conçus, programmés, entraînés et alimentés avec des données choisies et produites par des humains, via une préparation souvent longue et fastidieuse.

Les nouvelles applications doivent absolument être nourries de données fiables et de qualité. Ce sont les professionnels de la conservation, qui connaissent les collections, qui doivent les produire.

**Attention aux biais** : Si l'IA est entraînée sur des données historiques reflétant des biais coloniaux ou sexistes, elle reproduira ces biais dans ses suggestions d'indexation. Par exemple, un système entraîné principalement sur l'art occidental pourrait mal classifier ou mal interpréter des œuvres d'autres traditions culturelles.

**Recommandations UNESCO** : Guidé par la Déclaration de MONDIACULT 2022, la Recommandation de 2015 concernant la protection et la promotion des musées et des collections, leur diversité et leur rôle dans la société, et la Recommandation de 2021 sur l'éthique de l'intelligence artificielle, ce dialogue international explorera le rôle transformateur de l'intelligence artificielle dans la pratique muséale, en mettant l'accent sur la gouvernance éthique, la durabilité, la diversité, l'inclusion et l'innovation.


- UNESCO. (2021). *Recommandation sur l'éthique de l'intelligence artificielle*.
- Ridge, M., Colavizza, G., Brake, L., Ehrmann, M., Moreux, J.-P., & Prescott, A. (2020). "The Past, Present and Future of Digital Scholarship with Newspaper Collections". *NewsEye Project White Paper*.



Emma june : projet ia en lien avec leducation 



### Les bases de l’intelligence artificielle appliquées aux objets culturels

Les différents types d’IA : Avantages et limites
Comment un modèle apprend à partir d’exemples
Fonctionnement de l’IA générative
Le texte : Compréhension du langage naturel
Les images : Vision par ordinateur
L’audio-visuel : Reconnaissance de la parole et analyse de vidéo
Mise en œuvre et évaluation de la performance

### Cas d’usage : L'IA pour la conservation et l'enrichissement des collections

Extraction et la normalisation d’informations
Indexation automatique des fonds
Recherche sémantique dans le contenu des médias
Recherche par similarité
Explicabilité des résultats
Vision distante : nouvelles méthodologies

### Cas d’usage : L'IA pour la médiation et la valorisation des collections

Maximiser l’accessibilité des contenus
Recommandations au visiteur
Cadrer un agent conversationnel avec des données contrôlées
Expérimenter avec la génération de médias
Ouverture des données et interopérabilité (IA agentique)

### L’adoption de l’IA dans le domaine muséal

Rappel sur les contraintes juridiques et environnementales
Ressources pour une veille des usages de l’IA dans les musées
Exemples de projets pionniers en France et à l’international
Echange sur les opportunités et les limites





securité : Exemple d attaque
quelle info sont sensibles d apres vous ?





survey du public contre



V A store house : george bartlett Amanda Shrelden consulte des objects. articles New York times

Don'T straighten our mess... You'll foul up the sytem. Carregie Muuseum of natural History 2026





https://dataland.art/







common eu data space for cultural heritage : campaign europeanna
