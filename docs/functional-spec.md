# TravelSpace — Cahier des charges fonctionnel

## 1. Vue d'ensemble

TravelSpace est une super-app de voyage qui centralise dans un seul produit :
- Marketplace touristique (stays, activities, tours, transport)
- Création et gestion de trips sur mesure
- Open Trips (trips incomplets ouverts à complétion)
- Réseau professionnel touristique
- Community (feed, groupes, recommandations, événements)
- Chat centralisé (individuel, groupe, négociation)
- Assistant IA Trip Pilot
- Live Map
- Paiement centralisé avec split automatique

---

## 2. Comptes et permissions

### 2.1 Client

| Action | Autorisé |
|--------|----------|
| Réserver stays / activities / tours / transport | ✅ |
| Créer un trip | ✅ |
| Rejoindre un trip existant | ✅ |
| Rejoindre un open trip | ✅ |
| Rejoindre un groupe Community | ✅ |
| Publier dans le feed Community | ✅ |
| Chatter (individuel, groupe, trip) | ✅ |
| Utiliser Trip Pilot (Traveler Mode) | ✅ |
| Laisser des reviews | ✅ |
| Publier des services | ❌ |
| Gérer une équipe | ❌ |

### 2.2 Supplier

| Action | Autorisé |
|--------|----------|
| Toutes les actions Client | ✅ |
| Publier des listings (stay, activity, tour, transport) | ✅ |
| Répondre à des demandes (open trips, requests) | ✅ |
| Compléter un Open Trip (soumettre un service) | ✅ |
| Créer ses propres trips | ✅ |
| Collaborer avec d'autres suppliers | ✅ |
| Recevoir des paiements via wallet | ✅ |
| Accéder au Supplier Dashboard | ✅ |
| Utiliser Trip Pilot Pro (Supplier Mode) | ✅ |
| Gérer une équipe | ❌ |
| Gérer des commissions | ❌ |

### 2.3 Organisation

Compte vérifié étendu du Supplier.

| Action | Autorisé |
|--------|----------|
| Toutes les actions Supplier | ✅ |
| Créer des trips complexes multi-suppliers | ✅ |
| Assembler plusieurs suppliers dans un trip | ✅ |
| Gérer une équipe avec rôles et permissions | ✅ |
| Gérer des commissions et marges | ✅ |
| Publier des offres complètes packagées | ✅ |
| Accéder au Organization Dashboard | ✅ |
| Utiliser Trip Pilot (Organization Mode) | ✅ |
| Simuler des scénarios de pricing | ✅ |

---

## 3. Modules fonctionnels

### 3.1 Home

**Objectif :** Point d'entrée personnalisé et accès rapide à toutes les fonctionnalités.

**Sections :**
- Search bar globale (destinations, dates, type)
- Recommandations personnalisées (basées sur historique, préférences, localisation)
- Destinations populaires
- Trending Stays / Activities / Tours
- Trips recommandés
- Open Trips à proximité
- Deals du moment
- Live Map preview
- Continuer un trip en brouillon
- Suggestions Trip Pilot

**Logique de personnalisation :**
- Si nouveau compte : afficher les tendances globales et les destinations populaires
- Si compte avec historique : prioriser les destinations visitées, les types d'activités réservées, le budget habituel
- Géolocalisation optionnelle pour les Open Trips et Deals proches

---

### 3.2 Marketplace

#### 3.2.1 Stays

**Description :** Catalogue de tous les hébergements disponibles.

**Catégories :** Hotels, Riads, Apartments, Villas, Resorts, Hostels, Camps, Glamping, Guest Houses, Unique Stays.

**Fonctionnement :**
1. Le Supplier crée un listing (unité, tarifs, disponibilités, photos, règles)
2. Le Client recherche via filtres (destination, dates, guests, prix, rating, amenities)
3. Le Client consulte le Stay Detail (galerie, description, équipements, reviews, carte, profil hôte)
4. Le Client sélectionne dates et guests → voir disponibilité
5. Le Client réserve → paiement → confirmation → chat avec hôte possible
6. Post-séjour : le Client laisse une review

**Filtres :** destination, dates, guests, prix (min/max), rating minimum, vérifié uniquement, amenities (piscine, wifi, parking, etc.), politique d'annulation, instant booking.

