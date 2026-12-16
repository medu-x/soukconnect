# SoukConnect — Spécifications fonctionnelles générales (SFG)

**Version 1.0** · 11 octobre 2026

**ELAMLIH Mouaad** · Filière GCIAC

## 1. Introduction

SoukConnect est une plateforme de commerce en ligne destinée au marché marocain.
Les product managers y présentent leurs produits et gèrent leurs stocks et leurs commandes.
Les clients peuvent parcourir le catalogue, passer commande et suivre la livraison.

Ce document définit le périmètre fonctionnel, les responsabilités des acteurs, les cas
d’utilisation, les règles de gestion et les critères d’acceptation de la plateforme.

## 2. Périmètre fonctionnel

La première version de SoukConnect est une application web. Les fonctionnalités sont
classées selon la méthode MoSCoW. Chaque identifiant permet de retrouver l’exigence
correspondante lors de la validation.

### 2.1. Must — Fonctionnalités indispensables à la première version

| ID | Fonctionnalité | Exigence |
| --- | --- | --- |
| M-01 | Comptes et accès | Les utilisateurs peuvent s’inscrire et se connecter. Les droits d’accès dépendent du rôle de chaque utilisateur (client, product manager, agent de support ou administrateur). |
| M-02 | Gestion des produits | Le product manager peut ajouter, modifier ou retirer ses produits et gérer leurs photos, leurs descriptions et leurs prix. |
| M-03 | Catalogue | Le client peut parcourir le catalogue et consulter les fiches des produits. |
| M-04 | Recherche | Le client peut rechercher des produits par mots-clés. |
| M-05 | Filtres | Le client peut filtrer les produits par catégorie, par prix et selon les caractéristiques propres à chaque catégorie, comme la couleur ou la matière. |
| M-06 | Panier | Le client peut ajouter ou retirer des articles, modifier les quantités et consulter le total. |
| M-07 | Commande | Le client renseigne les informations de livraison, choisit entre le paiement à la livraison (COD) et le paiement en ligne, puis confirme sa commande. |
| M-08 | Stocks | Le product manager peut mettre à jour les quantités disponibles. Le système bloque toute commande qui dépasse le stock disponible. |
| M-09 | Gestion des commandes | Le product manager peut consulter et traiter les commandes qui le concernent. |
| M-10 | Suivi et réception | Le client peut suivre sa commande jusqu’à la livraison et confirmer sa réception. |
| M-11 | Support et remboursement | Le client peut contacter un agent, signaler un problème et demander un remboursement dans les conditions prévues par la règle RG-10. |
| M-12 | Administration | L’administrateur gère la plateforme et résout les problèmes techniques. Les agents de support traitent les problèmes des clients. |

### 2.2. Should — Fonctionnalités importantes pouvant être reportées

| ID | Fonctionnalité | Exigence |
| --- | --- | --- |
| S-01 | Notifications | Informer le client de chaque changement de statut de sa commande. |
| S-02 | Alertes de stock | Avertir le product manager lorsqu’un produit est épuisé. |
| S-03 | Offres limitées | Permettre au product manager de définir une période de validité pour ses promotions. |
| S-04 | Assistant intelligent | Répondre aux questions du client sur les produits et l’aider à trouver un article. |
| S-05 | Historique des commandes | Permettre au client de consulter ses commandes précédentes. |
| S-06 | Recherche par image | Retrouver des produits similaires à celui qui figure sur une photo fournie par le client. |
| S-07 | Filtres intelligents | Proposer des filtres adaptés à la demande du client. |
| S-08 | Boutique personnalisée | Adapter les produits présentés au client connecté via Google en fonction de son historique d’achats sur SoukConnect. |

### 2.3. Could — Fonctionnalités optionnelles

#### Options à réaliser si le temps le permet

