# < TROUBLESHOOTING DNS >

* Auteur(s) : Nathan Meeùs
* Date : 26/11/2026
* Usage des IAGs :


## 1. Bug Report
Le directeur se plaint de ne pas pouvoir pouvoir se rendre sur internet ainsi que de ne pas avoir accès au serveur de l'entreprise. 

Ce bug survient des que l'utilisateur souahite se connecter as internet sans qu'aucune manipulation préalable ne soit réaliser de sa part. 

## 2. Collecte des symptômes


Afin d'etablire d'où provient le probleme, je commence par réaliser un ping 1.1.1.1 ce qui donne le résultat suivant : 

```BASH
oot@direction:/# ping 1.1.1.1  
PING 1.1.1.1 (1.1.1.1) 56(84) bytes of data.
64 bytes from 1.1.1.1: icmp_seq=1 ttl=127 time=10.8 ms
64 bytes from 1.1.1.1: icmp_seq=2 ttl=127 time=10.1 ms
64 bytes from 1.1.1.1: icmp_seq=3 ttl=127 time=10.1 ms
64 bytes from 1.1.1.1: icmp_seq=4 ttl=127 time=10.3 ms
64 bytes from 1.1.1.1: icmp_seq=5 ttl=127 time=10.1 ms
64 bytes from 1.1.1.1: icmp_seq=6 ttl=127 time=10.5 ms
64 bytes from 1.1.1.1: icmp_seq=7 ttl=127 time=9.85 ms
64 bytes from 1.1.1.1: icmp_seq=8 ttl=127 time=9.59 ms
64 bytes from 1.1.1.1: icmp_seq=9 ttl=127 time=10.2 ms
64 bytes from 1.1.1.1: icmp_seq=10 ttl=127 time=9.94 ms
64 bytes from 1.1.1.1: icmp_seq=11 ttl=127 time=11.7 ms
^C
--- 1.1.1.1 ping statistics ---
11 packets transmitted, 11 received, 0% packet loss, time 10017ms
rtt min/avg/max/mdev = 9.586/10.281/11.687/0.536 ms

```


Après la description du bug vient la phase d'enquête. Vous devez récolter un maximum d'indices pour faire la lumière sur le problème rencontré. Pour cela, à vous d'utiliser les bons outils !

Dans ce rapport, pour chaque outil utilisé :

* Nommez-le
* Indiquez sur quelle machine (ou lien) vous l'utilisez, et avec quels paramètres
* Indiquez quel serait le résultat que vous obtiendriez en situation normale (= *output attendu*)
* Donnez l'*output obtenu* (screenshot ou output textuel selon les circonstances)
* Indiquez ce que vous déduisez de cet output (comparaison output attendu/output obtenu + analyse)

### Liste des outils :

Dans le cadre de ce cours, vous devez autant que possible utiliser systématiquement :

* Wireshark,
* netstat,
* les logs du/des services concernés

Selon les cas, vous pourriez aussi utiliser :

* ping,
* traceroute,
* ip a,
* dig/nslookup,
* affichage de fichiers systèmes,
* nmap, ...

Note : Au stade actuel, vous **ne devez toujours pas** aller **examiner les fichiers de configuration**. Ce sont vos déductions qui vous indiqueront où regarder dans les configs.

## 3. Identification et description du problème

Sur base de vos indices, vous devriez à présent arriver à comprendre le problème.

1. Décrivez et expliquez, sur base d'une synthèse des indices récoltés et des conclusions que vous en avez tiré, une hypothèse expliquant le bug observé. Il doit y avoir un lien clair entre les indices et l'hypothèse.

Exemple fictif et non technique :

* Mon "bug" est la disparition du chocolat de l'armoire à friandise alors qu'il y avait une tablette complète une heure plus tôt.
* J'investigue et récolte un indice : mon fils a du chocolat sur le visage
* Hypothèse : mon fils a mangé le chocolat.
  Ici, le lien entre l'indice observé et l'hypothèse est assez évident.

2. Votre hypothèse devrait vous indiquer une erreur probable dans les configurations. Allez à présent vérifier dans les fichiers de configuration si elle est correcte.

## 4. Proposition de solution

Une fois le problème identifié, il faut le corriger.

* Expliquez les changements effectués pour rétablir l'état attendu du système.
* Validez votre résolution :
  * donnez les commandes à utiliser pour prouver que le bug est résolu.
  * montrer une preuve (screenshot) que c'est bien le cas
````[cite: 5, 6, 7]
