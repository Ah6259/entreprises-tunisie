# Entreprises Tunisie — annuaire

Annuaire gratuit des entreprises en Tunisie (grossistes, grossistes alimentaires, fournisseurs, import-export, industrie, BTP, services),
par gouvernorat, en français et en arabe : https://entreprises.clicvia.com/

- Sociétés du registre du commerce : fichier ouvert « TN Personnes morales » de l'INNORPI / RNE (catalog.data.gov.tn, données 2016).
  Seules colonnes lues : dénomination, activité, adresse du siège, gouvernorat. Jamais de gérant ni de bénéficiaire.
- Une société sans téléphone a sa carte dans les listes (nom, adresse, source, itinéraire) ; elle a sa page dès qu'un téléphone arrive.
- Aussi : OpenStreetMap (© les contributeurs, licence ODbL) et demandes des entreprises.

## Moteur commun

Site statique (GitHub Pages) fabriqué à partir de `config.json` et des fiches de `donnees/` (fiches du registre en morceaux : `donnees/manuels/`).

- Mise à jour par le robot GitHub (`.github/workflows/maj.yml`), sans intervention.
- Ajouter ou corriger une fiche : page « Professionnels » du site.

## Plan de continuité
Tout tourne sur GitHub : si personne n'intervient, le site continue d'être mis à jour. En cas de panne d'une source,
l'ancien fichier est gardé et GitHub prévient par e-mail.