| ID | Fonctionnalité | Exigence |
| --- | --- | --- |
| C-01 | Recommandations | Suggérer des produits en fonction des préférences du client. |
| C-02 | Aide à la rédaction | Générer une description de produit à partir d’une photo et la soumettre au product manager pour vérification. |
| C-03 | Assistant d’achat | Suggérer des produits à partir d’une demande, par exemple les ingrédients d’un gâteau, puis les ajouter au panier après confirmation du client. |
| C-04 | Application mobile native | Proposer une application mobile native en complément de l’application web. |
| C-05 | Vente à l’international | Permettre la vente et la livraison à l’international. |
| C-06 | Flotte de livraison | Gérer une flotte de livraison propre à SoukConnect. |
| C-07 | Achats et paiements autonomes | Permettre à l’intelligence artificielle (IA) d’effectuer des achats ou des paiements sans confirmation du client. |

#### Fonctionnalités complémentaires retenues

| ID | Fonctionnalité | Exigence |
| --- | --- | --- |
| C-08 | Achats groupés | Regrouper les livraisons de commandes d’une même zone pour réduire les frais, selon les conditions du partenaire de livraison. |
| C-09 | Comparateur de produits | Permettre au client de comparer des produits avec l’aide de l’assistant intelligent. |
| C-10 | Listes partagées | Permettre à plusieurs personnes de contribuer à un panier commun, notamment pour préparer un événement. |
| C-11 | Commandes récurrentes | Programmer des commandes hebdomadaires ou mensuelles. Chaque commande doit être payée à l’avance. Le paiement à la livraison est exclu. |
| C-12 | Prévision des stocks | Aider le product manager à anticiper ses besoins de réapprovisionnement grâce à l’assistant intelligent. |
| C-13 | Vente en direct | Présenter des produits en direct, proposer des promotions et permettre aux clients de commander pendant la présentation. |
| C-14 | Connexion à un chatbot externe | Connecter SoukConnect au chatbot choisi par le client, sous réserve de compatibilité et des autorisations nécessaires. |
| C-15 | Conversation audio | Permettre au client d’échanger oralement avec l’assistant intelligent. |
| C-16 | Essayage virtuel | Montrer au client un aperçu du rendu d’un article à partir des photos qu’il fournit. |

### 2.4. Won’t — Exclusions de la première version

Aucune exclusion supplémentaire n’est définie à ce stade. Les priorités Must, Should
et Could déterminent l’ordre de réalisation.

## 3. Glossaire et cadre de fonctionnement

### 3.1. Glossaire

| Terme | Définition |
| --- | --- |
| Product manager | Personne responsable de ses produits, de leurs stocks et des commandes associées. |
| Client | Personne qui consulte le catalogue et passe commande. |
| SKU | Code unique qui identifie une variante de produit, par exemple un vêtement dans une taille et une couleur données. |
| Panier | Liste des articles sélectionnés avant la confirmation d’une commande. |
| Commande | Achat confirmé auquel sont associés une référence, un montant et un statut. |
| COD | Paiement à la livraison (*Cash on Delivery*). |
| Back office | Espace de gestion de la plateforme réservé aux utilisateurs autorisés. |
| Remboursement | Restitution totale ou partielle d’un montant déjà payé, après validation de la demande. |

### 3.2. Dispositions confirmées

- Le client doit disposer d’un compte pour passer commande.
- Un partenaire externe assure la livraison et met à jour les statuts de livraison.
- Un prestataire externe traite les paiements en ligne.

### 3.3. Remboursement en cas de non-réception

Le client peut demander un remboursement si les trois conditions suivantes sont réunies.

- Le client a déjà versé un montant pour la commande.
- Le client n’a pas reçu le produit.
- Le partenaire de livraison confirme la non-réception.

Les responsabilités liées à la validation et à l’exécution du remboursement restent
à préciser (section 8.2).

## 4. Acteurs et diagramme de cas d’utilisation

### 4.1. Acteurs et responsabilités

| Acteur | Responsabilités |
| --- | --- |
| Client | Consulte les produits, passe commande, suit la livraison, confirme la réception et contacte le support si nécessaire. |
| Product manager | Gère ses produits et ses stocks, traite les commandes qui le concernent et remet les produits préparés au partenaire de livraison. |
| Agent de support | Examine les problèmes signalés par les clients et les accompagne dans leur résolution. |
| Administrateur | Administre la plateforme, gère les accès et résout les problèmes techniques. |
| Partenaire de livraison | Prend en charge les produits, met à jour les statuts de livraison et confirme les cas de non-réception. |
| Banque ou prestataire de paiement | Traite les paiements en ligne et transmet le résultat des transactions à SoukConnect. |

