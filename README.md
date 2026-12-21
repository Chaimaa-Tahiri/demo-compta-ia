# Smart Compta : automatiser la comptabilité avec validation humaine

**Démo en ligne : https://chaimaaatahiri1-123.github.io/demo-compta-ia/**

Un démonstrateur qui montre comment automatiser les tâches répétitives d'un service comptable, sans jamais retirer la décision à l'humain. Il porte sur une marque fictive, NOVADENT.

## Ce que fait la démo

- **Centralisation des données** : six sources (boutique en ligne, marketplaces, pharmacies et distributeurs, banque, factures fournisseurs, notes de frais) sont réunies, nettoyées et harmonisées dans une base unique, avec un rapport de qualité des données et un référentiel client unique.
- **Factures fournisseurs** : les données sont extraites, puis contrôlées (TVA, total TTC, doublon, bon de commande, IBAN, seuil de double validation). Une écriture comptable est proposée et le comptable la valide, la met en attente ou la rejette.
- **Rapprochement bancaire** : chaque ligne du relevé est associée à sa facture avec un taux de confiance. Les lignes sans correspondance sont signalées.
- **Relances clients** : une relance est préparée avec un ton adapté au retard. Elle est suspendue automatiquement si le client a un litige ouvert au SAV.
- **Tableau de bord et gains** : paiements à risque bloqués, temps gagné à partir d'hypothèses réglables, export des écritures validées.

## Garde-fous

- **Aucun paiement automatique** : l'outil prépare, l'humain décide.
- Double validation au-delà de 10 000 € TTC.
- En cas de changement d'IBAN, la facture est bloquée et le fournisseur est rappelé à son numéro habituel, pour éviter la fraude au faux fournisseur.
- Chaque action est tracée.

## Comment ce serait construit

Avec Make ou n8n : déclencheur sur la boîte factures (Gmail ou Outlook), extraction par OCR et IA, contrôles par rapport au référentiel fournisseurs et aux bons de commande, notification au comptable pour validation, puis export vers le logiciel comptable.

## Données d'exemple

Fournisseurs, clients, montants et IBAN sont **fictifs**. NOVADENT est une marque fictive. Rien n'est envoyé ni payé depuis la démo.

## Technique

Une seule page HTML, CSS et JavaScript, sans dépendance ni serveur.

---

Réalisé par **Chaimaa Tahiri**, étudiante en MSc Management, conseil en transformation digitale et IA (INSEEC Business School) · [LinkedIn](https://www.linkedin.com/in/chaimaa-tahiri) · Autres démos : [service client augmenté par l'IA](https://chaimaaatahiri1-123.github.io/demo-sav-ia/) · [cadrage de cas d'usage IA](https://chaimaaatahiri1-123.github.io/demo-cadrage-ia/) · [chatbot de service client](https://chaimaaatahiri1-123.github.io/demo-chatbot-ia/) · [stratégie GEO](https://chaimaaatahiri1-123.github.io/demo-geo-ia/) · [Pipeline Pilot](https://chaimaaatahiri1-123.github.io/demo-pipeline-ia/) · [Prépa RDV & ROI](https://chaimaaatahiri1-123.github.io/demo-rdv-roi-ia/)
