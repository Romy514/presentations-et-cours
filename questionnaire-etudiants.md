# Questionnaire de début de module

**Module :** UE 702a, Conception avancée (design patterns, principes SOLID) et Développement orienté test et refactoring (test unitaire, mock)
**Formation :** Master MIASHS, parcours ICE-LD (Ingénierie continue pour les écosystèmes logiciels et données), Université Toulouse - Jean Jaurès

Ce questionnaire sert à mieux connaître votre parcours, ce que vous savez déjà et ce que vous attendez du module. Il n'est pas noté. Répondez le plus honnêtement possible : une réponse « je ne sais pas » est une information utile.

Les réponses sont utilisées uniquement pour préparer le module. Ne mettez pas de données sensibles (santé, situation familiale, opinions).

---

## 1. Identité

- Nom et prénom : Chauvière Romy
- Adresse e-mail (université) : romy.chauviere@etu.univ-tlse2.fr
- Année : [x] M1 &nbsp;&nbsp; [ ] M2
- Groupe de TD (si connu) : x

- Présente au cours du 11/12/2026

## 2. Parcours

- Diplôme d'entrée (licence, BUT, école, autre) et année d'obtention : BUT informatique 2026
- Parcours précédent en informatique (formation, stages, alternance) : 1 stage a l'étranger de 2 mois et 1 an d'alternance
- Avez-vous déjà travaillé en entreprise dans le développement logiciel ? [x] Oui &nbsp;&nbsp; [ ] Non
  - Si oui, durée et type de poste : 1 an d'alternance en tant qu'ingénieure logiciel et des données
- Entreprise d'alternance ou de stage actuelle (secteur et taille, si vous le souhaitez) : Capgemini 
- Rythme d'alternance : 3 semaines à l'université, 6 semaines en entreprise. Ce rythme pose-t-il une contrainte particulière pour le suivi du module ? : 4 semaines en cours, 4 semaines en entreprise

## 3. Langages et outils

1. **Niveau par domaine.** Indiquez votre niveau dans chaque domaine : **0** = jamais utilisé, **1** = notions, **2** = pratique régulière, **3** = à l'aise, je peux enseigner.

   | Domaine                                     | Niveau (0-3) | Commentaire |
   | ------------------------------------------- | ------------ | ----------- |
   | Programmation orientée objet                |      2       |             |
   | Java                                        |      2       |             |
   | C# / .NET                                   |      0       |             |
   | TypeScript / JavaScript                     |      1       |             |
   | Python                                      |      3       |             |
   | Tests unitaires                             |      2       |             |
   | TDD (développement piloté par les tests)    |      1       |             |
   | Git et travail en équipe                    |      3       |             |
   | Docker / conteneurs                         |      1       |             |
   | API REST / HTTP                             |      1       |             |
   | UML et modélisation                         |      2       |             |
   | Bases de données relationnelles             |      2       |             |
   | Messagerie (RabbitMQ, Kafka, ou équivalent) |      0       |             |
   | Cloud (AWS, Azure, GCP, ou équivalent)      |      0       |             |

2. **Autres langages ou outils.** Ajoutez ceux que vous utilisez.

   | Langage ou outil | Niveau (0-3) | Commentaire |
   | ---------------- | ------------ | ----------- |
   |                  |              |             |
   |                  |              |             |
   |                  |              |             |

## 4. Patrons et architectures

1. **Connaissances.** Indiquez ce que vous connaissez déjà, même vaguement.

   | Notion                                                                     | Connue ? (Oui / Un peu / Non) | Où l'avez-vous rencontrée ? |
   | -------------------------------------------------------------------------- | ----------------------------- | --------------------------- |
   | Patrons de conception (GoF) : fabrique, singleton, observateur, stratégie… |           un peu              |  en cours uniquement        |
   | Injection de dépendances / inversion de contrôle                           |           un peu              |           idem              |
   | Architecture en couches, MVC                                               |             Oui               |                             |
   | Monolithe modulaire                                                        |             Non               |                             |
   | Architecture hexagonale (ports et adaptateurs)                             |             Non               |                             |
   | Vertical Slice Architecture                                                |             Non               |                             |
   | CQRS                                                                       |             Non               |                             |
   | Event sourcing                                                             |             Non               |                             |
   | Architectures événementielles, bus de messages                             |             Non               |                             |
   | Principes SOLID                                                            |             Oui               |                             |
   | Clean code                                                                 |             Un peu            |                             |
   | Pyramide de tests, tests d'architecture                                    |             Non               |                             |