### 4.2. Diagramme UML

Le diagramme de cas d’utilisation ne figure pas dans cette version du document.
La section 5 décrit les cas d’utilisation et leurs relations.

## 5. Cas d’utilisation

Les tableaux ci-dessous décrivent les cas d’utilisation du diagramme. La section 2
présente également les fonctionnalités complémentaires.

### 5.1. Compte, panier et commande

| ID | Cas d’utilisation | Acteur ou système | Description |
| --- | --- | --- | --- |
| UC-01 | S’inscrire | Client | Créer un compte en fournissant les informations requises. |
| UC-02 | Se connecter | Client | Accéder à son compte avec des identifiants valides. |
| UC-03 | Consulter le catalogue | Client | Parcourir les produits et consulter leurs fiches. |
| UC-04 | Ajouter un article au panier | Client | Sélectionner un article et une quantité disponible. |
| UC-05 | Vérifier le stock | Système | Contrôler la disponibilité de la quantité demandée lors de l’ajout au panier. |
| UC-06 | Signaler un stock insuffisant | Système | Informer le client si la quantité demandée dépasse le stock disponible. |
| UC-07 | Retirer un article du panier | Client | Retirer un article du panier. Le système recalcule le total. |
| UC-08 | Confirmer la commande | Client | Valider le contenu du panier, les informations de livraison et le mode de paiement. |
| UC-09 | Renseigner les informations de livraison | Client | Fournir les informations nécessaires à la livraison. |
| UC-10 | Choisir le mode de paiement | Client | Choisir entre le paiement à la livraison et le paiement en ligne. |
| UC-11 | Traiter le paiement en ligne | Client et prestataire de paiement | Le client lance le paiement. Le prestataire traite la transaction et transmet le résultat à SoukConnect. |

**Relations entre les cas d’utilisation**

- L’ajout au panier (UC-04) inclut la vérification du stock (UC-05). Le système
  signale un stock insuffisant (UC-06) uniquement si la quantité demandée est indisponible.
- La confirmation de commande (UC-08) inclut la saisie des informations de livraison
  (UC-09) et le choix du mode de paiement (UC-10). Le traitement du paiement en ligne
  (UC-11) intervient uniquement si le client choisit ce mode de paiement.

### 5.2. Back office et livraison

| ID | Cas d’utilisation | Acteurs | Description |
| --- | --- | --- | --- |
| UC-12 | Se connecter au back office | Product manager ou administrateur | Accéder à l’espace de gestion selon les droits associés à son rôle. |
| UC-13 | Consulter les stocks | Product manager | Consulter les quantités disponibles pour ses produits. |
| UC-14 | Modifier les stocks | Product manager | Mettre à jour les quantités disponibles. |
| UC-15 | Gérer les produits | Product manager | Ajouter, modifier ou retirer ses produits. |
| UC-16 | Remettre les produits au partenaire de livraison | Product manager et partenaire de livraison | Le product manager remet la commande préparée au partenaire de livraison. |
| UC-17 | Administrer le back office | Administrateur | Gérer les activités de la plateforme et les droits d’accès. |
| UC-18 | Accéder à la base de données | Administrateur | Consulter les données nécessaires à l’administration dans les limites de ses droits. |
| UC-19 | Traiter un problème technique | Administrateur | Analyser et résoudre un dysfonctionnement technique. |
| UC-20 | Mettre à jour les statuts de livraison | Partenaire de livraison | Actualiser le statut de la livraison à mesure qu’elle progresse. |
| UC-21 | Confirmer la non-réception | Partenaire de livraison | Confirmer que le client n’a pas reçu le produit. |

L’administration du back office (UC-17) inclut l’accès aux données nécessaires (UC-18).

### 5.3. Suivi, réception et support