**Règles métier :**
- Un Supplier peut avoir plusieurs listings
- Chaque listing a un calendrier de disponibilité indépendant
- Le prix peut être dynamique (weekend, saison, last minute)
- La politique d'annulation est définie par le Supplier (flexible, modérée, stricte)
- L'instant booking permet la confirmation automatique sans validation manuelle

---

#### 3.2.2 Activities

**Description :** Catalogue d'activités proposées par des Suppliers.

**Catégories :** Adventure, Outdoor, Desert, Water Sports, Cultural, Food Experiences, Wellness, Workshops, Family Activities, Nightlife.

**Fonctionnement :**
1. Le Supplier crée une activité (type, description, capacité, durée, prix, créneaux)
2. Le Client recherche (filtres : destination, date, prix, durée, individuel/groupe, langue)
3. Le Client consulte l'Activity Detail
4. Le Client choisit un créneau → réservation → paiement
5. Option "Add to Trip" : ajoute l'activité à un trip existant ou crée un nouveau trip

**Règles métier :**
- Une activité a une capacité maximale par créneau
- Si capacité atteinte : afficher "Complet" + option liste d'attente
- Les activités peuvent être individuelles ou en groupe
- Le transport peut être inclus ou en option payante

---

#### 3.2.3 Tours

**Description :** Circuits organisés, d'une journée ou multi-jours.

**Catégories :** Day Trips, Multi-Day Trips, Desert Trips, Guided Tours, Private Tours, Group Tours, City Tours, Road Trips.

**Fonctionnement :**
1. Le Supplier/Organisation crée un tour avec itinéraire détaillé
2. Le Client consulte le Tour Detail avec l'itinéraire jour par jour
3. Le Client réserve une place (individuelle ou groupe)
4. Option Join : rejoindre un tour existant avec des places libres

**Règles métier :**
- Un tour a un nombre de participants min et max
- Si min non atteint à J-X avant départ : le tour peut être annulé ou reporté
- Le Supplier fixe le prix par personne (individuel) ou par groupe
- Multi-Day Tours incluent l'hébergement et/ou le transport selon configuration

---

#### 3.2.4 Transport

**Description :** Tous les services de transport.

**Catégories :** Airport Transfers, Tourist Transport, Private Driver, Car Rental, Van/Minibus, Flight Tickets, Train Tickets, Ferry Tickets, Bus Tickets.

**Fonctionnement :**
1. Le Client entre itinéraire (départ, arrivée, date, passagers)
2. Résultats filtrés par type, prix, rating, véhicule
3. Le Client réserve → paiement → confirmation + coordonnées chauffeur/provider

**Règles métier :**
- Airport Transfer : le provider suit les infos de vol pour ajuster l'heure
- Car Rental : gestion de la disponibilité du véhicule par dates
- Les tickets (vols, trains, ferries) sont soit fournis directement par des Suppliers soit via intégrations tierces

---

#### 3.2.5 Trips

**Description :** Trips complets créés par des Clients, Suppliers ou Organisations.

**Concept :** Un Trip est un assemblage d'éléments (stay, activity, transport, guide) avec un itinéraire, des dates, un budget et des participants.

**Types :**
- **Individual Trip :** pour une seule personne ou un groupe privé
- **Group Trip :** ouvert à d'autres participants (jusqu'à capacité max)

**Statuts d'un Trip :**
- `draft` : en cours de création
- `published` : visible publiquement
- `open` : accepte encore des participants
- `confirmed` : complet et confirmé
- `ongoing` : en cours
- `completed` : terminé
- `cancelled` : annulé

**Fonctionnement :**
1. Créateur (Client/Supplier/Organisation) crée le Trip
2. Définit itinéraire, dates, budget, type (individual/group), visibilité (public/private)
3. Ajoute des composants (stays, activities, transport) via Marketplace ou Open Trip
4. Publie le Trip
5. Si Group : autres utilisateurs peuvent rejoindre (selon règles du créateur)
6. Paiement centralisé : chaque participant paie sa part, distribution automatique aux Suppliers

**Règles métier :**
- Un Trip peut être entièrement créé manuellement, ou assisté par Trip Pilot
- Le créateur peut inviter des participants directement
- Le créateur peut définir des conditions d'accès (approbation manuelle, questions, etc.)
- Un Trip peut devenir un Open Trip si des éléments sont manquants

