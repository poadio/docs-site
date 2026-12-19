# Scanner, JSON form and PDF

> Three app components: read a code with the camera, edit an object described by a JSON schema, read a PDF in the page.

All three are in the designer palette (**Forms** and **Display** groups), in the `@poadio/ui-vue`, `ui-react`, `ui-angular` and `ui-elements` libraries, and described to assistants by the MCP (`front_get_catalog`).

## Scanner

Reads a QR code or a barcode with the phone or computer camera. The value goes into the bound field (a form, a Local store) and into the **Code read** event (`event.value`, `event.format`).

- Video preview with an aiming frame, front or back camera, camera list, torch when the hardware has one.
- Formats: QR, EAN-13, EAN-8, UPC-A, Code 128, and depending on the browser Code 39, DataMatrix, PDF417…
- Single or continuous reading, with a delay before reading the same code again; optional beep and vibration.
- **Photo**: read the code from a picture when the camera cannot be used.
- Clear messages: the page must be https, camera access is denied, no camera, camera busy. The **Error** event gives the code (`insecure`, `denied`, `no_device`, `in_use`, `unsupported`).

Decoding first uses the browser reader (Chrome, Edge, Android). Elsewhere (Firefox, Safari), a built-in reader takes over: QR, EAN-13, EAN-8, UPC-A and Code 128.

### Example: inventory by scan

The code read fills a Local store; the `produits` table store reloads on that code and the record shows.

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

## JSON form

A JSON schema (draft 2020-12 or 7) becomes a form: strings (email, date, URL…), bounded numbers, checkboxes, lists for `enum`, nested objects as groups, arrays of objects as rows to add and remove. The `required`, `minimum` / `maximum`, `minLength`, `pattern`, `minItems` rules are checked while typing.

- Same fields, same grid and same messages as the Form: “This field is required.”, “The minimum is 0.”…
- The schema is written in the **JSON schema** property (code editor with checks), by a formula, or taken from the comment of the bound json column (**From the column**).
- An optional UI schema sets order, component and help: `ui:order`, `ui:widget`, `ui:help`.
- The value is the edited object, in a json field of the store. Events: change, **Submit** (valid value), **Send refused** (fields to fix).

### Example: declaration form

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

## PDF viewer

Shows a PDF in the page, without the browser viewer: drawn pages, thumbnails, zoom (width, whole page), rotation, search with highlights, selectable text, go to a page, download, print. A large file is read in chunks: only visible pages are drawn.

- Source: a Storage file (`bucket/path.pdf` or `/storage/v1/…`), a formula, or a store field. A private bucket is read through an address signed for the visitor.
- Events: **Document loaded** (`event.pages`), **Page changed** (`event.page`), **Error** (`event.code`).
- The engine (pdf.js) is served by poad itself and loaded only by pages that place a viewer.

> Before, a PDF went through the Media component: the browser viewer in a frame, or a plain file card where the browser has none. The viewer works the same everywhere.

### Example: PDF contracts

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

## Logs

Everything goes to the log sink (`poad logs app`), never the content read, typed or shown: `app_scanner_read` (format, duration), `app_scanner_error`, `app_json_form_submit` / `app_json_form_invalid` (counts, rules), `app_pdf_load` (pages, bytes, duration), `app_pdf_error`.