## 5. Ce que vous avez déjà mis en pratique

Écrivez vos réponses sous chaque « Réponse : ». Vous pouvez continuer sur plusieurs lignes, en les indentant de 4 espaces.

- Décrivez en quelques lignes un projet, un code ou une architecture que vous avez conçu ou fait évoluer.
  - Réponse : j'ai développé un pipeline ETL en qui charge, traite et met en base de données des log de tests d'équipement avionique, pour faire un modèle permettant de classifier les causes d'erreur des tests.
- Langage : 
  - Réponse : python/bash (scripting), mongodb
- Taille approximative (lignes de code, nombre de classes, nombre d'utilisateurs) :
  - Réponse : 600 ? 2 scripts principaux, tout mon service (10-aine de personne)
- Ce qui vous a posé problème :
  - Réponse : Normalisation des données, gestion des différentes sorties selon les versions du software sur l'équipement

## 6. Usage de l'IA

Cochez les cases avec un `x` (`[x]`). Écrivez vos réponses sous chaque « Réponse : », sur plusieurs lignes si besoin, en les indentant de 4 espaces.

- Utilisez-vous des outils d'IA générative (ChatGPT, Claude, Copilot, Cursor, etc.) dans la vie courante ?
  - [ ] Jamais
  - [x] Parfois
  - [ ] Souvent
  - [ ] Tous les jours
- Et pour vos études (rédaction, compréhension de cours, révisions) ? Lesquels et pour quoi faire :
  - Réponse : pour générer des quiz à partir de cours, expliquer des notions, faire des recherches si google ne suffit pas
- Dans le développement logiciel, que faites-vous avec l'IA ?
  - [ ] Compléter du code
  - [ ] Générer des fonctions ou des classes
  - [x] Écrire des tests
  - [ ] Refactorer
  - [x] Expliquer du code existant
  - [x] Déboguer
  - [ ] Utiliser un agent de codage autonome
  - [ ] Rien de tout cela
- Votre entreprise d'alternance encadre-t-elle l'usage de l'IA (outils autorisés, interdits, règles de confidentialité) ?
  - Réponse : l'usage y est encouragé, chaque membre peut demander des tokens, personnellement mon usage est très léger.
- Comment vérifiez-vous le code produit par une IA avant de l'utiliser ?
  - Réponse : toujours il faut !!!
- Un exemple où l'IA vous a fait gagner du temps :
  - Réponse : les tests 
- Un exemple où l'IA vous a fait perdre du temps ou vous a induit en erreur :
  - Réponse : quand je dois faire du frontend en particulier React, beaucoup de confusions entre les versions
- Selon vous, comment l'IA va-t-elle changer les métiers du logiciel (développeur, architecte, testeur, data) d'ici 5 ans ?
  - Réponse : je pense que le développement sera beaucoup délégué à l'IA et une partie de la validation avec un agent un peu comme un collaborateur (revues, réalisation et validation des tests,...)
- Quelles compétences deviennent plus importantes, lesquelles moins ?
  - Réponse : Architecture, qualité de code, data (il faudra bien des gens pour entraîner les modèles, au moins au début)
- Souhaitez-vous que le module intègre l'IA (par exemple l'utiliser pour générer des tests ou refactorer, puis critiquer le résultat) ?
  - [x] Oui
  - [ ] Non
  - [ ] Sans avis

## 7. Attentes

- Qu'attendez-vous de ce module ? (trois points au maximum)
  - Attente 1 : Revoir les principes SOLID
  - Attente 2 : Mettre en pratique les patterns dans des cas "concrets"
  - Attente 3 :
- Quelle utilisation professionnelle prévoyez-vous des patrons et architectures vus en cours ?
  - Réponse : Pouvoir remobiliser ces connaissances et appliquer ces patrons on concevoir une architecture
- Un sujet que vous voudriez absolument voir traiter :
  - Réponse : 
- Un sujet que vous voudriez éviter :
  - Réponse :
- Préférez-vous des exercices plutôt :
  - [ ] en binôme
  - [ ] seul
  - [x] indifférent

## 8. Pour finir

- Une question que vous vous posez sur le sujet :
  - Réponse :
- Autre chose que l'enseignant doit savoir sur votre situation pour bien vous accompagner ?
  - Réponse : 

---

Merci. Vos réponses permettront d'ajuster le rythme et les exemples du module.
