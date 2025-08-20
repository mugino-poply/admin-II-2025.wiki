
Noms des auteurs :  AMORY Hippolyte, DOUSSIS Georgios
Date de réalisation : 19/02/25


## 1. Premier container

### 1.1. Hello World 

Pouvez-vous expliquer avec vos mots ce qui s'est passé suite à l'exécution de cette commande?

J'ai eu un message me signifiant que tout fonctionnait correctement.
 

### 1.2.  Observer un container


Retrouvez les informations suivantes sur le container lancé précédemment : 
1. Quel est son identifiant ? d957e20dc065
2. Quel est son nom ? reverent_burnell
3. Quel est son état ? Exited (0) 2 minutes ago
4. Quel est le nom de son image?  Avez-vous vu au point 1.1. d''où cette image provenait? Nom de l'image: hello-world, provient du Docker Hub, et plus précisément de la librairie hello-world
5. Quelle commande le container a-t-il exécuté? "/hello"
6. Si vous avez installer Docker Desktop, pouvez-vous retrouver ces mêmes informations dans l'interface graphique? Oui

### 1.3. Les images 

1. Quelles informations voyez-vous?  Quel est le lien avec ce que vous avez observé auparavant? REPOSITORY    TAG       IMAGE ID       CREATED       SIZE
2. Comparez l'output de cette commande avec la vue correspondante de l'interface graphique.  Il y a un champ action en plus dans l'interface graphique.
3. Essayez de trouver la commande qui vous permettra de supprimer cette image.  C'est une bonne idée de ne pas conserver les images non utilisées sur votre système de fichiers : même avec la mutualisation de couches, elles prennent de l'espace sur le disque! docker rmi <IMAGE_ID>

## 2. Utiliser un container

### 2.1. Interagir avec un container

1. A quoi servent les options ```i``` et ```t```dans la commande ci-dessus?
i garde stdin ouverte pour qu'on puisse interagir avec le conteneur
t alloue un terminal virtuel
2. Chaque container Docker est destiné à exécuter une commande unique.  Quelle est-elle dans ce cas-ci? "bash"
3. Dans le container, quels sont les processus présents?  Et leurs PIDs? bash pid: 697
4. Avec quel utilisateur êtes-vous loggé? root
5. Votre container a-t'il accès à Internet?  Qui est son résolveur? Oui, résolveur: 192.168.65.7

### 2.2. Inspecter un container


1. Chaque container dispose d'une interface réseau.  Quelle est l'adresse **IP** de l'interface de votre container? 172.17.0.2
2.  Votre container a-t'il des **ports** ouverts?  Non


### 2.3. Faire tourner un service dans un container



- Qu'avez-vous observé au niveau des "ports" ?  Expliquez et illustrez votre réponse avec des screenshots. 
Le port 80 est ouvert, et a un port et une IP correspondants sur la machine hôte.
<img width="286" alt="Capture d’écran 2025-02-19 à 12 06 11" src="https://github.com/user-attachments/assets/bc855fab-5fe0-4b7d-b422-4f47cee31905" />


## 3. Construire des images

### 3.1. Figer un container 

<img width="1290" alt="Capture d’écran 2025-02-19 à 12 23 03" src="https://github.com/user-attachments/assets/9e017734-139b-457f-8004-22fd8d455f70" />
<img width="1301" alt="Capture d’écran 2025-02-19 à 12 23 22" src="https://github.com/user-attachments/assets/b42a2972-4a20-41b3-801b-7fbdaef40d26" />


### 3.2. Créer une image sur base d'un Dockerfile


## Exercices récapitulatifs

Documentez ici la réalisation des exercices, via des explications et des snapshots. 
### 4.1. Démarrer un serveur Web Apache


### 4.2. Lancer un résolveur Bind dans un container Docker

1. Quelle configuration avez-vous effectuée au niveau des ports ? 
2. Qu'avez-vous observé dans la trace Wireshark qui prouve que la configuration est correcte?  Illustrez avec un screenshot de la capture. 

### 4.3. Container avec script Python