---

#### 3.2.6 Open Trips

**Description :** Trips incomplets ouverts à la complétion.

**Raison d'être :**
- Un Client a une idée de trip mais n'a pas trouvé tous les éléments
- Un Client cherche d'autres voyageurs pour compléter un groupe
- Un Client cherche des Suppliers pour des composants spécifiques
- Un Supplier cherche des partenaires pour assembler une offre

**Statuts possibles :**
- `Missing Activity` : cherche une activité
- `Missing Transport` : cherche du transport
- `Missing Stay` : cherche un hébergement
- `Missing Guide` : cherche un guide
- `Missing Travelers` : cherche des co-voyageurs
- `Pending Budget` : budget non encore fixé
- `Awaiting Confirmation` : en attente de confirmation de composants

**Fonctionnement :**
1. Créateur publie un Open Trip avec description du besoin
2. Suppliers voient les Open Trips correspondant à leurs services → soumettre une proposition
3. Autres Clients voient les Open Trips avec `Missing Travelers` → demande de rejoindre
4. Quand tous les éléments sont complets : le Trip passe en statut `confirmed`

**Flux de proposition Supplier :**
1. Supplier consulte l'Open Trip Detail
2. Supplier clique "Propose my service"
3. Supplier soumet une offre (prix, conditions, détails)
4. Créateur reçoit la proposition dans son Chat (Negotiation Thread)
5. Négociation possible
6. Acceptation → le service est ajouté au Trip → paiement planifié

**Règles métier :**
- Un Open Trip peut recevoir plusieurs propositions pour le même besoin
- Le créateur choisit la proposition retenue
- Un Supplier peut modifier sa proposition tant qu'elle n'est pas acceptée
- Si un Open Trip n'est pas complété dans X jours : notification au créateur

---

#### 3.2.7 Deals

**Description :** Offres promotionnelles et réductions limitées dans le temps.

**Types :** Last Minute, Flash Deals, Seasonal Offers, Supplier Promotions, Group Deals, Premium Deals.

**Fonctionnement :**
- Les Suppliers créent des Deals avec prix réduit, période de validité et conditions
- Les Deals apparaissent dans la section Deals, sur la Home et dans les résultats de recherche (badge)
- Le Client peut "Claim" un Deal (réservation directe) ou le sauvegarder / partager
- Les Flash Deals ont un compte à rebours visible

**Règles métier :**
- Un Deal a une date d'expiration stricte
- Un Deal peut avoir un nombre limité de places
- Les Group Deals requièrent un nombre minimum de participants pour être activés

---

#### 3.2.8 Concierge

**Description :** Service premium de planification personnalisée avec un humain ou une IA.

**Types :** Personal, Luxury, Group, Corporate.

**Fonctionnement :**
1. Le Client soumet une requête (destination, dates, budget, préférences)
2. Attribution à un concierge (humain ou Trip Pilot avancé)
3. Communication via Concierge Chat
4. Le concierge propose un itinéraire géré
5. Client approuve et paie
6. Suivi en temps réel possible

---

### 3.3 Community

**Objectif :** Couche sociale d'inspiration, partage et connexion entre voyageurs.

#### 3.3.1 Feed

- Posts (texte, photo, vidéo, story, travel updates)
- Contenu de Suppliers (nouvelles offres, disponibilités)
- Algorithme de feed basé sur : relations, destinations sauvegardées, groupes rejoints, activité récente
- Actions : Like, Comment, Share, Save, Message, Join Trip depuis un post

#### 3.3.2 Groups

- Groupes par destination, intérêt ou planification de trip
- Types : public (visible et rejoignable librement) / privé (sur invitation ou approbation)
- Chaque groupe a : feed de posts, chat dédié, liste de membres, section trips
- Action "Start trip from group" : créer un Trip en prenant les membres du groupe comme participants

#### 3.3.3 Discussions

- Forum de questions/réponses et discussions thématiques
- Topics créés par les utilisateurs
- Replies et mentions
- Modération par la plateforme

#### 3.3.4 Recommendations

- Lieux recommandés par la communauté (restaurants, cafés, plages, hidden gems, etc.)
- Note globale agrégée depuis les reviews
- Vue carte des recommandations
- Filtre "Nearby" basé sur la géolocalisation

