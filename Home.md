
# <TroubleShooting>

- Auteur(s) :  Théo Vanroy
- Date : 26-11-2025
- Usage des IAGs : 

Note : Si vous utilisez une IAG pour autre chose que la correction orthographique ou la formulation (ex : rédaction, aide à la résolution de problème, ...), vous devez insérer à la fin de votre rapport un compte-rendu de cet usage (ex : prompts + réponses).  


## 1. Bug Report

Le problème rencontré par le client dans la première situation est l’impossibilité de ping google (ping [www.google.com](http://www.google.com/) =>Temporary failure in name resolution)

<img width="1078" height="69" alt="image" src="https://github.com/user-attachments/assets/b9fcba06-9a9b-49d8-bff0-86404175d4ae" />

 
## 2. Collecte des symptômes

Lors d'un ping [www.google.com](http://www.google.com/), il n'y avait aucun contact avec l'extérieur du réseau comme on pouvait le voir avec une capture wireshark. 

<img width="1031" height="342" alt="image" src="https://github.com/user-attachments/assets/24ce4103-4cf0-4330-ac01-0a291df73f80" />


De plus lors d'un dig google.com,cela générait une erreur, la recursion étant indisponible (;; WARNING: recursion requested but not available).

Outils : 

- Wireshark,
- named -g,
- ping,

## 3. Identification et description du problème 

L'erreur se trouvait dans le fichier /etc/bind/named.conf du resolveur ou une adresse ip était fausse. En effet, le réseau était identifié via l'ip 192.168.1.0 qui est fausse puisque l'adresse du réseau est 192.168.0.0.

## 4. Proposition de solution 

Régler ce problème nécéssite de modifier la première adresse de l'option allow-recursion dans le fichier /etc/bind/named.conf dans le resolveur. il suffisait de changer l'ip 192.168.1.0 par 192.168.0.0. Ensuite, il faut sauvegarder le fichier (ctrl + o) et kill named.conf afin de le relancer juste apres(named)