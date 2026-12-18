# Memoria — arbre généalogique familial

Visionneuse d'arbre généalogique (export GEDCOM de Geneanet), pour mobile et ordinateur.

- Application : `index.html`, publiée par GitHub Pages.
- Données : `arbre.ged.enc`, l'export GEDCOM **chiffré** (AES-256-GCM, clé dérivée du mot de passe par PBKDF2). Le fichier est illisible sans le mot de passe ; le déchiffrement se fait uniquement dans le navigateur.
- Chronique familiale : `chronique.enc`, le récit de la famille chiffré avec le même mot de passe que l'arbre (rubrique « Chronique »). Les personnes citées renvoient à leur fiche.
- Mise à jour : dans l'application, « Publier une version » → choisir l'export Geneanet (.zip ou .ged). Chaque publication crée un commit, ce qui permet de comparer les versions (« Quoi de neuf ? »).

Le jeton GitHub et le mot de passe restent dans le navigateur de l'appareil utilisé.