#### 3.3.5 Events

- Événements créés par des Clients, Suppliers ou Organisations
- Types : événement local, trip event, meet-up de voyageurs
- Rejoindre un événement = inscription + notification de rappel

#### 3.3.6 Live Map

- Carte temps réel type Snap Map
- Affiche : activités en cours, trips en cours, statuts de Suppliers, stories, deals proches, Open Trips proches
- Clic sur un point : profil, statut, activité, disponibilité, boutons Message / Join / Book
- Partage de localisation : optionnel et contrôlé par chaque utilisateur dans les Settings

---

### 3.4 Chat

**Objectif :** Messagerie centrale pour toutes les interactions de la plateforme.

#### Types de conversations

| Type | Description |
|------|-------------|
| Individual Chat | 2 utilisateurs (client ↔ client, client ↔ supplier, etc.) |
| Group Chat | Plusieurs utilisateurs (groupe Community) |
| Trip Chat | Tous les participants d'un Trip |
| Negotiation Chat | Client ↔ Supplier lors d'une soumission d'offre |
| Supplier-to-Supplier Chat | Collaboration entre Suppliers |
| Concierge Chat | Client ↔ Concierge |
| Support Chat | Utilisateur ↔ Support TravelSpace |

#### Fonctionnalités

- Texte, audio, image, document, localisation
- Offer Card : partage d'une offre directement dans le chat
- Payment Link : demande de paiement depuis le chat
- Invite to Trip : invitation à rejoindre un trip
- Statut vu (read receipts)
- Filtres inbox : All / Trips / Groups / Suppliers / Concierge / Support

#### Règles métier

- Le Negotiation Chat est créé automatiquement quand un Supplier soumet une offre sur un Open Trip
- Le Trip Chat est créé automatiquement quand le Trip est publié / confirmé
- Les messages contenant des Payment Links sont tracés et liés aux transactions

---

### 3.5 Profile

#### 3.5.1 Dashboard

**Client :** upcoming bookings, my trips, open requests, suggestions, recent chats.

**Supplier :** bookings, matching requests (open trips et demandes matchant ses services), revenue (ce mois), profile improvement score, open opportunities.

**Organisation :** active trips, partner activity, team tasks, revenue, collaboration requests.

#### 3.5.2 Bookings

Liste de toutes les réservations (stays, activities, tours, transport, concierge) avec statut : `pending`, `confirmed`, `ongoing`, `completed`, `cancelled`.

#### 3.5.3 Trips

- Created Trips : trips créés par l'utilisateur
- Joined Trips : trips rejoints
- My Offers : offres soumises (Supplier)
- Draft Trips : trips en cours de création

#### 3.5.4 Open Trips

- My Open Trips : trips ouverts créés
- Joined Open Trips : open trips rejoints
- Missing Items : liste des composants manquants sur mes trips
- Completion Suggestions : suggestions de Trip Pilot pour compléter les items manquants

#### 3.5.5 Saved

Listes de favoris par catégorie : stays, activities, tours, trips, deals, suppliers.

#### 3.5.6 Reviews

- Reviews Given : avis laissés
- Reviews Received : avis reçus
- Pending Reviews : réservations/trips complétés sans review encore

**Règles :**
- Un utilisateur peut noter le trip global + chaque supplier individuellement
- Les reviews en attente génèrent des rappels notifications
- Une review peut être éditée dans les 48h après publication

#### 3.5.7 Payments

- Wallet : solde disponible
- Transactions : historique complet
- Payouts : retraits vers compte bancaire (Supplier/Organisation)
- Refunds : remboursements
- Payment Methods : cartes, Apple Pay, Google Pay, PayPal
- Bank Accounts : comptes bancaires pour les payouts

#### 3.5.8 Settings

