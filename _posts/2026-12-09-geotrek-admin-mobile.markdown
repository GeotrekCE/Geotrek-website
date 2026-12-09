---
title: "Geotrek-admin-mobile : une nouvelle application dédiée aux usages de terrain"
date: 2026-12-09
lang: fr
ref: post-20261209
---

<h3>
  La première version de <a href="https://github.com/GeotrekCE/Geotrek-admin/releases/tag/2.125.0"><strong>Geotrek-admin-mobile (GTAM)</strong></a> est disponible ! Présentée à la communauté lors des Rencontres Geotrek 2026 à Millau, cette nouvelle application permet aux agents et gestionnaires de consulter, modifier et créer des données directement depuis leur smartphone ou leur tablette, y compris hors connexion.
</h3>

<p>
  Pensée comme un prolongement de Geotrek-admin sur le terrain, elle vise à faciliter la saisie des données au plus près des interventions, limiter les doubles saisies et fluidifier les échanges entre le terrain et le bureau.
</p>

<p>
  <img style="max-width: 100%;" src="{{ site.baseurl }}/assets/img/2026/gtam3.png" title="Interface de Geotrek-admin-mobile">
</p>


<!--more-->

<h2>Un projet issu des besoins de la communauté Geotrek</h2>
<p>Geotrek-admin-mobile est né de besoins exprimés par les structures gestionnaires, confrontées aux contraintes de consultation et de saisie des données lors de leurs interventions sur le terrain.</p>
<p>Porté dans le cadre du <strong>groupement de développement Geotrek</strong>, le projet a bénéficié d'une mutualisation des moyens et d'une démarche de conception collective associant groupes de travail, ateliers de conception et Cafés Geotrek.</p>
<p>Ces échanges ont permis de définir les usages prioritaires, de prendre en compte les contraintes du travail hors connexion et de préciser le périmètre fonctionnel de cette première version.</p>

<h2>Une application pensée pour les usages de terrain</h2>
<p>Geotrek-admin-mobile repose sur une Progressive Web App (PWA), une application web accessible directement depuis un navigateur, sans installation depuis un store. Elle peut également être ajoutée à l'écran d'accueil d'un smartphone ou d'une tablette.</p>
<p>Cette première version se concentre sur quatre modules particulièrement utiles lors des sorties terrain :</p>
<ul>
  <li>Aménagements</li>
  <li>Signalétiques</li>
  <li>Interventions</li>
  <li>Signalements</li>
</ul>
<p>L'application s'articule autour de <strong>trois usages principaux</strong> :</p>
<ul>
  <li><strong>Consulter les données existantes</strong> : retrouver les objets à proximité sur une carte interactive, à l'aide de la géolocalisation, de la recherche et des filtres. Depuis la fiche métier, le bouton « Itinéraire » permet de lancer un calcul d'itinéraire vers l'objet via l'application de navigation de l'appareil.</li>
  <li><strong>Modifier les informations existantes</strong> : actualiser une fiche métier, renseigner des observations ou ajouter des photos directement sur le terrain.</li>
  <li><strong>Créer de nouveaux objets</strong> : inventorier un aménagement, recenser une signalétique, renseigner une intervention ou créer un signalement.</li>
</ul>
<p>Les formulaires de saisie, les référentiels et les permissions des utilisateurs s'appuient sur ceux de Geotrek-admin, assurant une continuité entre les deux environnements.</p>

<h2>Le mode hors ligne au cœur de l'application</h2>
<p>Le fonctionnement de Geotrek-admin-mobile repose sur un système de synchronisation différée permettant de travailler dans des secteurs où la couverture réseau est limitée ou inexistante.</p>
<p><strong>Avant la sortie terrain</strong>, l'utilisateur télécharge les référentiels de saisie, les fonds cartographiques disponibles hors ligne et les données métiers correspondant à sa zone d'intervention.</p>
<p><strong>Pendant la sortie</strong>, il peut consulter, modifier et créer des données sans connexion. Les informations saisies sont enregistrées localement sur son appareil.</p>
<p><strong>De retour en zone couverte</strong>, l'utilisateur synchronise ses créations et modifications avec Geotrek-admin afin de les intégrer à la base de données.</p>
<p>Ce fonctionnement permet de limiter les ressaisies tout en conservant Geotrek-admin comme socle central de gestion des données.</p>

<h2>Comment accéder à Geotrek-admin-mobile ?</h2>
<p>Geotrek-admin-mobile est disponible à partir de la version 2.125.0 de Geotrek-admin.</p>
<p>Pour le moment, le raccourci vers l'application dans le menu utilisateur de Geotrek-admin est masqué. Pour y accéder, il suffit d'ajouter <strong><code>/m</code> à la fin de l'adresse de son instance Geotrek-admin</strong>, depuis le navigateur de son smartphone ou de sa tablette.</p>
<p>Par exemple, pour l'instance de démonstration de Geotrek : <a href="https://demo-admin.geotrek.fr/m">https://demo-admin.geotrek.fr/m</a></p>
<p>L'utilisateur peut ensuite se connecter avec ses identifiants habituels Geotrek-admin et procéder au téléchargement des données nécessaires à sa sortie terrain.</p>
<p>
  <img style="max-width: 100%; height: auto;" width="570" src="{{ site.baseurl }}/assets/img/2026/gtam1.png" alt="Interfaces de Geotrek-admin-mobile">
