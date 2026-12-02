-- =====================================================================
-- Portfolio de compétences – BUT Science des Données, parcours VCOD
-- Script d'initialisation REJOUABLE (exécuté à chaque démarrage)
--   CREATE TABLE IF NOT EXISTS : ne recrée pas une table existante
--   ON CONFLICT ... DO UPDATE   : met à jour les lignes déjà présentes
-- Ordre : les tables référencées par une clé étrangère sont créées avant.
-- Les lignes marquées "EXEMPLE" sont à remplacer par MES vraies données.
-- =====================================================================

-- ---------------------------------------------------------------------
-- 1. ETUDIANT : moi (présentation, contact, compte de connexion)
--    Relie PROJET et PARCOURS : aucune table isolée.
-- ---------------------------------------------------------------------
CREATE TABLE IF NOT EXISTS etudiant (
    id_etudiant       SERIAL PRIMARY KEY,
    nom               TEXT NOT NULL,
    prenom            TEXT NOT NULL,
    accroche          TEXT,
    email             TEXT,
    github            TEXT,
    linkedin          TEXT,
    login             TEXT UNIQUE,
    mot_de_passe_hash TEXT              -- jamais de mot de passe en clair
);

-- ---------------------------------------------------------------------
-- 2. COMPETENCE : les 4 compétences du BUT SD VCOD + mes compétences humaines
-- ---------------------------------------------------------------------
CREATE TABLE IF NOT EXISTS competence (
    id_competence CHAR(2) PRIMARY KEY,
    intitule      TEXT NOT NULL,
    description   TEXT,
    categorie     TEXT NOT NULL CHECK (categorie IN ('technique', 'humaine'))
);

-- ---------------------------------------------------------------------
-- 3. ANNEE : BUT1, BUT2, BUT3
-- ---------------------------------------------------------------------
CREATE TABLE IF NOT EXISTS annee (
    id_annee CHAR(4) PRIMARY KEY,
    intitule TEXT NOT NULL
);

-- ---------------------------------------------------------------------
-- 4. APPRENTISSAGE_CRITIQUE (AC) : acquis visés par année et compétence
-- ---------------------------------------------------------------------
CREATE TABLE IF NOT EXISTS apprentissage_critique (
    id_ac         VARCHAR(12) PRIMARY KEY,
    intitule      TEXT NOT NULL,
    niveau        INT,
    id_annee      CHAR(4) REFERENCES annee(id_annee),
    id_competence CHAR(2) REFERENCES competence(id_competence)
);

-- ---------------------------------------------------------------------
-- 5. COURS : ressources suivies, avec volume horaire et semestre
-- ---------------------------------------------------------------------
CREATE TABLE IF NOT EXISTS cours (
    id_cours       SERIAL PRIMARY KEY,
    code_ressource TEXT UNIQUE,
    libelle        TEXT NOT NULL,
    heures         INT NOT NULL DEFAULT 0,
    semestre       INT CHECK (semestre BETWEEN 1 AND 6),
    id_competence  CHAR(2) REFERENCES competence(id_competence)
);

-- ---------------------------------------------------------------------
-- 6. NIVEAU_SEMESTRE (ajout perso) : mon niveau de 1 à 5 par semestre
--    -> alimente les bulles et le curseur de semestre
-- ---------------------------------------------------------------------
CREATE TABLE IF NOT EXISTS niveau_semestre (
    id_competence CHAR(2) REFERENCES competence(id_competence),
    semestre      INT CHECK (semestre BETWEEN 1 AND 6),
    niveau        INT NOT NULL CHECK (niveau BETWEEN 1 AND 5),
    commentaire   TEXT,
    PRIMARY KEY (id_competence, semestre)
);

-- ---------------------------------------------------------------------
-- 7. PROJET (ajout perso) : SAÉ, projets personnels, stages
--    -> alimente la frise
-- ---------------------------------------------------------------------
CREATE TABLE IF NOT EXISTS projet (
    id_projet   SERIAL PRIMARY KEY,
    titre       TEXT NOT NULL UNIQUE,
    description TEXT,
    type        TEXT NOT NULL CHECK (type IN ('SAE', 'personnel', 'stage')),
    semestre    INT,
    date_debut  DATE,
    date_fin    DATE,
    lien_github TEXT,
    id_etudiant INT REFERENCES etudiant(id_etudiant)
);

