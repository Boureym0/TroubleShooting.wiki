# Troubleshooting Admin - Mail - situation 1

Auteur(s) : JUNION Benjamin (HE202482)
Date : 13/01/2026
Usage des IAGs : Mise en page, restructuration des phrases

## 1. Bug Report

### Description du système

L’entreprise WoodyToys a un réseau local avec le domaine woodytoys.lab et une plage d’adresses 192.168.0.0/24.
On a deux postes Linux (direction et atelier) en DHCP, et un serveur mail en 192.168.0.5 qui utilise Postfix pour SMTP et Dovecot pour IMAP.

Les autres serveurs sont : DHCP (192.168.0.1), DNS résolveur (192.168.0.2), DNS SOA (192.168.0.3), web (192.168.0.4, pas utile ici).
Les utilisateurs lisent leurs mails avec mutt via IMAP et envoient via SMTP vers mail.woodytoys.lab.

### Circonstances du bug

Depuis un poste client, l’utilisateur toto@woodytoys.lab essaie d’envoyer un mail à tutu@woodytoys.lab avec mutt.
La lecture des mails marche, mais l’envoi échoue à chaque fois.

### Étapes typiques :

Lancer mutt

Rédiger un mail de toto vers tutu

Tenter l’envoi via le serveur SMTP interne



### Bug observé

Résultat obtenu : le mail n’est pas accepté par le serveur, tutu ne reçoit rien.

Résultat attendu : tous les postes internes doivent pouvoir envoyer et recevoir des mails via mail.woodytoys.lab.

## 2. Collecte des symptômes
Mutt (client mail)
Machine : poste direction (client Linux, DHCP).

Attendu : le mail est envoyé sans erreur et arrive dans la boîte de tutu.

Observé : mutt affiche une erreur d’envoi, aucun mail reçu côté tutu.

Déduction : le problème semble côté serveur SMTP, pas côté client.

<img width="811" height="588" alt="image" src="https://github.com/user-attachments/assets/141a5923-8ee9-43fe-91b7-8072f332d14e" />


### Logs Dovecot (IMAP)
Machine : serveur mail 192.168.0.5.

Attendu : connexions IMAP normales, authentification OK, lecture des boîtes sans erreur.

Observé : les logs montrent une connexion, login réussi, accès à la boîte et déconnexion propre.

Déduction : IMAP fonctionne bien, les comptes existent et l’authentification marche.

[message.txt](https://github.com/user-attachments/files/24614138/message.txt)



### Logs Postfix (SMTP)
Machine : serveur mail.

Attendu : pour un mail interne, Postfix doit accepter RCPT TO:<tutu@woodytoys.lab> et continuer jusqu’à la fin du message.
​

Observé : rejet à la commande RCPT TO avec une erreur du type
554 5.7.1 <tutu@woodytoys.lab>: Recipient address rejected: Access denied.
​

[logs postfix.txt](https://github.com/user-attachments/files/24614215/logs.postfix.txt)


Déduction : le serveur est accessible, mais la politique SMTP bloque le destinataire, probablement à cause d’un filtrage (réseaux autorisés, relais, etc.).
​

### Wireshark
Machine : capture sur le LAN (client ou serveur).

Attendu : dialogue complet EHLO, MAIL FROM, RCPT TO, DATA, puis réponse 250 OK finale.
​

Observé :

MAIL FROM accepté

RCPT TO → réponse 554 5.7.1 Access denied

Pas de phase DATA.
​
<img width="799" height="216" alt="image" src="https://github.com/user-attachments/assets/6774b398-c5e7-409b-b7e6-97b3bee8a5c7" />


Déduction : le blocage se fait exactement au moment de la vérification du destinataire, donc au niveau de la configuration Postfix, pas au niveau réseau bas niveau.
​

## 3. Identification et description du problème

Les indices montrent : IMAP OK, donc les utilisateurs existent et peuvent lire leurs mails ; c’est seulement la partie SMTP (envoi) qui bloque à RCPT TO avec 554 5.7.1 Access denied.
​
Ce genre d’erreur est typique d’un serveur qui ne considère pas le client comme autorisé à utiliser le relais, souvent à cause d’un mauvais réglage de mynetworks dans Postfix.
​

### Hypothèse :

La directive mynetworks ne correspond pas au vrai réseau interne 192.168.0.0/24 (par exemple un réseau du style 182.168.0.0/24 ou autre), donc les postes du LAN ne sont pas vus comme « de confiance ».
​

Du coup, Postfix refuse le destinataire pour ces clients, ce qui cause l’erreur Recipient address rejected: Access denied.
​

En regardant la config Postfix (/etc/postfix/main.cf), on trouve une valeur mynetworks qui ne colle pas avec 192.168.0.0/24, et seulement 127.0.0.1 correctement défini.

<img width="731" height="533" alt="image" src="https://github.com/user-attachments/assets/d77d5da1-509b-4496-b993-f2221881821f" />

## 4. Proposition de solution
### Changements
But : autoriser le vrai réseau interne à utiliser le serveur comme relais, sans ouvrir le serveur à tout Internet.
​

Avant :

mynetworks contenait un mauvais réseau (par ex. 182.168.0.0/24) + 127.0.0.1, donc les clients 192.168.0.x n’étaient pas inclus.



Après :

Modification de mynetworks pour coller à l’adresse du LAN :

mynetworks = 127.0.0.1/8, 192.168.0.0/24.
​
<img width="790" height="474" alt="image" src="https://github.com/user-attachments/assets/1c5d36cb-fd15-4bfb-8820-8b3c655fa255" />

Redémarrage du service Postfix pour appliquer la nouvelle config (par ex. systemctl restart postfix).
​

Ainsi, seuls localhost et le réseau interne peuvent relayer, les autres réseaux restent refusés.
​

### Validation
Pour vérifier que le problème est vraiment corrigé :
​

Test depuis un poste client

Relancer mutt sur le poste direction.

Envoyer un mail de toto@woodytoys.lab vers tutu@woodytoys.lab.

<img width="1633" height="580" alt="image" src="https://github.com/user-attachments/assets/a1f35bcc-cde4-4cb7-8c48-51d1f30b71f8" />

Le mail part sans erreur et apparaît dans la boîte de tutu.


### Contrôle des logs Postfix

Les logs montrent un RCPT TO accepté (code 250) et le message accepté sans 554 5.7.1 pour les adresses du réseau interne.
​

### Wireshark

La capture affiche maintenant tout le dialogue SMTP jusqu’au DATA et la réponse finale 250 OK.
​
<img width="1911" height="808" alt="image" src="https://github.com/user-attachments/assets/df42f7bd-2e9f-4b45-a7cc-3fe713492a54" />
<img width="1352" height="727" alt="image" src="https://github.com/user-attachments/assets/ea399813-3bfd-4d64-ae7f-80e840e4da0e" />


### Lecture côté destinataire

tutu se connecte en IMAP et voit le mail de toto dans sa boîte.

<img width="1974" height="989" alt="image" src="https://github.com/user-attachments/assets/357c9402-5ff8-4f12-b44e-df27aa47f724" />


On peut donc conclure que le bug venait bien d’une mauvaise valeur de mynetworks dans la configuration de Postfix, et que la correction de ce paramètre remet le service mail en état de marche pour le réseau interne.
​
***
