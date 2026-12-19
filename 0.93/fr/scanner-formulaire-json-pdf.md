# Scanner, formulaire JSON et PDF

> Trois composants des applications : lire un code par la caméra, saisir un objet décrit par un schéma JSON, lire un PDF dans la page.

Les trois sont dans la palette du designer (groupes **Formulaires** et **Affichage**), dans les bibliothèques `@poadio/ui-vue`, `ui-react`, `ui-angular` et `ui-elements`, et décrits aux assistants par le MCP (`front_get_catalog`).

## Scanner

Lit un QR code ou un code-barres par la caméra du téléphone ou de l’ordinateur. La valeur lue va dans le champ lié (un formulaire, un store Local) et part dans l’événement **Code lu** (`event.value`, `event.format`).

- Aperçu vidéo avec un cadre de visée, caméra avant ou arrière, liste des caméras, lampe torche quand le matériel en a une.
- Formats : QR, EAN-13, EAN-8, UPC-A, Code 128, et selon le navigateur Code 39, DataMatrix, PDF417…
- Lecture unique ou continue, avec un délai avant de relire le même code ; bip et vibration en option.
- **Photo** : lire le code sur une image quand la caméra n’est pas utilisable.
- Messages clairs : la page doit être en https, l’accès à la caméra est refusé, aucune caméra, caméra occupée. L’événement **Erreur** donne le code (`insecure`, `denied`, `no_device`, `in_use`, `unsupported`).

Le décodage utilise d’abord le lecteur du navigateur (Chrome, Edge, Android). Ailleurs (Firefox, Safari), un lecteur intégré prend le relais : QR, EAN-13, EAN-8, UPC-A et Code 128.

### Exemple : inventaire par scan

Le code lu remplit un store Local ; le store de la table `produits` se relit sur ce code et la fiche s’affiche.

```json
[
 {
  "id": "nv-saisie",
  "type": "store",
  "name": "saisie",
  "store": {
   "source": "data",
   "fields": [
    {
     "field": "code",
     "type": "text",
     "default": ""
    }
   ]
  }
 },
 {
  "id": "nv-produit",
  "type": "store",
  "name": "produit",
  "store": {
   "source": "table",
   "table": "produits",
   "where": {
    "code": ":code"
   },
   "params": {
    "code": "{{ saisie.code }}"
   },
   "dependsOn": {
    "store": "saisie",
    "field": "code",
    "param": "code"
   }
  }
 },
 {
  "id": "is-scan",
  "type": "scanner",
  "name": "scanner",
  "props": {
   "label": "Code du produit",
   "formats": [
    "ean_13",
    "ean_8",
    "upc_a",
    "code_128",
    "qr_code"
   ],
   "beep": true
  },
  "data": {
   "store": "saisie",
   "field": "code"
  }
 },
 {
  "id": "is-nom",
  "type": "field",
  "name": "nom",
  "props": {
   "label": "Produit",
   "readonly": true
  },
  "data": {
   "store": "produit",
   "field": "nom"
  }
 }
]
```

## Formulaire JSON

Un schéma JSON (draft 2020-12 ou 7) devient un formulaire : chaînes (e-mail, date, adresse…), nombres bornés, cases à cocher, listes pour `enum`, objets imbriqués en groupes, tableaux d’objets en lignes à ajouter et retirer. Les règles `required`, `minimum` / `maximum`, `minLength`, `pattern`, `minItems` sont vérifiées à la saisie.

- Mêmes champs, même grille et mêmes messages que le Formulaire : « Ce champ est obligatoire. », « Le minimum est 0. »…
- Le schéma s’écrit dans la propriété **Schéma JSON** (éditeur de code avec vérification), par une formule, ou se reprend du commentaire de la colonne json liée (**Depuis la colonne**).
- Un schéma d’interface facultatif règle l’ordre, le composant et l’aide : `ui:order`, `ui:widget`, `ui:help`.
- La valeur est l’objet saisi, dans un champ json du store. Événements : changement, **Envoyer** (valeur conforme), **Envoi refusé** (champs à corriger).

### Exemple : formulaire de déclaration

```json
{
 "type": "object",
 "required": [
  "declarant"
 ],
 "properties": {
  "declarant": {
   "type": "object",
   "title": "Déclarant",
   "required": [
    "nom",
    "email"
   ],
   "properties": {
    "nom": {
     "type": "string",
     "title": "Nom"
    },
    "email": {
     "type": "string",
     "format": "email",
     "title": "E-mail"
    }
   }
  },
  "date": {
   "type": "string",
   "format": "date",
   "title": "Date"
  },
  "nature": {
   "type": "string",
   "enum": [
    "vol",
    "degat",
    "perte"
   ],
   "title": "Nature"
  },
  "lignes": {
   "type": "array",
   "title": "Objets",
   "minItems": 1,
   "items": {
    "type": "object",
    "required": [
     "libelle"
    ],
    "properties": {
     "libelle": {
      "type": "string",
      "title": "Objet"
     },
     "valeur": {
      "type": "number",
      "minimum": 0,
      "title": "Valeur (€)"
     }
    }
   }
  }
 }
}
```

## Visionneuse PDF

Affiche un PDF dans la page, sans le lecteur du navigateur : pages dessinées, miniatures, zoom (largeur, page entière), rotation, recherche avec surlignage, texte sélectionnable, aller à une page, télécharger, imprimer. Une grosse pièce se lit par morceaux : seules les pages visibles sont dessinées.

- Source : un fichier du Stockage (`seau/chemin.pdf` ou `/storage/v1/…`), une formule, ou le champ d’un store. Un seau privé est lu par une adresse signée pour le visiteur.
- Événements : **Document chargé** (`event.pages`), **Page changée** (`event.page`), **Erreur** (`event.code`).
- Le moteur (pdf.js) est servi par poad lui-même et chargé seulement par les pages qui posent une visionneuse.

> Avant, un PDF passait par le composant Média : le lecteur du navigateur dans un cadre, ou une simple fiche de fichier là où le navigateur n’en a pas. La visionneuse fonctionne partout de la même façon.

### Exemple : contrats PDF

```json
[
 {
  "id": "nv-contrats",
  "type": "store",
  "name": "contrats",
  "store": {
   "source": "data",
   "data": [
    {
     "id": 1,
     "titre": "Bail commercial",
     "fichier": "contrats/contrat-location.pdf"
    },
    {
     "id": 2,
     "titre": "Contrat cadre",
     "fichier": "contrats/contrat-cadre.pdf"
    }
   ]
  }
 },
 {
  "id": "pdf-liste",
  "type": "table",
  "name": "listeContrats",
  "data": {
   "store": "contrats",
   "fields": [
    "titre"
   ]
  }
 },
 {
  "id": "pdf-vue",
  "type": "pdf-viewer",
  "name": "visionneuse",
  "props": {
   "thumbnails": true
  },
  "data": {
   "store": "contrats",
   "field": "fichier"
  }
 }
]
```

## Journaux

Tout va dans le puits (`poad logs app`), jamais le contenu lu, saisi ou affiché : `app_scanner_read` (format, durée), `app_scanner_error`, `app_json_form_submit` / `app_json_form_invalid` (compteurs, règles), `app_pdf_load` (pages, octets, durée), `app_pdf_error`.