- Personal Info (nom, photo, bio, langues parlées)
- Security (mot de passe, 2FA, sessions actives)
- Notifications (granularité par type d'événement, canal : push/email/SMS)
- Language
- Currency
- Privacy (visibilité profil, partage localisation, qui peut me contacter)
- Verification Status (badge de vérification identité/entreprise)
- Travel Preferences (types d'activités préférées, budget habituel, destinations favorites)

---

### 3.6 Trip Pilot

**Objectif :** Assistant IA central de TravelSpace, accessible depuis le bouton flottant.

#### 3.6.1 Traveler Mode

L'utilisateur décrit son besoin en langage naturel (texte ou voix).

**Flux :**
1. Utilisateur saisit ou dicte son besoin ("Je veux 3 jours dans le désert avec du camping pour 4 personnes, budget 800€")
2. Trip Pilot analyse l'intention (destination, durée, type, budget, groupe)
3. Trip Pilot cherche les offres existantes dans la Marketplace
4. Si offres trouvées : présente les options avec comparatif
5. Si offres partiellement trouvées : propose d'assembler les éléments disponibles
6. Si offres insuffisantes : propose de créer un Trip ou un Open Trip
7. Budget Optimizer : pour chaque option, affiche la répartition budgétaire et les économies possibles
8. L'utilisateur peut réserver directement, créer un Trip ou publier en Open Trip

**Capacités :**
- Compréhension du langage naturel (texte + voix)
- Contextualisation (historique de l'utilisateur, ses préférences, ses trips passés)
- Matching avec les offres de la Marketplace
- Génération d'itinéraire jour par jour
- Détection de conflits (chevauchements de dates, distance impossible)
- Suggestions d'alternatives si budget dépassé
- Recommandation de Suppliers selon trust score et disponibilité

#### 3.6.2 Supplier Mode

Le Supplier veut construire et publier une offre.

**Flux :**
1. Supplier décrit ce qu'il peut offrir ("J'ai un camp dans le désert pour 8 personnes, je cherche un guide et du transport depuis Marrakech")
2. Trip Pilot identifie ce qui manque
3. Trip Pilot cherche des Suppliers compatibles (guide, transport)
4. Trip Pilot propose des partenariats + pricing recommandé
5. Trip Pilot génère une version standard et une version premium de l'offre
6. Supplier publie l'offre complète ou envoie une proposition aux partenaires

#### 3.6.3 Organization Mode

Pour les Organisations qui assemblent des trips complexes.

**Fonctions supplémentaires :**
- Ajouter des composants multiples (plusieurs stays, plusieurs activités, guides multiples)
- Définir les marges par composant
- Simuler différents scénarios de pricing (low cost, standard, premium)
- Définir les commissions par rôle (organisateur principal, co-organisateur, supplier)
- Gérer les rôles d'équipe dans la construction du trip
- Publier le trip assemblé avec toutes les informations

#### 3.6.4 Historique IA

- Sessions sauvegardées : chaque conversation Trip Pilot est sauvegardée
- Plans sauvegardés : itinéraires générés mais pas encore réservés
- Supplier searches sauvegardées
- Possibilité de rouvrir une session et la continuer

---

### 3.7 Système de reviews

**Architecture des notes :**

Pour chaque Trip complété, le Client peut noter :

1. **Le Trip global** (1-5 étoiles + commentaire) — mesure l'expérience complète
2. **Chaque Supplier individuellement** (1-5 étoiles + commentaire par dimension) — permet d'identifier précisément l'origine d'une mauvaise expérience
3. **L'organisateur / Organisation** (si applicable) — mesure la coordination, communication, sérieux

**Dimensions de note par Supplier (exemples) :**
- Stay : propreté, confort, rapport qualité/prix, communication hôte, emplacement
- Activity : sécurité, fun, guide, équipement, rapport qualité/prix
- Transport : ponctualité, confort, chauffeur, propreté

**Impact des reviews :**
- Mise à jour du score global Supplier (moyenne pondérée des reviews)
- Impact sur le ranking dans les résultats de recherche
- Impact sur le trust score (voir section dédiée)
- Les reviews négatives déclenchent une alerte dans l'Admin Panel

**Règles :**
- Un Client ne peut noter qu'après la fin de la réservation / du trip
- Un Supplier peut répondre publiquement à une review
- Les reviews sont modérées (signalement possible)
- Une review ne peut pas être supprimée par le Supplier, seulement par l'Admin en cas de violation

---

### 3.8 Système de confiance (Trust Score)

**Vérification des comptes :**

| Niveau | Éléments vérifiés |
|--------|-------------------|
| Basic | Email + téléphone |
| Identity | Pièce d'identité |
| Business | Registre commercial + licence |
| Premium | Assurance + documents légaux + coordonnées vérifiées |

**Badges :**
- `Verified` : identité ou entreprise vérifiée
- `Top Rated` : note moyenne ≥ 4.8 sur 50+ reviews
- `Trusted` : haut taux de completion + faible taux d'annulation
- `Fast Response` : temps de réponse moyen < 1h
- `Premium Partner` : vérification complète + partenariat officiel

**Trust Score (0-100) calculé sur :**
- Score de reviews (pondéré par volume)
- Taux d'annulation (impact négatif fort)
- Taux de plaintes et disputes
- Vitesse de réponse moyenne
- Taux de completion (trips/bookings terminés vs annulés)
- Niveau de vérification atteint

---

### 3.9 Système de paiement

**Principe :** Le Client paie une seule fois. La plateforme distribue automatiquement les montants aux Suppliers concernés.

**Flux de paiement :**
```
Client paie → Escrow/Wallet plateforme → Confirmation du service → Split automatique → Payout Suppliers
```

**Étapes détaillées :**
1. **Booking** : Client sélectionne son service et valide
2. **Paiement** : Client paie via le moyen de son choix
3. **Escrow** : Le montant est retenu sur le wallet plateforme
4. **Confirmation** : Supplier confirme la prestation (check-in, départ, etc.)
5. **Split** : La plateforme calcule la répartition (Supplier A : X%, Supplier B : Y%, commission plateforme : Z%)
6. **Payout** : Chaque Supplier reçoit sa part dans son wallet → retrait vers compte bancaire

**Moyens de paiement :**
- Carte bancaire (Visa, Mastercard)
- Apple Pay
- Google Pay
- PayPal
- Wallet TravelSpace
- Virement bancaire

**Cas d'un trip multi-suppliers :**
```
Trip total = 1200€
├── Stay (Supplier A) : 600€ → Payout Supplier A après check-in
├── Activity (Supplier B) : 200€ → Payout Supplier B après activité
├── Transport (Supplier C) : 150€ → Payout Supplier C après trajet
├── Guide (Supplier D) : 150€ → Payout Supplier D après prestation
└── Commission plateforme : 100€ (≈8.3%)
```

**Remboursements :**
- Selon la politique d'annulation du Supplier
- En cas de litige : l'Admin intervient et peut forcer un remboursement
- Les remboursements retournent sur le wallet ou le moyen de paiement original

---

### 3.10 Système de notifications

**Canaux :** Push mobile, Email, SMS (pour les événements critiques).

**Types d'événements notifiés :**

| Événement | Push | Email | SMS |
|-----------|------|-------|-----|
| Nouvelle réservation | ✅ | ✅ | ✅ |
| Confirmation réservation | ✅ | ✅ | ✅ |
| Nouveau message | ✅ | ❌ | ❌ |
| Nouvelle proposition sur Open Trip | ✅ | ✅ | ❌ |
| Rappel review en attente | ✅ | ✅ | ❌ |
| Deal proche expirant | ✅ | ❌ | ❌ |
| Nouveau participant Trip | ✅ | ✅ | ❌ |
| Paiement reçu | ✅ | ✅ | ✅ |
| Annulation | ✅ | ✅ | ✅ |
| Alerte sécurité | ✅ | ✅ | ✅ |

---

## 4. Règles transversales

### Modération
- Tout contenu publié (listings, posts, reviews, profiles) est soumis à modération
- Modération automatique (filtres IA sur contenu interdit) + modération humaine pour les signalements
- Un listing/compte suspendu ne disparaît pas immédiatement mais est masqué en attente d'examen

### Gestion des conflits (Disputes)
1. Utilisateur signale un problème via l'interface
2. Création automatique d'un ticket Dispute dans l'Admin Panel
3. Les deux parties peuvent soumettre des preuves (photos, messages, documents)
4. L'Admin tranche dans un délai de 5 jours ouvrables
5. Décision : remboursement total, partiel, ou rejet de la demande

### Annulations
- Chaque Supplier définit sa politique (flexible / modérée / stricte)
- En cas d'annulation par le Supplier : remboursement intégral + compensation Client si applicable
- En cas d'annulation par le Client : selon la politique du Supplier

### RGPD / Privacy
- Les données de localisation ne sont jamais stockées sans consentement explicite
- Le partage de localisation sur la Live Map est opt-in
- Les données personnelles sont exportables et supprimables sur demande
