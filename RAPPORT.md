# TROUBLESHOOTING DNS 

- Auteur(s) : Nathan Meeùs
- Date : 26/11/2026
- Excices : 1
- Usage des IAGs : Relecture et correction orthographique du document.


## 1. Bug Report
Situation : le directeur se plaint de problèmes de connexion Internet ou d'accès aux services de l'entreprise

Ce bug peut être reproduit de la facon suivante : 
- Lancer GNS3
- Lancer le DHCP avec la cmd `dhcpd`
- Lancer le DNS ainsi que le SOA avec la cmd `named`
- Sur le poste direction, lancer le terminal et essayer de ping un nom de domain du type google. 


## 2. Collecte des symptômes

Afin d'établir d'où provient le problème, je commence par réaliser un `ping 1.1.1.1` sur la machine `direction`, ce qui est censé fonctionner.

Cela donne ça comme résultat :

```bash
root@direction:/# ping 1.1.1.1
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

Le résultat permet de déduire que le `ping` fonctionne, que le problème ne vient pas d'un dysfonctionnement du matériel informatique et que la passerelle fonctionne correctement.

Je teste ensuite le DNS avec un `ping google.com`, toujours sur la machine `direction`, qui est censé donner les mêmes résultats que le `ping` précédent.
Cela donne le résultat suivant :

```bash
root@direction:/# ping google.com
ping: google.com: Temporary failure in name resolution
```

Ce test permet de déduire qu'il y a un problème avec la résolution du nom de domaine.

Afin de confirmer cette hypothèse, j'effectue un `dig` sur la même machine. Il donne le résultat suivant :

```bash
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

Cela montre que le serveur DNS (`192.168.0.2`) a refusé de traiter la requête du PC `direction`.

Afin de vérifier que le serveur DNS répond bien au `ping`, je vais effectuer la commande `netstat` sur la machine.
Cela affiche le résultat suivant :

```bash
root@direction:/# ping 1.1.1.1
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

Cela montre que le serveur DNS fonctionne correctement et qu'il est bien à l'écoute.

Étant donné que le serveur DNS est bien en écoute, je lance une trace `Wireshark` afin de pouvoir examiner la requête plus en détail.
Voici le résultat :

<img width="1816" height="441" alt="tracewireshark" src="https://github.com/user-attachments/assets/05cac55f-a006-44e0-9cf4-45a8013d71ee" />


Cela nous montre bien que le DNS a bien reçu la requête, mais a décidé de la refuser.

Avant d'allez verifier le DNS je vais allez regarder les logs du serveur afin de voir ce qu'il s'y passe.

```bash
16-Dec-2026 13:30:53.816 running
16-Dec-2026 13:31:12.805 client @0x7c6bf81b07d8 192.168.0.10#51000 (google.com): query (cache) 'google.com/A/IN' denied (allow-query-cache did not match)
16-Dec-2026 13:31:12.806 client @0x7c6bf81b3e38 192.168.0.10#51000 (google.com): query (cache) 'google.com/AAAA/IN' denied (allow-query-cache did not match)
16-Dec-2026 13:31:12.806 client @0x7c6bf81b3e38 192.168.0.10#51000 (google.com): query (cache) 'google.com/A/IN' denied (allow-query-cache did not match)
16-Dec-2026 13:31:12.806 client @0x7c6bf81b07d8 192.168.0.10#51000 (google.com): query (cache) 'google.com/AAAA/IN' denied (allow-query-cache did not match)
16-Dec-2026 13:31:12.807 client @0x7c6bf81b07d8 192.168.0.10#42534 (google.com.woodytoys.lab): query (cache) 'google.com.woodytoys.lab/A/IN' denied (allow-query-cache did not match)
16-Dec-2026 13:31:12.807 client @0x7c6bf81b3e38 192.168.0.10#42534 (google.com.woodytoys.lab): query (cache) 'google.com.woodytoys.lab/AAAA/IN' denied (allow-query-cache did not match)
16-Dec-2026 13:31:12.807 client @0x7c6bf81b3e38 192.168.0.10#42534 (google.com.woodytoys.lab): query (cache) 'google.com.woodytoys.lab/A/IN' denied (allow-query-cache did not match)
16-Dec-2026 13:31:12.808 client @0x7c6bf81b07d8 192.168.0.10#42534 (google.com.woodytoys.lab): query (cache) 'google.com.woodytoys.lab/AAAA/IN' denied (allow-query-cache did not match)
```

Les logs nous montre que la requetes est directement refusée par `allow-query-cache`

Grâce à ces différents tests, je vais aller examiner le fichier de configuration du DNS (`/etc/bind/named.conf`) afin de vérifier qu'il a bien été configuré.[cite: 8]


## 3. Identification et description du problème

Les différents tests ont permis de vérifier que le PC pouvait bien communiquer avec des appareils en dehors du réseau, que le serveur DNS avait bien ses ports ouverts et qu'il recevait bien les requêtes, mais que malgré cela, toutes les requêtes DNS sont directement refusées. Cela permet de déduire qu'il doit y avoir un problème avec le fichier de configuration du résolveur.

Quand on va regarder ledit fichier (`/etc/bind/named.conf`), on peut observer ceci :[cite: 8]

```bash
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

On peut constater que le fichier de configuration (`/etc/bind/named.conf`) a bel et bien un problème[cite: 8]. Le réseau configuré dans la partie `allow-recursion` n'est pas le bon : c'est le réseau `192.168.1.0/24` (`192.168.1.0`) qui a été ajouté, alors que le réseau de l'entreprise est `192.168.0.0/24` (`192.168.0.0`).

Afin de résoudre le problème, il faut par conséquent modifier la configuration du DNS et plus précisément la directive `allow-recursion` afin de remplacer le réseau `192.168.1.0/24` (`192.168.1.0`) par celui de l'entreprise (`192.168.0.0/24`).


## 4. Proposition de solution

Il faut remplacer dans le fichier de configuration (`/etc/bind/named.conf`) la partie suivante :[cite: 8]

```bash
allow-recursion {
			192.168.1.0/24;
			127.0.0.1/32;
	};
```

par la partie suivante :

```bash
allow-recursion {
			192.168.0.0/24;
			127.0.0.1/32;
	};
```

Une fois cela fait, la commande `ping google.com` fonctionne comme le montre le test suivant :

<img width="888" height="248" alt="image" src="https://github.com/user-attachments/assets/2305af1f-9573-4d9b-bd47-b30691935a37" />