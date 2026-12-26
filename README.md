# AppelRapide
Application mobile pour faire l'appel de plus de 1000 étudiants en 5 minutes maximum, sans Internet ni projecteur.

## Problème
À l'université, l'appel se fait sur papier : chaque étudiant écrit son nom sur une feuille. Avec plus de 1000 étudiants, cela prend une grande partie du cours.

## Solution
Chaque étudiant confirme sa présence sur son propre téléphone. L'enseignant reçoit la liste automatiquement, sans connexion Internet.

## Fonctionnement

### Inscription (une seule fois)
1. L'étudiant entre son nom, son matricule et sa photo.
2. Il active la validation par empreinte.
3. Son compte est lié à son téléphone : un matricule = un téléphone.

### Pendant le cours
1. L'enseignant clique sur **Démarrer l'appel**.
2. L'étudiant ouvre l'application et pose son doigt.
3. Son nom apparaît.
4. Il coche **Présent** et valide avec **OK**.
5. Sa présence est enregistrée dans la base de l'enseignant.
6. L'appel se ferme après 5 minutes et la liste des présents et des absents s'affiche.

## Transmission sans Internet
- **QR code :** l'étudiant affiche un QR code, scanné par un délégué.
- **Bluetooth (BLE) :** la présence est envoyée automatiquement au téléphone d'un délégué ou de l'enseignant.
- **Délégués relais :** 10 à 15 délégués collectent chacun une zone de l'amphi, puis transmettent leur liste à l'enseignant.

Estimation : 1000 étudiants / 10 délégués x 3 secondes par scan = 5 minutes.

## Sécurité
- L'empreinte est vérifiée par le téléphone. L'application ne la voit pas et ne la stocke pas.
- Un nouveau code est créé à chaque séance et expire à la fin de l'appel.
- L'enseignant peut contrôler des photos au hasard.
- Un étudiant sans téléphone est coché manuellement.
## Exigences fonctionnelles
- **EF1 :** l'étudiant s'inscrit avec son nom, son matricule et sa photo.
- **EF2 :** le système lie un matricule à un seul téléphone.
- **EF3 :** l'enseignant crée une séance, puis démarre et ferme l'appel.
- **EF4 :** l'étudiant confirme sa présence avec son empreinte.
- **EF5 :** le délégué collecte les présences par QR code ou Bluetooth.
- **EF6 :** le délégué transmet sa liste à l'enseignant.
- **EF7 :** le système fusionne les listes et supprime les doublons.
- **EF8 :** l'enseignant coche manuellement un étudiant sans téléphone.
- **EF9 :** le système affiche les présents et les absents.
- **EF10 :** l'enseignant exporte la liste en Excel ou PDF.

## Exigences non fonctionnelles
- **Performance :** appel de 1000 étudiants en 5 minutes maximum.
- **Disponibilité :** l'appel fonctionne sans Internet.
- **Sécurité :** le QR code change régulièrement et expire à la fin de l'appel.
- **Confidentialité :** l'empreinte n'est ni lue ni stockée par l'application.
- **Fiabilité :** aucune présence enregistrée n'est perdue si l'application se ferme.
- **Simplicité :** l'étudiant valide sa présence en quelques secondes.
- **Compatibilité :** un code PIN remplace l'empreinte si le téléphone n'a pas de capteur.

## Cas d'utilisation

| Acteur | Actions |
|---|---|
| Étudiant | S'inscrire, confirmer sa présence, afficher son QR code |
| Délégué | Scanner les QR codes, transmettre sa liste |
| Enseignant | Démarrer et fermer l'appel, corriger une présence, contrôler les photos, exporter la liste |

### Cas principal : confirmer sa présence
- **Acteurs :** étudiant, délégué
- **Précondition :** l'étudiant est inscrit et l'appel est ouvert.
- **Scénario :**
  1. L'étudiant ouvre l'application et pose son doigt.
  2. Il coche **Présent** et valide avec **OK**.
  3. L'application affiche son QR code.
  4. Le délégué scanne le code.
  5. Le délégué transmet sa liste à l'enseignant.
- **Exceptions :** empreinte refusée, appel fermé, étudiant déjà enregistré, téléphone absent.
- **Résultat :** la présence est enregistrée une seule fois.
## Technologies prévues
- **Application :** Flutter
- **Base de données locale :** SQLite
- **Empreinte :** `local_auth`
- **Échanges :** QR code et Bluetooth Low Energy

## Base de données
- **etudiants :** id, nom, matricule, photo, id_telephone
- **seances :** id, matiere, date, code, heure_debut, heure_fin
- **presences :** id, etudiant_id, seance_id, heure, methode

Un étudiant ne peut être enregistré qu'une seule fois par séance.

## Étapes
- [ ] Inscription des étudiants
- [ ] Validation par empreinte
- [ ] Démarrage et fermeture de l'appel
- [ ] Présence par QR code
- [ ] Fusion des listes des délégués
- [ ] Export Excel et PDF
- [ ] Test avec 50 étudiants
- [ ] Ajout du Bluetooth
- [ ] Tests avec 200, puis 1000 étudiants

## Statut
Projet en cours de conception. Les contributions sont les bienvenues.
