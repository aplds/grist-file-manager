# Gestionnaire de fichiers pour Grist

Widget autonome qui transforme un document Grist en armoire à fichiers : déposer,
retrouver, télécharger les pièces qu'il contient. Une seule page HTML, aucune
dépendance externe, aucune construction.

C'est aussi une sonde : un panneau de diagnostic teste pour de vrai, un par un,
les appels d'API dont un gestionnaire de fichiers a besoin. Il sert notamment à
vérifier ce qu'accepte une instance Grist restrictive (instance publique,
gouvernementale ou d'entreprise) avant d'y bâtir autre chose.

## Ce qu'il fait

- **Déposer** des fichiers (glisser-déposer ou sélection), dans le magasin de
  pièces du document (table native `_grist_Attachments`).
- **Lister** toutes les pièces du document, avec taille, date de dépôt et filtre
  par nom, qu'elles soient ou non rattachées à une cellule.
- **Télécharger** chaque pièce.
- **Retirer les pièces orphelines** (celles qu'aucune cellule ne référence),
  quand l'instance et les droits le permettent.
- **Diagnostiquer** l'instance : jeton d'accès, liste, envoi, téléchargement,
  retrait des orphelines ; chaque ligne dit ce qui passe et ce qui échoue.

## Installation

1. Héberger ce dossier en HTTPS. Le plus simple : forker ce dépôt et activer
   GitHub Pages (Settings → Pages → branche `main`, dossier racine).
2. Ouvrir un document Grist, ajouter un widget : **Ajouter au widget →
   Personnalisé (Custom URL)**.
3. Coller l'adresse de `index.html` (par exemple
   `https://votre-compte.github.io/grist-file-manager/`).
4. Dans la configuration du widget, régler l'accès sur **Complet (Full
   access)**. Sans lui, Grist ne délivre aucun jeton et le widget reste en
   mode diagnostic.

Le widget ne demande aucune autre permission : il ne parle qu'au document dans
lequel il est ajouté, via le jeton éphémère que Grist lui confie.

## Utilisation

- Le panneau **Diagnostic de l'instance** se remplit tout seul à l'ouverture :
  c'est lui qui dit si l'instance accepte les pièces jointes par widget.
- Déposez des fichiers dans la zone pointillée ; ils apparaissent dans la
  liste avec leur taille et leur date.
- Le bouton **Télécharger** restitue le fichier tel qu'il a été déposé.
- **Retirer les pièces orphelines** supprime du magasin les pièces qu'aucune
  cellule ne référence. Utile après un nettoyage de tableau : Grist garde
  sinon les pièces retirées des cellules.

## Limites

- Grist n'offre pas de suppression d'une pièce prise isolément : on retire une
  pièce d'une cellule, ou toutes les orphelines d'un coup, jamais l'une sans
  l'autre.
- La taille maximale d'un dépôt est fixée par l'instance
  (`GRIST_MAX_UPLOAD_ATTACHMENT_MB`) ; un fichier trop gros est refusé par le
  serveur et le diagnostic l'affiche.
- Le retrait des orphelines exige d'être propriétaire du document et une
  version récente de Grist ; sinon la ligne du diagnostic l'indique.
- Les pièces voyagent avec le document : exporter le `.grist`, c'est
  sauvegarder aussi les fichiers. Un document chargé de pièces est un document
  lourd.

## Licence

MIT — voir `LICENSE`.

