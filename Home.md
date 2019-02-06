# Welcome to the ADVANCED-KEY-LOGGER-WITH-TWITTER-REPORTING wiki!

Université Sidi Mohamed Ben Abdallah - Faculté des sciences Dhar El Mahraz - 

Master de Recherche « Big Data Analytics & Smart Systems »
***

> Ce projet est réalisé par:
* RAMAH SALAH-EDDINE 
* SADIQI HAMZA

> Encadré par: 
* Pr. ISMAIL BERRADA


## Plan
1. C’est quoi un Key-Logger ?
2. Key-Logger Internet Relay Chat (IRC)
3. Architecture Client/Master
4. Fonctionnement général
5. Avantages
6. Demonstration
7. Conclusion


### 1. C’est quoi un Key-Logger ?
<p align="center">
  <img src="https://raw.githubusercontent.com/SRamah/ADVANCED-KEY-LOGGER-WITH-TWITTER-reporting/master/img/Key-Loggers.png" width="350" title="Key-Logger IRC">
</p>
Un Key-Logger (littéralement enregistreur de touches) est un dispositif chargé d'enregistrer les frappes de touches du clavier et de les enregistrer, à l'insu de l'utilisateur. Il s'agit donc d'un dispositif d’espionnage.

Certains Key-Logger sont capables d'enregistrer les URL visitées, les courriers électroniques consultés ou envoyés, les fichiers ouverts, voire de créer une vidéo retraçant toute l'activité de l'ordinateur ! 

### 2. Key-Logger Internet Relay Chat (IRC)
IRC est un protocole de chat simple, efficace et rapide! IRC fonctionne en client-serveur. On appelle réseau IRC, un ensemble de serveur IRC. Sur ce réseau il y a des salons de discussions dans lesquels vous « t’chatter ».

<p align="center">
  <img src="https://raw.githubusercontent.com/SRamah/ADVANCED-KEY-LOGGER-WITH-TWITTER-reporting/master/img/IRC.png" width="350" title="IRC">
</p>

Le client se connecte sur le réseau, il est dirigé vers un serveur précis. Tous les serveurs du réseau disposent des mêmes salons. Vous discutez donc avec des personnes sur un salon, mais ils ne sont pas tous sur le même serveur que vous. Vous pouvez bien sûr aussi discuter en privé avec une personne précise.

Ca c’est la partie émergé! Derrière tout ça, il y a un vocabulaire, des conventions sur ces réseaux.


<p align="center">
  <img src="https://raw.githubusercontent.com/SRamah/ADVANCED-KEY-LOGGER-WITH-TWITTER-reporting/master/img/Key-Logger-IRC.png" width="350" title="Key-Logger IRC">
</p>

Donc un **Key-Logger IRC** utilise un canal de discussion pour envoyer les données collectées chez le client vers le master.

Pourquoi IRC? Simplement parce que le canal de communication proposé s’adapte bien au contrôle d’un key-logger ou d’un botnet. Tous les ordinateurs infecté sont enfaite vus comme des utilisateurs connectés sur un salon de discussion (Le salon est en général privé ;). Par contre il y a un utilisateur connecté au salon qui lui est bien réel, c’est le pirate!

Pour nous Twitter représente la canal de communication, et pour garder le flux privé en le crypté.

### 3. Architecture Client/Master
<p align="center">
  <img src="https://raw.githubusercontent.com/SRamah/ADVANCED-KEY-LOGGER-WITH-TWITTER-reporting/master/img/Architecture.png" width="350" title="Key-Logger IRC">
</p>

### 4. Fonctionnement général
`Client`
* Identifier le client par:
    * Numero de seriale de HardDrive (NHD)
    * IP
* Collection des données:
    * Frappes de clavier
    * Capture d’écran
* Structuration de message:
    * NHD+IP+Données
* Cryptage de message par:
    * AES
* Tweeter le message:
    * API Twitter

`Client >> Gestion des frappe de clavier`
* Identifier l’ensemble des touches foncées:
    * Maj+Caractère
    * Shift+Caractère
    * Atl+à
    * …
* Dictionnaire de frappe:
    * Transformer l’ensemble en un langage claire

`Master`
* Chercher les messages tweeter:
    * NHD+IP+Données
* Décrypter les messages:
    * AES
* Identifier les clients par:
    * Numero de seriale de HD
    * IP
* Extraire les données
* Stocker les informations de chaque client dans une BD

### 5. Avantages de notre Application
* Indépendant du plate forme
* Léger et indétectable par les AntiVirus
* Identifier les URL
* Mastre non identifiable

#### Binding
<p align="center">
  <img src="https://raw.githubusercontent.com/SRamah/ADVANCED-KEY-LOGGER-WITH-TWITTER-reporting/master/img/binding.png" width="350" title="Key-Logger IRC">
</p>

### 6. Demonstration
![Video](https://raw.githubusercontent.com/SRamah/ADVANCED-KEY-LOGGER-WITH-TWITTER-reporting/master/demo/Key-Logger-IRC.mov)

<video controls="controls">
  <source type="video/mp4" src="https://github.com/SRamah/ADVANCED-KEY-LOGGER-WITH-TWITTER-reporting/blob/master/demo/Key-Logger-IRC.mov"></source>
  <p>Your browser does not support the video element.</p>
</video>

### 7. Conclusion
La meilleure façon de se protéger est la vigilance:

* N'installez pas de logiciels dont la provenance est douteuse,
* Soyez prudent lorsque vous vous connectez sur un ordinateur qui ne vous appartient pas !