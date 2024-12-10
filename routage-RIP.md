Welcome to the R-seaux-2-synth-se wiki!


**RAPPEL: à quoi sert un router?**

Un router permet l'échange d'information à travers les différents segments et réseaux.

---

**Avantage du routage RIP par rapport au routage statique:**

-dynamique (les routeurs apprennent les routes automatiquement)  ==> statique dans le cas d'un routage statique (logique)

-s'adapte aux changements(détecte les changements de topologie dans le réseau, met à jour les tables de routages en conséquence) ==> si il y a une nouvelle route, l'admin réseau doit l'encoder sur tout les router dans le cas d'un routage statique.

-échange d'infos de routage entre les différents routeurs ==> aucun échange entre les routeurs dans le cas d'un routage statique.

---

**exemple de routage statique : **
R1(config)#ip route 192.168.30.0 255.255.255.0 192.168.20.254

**exemple en routage RIP : **
R1(config)# router rip
R1(config-router)#network 192.168.30.0
R1(config-router)#network 192.168.20.0


Si on utilise des sous-réseaux de tailles différentes, il faut utiliser rip version 2.

R1(config)#router rip
R1(config-router)#version 2


On peut également rajouter la passive-interface dans la configuration du router qui indique à celui-ci qu'il ne faut pas envoyer les tables de routages sur les tables où ce n'est pas nécéssaire (sur pc1 par exemple).

R1(config-router)#passive-interface G0/0

---


**Qu'est ce que le routage dynamique à vecteur de distance?(chapitre 3)**

Le **routage dynamique à vecteur de distance** est une méthode de routage utilisée dans les réseaux pour déterminer les meilleurs chemins entre les nœuds en se basant sur une métrique de distance. Voici une explication détaillée :

---

### **Principe de base**
Chaque routeur :
1. Maintient une **table de routage** qui contient :
   - Les destinations possibles.
   - La distance vers chaque destination (par exemple, le nombre de sauts, le coût en bande passante, etc.).
   - Le prochain saut (le voisin à utiliser pour atteindre la destination).

2. Partage périodiquement ou lors de changements sa table de routage avec ses voisins.

3. Met à jour sa table de routage en fonction des informations reçues des voisins.

---

### **Fonctionnement**
1. **Initialisation :**  
   - Au démarrage, chaque routeur connaît uniquement ses voisins directs et leur coût.

2. **Échange de vecteurs de distance :**  
   - Les routeurs s'envoient périodiquement leur "vecteur de distance", une liste des distances connues vers chaque destination.

3. **Mise à jour des tables de routage :**  
   - Lorsqu'un routeur reçoit un vecteur de distance d'un voisin, il compare les distances reçues avec celles qu'il connaît déjà.
   - Si un chemin plus court est trouvé via ce voisin, il met à jour sa table de routage.

---

### **Exemple simple**
Considérons un réseau avec 3 routeurs A, B, et C :
- **Étape 1 :**  
   - A connaît la distance vers B (1) et vers C (2).  
   - B connaît la distance vers A (1) et vers C (1).  
   - C connaît la distance vers A (2) et vers B (1).

- **Étape 2 :**  
   - A envoie sa table à B et C.  
   - B envoie sa table à A et C.  
   - C envoie sa table à A et B.

- **Étape 3 :**  
   - Après échange, A découvre qu'il peut atteindre C via B avec une distance totale de 2 (1 saut jusqu'à B, puis 1 saut jusqu'à C).

---

### **Avantages**
- **Simplicité :** Facile à mettre en œuvre.
- **Adaptabilité :** Les routes s'ajustent automatiquement en cas de changement de topologie réseau (ex. déconnexion d'un lien).
- **Économie de ressources :** Moins d'informations échangées comparé à d'autres protocoles comme le routage à état de lien.

---

### **Inconvénients**
1. **Lente convergence :**  
   - En cas de changement, le réseau met du temps à se stabiliser (phénomène de *count-to-infinity*).

2. **Boucles de routage possibles :**  
   - Les routes peuvent temporairement se diriger en cercle, ce qui provoque des inefficacités.

3. **Pas toujours optimal :**  
   - La métrique utilisée peut ne pas refléter précisément les performances du réseau.

---

### **Exemples de protocoles à vecteur de distance**
- **RIP (Routing Information Protocol) :** Utilise le nombre de sauts comme métrique (limité à 15 sauts pour éviter les boucles).
- **IGRP (Interior Gateway Routing Protocol) :** Protocole Cisco, avec une métrique basée sur plusieurs critères (bande passante, délai, fiabilité, charge).

---

### **Conclusion**
Le routage dynamique à vecteur de distance est une approche simple et efficace pour gérer les routes dans les réseaux de petite à moyenne taille. Cependant, pour des réseaux plus complexes, d'autres méthodes comme le routage à état de lien (ex. OSPF) peuvent être préférables en raison de leur rapidité de convergence et de leur précision.(explications données par chat gpt, ca correspond plutot bien au cours)

---

**Le hold-down timer **

Le hold-down timer (compteur de retenue) est un mécanisme utilisé dans les protocoles de routage à vecteur de distance, comme RIP, pour stabiliser le réseau en cas de changement. Lorsqu'une route devient inaccessible ou que sa métrique augmente soudainement, elle est placée dans un état de retenue. Pendant cette période, les mises à jour pour cette route sont ignorées, sauf si elles proposent un chemin plus court. Ce mécanisme empêche la propagation des informations incorrectes ou instables et limite les boucles de routage. À l'expiration du timer, la route est soit mise à jour avec des informations valides, soit supprimée si aucune alternative n'est trouvée. Bien que le hold-down timer améliore la stabilité, il rallonge le temps de convergence du réseau.

---

**Le split-horizon :** 

Split horizon empêche un routeur d'envoyer des informations
à travers l'interface par laquelle elle a appris l'information. 

R1(config-if)# no ip split-horizon



