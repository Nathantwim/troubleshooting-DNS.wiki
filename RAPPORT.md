# < TROUBLESHOOTING DNS >

* Auteur(s) : Nathan Meeùs
* Date : 26/11/2026
* Usage des IAGs :


## 1. Bug Report
Le directeur se plaint de ne pas pouvoir pouvoir se rendre sur internet ainsi que de ne pas avoir accès au serveur de l'entreprise. 

Ce bug survient des que l'utilisateur souahite se connecter as internet sans qu'aucune manipulation préalable ne soit réaliser de sa part. 

## 2. Collecte des symptômes


Afin d'etablire d'où provient le probleme, je commence par réaliser un ping 1.1.1.1 sur la machine direction ce qui est sencée fonctionnée. 

Cela donne sa comme resultat : 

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

Le resultat permet de deduire que le ping fonctionne et que le probleme ne vient pas d'un disfonctionnement du materiel informatique et que la passerrelle fonctione correctement. 


Je teste ensuite le DNS avec un ping google.com toujours sur la machine direction qui est sencée donnée les même resultat que le ping precedent.
Cela donne le resultat suivant : 
  
```DASH
root@direction:/# ping google.com
ping: google.com: Temporary failure in name resolution
```

Se teste permet de deduire qu'il y as un probleme avec la résolution du nom de domaine.

Afin de confirmer cette hypothese, j'effectue un dig sur la même machine. Il donne le resultat suivant : 

```BASH

; <<>> DiG 9.18.28-0ubuntu0.20.04.1-Ubuntu <<>> google.com
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: REFUSED, id: 20097
;; flags: qr rd; QUERY: 1, ANSWER: 0, AUTHORITY: 0, ADDITIONAL: 1
;; WARNING: recursion requested but not available

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: 00de1414eaea66dd010000006b083ef1d73d8ad17ab3d9ca (good)
; EDE: 18 (Prohibited)
;; QUESTION SECTION:
;google.com.			IN	A

;; Query time: 2 msec
;; SERVER: 192.168.0.2#53(192.168.0.2) (UDP)
;; WHEN: Thu Nov 26 14:15:13 UTC 2026
;; MSG SIZE  rcvd: 73
```

Cela montre que le serveur DNS as refuser de traiter la requete du PC direction. 

Afin de verifier que le serveur DNS repond bien au ping, je vais effectuez la CMD netstat sur la machine.
Cela affiche le resultat suivant : 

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

Cela montre que le serveur DNS fonctionne correctement et qu'il est bien as l'ecoute.

Etant donnée que le serveur DNS est bien en écoute, je lance une trace wireshark afin de pouvoir examiner la requete plus en details. 
Voici le resultat.

<img width="1150" height="526" alt="Capture d&#39;écran 2026-11-26 142005" src="https://github.com/user-attachments/assets/01633c04-b1a4-403f-aad0-3727d3c7914c" />

Cela nous montre bien que le DNS as bien recu la requete mais as decider de la refuser.

Grace as different teste, je vais allez examiner le fichier de configuration du DNS afin de verifier qu'il as bien été réalisée.




## 3. Identification et description du problème

Les differentes test on permit de verifier que le PC pouvait bien communiquer avec des appareil en dehors du resaux, que le serveur DNS avait bien ses portes ouvert et qu'il recevait bien les requetes mais que malgrée cela, toutes les requetes DNS sont directement refusée. Cela permet de deduire qu'il doit y avoir un probleme avec le fichier de configuration du resolveur. 

Quand on va regarder se dit fichier, on peut observer cela : 

```BAHS
root@resolver:/# cat /etc/bind/named.conf
options {
	directory "/var/cache/bind";
	allow-recursion {
			192.168.1.0/24;
			127.0.0.1/32;
	};
	// Configure the IPs to listen on here.
	listen-on { any; };
	listen-on-v6 { none; };
	pid-file "/var/run/named/named.pid";
	allow-transfer { none; };
	dnssec-validation no;
};

zone "." IN {
    type hint;
    file "/usr/share/dns/root.hints";
};

zone "woodytoys.lab" IN {
	type forward;
	forwarders{192.168.0.3;};
};

zone "0.168.192.in-addr.arpa" IN {
        type forward;
        forwarders{192.168.0.3;};
};
```

On peut constater que le fichier de configuration as belle et bien un probleme. Le resaux configurée dans la partie allow-recursion n'est pas le bon, c'est le resaux 192.168.1.0 qui as été ajouter alors que le resaux de l'entreprise est le 192.168.0.0.

Afin de resoudre le probleme il faut par consequence modifier la configuration du DNS et plus precisement du allow-recursion afin de remplacer le resaux 192.168.1.0 par celui de l'entreprise.


## 4. Proposition de solution

Il faut remplacer dans le fichier de configuration la partie suivante : 

```BASH
allow-recursion {
			192.168.1.0/24;
			127.0.0.1/32;
	};
```

par la partie suivante : 

```BASH
allow-recursion {
			192.168.0.0/24;
			127.0.0.1/32;
	};
```
Une fois cela fait, le ping google.com fonctionne comme montre le test suivant : 

```BASH 
<img width="1150" height="526" alt="Capture d&#39;écran 2026-11-26 142005" src="https://github.com/user-attachments/assets/2f8319e0-adb2-4470-9a87-cead56c64f45" />
```


