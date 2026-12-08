# TP14 – Client SOAP Android en Kotlin avec kSOAP

## 1. Lancement de l’application

Le projet `SOAPCompteApp` utilise Kotlin, Material Components 1.4.0 et kSOAP 3.6.4. Nous lançons `DemoApplication` dans le [projet SOAP du TP13](../TP13_Service_SOAP_JAX_WS_Spring_Boot), puis nous ouvrons le projet TP14 dans Android Studio et lançons l’application sur l’émulateur. Le client accède au serveur local à l’adresse `http://10.0.2.2:8082/services/ws`.

## 2. Tests sur l’émulateur Android

### Création d’un compte

![Formulaire Nouveau compte avec un solde de 1500](captures/01-nouveau-compte.png)

Nous ouvrons **Ajouter**, saisissons un solde de 1 500 DH, sélectionnons **COURANT** et validons. L’application envoie la requête SOAP `createCompte`.

### Liste des comptes

![Compte courant affiché après sa création](captures/02-liste-des-comptes.png)

Après la création, `getComptes` recharge la liste. Le compte numéro 2 apparaît avec le solde de 1 500 DH, son type et sa date de création.

### Suppression d’un compte

![Boîte de dialogue de confirmation de la suppression](captures/03-confirmer-la-suppression.png)

Le bouton **Supprimer** ouvre une boîte de confirmation. Après validation, l’application envoie l’identifiant du compte à `deleteCompte`.

![Liste vide après la suppression du compte](captures/04-liste-apres-suppression.png)

Le compte disparaît de l’écran. Un appel SOAP à `getComptes` confirme que la liste est vide côté serveur.

## 3. Problèmes rencontrés et corrections

kSOAP refusait de sérialiser le solde de type `Double`. Nous avons enregistré `MarshalFloat` avant l’envoi. Pour la suppression, kSOAP renvoyait un `SoapPrimitive`. Nous lisons sa valeur booléenne sous forme de texte pour mettre la liste à jour.

Le serveur du TP13 déclare l’espace de noms `http://ws.soapAcount/` utilisé dans le code du TP14. Le bouton **Modifier** figure dans la mise en page du sujet. Le code fourni ne définit pas d’action de modification.