-- ---------------------------------------------------------------------
-- 8. PREUVE (comme dans le cours) : image et/ou texte qui prouve un AC,
--    rattachée au projet où je l'ai acquis
--    La colonne image contient le NOM du fichier (dans public/images/)
-- ---------------------------------------------------------------------
CREATE TABLE IF NOT EXISTS preuve (
    id_preuve SERIAL PRIMARY KEY,
    image     TEXT,
    texte     TEXT,
    id_ac     VARCHAR(12) REFERENCES apprentissage_critique(id_ac),
    id_projet INT REFERENCES projet(id_projet),
    UNIQUE (id_ac, id_projet)
);

-- ---------------------------------------------------------------------
-- 9. PROJET_COMPETENCE (ajout perso) : relie aussi les projets perso
--    (qui ne valident pas d'AC) aux compétences -> vues liées
-- ---------------------------------------------------------------------
CREATE TABLE IF NOT EXISTS projet_competence (
    id_projet     INT REFERENCES projet(id_projet),
    id_competence CHAR(2) REFERENCES competence(id_competence),
    PRIMARY KEY (id_projet, id_competence)
);

-- ---------------------------------------------------------------------
-- 10. TECHNOLOGIE + PROJET_TECHNO (ajout perso)
-- ---------------------------------------------------------------------
CREATE TABLE IF NOT EXISTS technologie (
    id_techno SERIAL PRIMARY KEY,
    nom       TEXT NOT NULL UNIQUE,
    type      TEXT
);

CREATE TABLE IF NOT EXISTS projet_techno (
    id_projet INT REFERENCES projet(id_projet),
    id_techno INT REFERENCES technologie(id_techno),
    PRIMARY KEY (id_projet, id_techno)
);

-- ---------------------------------------------------------------------
-- 11. PARCOURS (ajout perso) : étapes de mon parcours, sur la frise
-- ---------------------------------------------------------------------
CREATE TABLE IF NOT EXISTS parcours (
    id_etape      SERIAL PRIMARY KEY,
    titre         TEXT NOT NULL UNIQUE,
    etablissement TEXT,
    type          TEXT CHECK (type IN ('formation', 'stage', 'experience', 'diplome')),
    date_debut    DATE,
    date_fin      DATE,
    description   TEXT,
    id_etudiant   INT REFERENCES etudiant(id_etudiant)
);


-- =====================================================================
-- DONNÉES
-- =====================================================================

-- Moi (EXEMPLE : mettre mes vraies infos, pas de téléphone ni d'adresse)
INSERT INTO etudiant (id_etudiant, nom, prenom, accroche, email, github, linkedin) VALUES
 (1, 'Nom', 'Jean-Claude',
  'Étudiant en BUT Science des Données, parcours VCOD : je transforme des données en outils qui aident à décider.',
  'prenom.nom@exemple.fr', 'https://github.com/Akalajean31-cloud', 'https://www.linkedin.com/')
ON CONFLICT (id_etudiant) DO UPDATE SET
  nom = EXCLUDED.nom, prenom = EXCLUDED.prenom, accroche = EXCLUDED.accroche,
  email = EXCLUDED.email, github = EXCLUDED.github, linkedin = EXCLUDED.linkedin;

-- ---------------------------------------------------------------------
-- Données OFFICIELLES fournies par l'enseignante, adaptées à mon schéma
-- ---------------------------------------------------------------------

-- Compétences du BUT SD (descriptions officielles) + mes compétences humaines
-- Adaptation : colonne "categorie" ajoutée ; la colonne "preuve" du script
-- de l'enseignante est remplacée par ma table PREUVE (plusieurs preuves possibles)
INSERT INTO competence (id_competence, intitule, description, categorie) VALUES
('C1', 'Traiter des données à des fins décisionnelles', $$
En intervenant à toutes les étapes du cycle de vie de la donnée (insertion, modification, extraction, suppression)
En utilisant le modèle de données adapté aux besoins
En s’inscrivant dans une démarche de documentation des réalisations adaptée au public visé
En traduisant correctement les demandes métier en programmes, avec le respect du cahier des charges s'il existe
En écrivant un programme correctement structuré et documenté, respectant les bonnes pratiques
En identifiant les librairies et langages dédiés
$$, 'technique'),
('C2', 'Analyser statistiquement les données', $$
En tenant compte du contexte de l’étude (économique, socio-démographique, commerciale, clinique...)
En mettant en évidence les grandes tendances et les informations principales
En identifiant et en mettant en œuvre les techniques adaptées aux attentes du client ou de l’instance décisionnaire
En identifiant et en mettant en œuvre les techniques adaptées aux données complexes (données massives, données mal structurées, flux de données…)
En tenant compte du contexte inférentiel (variabilité de l’échantillon)
$$, 'technique'),
('C3', 'Valoriser une production dans un contexte professionnel', $$
En s’adaptant au niveau d’expertise, à la culture et au statut du destinataire
En s’exprimant correctement, aussi bien en français qu’en anglais, à l'oral comme à l'écrit
En veillant aux aspects éthiques, déontologiques et réglementaires d’utilisation et de diffusion des données
En interprétant et contextualisant les résultats (citations, vérification des sources, esprit critique)
En utilisant la forme de restitution adaptée
En tenant compte des réalités économiques et managériales des entreprises
$$, 'technique'),
('C4', 'Développer un outil décisionnel', $$
En mettant en œuvre une structuration des données adaptée à leurs caractéristiques (type, volume...)
En assurant la qualité des données et minimisant les biais liés à l’incertitude et l’imprécision dans les sources
En étant sensible aux aspects éthiques, déontologiques et juridiques d’utilisation et de diffusion des données
En réalisant des solutions de visualisation spécifiques aux données métier
En intervenant à différents niveaux de la chaîne décisionnelle
En utilisant des méthodes de développement logiciel
$$, 'technique'),
('H1', 'Travail en équipe', 'EXEMPLE : à adapter (projets en groupe, sport collectif...).', 'humaine'),
('H2', 'Communication orale', 'EXEMPLE : à adapter (soutenances, présentations...).', 'humaine')
ON CONFLICT (id_competence) DO UPDATE SET
  intitule = EXCLUDED.intitule, description = EXCLUDED.description, categorie = EXCLUDED.categorie;

INSERT INTO annee (id_annee, intitule) VALUES
('BUT1', 'Traiter des données structurées / Mettre en œuvre une analyse descriptive / Contextualiser et présenter les données'),
('BUT2', 'Automatiser le traitement de données multidimensionnelles / Mettre en œuvre une analyse exploratoire / Restituer et argumenter ses résultats / Développer un composant d’une solution décisionnelle'),
('BUT3', 'Intégrer le traitement de données complexes / Mettre en œuvre l''analyse exploratoire de données complexes / Intégrer et valoriser sa production dans l''écosystème de l''entreprise / Participer au déploiement d''une solution décisionnelle')
ON CONFLICT (id_annee) DO UPDATE SET intitule = EXCLUDED.intitule;

-- Apprentissages critiques officiels
-- Adaptation : le script de l'enseignante ne relie pas les AC aux compétences.
-- Le code les contient : AC<année><compétence>.<numéro>, ex : AC24.01VCOD
--   -> 3e caractère = année (niveau), 4e caractère = compétence
-- On calcule donc niveau et id_competence au moment de l'insertion.
INSERT INTO apprentissage_critique (id_ac, intitule, id_annee, niveau, id_competence)
SELECT v.id_ac, v.intitule, v.id_annee,
       SUBSTRING(v.id_ac, 3, 1)::int,
       'C' || SUBSTRING(v.id_ac, 4, 1)
FROM (VALUES
-- BUT1
('AC11.01', 'Correctement interpréter et prendre en compte le besoin du commanditaire ou du client', 'BUT1'),
('AC11.02', 'Respecter les formalismes de notation', 'BUT1'),
('AC11.03', 'Connaître la syntaxe des langages et savoir l’utiliser', 'BUT1'),
('AC11.04', 'Mesurer l’importance de maîtriser la structure des données à exploiter', 'BUT1'),
('AC11.05', 'Comprendre les structures algorithmiques de base et leur contexte d’usage', 'BUT1'),
('AC11.06', 'Prendre conscience de l’intérêt de la programmation', 'BUT1'),
('AC12.01', 'Réaliser que les sources de données ont des caractéristiques propres à considérer (variation, précision, mise à jour...)', 'BUT1'),
('AC12.02', 'Comprendre qu’une analyse correcte ne peut émaner que de données propres et préparées', 'BUT1'),
('AC12.03', 'Comprendre l’intérêt des synthèses numériques et graphiques pour décrire une variable statistique', 'BUT1'),
('AC12.04', 'Comprendre l’intérêt des synthèses numériques et graphiques pour mettre en évidence des liaisons entre variables.', 'BUT1'),
('AC12.05', 'Comprendre l''intérêt de l’utilisation d’un modèle probabiliste', 'BUT1'),
('AC12.06', 'Appréhender la notion de fluctuation d''échantillonnage, notamment à l’aide de simulations probabilistes', 'BUT1'),
('AC13.01', 'Prendre connaissance des biais rencontrés dans la mise en place d’une enquête', 'BUT1'),
('AC13.02', 'Identifier l’importance de contextualiser ses données', 'BUT1'),
('AC13.03', 'Mesurer l’importance de mettre en évidence des résultats clés par l’utilisation d’indicateurs pertinents', 'BUT1'),
('AC13.04', 'Lors de la restitution des résultats, mesurer l’importance d’expliciter également la démarche suivie', 'BUT1'),
('AC13.05', 'Comprendre les intérêts de la data visualisation et de l’infographie', 'BUT1'),
('AC13.06', 'Mesurer l’importance d’une expression précise et nuancée dans la communication en français et dans une langue étrangère des résultats', 'BUT1'),
-- BUT2
('AC21.01', 'Comprendre l''organisation des données de l''entreprise', 'BUT2'),
('AC21.02', 'Réaliser le rôle central et spécifique de l''entrepôt de données dans la chaine décisionnelle', 'BUT2'),
('AC21.03', 'Identifier et résoudre les problèmes d’intégration de sources complémentaires et hétérogènes', 'BUT2'),
('AC21.04', 'Comprendre la nécessité de tester, corriger et documenter un programme', 'BUT2'),
('AC21.05', 'Apprécier l’intérêt de briques logicielles existantes et savoir les utiliser', 'BUT2'),
('AC22.01', 'Prendre conscience de la différence entre modélisation statistique et analyse exploratoire', 'BUT2'),
('AC22.02', 'Saisir la spécificité de l’analyse des données temporelles', 'BUT2'),
('AC22.03', 'Comprendre l’intérêt des analyses multivariées pour synthétiser et résumer l’information portée par plusieurs variables', 'BUT2'),
('AC22.04', 'Appréhender l’idée de confronter une hypothèse avec la réalité pour prendre une décision', 'BUT2'),
('AC22.05', 'Apprécier les limites de validité et les conditions d’application d’une analyse', 'BUT2'),
('AC23.01', 'Saisir l’intérêt de mobiliser de manière proactive des ressources métiers liées à l''environnement (y compris économique, international…)', 'BUT2'),
('AC23.02', 'Savoir défendre ses choix d’analyses', 'BUT2'),
('AC23.03', 'Saisir la nécessité de choisir des indicateurs pertinents pour communiquer sur les résultats', 'BUT2'),
('AC23.04', 'Prendre conscience de la rigueur requise dans ses productions et dans la communication à leur propos', 'BUT2'),
('AC23.05', 'Comprendre les enjeux des relations en milieu professionnel adaptées à l’interlocuteur et à sa culture', 'BUT2'),
('AC24.01VCOD', 'Comprendre le rôle fondamental de l’analyse des besoins et de l’existant dans un projet décisionnel (architecture, visualisation...)', 'BUT2'),
('AC24.02VCOD', 'Percevoir les enjeux de l’automatisation et de l''interopérabilité d’un ensemble de tâches', 'BUT2'),
('AC24.03VCOD', 'Prendre conscience des différences entre outils (logiciels, langages) pour choisir le plus adapté', 'BUT2'),
('AC24.04VCOD', 'Comprendre le cycle de vie d’un projet informatique', 'BUT2'),
-- BUT3
('AC31.01', 'Identifier les solutions technologiques permettant la collecte et la diffusion de données', 'BUT3'),
('AC31.02', 'Comprendre les spécificités des données complexes et de leur exploitation', 'BUT3'),
('AC31.03', 'Savoir mener une veille technologique', 'BUT3'),
('AC32.01', 'Prendre conscience des différences entre des outils statistiques pour choisir le plus adapté', 'BUT3'),
('AC32.02', 'Saisir l’importance de la mise en œuvre de méthodes adaptées à des domaines et des données spécifiques (Marketing, Biostatistique, Statistique spatiale, Gestion …)', 'BUT3'),
('AC32.03', 'Prendre conscience des limites des méthodes classiques pour l’analyse des données complexes (données massives, données mal structurées…)', 'BUT3'),
('AC32.04', 'Comprendre les mécanismes de bases de l’intelligence artificielle (apprentissage statistique supervisé, échantillons d''apprentissage et échantillons de test…)', 'BUT3'),
('AC33.01', 'Savoir transformer la donnée pour la mettre en conformité avec des normes (anonymisation, normalisation)', 'BUT3'),
('AC33.02', 'Mesurer l''impact d''un respect de la législation en terme de droit des données.', 'BUT3'),
('AC33.03', 'Identifier les clés d''une bonne communication (procédures et techniques utilisées)', 'BUT3'),
('AC33.04', 'Mesurer l’importance de comprendre et de répondre à l''ensemble des problématiques posées', 'BUT3'),
('AC33.05', 'Être force de proposition', 'BUT3'),
('AC33.06', 'Prendre conscience de la nécessité d’intégrer la vision de l’interlocuteur (transversalité, international, multiculture, niveau d’expertise…)', 'BUT3'),
('AC34.01VCOD', 'Prendre conscience de la nécessité d’utiliser des moyens spécifiques pour exploiter les Big Data ou les flux de données', 'BUT3'),
('AC34.02VCOD', 'Défendre ses choix de solution par un argumentaire éclairé', 'BUT3'),
('AC34.03VCOD', 'Réaliser l’intérêt d’appliquer les méthodes de développement dans la réalisation d’un projet informatique', 'BUT3'),
('AC34.04VCOD', 'Apprécier l’intérêt de l’utilisation d’un gestionnaire de versions de code', 'BUT3')
) AS v(id_ac, intitule, id_annee)
ON CONFLICT (id_ac) DO UPDATE SET
  intitule = EXCLUDED.intitule, niveau = EXCLUDED.niveau,
  id_annee = EXCLUDED.id_annee, id_competence = EXCLUDED.id_competence;

-- Activités pédagogiques fournies par l'enseignante, rangées dans ma table COURS
-- (skill -> libelle, heure -> heures ; code_ressource = AP + numéro d'activité)
INSERT INTO cours (code_ressource, libelle, heures, semestre, id_competence) VALUES
('AP01', 'Collecter et préparer des données issues de sources variées', 30, 1, 'C1'),
('AP02', 'Appliquer des traitements de nettoyage et de transformation', 45, 1, 'C1'),
('AP03', 'Programmer des scripts pour manipuler les données', 40, 1, 'C3'),
('AP04', 'Présenter les premiers résultats d’analyse', 25, 1, 'C4'),
('AP05', 'Concevoir et interroger une base de données relationnelle', 40, 2, 'C1'),
('AP06', 'Réaliser une visualisation adaptée à un jeu de données', 35, 2, 'C4'),
('AP07', 'Mettre en œuvre des méthodes statistiques descriptives et inférentielles', 40, 2, 'C2'),
('AP08', 'Développer un programme d’analyse automatisée', 45, 3, 'C3'),
('AP09', 'Effectuer une veille technologique et scientifique en science des données', 30, 3, 'C3'),
('AP10', 'Travailler en équipe sur un projet de traitement de données', 35, 3, 'C3'),
('AP11', 'Concevoir une chaîne complète d’analyse de données (ETL)', 40, 4, 'C3'),
('AP12', 'Mettre en œuvre des algorithmes d’apprentissage automatique supervisé', 30, 4, 'C2'),
('AP13', 'Documenter et versionner le code d’un projet', 25, 4, 'C4'),
('AP14', 'Déployer une solution d’analyse sur un serveur ou dans le cloud', 40, 5, 'C3'),
('AP15', 'Mettre en place un traitement distribué sur de grands volumes de données', 30, 5, 'C3'),
('AP16', 'Créer un tableau de bord décisionnel interactif', 25, 5, 'C4'),
('AP17', 'Piloter un projet complet de science des données', 40, 6, 'C3'),
('AP18', 'Évaluer la performance et la robustesse d’un modèle prédictif', 35, 6, 'C2'),
('AP19', 'Communiquer les résultats à des décideurs non techniques', 20, 6, 'C4'),
('AP20', 'Garantir la conformité, la qualité et l’éthique dans la gestion des données', 30, 6, 'C2')
ON CONFLICT (code_ressource) DO UPDATE SET
  libelle = EXCLUDED.libelle, heures = EXCLUDED.heures,
  semestre = EXCLUDED.semestre, id_competence = EXCLUDED.id_competence;

-- Les anciennes lignes d'exemple (si elles existent) sont supprimées
DELETE FROM preuve WHERE id_ac LIKE 'AC-EX-%';
DELETE FROM apprentissage_critique WHERE id_ac LIKE 'AC-EX-%';
DELETE FROM cours WHERE code_ressource LIKE 'EX-R%';

-- ---------------------------------------------------------------------
-- MES données personnelles (les lignes EXEMPLE sont à remplacer)
-- ---------------------------------------------------------------------

-- EXEMPLES : mon auto-évaluation de 1 à 5, semestre par semestre
INSERT INTO niveau_semestre (id_competence, semestre, niveau, commentaire) VALUES
 ('C1', 1, 2, NULL), ('C1', 2, 2, NULL), ('C1', 3, 3, NULL), ('C1', 4, 4, NULL), ('C1', 5, 4, NULL),
 ('C2', 1, 1, NULL), ('C2', 2, 2, NULL), ('C2', 3, 3, NULL), ('C2', 4, 3, NULL), ('C2', 5, 4, NULL),
 ('C3', 1, 1, NULL), ('C3', 2, 2, NULL), ('C3', 3, 2, NULL), ('C3', 4, 3, NULL), ('C3', 5, 4, NULL),
 ('C4', 3, 1, 'Début du parcours VCOD'), ('C4', 4, 2, NULL), ('C4', 5, 3, NULL),
 ('H1', 1, 2, NULL), ('H1', 2, 3, NULL), ('H1', 3, 3, NULL), ('H1', 4, 4, NULL), ('H1', 5, 4, NULL),
 ('H2', 1, 1, NULL), ('H2', 2, 2, NULL), ('H2', 3, 3, NULL), ('H2', 4, 3, NULL), ('H2', 5, 4, NULL)
ON CONFLICT (id_competence, semestre) DO UPDATE SET
  niveau = EXCLUDED.niveau, commentaire = EXCLUDED.commentaire;

-- EXEMPLES : mes vrais projets (SAÉ, perso, stage)
INSERT INTO projet (titre, description, type, semestre, date_debut, date_fin, lien_github, id_etudiant) VALUES
 ('EXEMPLE – SAÉ base de données', 'Conception et interrogation d''une base de données. À remplacer.', 'SAE', 1, '2024-10-01', '2024-12-15', NULL, 1),
 ('EXEMPLE – SAÉ tableau de bord', 'Tableau de bord décisionnel pour un commanditaire. À remplacer.', 'SAE', 3, '2025-10-01', '2026-01-15', NULL, 1),
 ('EXEMPLE – Projet personnel', 'Un projet fait en dehors des cours. À remplacer.', 'personnel', 4, '2026-03-01', '2026-05-01', NULL, 1),
 ('Portfolio de compétences', 'Ce site : base PostgreSQL, serveur Express, visualisations Chart.js.', 'SAE', 5, '2026-10-06', NULL, 'https://github.com/Akalajean31-cloud', 1)
ON CONFLICT (titre) DO UPDATE SET
  description = EXCLUDED.description, type = EXCLUDED.type, semestre = EXCLUDED.semestre,
  date_debut = EXCLUDED.date_debut, date_fin = EXCLUDED.date_fin, lien_github = EXCLUDED.lien_github;

INSERT INTO technologie (nom, type) VALUES
 ('SQL', 'langage'), ('Python', 'langage'), ('R', 'langage'),
 ('Power BI', 'outil'), ('JavaScript', 'langage'), ('PostgreSQL', 'SGBD')
ON CONFLICT (nom) DO UPDATE SET type = EXCLUDED.type;

-- Liaisons : on retrouve les id grâce aux titres et aux noms (pas d'id écrit en dur)
INSERT INTO projet_techno (id_projet, id_techno)
SELECT p.id_projet, t.id_techno FROM projet p, technologie t
WHERE (p.titre, t.nom) IN (
  ('EXEMPLE – SAÉ base de données', 'SQL'),
  ('EXEMPLE – SAÉ tableau de bord', 'Power BI'),
  ('EXEMPLE – SAÉ tableau de bord', 'SQL'),
  ('EXEMPLE – Projet personnel', 'Python'),
  ('Portfolio de compétences', 'JavaScript'),
  ('Portfolio de compétences', 'PostgreSQL'))
ON CONFLICT DO NOTHING;

INSERT INTO projet_competence (id_projet, id_competence)
SELECT p.id_projet, c.id_competence FROM projet p, competence c
WHERE (p.titre, c.id_competence) IN (
  ('EXEMPLE – SAÉ base de données', 'C1'),
  ('EXEMPLE – SAÉ base de données', 'H1'),
  ('EXEMPLE – SAÉ tableau de bord', 'C3'),
  ('EXEMPLE – SAÉ tableau de bord', 'C4'),
  ('EXEMPLE – Projet personnel', 'C2'),
  ('Portfolio de compétences', 'C1'),
  ('Portfolio de compétences', 'C4'))
ON CONFLICT DO NOTHING;

INSERT INTO preuve (image, texte, id_ac, id_projet)
SELECT v.image, v.texte, v.id_ac, p.id_projet
FROM (VALUES
  ('preuve_exemple_1.png', 'EXEMPLE – Schéma de la base conçue', 'AC11.04', 'EXEMPLE – SAÉ base de données'),
  ('preuve_exemple_2.png', 'EXEMPLE – Capture du tableau de bord', 'AC24.01VCOD', 'EXEMPLE – SAÉ tableau de bord')
) AS v(image, texte, id_ac, titre)
JOIN projet p ON p.titre = v.titre
ON CONFLICT (id_ac, id_projet) DO UPDATE SET image = EXCLUDED.image, texte = EXCLUDED.texte;

-- EXEMPLES : mon vrai parcours
INSERT INTO parcours (titre, etablissement, type, date_debut, date_fin, description, id_etudiant) VALUES
 ('Baccalauréat', 'EXEMPLE – Lycée', 'diplome', '2021-09-01', '2024-07-01', 'À compléter (spécialités...).', 1),
 ('BUT Science des Données', 'EXEMPLE – IUT', 'formation', '2024-09-01', NULL, 'Parcours VCOD à partir de la 2e année.', 1),
 ('EXEMPLE – Stage', 'EXEMPLE – Entreprise', 'stage', '2026-04-01', '2026-06-15', 'À compléter.', 1)
ON CONFLICT (titre) DO UPDATE SET
  etablissement = EXCLUDED.etablissement, type = EXCLUDED.type,
  date_debut = EXCLUDED.date_debut, date_fin = EXCLUDED.date_fin, description = EXCLUDED.description;
