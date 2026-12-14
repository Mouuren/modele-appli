# Socle de modele-appli

Version 1.0.0 (14/12/2026) : première version.
- Coquille : connexion sans inscription, mot de passe oublié, onglets en bas (4 + « Plus ») et barre latérale sur PC, grand titre qui se réduit, pages publiques sans compte.
- Hors ligne : cache renouvelé par la version de config.js, copie locale des tables, file d'attente des changements, bandeau d'état, alerte de nouvelle version.
- Modules : notifications push et rappels (fonction push commune), Quoi de neuf, export JSON/CSV, stats d'usage.
- SQL : commun.sql (tables commun_, RLS, planificateur 15 min).
- Design system ds 1.0.

Mettre à jour le socle d'une appli : remplacer socle/, outils/, index.html et sw.js par ceux de la nouvelle version.
Ne jamais toucher à appli/ (config.js, clés, pages).
