# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Stack
App web installable (PWA), responsive : mobile d'abord, ordinateur ensuite. Hébergement Vercel, code sur GitHub (ckn69/sabiil), backend Supabase (projet `sabiil`, eu-west-1 : base de données, auth, stockage, RLS). Décision de Nassim du 27/12/2026 : remplace la cible Expo / React Native, gardée éventuellement pour une V2. État actuel : prototype HTML autonome exporté de Claude Design (`index.html`, bundle), données en mémoire et en localStorage, pas encore branché à Supabase.

## Users
- Utilisateur principal : Nassim, musulman francophone pratiquant, qui organise sa journée autour des cinq prières et apprend sa religion (Coran, cours, mutūn, arabe).
- Première version : Nassim + des frères invités. App privée, accès sur invitation uniquement, pas d'inscription libre.
- Contexte d'usage : surtout sur téléphone, plusieurs fois par jour (autour des prières), parfois sur ordinateur.

## Product Purpose
Compagnon quotidien du musulman : organiser la journée autour des prières, puis compléter avec l'apprentissage et la discipline. Le succès se mesure à la rétention (revenir chaque jour), pas au temps passé dans l'app.

## Positioning
L'agenda est construit autour des cinq prières, pas l'inverse : chaque journée part des horaires de prière, et chaque activité porte un rappel de son mérite (hadith sourcé). Réunit dans un seul outil ce que l'utilisateur trouve aujourd'hui dans une app de prière, un agenda, une plateforme de cours et un tracker d'habitudes.

## Operating Context
- Les horaires de prière dépendent de la mosquée de l'utilisateur (Mawaqit visé ; aujourd'hui données locales).
- Ressources religieuses ajoutées et organisées par Nassim lui-même au fil du temps (Coran, adhkār, mutūn, cours audio et PDF), sans toucher au code.
- Groupe privé entre frères : messages, rappels bénéfiques, partage de ressources.

## Capabilities and Constraints
- Quatre espaces prioritaires pour la V1 : Accueil (tableau de bord), Bibliothèque de ressources, Emploi du temps, Groupe entre frères.
- Les autres modules existants (Apprendre, Mushaf, Adhkār, Notes, Objectifs, Habitudes, Flashcards, Zakat, Mode focus, Assistant, Profil/niveau, Mode voyage/dérogations) sont conservés et redessinés, pas supprimés.
- Navigation actuelle à 5 onglets : Accueil, Agenda, Apprendre, Groupes, Assistant.
- Responsive obligatoire : proportions justes sur mobile en priorité, puis ordinateur.
- Aucune fonctionnalité visible mais non fonctionnelle ; toute simulation doit être signalée clairement.
- Contenu pédagogique (leçons, fiches, QCM) écrit par Nassim uniquement.
- Groupes strictement privés, jamais de découverte publique ; confidentialité et sécurité des comptes prises au sérieux.
- Pas de services payants inutiles ; Supabase gratuit (partagé avec un autre projet de la même organisation).
- Undecided : stockage des fichiers lourds (Supabase Storage seul ou + Cloudflare R2), selon le volume de ressources ; structure de la base ; notifications.

## Brand Commitments
- Nom : Sabīl (سبيل).
- Langue : français ; termes arabes translittérés avec diacritiques corrects (Ṣalāt, ʿAṣr, ʿIshāʾ, adhkār, mutūn).
- Ton sobre et adulte, jamais infantilisant ; pas d'emoji dans l'interface (sauf éléments d'UI comme les arbres du mode focus).
- Direction demandée par Nassim : interface très simple, épurée, au style du dernier iOS (cartes aux beaux contours, couleurs sobres, rien de « fantaisie »), avec un beau vert islam ; couleurs inspirées de la Mosquée du Prophète (Masjid an-Nabawī) : vert profond du tapis, blanc marbre chaud, touches dorées. Refusé : l'arc solaire / ciel qui change selon l'heure.

## Evidence on Hand
- Prototype en ligne : sabiil-seven.vercel.app (fichier `index.html` du dépôt).
- Aucune donnée réelle d'utilisateur, aucun témoignage. Les données actuelles (utilisateur « Samy », date figée au vendredi 14 juin 2026, groupes, messages) sont des données de démonstration et ne doivent jamais être présentées comme réelles.

## Product Principles
1. La prière d'abord : tout le reste s'organise autour des cinq prières.
2. Simple et utile chaque jour plutôt que riche et chargé.
3. Rien d'affiché qui ne fonctionne pas vraiment.
4. Nassim garde la main : il ajoute ses ressources et décide des choix importants.
5. Privé par défaut : les échanges entre frères restent entre eux.
