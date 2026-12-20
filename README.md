# TOM Brasserie — registre des pertes

Application privée (accès par mot de passe) pour saisir les pertes de l'établissement
(denrées, vin bouchonné, casse…) et générer le récapitulatif PDF annuel pour le comptable.

- `index.html` : l'application, chiffrée (AES-256-GCM, clé dérivée du mot de passe par PBKDF2-SHA256).
- Branche `donnees` : `pertes.enc`, les saisies, et `produits.enc`, le catalogue des produits tiré des factures fournisseurs (prix HT, TVA, unité), chiffrés avec le même mot de passe.

Réalisé par Lolenco.