</p>

<h2>Un outil complémentaire à Geotrek-admin</h2>
<p>Geotrek-admin-mobile n'a pas vocation à remplacer Geotrek-admin ni à reproduire l'ensemble de ses fonctionnalités sur smartphone.</p>
<p>Les opérations complexes, telles que la gestion des tronçons, la segmentation dynamique ou l'administration avancée de la plateforme, restent réalisées dans Geotrek-admin.</p>
<p>Les deux applications répondent ainsi à des contextes d'utilisation complémentaires :</p>
<ul>
  <li><strong>Geotrek-admin</strong> pour administrer, structurer et gérer les données ;</li>
  <li><strong>Geotrek-admin-mobile</strong> pour les consulter, les créer et les actualiser au plus près du terrain.</li>
</ul>
<p>
  <img style="max-width: 100%; height: auto;" width="570" src="{{ site.baseurl }}/assets/img/2026/gtam2.png" alt="Interfaces de Geotrek-admin-mobile">
</p>

<h2>Une première version appelée à évoluer</h2>
<p>Cette première version constitue une base fonctionnelle qui pourra être enrichie progressivement en fonction des besoins et des retours d'expérience des structures utilisatrices.</p>
<p>Plusieurs pistes d'évolution ont déjà été identifiées ou restent à étudier :</p>
<ul>
  <li>La configuration des champs affichés dans les formulaires</li>
  <li>Le filtrage temporel des données à télécharger</li>
  <li>Le téléchargement des médias pour une consultation hors connexion</li>
  <li>L'affichage des objets et itinéraires liés</li>
  <li>L'amélioration de la gestion des conflits de synchronisation</li>
  <li>L'ouverture à de nouveaux modules, comme les chantiers, les points d'intérêt (POI) ou les événements</li>
</ul>
<p>Ces évolutions pourront être discutées et priorisées collectivement au sein de la communauté Geotrek.</p>

<h2>Contribuez aux prochaines évolutions de Geotrek-admin-mobile !</h2>
<p>Les structures utilisatrices sont invitées à expérimenter cette première version et à partager leurs retours d'expérience, les difficultés rencontrées et leurs suggestions d'amélioration.</p>
<p>Ces contributions permettront d'alimenter les réflexions collectives et d'orienter les prochaines évolutions de l'application au regard des usages réels sur le terrain.</p>
<p>Les retours peuvent être partagés dans <a href="https://docs.numerique.gouv.fr/docs/6d82e4e0-6634-4389-95de-a1258efc89cc/" target="_blank" rel="noopener">l'espace collaboratif dédié aux évolutions de Geotrek-admin-mobile</a> ou directement sur le <a href="https://github.com/GeotrekCE/Geotrek-admin/issues" target="_blank" rel="noopener">dépôt GitHub de Geotrek-admin</a>.</p>

<h2>Ressources pour aller plus loin</h2>
<ul>
  <li><a href="https://github.com/GeotrekCE/Geotrek-admin/releases/tag/2.125.0" target="_blank" rel="noopener">Notes de version de Geotrek-admin 2.125.0</a></li>
  <li><a href="https://geotrek.readthedocs.io/en/latest/advanced-configuration/settings-for-geotrek-admin-mobile.html#settings-for-geotrek-admin-mobile" target="_blank" rel="noopener">Documentation de Geotrek-admin-mobile</a></li>
  <li><a href="https://geotrek.ecrins-parcnational.fr/rencontres/2026/ateliers/Atelier-1C-Geotrek-admin-mobile.pdf" target="_blank" rel="noopener">Présentation de Geotrek-admin-mobile aux Rencontres Geotrek 2026</a></li>
  <li><a href="https://geotrek.ecrins-parcnational.fr/ressources/gt/16-gta-mobile/2026-04-30-GTAM-Synthese-Conception-v1.pdf" target="_blank" rel="noopener">Synthèse de conception technique et fonctionnelle</a></li>
  <li><a href="https://geotrek.ecrins-parcnational.fr/ressources/gt/16-gta-mobile/2026-04-GTAM-ADR.pdf" target="_blank" rel="noopener">Enregistrement de décision architecturale (ADR)</a></li>
  <li><a href="https://docs.numerique.gouv.fr/docs/6d82e4e0-6634-4389-95de-a1258efc89cc/" target="_blank" rel="noopener">Espace collaboratif de recueil des retours utilisateurs</a></li>
  <li><a href="https://github.com/GeotrekCE/Geotrek-admin/issues" target="_blank" rel="noopener">Dépôt GitHub de Geotrek-admin</a></li>
</ul>