| ID | Cas d’utilisation | Acteurs | Description |
| --- | --- | --- | --- |
| UC-22 | Suivre la commande | Client | Consulter l’avancement de sa commande jusqu’à la livraison. |
| UC-23 | Confirmer la réception | Client | Confirmer avoir reçu le produit. |
| UC-24 | Demander un remboursement | Client | Demander le remboursement d’un montant déjà payé lorsque le partenaire de livraison confirme la non-réception du produit. |
| UC-25 | Contacter le support | Client et agent de support | Échanger au sujet d’un problème rencontré par le client. |
| UC-26 | Traiter un problème client | Agent de support | Examiner le problème signalé et accompagner le client dans sa résolution. |

## 6. Règles de gestion

### 6.1. Comptes et droits d’accès

- **RG-01** — Le client doit disposer d’un compte pour commander. Il ne peut accéder
  qu’à ses propres données et commandes.
- **RG-02** — Le rôle de chaque utilisateur détermine les données auxquelles il peut
  accéder et les actions qu’il peut effectuer.

### 6.2. Panier, stock et commande

- **RG-03** — La quantité commandée doit être strictement positive et ne peut pas
  dépasser le stock disponible. Le système vérifie le stock avant la confirmation de la commande.
- **RG-04** — Le système recalcule le total du panier après chaque ajout, retrait
  ou modification de quantité.
- **RG-05** — Pour confirmer une commande, le client doit avoir un panier non vide,
  fournir des informations de livraison valides et choisir un mode de paiement.

### 6.3. Paiement

- **RG-06** — Le système considère un paiement en ligne comme réussi uniquement
  après confirmation du prestataire de paiement.
- **RG-07** — Si le client choisit le COD, il paie sa commande à la livraison.

### 6.4. Livraison, remboursement et support

- **RG-08** — Le product manager remet les produits préparés au partenaire de
  livraison. Ce dernier met à jour les statuts de livraison.
- **RG-09** — Le client ne peut confirmer la réception qu’après avoir reçu le produit.
- **RG-10** — Le remboursement ne peut porter que sur un montant déjà payé.
  Le partenaire de livraison doit avoir confirmé la non-réception du produit.
- **RG-11** — L’agent de support traite les problèmes des clients. L’administrateur
  traite les problèmes techniques.

## 7. Données et conformité réglementaire

SoukConnect doit respecter la réglementation marocaine applicable, notamment
la loi n° 09-08 relative au traitement des données à caractère personnel [2]
et les dispositions applicables de la loi n° 05-20 relative à la cybersécurité [1].

Pour chaque traitement, il faut préciser les données collectées, les finalités du
traitement, les destinataires des données et les durées de conservation. Cette analyse
doit couvrir notamment les traitements liés au compte Google, à l’historique d’achats,
aux photos et aux échanges avec les assistants.

## 8. Critères d’acceptation et points à valider

### 8.1. Critères d’acceptation

Une fonctionnalité est acceptée uniquement si elle remplit les quatre conditions suivantes.

- Elle respecte les spécifications et les règles de gestion.
- Elle satisfait aux normes et aux exigences réglementaires applicables.
- Tous les tests prévus par la procédure de validation ont été exécutés avec succès.
- Les résultats sont documentés et approuvés par le responsable de la validation.

Toute fonctionnalité non conforme doit être corrigée puis testée à nouveau avant
son acceptation.

### 8.2. Points à valider

| Sujet | Décision attendue |
| --- | --- |
| Remboursements (RG-10) | Déterminer qui valide les demandes et qui exécute les remboursements. |
| Chatbots externes (C-14) | Préciser lors de la conception les services compatibles et les fonctions accessibles pour chacun. ChatGPT et Claude figurent parmi les pistes envisagées [3, 4]. |

## Références

- [1] Loi n° 05-20 relative à la cybersécurité, publiée au Bulletin officiel.
- [2] CNDP — Lignes directrices relatives à la conformité des sites web à la loi n° 09-08.
- [3] OpenAI — Connexion d’un serveur MCP à ChatGPT.
- [4] Claude — Connecteurs personnalisés utilisant MCP.
