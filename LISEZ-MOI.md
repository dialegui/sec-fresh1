# SEC-FRESH – Page produit (déshydrateur alimentaire)

Fichiers à mettre en ligne : `index.html` + dossier `images/`.

## Réglages (objet `CONFIG`, en bas de `index.html`)
| Champ | Valeur actuelle | Rôle |
|---|---|---|
| `boutique` | `"SEC-FRESH"` | Nom de la boutique |
| `prix` | `22000` | Prix promo (FCFA) |
| `prixBarre` | `35000` | Ancien prix barré (le % de remise et l'économie se calculent seuls) |
| `fraisLivraison` | `0` | Livraison gratuite |
| **`whatsapp`** | `"221703788574"` ✅ | Numéro qui reçoit les commandes, ex. `"221771234567"` (sans « + ») |
| `telephoneAffiche` | `"+221 70 378 85 74"` | Affiché dans le pied de page |
| `adresseBoutique`, `delaiLivraison` | vides | Facultatifs (masqués si vides) |
| `endpoint` | vide | Facultatif : copie des commandes vers Google Sheets / Formspree |

Le bandeau jaune « Mode configuration » disparaît dès que le numéro WhatsApp est renseigné.

## Commande (parcours unique WhatsApp)
Tous les boutons « Commander » mènent au formulaire. Le client remplit nom, téléphone, adresse et quantité, puis clique sur **Commander sur WhatsApp** :
WhatsApp s'ouvre (application sur mobile, nouvel onglet sur ordinateur) avec la commande déjà rédigée et adressée au +221 70 378 85 74. Le client appuie sur « Envoyer ».

Aucune connexion technique n'est nécessaire : le numéro doit simplement avoir WhatsApp ou WhatsApp Business.
Remarque : dans l'aperçu intégré d'Arena (cadre sécurisé), l'ouverture de WhatsApp peut être bloquée. Testez sur la page en ligne ou dans un vrai navigateur.

## Si WhatsApp ne s'ouvre pas
- Sur le vrai site (téléphone, Safari/Chrome, y compris les navigateurs Facebook/Instagram) : WhatsApp s'ouvre directement avec la commande déjà rédigée, il ne reste qu'à appuyer sur « Envoyer ».
- Dans l'aperçu intégré d'Arena : l'ouverture automatique est impossible (bac à sable). La page affiche un encadré jaune et propose « Copier ma commande ». Si la copie automatique échoue, un cadre « Copie manuelle » montre le message complet : le client maintient le doigt, « Tout sélectionner » → « Copier », puis colle le message dans une discussion WhatsApp au +221 70 378 85 74.
- Le formulaire fonctionne même dans cet aperçu : le bouton « Commander sur WhatsApp » traite le clic directement, sans dépendre de l'événement submit que les iframes sécurisées bloquent.
