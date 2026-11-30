Projet IMS Kamailio : cœur IMS en installation native

Projet de travaux pratiques « Réseaux Télécoms Multiservices », 
ESMT Dakar (enseignant : Pr Boudal Niang).

Ce dépôt contient les fichiers de configuration, les scripts et les captures réseau d'un cœur IMS déployé **sans Docker** sur une machine virtuelle Ubuntu 24.04 :

•	Trois instances Kamailio 6.1 : P-CSCF, I-CSCF, S-CSCF ;
•	Un HSS, PyHSS, qui parle Diameter (interface Cx) ;
•	Un DNS bind9 (enregistrements A et SRV) ;
•	 MariaDB(une base par CSCF) ;
•	RTPEngine(relais média).

Résultat obtenu : enregistrement complet de deux abonnés (REGISTER, 401, REGISTER, 200 OK avec SAR/SAA) puis appel 10001 vers 10002 (INVITE, 180, 200, ACK, BYE).

Contenu du dépôt

projet-ims-kamailio/
├── README.md
├── rapport/            rapport technique (Word ou PDF)
├── scripts/
│   ├── ue.py           client IMS-AKA : REGISTER avec calcul Milenage
│   ├── call.py         enregistre Alice et Bob puis fait un appel complet
│   └── reg401.xml      scénario SIPp : REGISTER jusqu'au 401
├── captures/
│   ├── reg.pcap        enregistrement jusqu'au 401
│   ├── reg200.pcap     enregistrement complet avec SAR/SAA et 200 OK
│   ├── appel.pcap      appel Alice vers Bob
│   └── appel.log       sortie de call.py
└── config/
    ├── kamailio_pcscf/ kamailio_icscf/ kamailio_scscf/
    ├── pyhss/          config.yaml, ifc_sans_as.xml
    ├── dns/            fichier de zone
    └── autres/         unité systemd, tmpfiles, rtpengine.conf


Les captures `.pcap` s'ouvrent avec Wireshark, ou en ligne de commande avec `tshark -r fichier.pcap`.

 Environnement

Élément	Valeur
Machine	VM VirtualBox, nom d'hôte ims
Système	Ubuntu 24.04 LTS
Domaine IMS	ims.mnc001.mcc001.3gppnetwork.org (MCC 001, MNC 01)
Kamailio	6.1.5 (branche stable 6.1, compilée avec les modules IMS)
PyHSS	branche master
bind9 / MariaDB	9.18 / 10.11
RTPEngine	11.5
Python	3.12

L'adresse IP de la VM est attribuée automatiquement et peut changer. Dans la suite, `<IP>` désigne l'adresse de la machine (`hostname -I`). Les ports sont : P-CSCF 5060, I-CSCF 4060, S-CSCF 6060, HSS 3868 (Diameter) et 8080 (API), RTPEngine 2223.

Procédure de reproduction

Toutes les commandes se lancent en root (`sudo -i`). Remplacez `<IP>` par votre adresse.

1. Paquets et compilation de Kamailio

bash
hostnamectl set-hostname ims
apt update && apt upgrade -y
apt install -y git build-essential bison flex pkg-config make libmysqlclient-dev libxml2-dev libssl-dev libcurl4-openssl-dev libpcre2-dev libsctp-dev libmnl-dev libjansson-dev libevent-dev libunistring-dev uuid-dev mariadb-server bind9 dnsutils redis-server python3-venv python3-dev sip-tester sngrep tshark curl rtpengine-daemon

mkdir -p /usr/local/src && cd /usr/local/src
git clone --depth 1 -b 6.1 https://github.com/kamailio/kamailio
cd kamailio
make cfg prefix=/usr/local include_modules="db_mysql cdp cdp_avp ims_auth ims_charging ims_dialog ims_icscf ims_ipsec_pcscf ims_isc ims_qos ims_registrar_pcscf ims_registrar_scscf ims_usrloc_pcscf ims_usrloc_scscf presence pua xmlrpc tls websocket sctp db_cluster dispatcher enum siptrace rtpengine sqlops statistics outbound"
make -j$(nproc) all
make install

adduser --quiet --system --group --disabled-password --no-create-home kamailio
mkdir -p /var/run/kamailio_pcscf /var/run/kamailio_icscf /var/run/kamailio_scscf
chown kamailio:kamailio /var/run/kamailio_*

kamailio -v                                             # version: kamailio 6.1.x
ls /usr/local/lib64/kamailio/modules | grep -c '^ims_'  # 11 attendus
```

2. DNS (bind9)

Créez la zone `/etc/bind/ims.mnc001.mcc001.3gppnetwork.org` (le fichier de référence est dans `config/dns/`, remplacez l'adresse par `<IP>`), puis :

bash
cat >> /etc/bind/named.conf.local << 'EOF'
zone "ims.mnc001.mcc001.3gppnetwork.org" {
 type master;
 file "/etc/bind/ims.mnc001.mcc001.3gppnetwork.org";
};
EOF
sed -i 's|^\(\s*\)// };|&\n\1forwarders { 8.8.8.8; };|' /etc/bind/named.conf.options
sed -i 's/dnssec-validation auto;/dnssec-validation no;/' /etc/bind/named.conf.options
named-checkzone ims.mnc001.mcc001.3gppnetwork.org /etc/bind/ims.mnc001.mcc001.3gppnetwork.org
systemctl restart bind9

mkdir -p /etc/systemd/resolved.conf.d
cat > /etc/systemd/resolved.conf.d/ims.conf << EOF
[Resolve]
DNS=<IP>
Domains=ims.mnc001.mcc001.3gppnetwork.org
EOF
systemctl restart systemd-resolved

dig +short scscf.ims.mnc001.mcc001.3gppnetwork.org
dig +short SRV _sip._udp.ims.mnc001.mcc001.3gppnetwork.org   # 0 0 4060 icscf...
```

 3. Bases de données

bash
mysql -e "CREATE DATABASE pcscf; CREATE DATABASE scscf; CREATE DATABASE icscf;"
cd /usr/local/src/kamailio/utils/kamctl/mysql
for f in standard presence ims_usrloc_pcscf ims_dialog; do mysql pcscf < $f-create.sql; done
for f in standard presence ims_usrloc_scscf ims_dialog ims_charging; do mysql scscf < $f-create.sql; done
for f in standard ims_icscf; do mysql icscf < $f-create.sql; done

mysql icscf -e "INSERT INTO nds_trusted_domains VALUES (1, 'ims.mnc001.mcc001.3gppnetwork.org'); INSERT INTO s_cscf VALUES (1, 'S-CSCF du TP', 'sip:scscf.ims.mnc001.mcc001.3gppnetwork.org:6060'); INSERT INTO s_cscf_capabilities VALUES (1, 1, 0), (2, 1, 1);"

mysql -e "CREATE USER 'pcscf'@'localhost' IDENTIFIED BY 'heslo'; CREATE USER 'pcscf'@'127.0.0.1' IDENTIFIED BY 'heslo'; CREATE USER 'scscf'@'localhost' IDENTIFIED BY 'heslo'; CREATE USER 'scscf'@'127.0.0.1' IDENTIFIED BY 'heslo'; CREATE USER 'icscf'@'localhost' IDENTIFIED BY 'heslo'; GRANT DELETE, INSERT, SELECT, UPDATE ON pcscf.* TO 'pcscf'@'localhost', 'pcscf'@'127.0.0.1'; GRANT DELETE, INSERT, SELECT, UPDATE ON scscf.* TO 'scscf'@'localhost', 'scscf'@'127.0.0.1'; GRANT DELETE, INSERT, SELECT, UPDATE ON icscf.* TO 'icscf'@'localhost'; FLUSH PRIVILEGES;"
```

Le mot de passe `heslo` est celui des fichiers d'exemple de Kamailio : à changer hors d'un contexte de TP.

 4. HSS (PyHSS)

bash
systemctl enable --now redis-server
cd /opt && git clone https://github.com/nickvsnetworking/pyhss && cd pyhss
python3 -m venv .venv && source .venv/bin/activate
pip3 install -r requirements.txt

sed -i "7s|\[\"127.0.0.1\"\]|[\"<IP>\"]|" config.yaml
sed -i '13s|"hss01"|"hss.ims.mnc001.mcc001.3gppnetwork.org"|' config.yaml
sed -i '16s|"epc.mnc001.mcc001.3gppnetwork.org"|"ims.mnc001.mcc001.3gppnetwork.org"|' config.yaml
sed -i '102s|"127.0.0.1"|"0.0.0.0"|' config.yaml      # sans effet constaté : l'API reste sur 127.0.0.1

cd services && mkdir -p /var/log/pyhss
nohup python3 hssService.py > /var/log/pyhss/hss.log 2>&1 &
sleep 3
nohup python3 diameterService.py > /var/log/pyhss/diameter.log 2>&1 &
nohup python3 apiService.py > /var/log/pyhss/api.log 2>&1 &
ss -ltnp | grep -E '3868|8080'
```

Ces trois services ne redémarrent pas seuls : il faut relancer ce bloc après chaque redémarrage de la machine.

5. Configuration des trois CSCF

bash
SRC=/usr/local/src/kamailio/misc/examples/ims
for x in pcscf icscf scscf; do
  cp -r $SRC/$x /etc/kamailio_$x
  (cd /etc/kamailio_$x && for f in *.sample; do mv "$f" "${f%.sample}"; done)
done
grep -rl '11\.22\.33\.44' /etc/kamailio_* | xargs -r sed -i "s/11\.22\.33\.44/<IP>/g"
sed -i "s/10\.4\.128\.21/<IP>/" /etc/kamailio_pcscf/pcscf.cfg

# pas de cœur EPC ni de smartphone VoLTE : on désactive Rx et IPsec
sed -i -E 's/^#!define (WITH_RX|WITH_RX_REG|WITH_RX_CALL|WITH_IPSEC)$/##!define \1/' /etc/kamailio_pcscf/pcscf.cfg
# passerelles d'interconnexion d'un opérateur réel : injoignables
sed -i 's/^1 sip:/#1 sip:/' /etc/kamailio_scscf/dispatcher.list
# adaptation de laboratoire : le P-CSCF reste en UDP (voir « Adaptations »)
sed -i 's/^udp_mtu_try_proto = TCP/udp_mtu_try_proto = UDP/' /etc/kamailio_pcscf/kamailio.cfg

for x in icscf scscf pcscf; do kamailio -c -f /etc/kamailio_$x/kamailio.cfg 2>&1 | grep -E "config file ok|ERROR"; done


 6. RTPEngine et services systemd

bash
cat > /etc/rtpengine/rtpengine.conf << EOF
[rtpengine]
interface = <IP>
listen-ng = 127.0.0.1:2223
port-min = 30000
port-max = 40000
EOF
systemctl enable --now rtpengine-daemon

dossier d'exécution recréé à chaque démarrage (sinon l'I-CSCF redémarre en boucle)
echo "d /run/kamailio 0755 kamailio kamailio -" > /etc/tmpfiles.d/kamailio.conf
systemd-tmpfiles --create

cp config/autres/kamailio-ims@.service /etc/systemd/system/
systemctl daemon-reload
for x in icscf scscf pcscf; do systemctl enable --now kamailio-ims@$x; sleep 5; done

systemctl is-active kamailio-ims@icscf kamailio-ims@scscf kamailio-ims@pcscf
ss -tn | grep ':3868'        # deux sessions Diameter (I-CSCF et S-CSCF)
```

 7. Abonnés (API de PyHSS)

bash
A=http://127.0.0.1:8080
j() { curl -s -X PUT "$A/$1" -H 'Content-Type: application/json' -d "$2"; echo; }

j apn/ '{"apn":"internet","apn_ambr_dl":0,"apn_ambr_ul":0}'
j apn/ '{"apn":"ims","apn_ambr_dl":0,"apn_ambr_ul":0}'

•	Alice
j auc/ '{"imsi":"001010000010001","ki":"5BAD8598D1F631E3ED76F9333B8AA26F","opc":"BA5205DDC6FCA1DF6B83A1CC69859514","amf":"8000","sqn":1}'
j subscriber/ '{"imsi":"001010000010001","enabled":true,"auc_id":1,"default_apn":1,"apn_list":"1,2","msisdn":"10001","ue_ambr_dl":0,"ue_ambr_ul":0}'
j ims_subscriber/ '{"imsi":"001010000010001","msisdn":"10001","msisdn_list":"[10001]","ifc_path":"default_ifc.xml","scscf":"sip:scscf.ims.mnc001.mcc001.3gppnetwork.org:6060","scscf_realm":"ims.mnc001.mcc001.3gppnetwork.org","scscf_peer":"scscf.ims.mnc001.mcc001.3gppnetwork.org"}'

•	Bob
j auc/ '{"imsi":"001010000010002","ki":"465B5CE8B199B49FAA5F0A2EE238A6BC","opc":"E8ED289DEBA952E4283B54E88E6183CA","amf":"8000","sqn":1}'
j subscriber/ '{"imsi":"001010000010002","enabled":true,"auc_id":2,"default_apn":1,"apn_list":"1,2","msisdn":"10002","ue_ambr_dl":0,"ue_ambr_ul":0}'
j ims_subscriber/ '{"imsi":"001010000010002","msisdn":"10002","msisdn_list":"[10002]","ifc_path":"default_ifc.xml","scscf":"sip:scscf.ims.mnc001.mcc001.3gppnetwork.org:6060","scscf_realm":"ims.mnc001.mcc001.3gppnetwork.org","scscf_peer":"scscf.ims.mnc001.mcc001.3gppnetwork.org"}'
```

Les clés Ki et OPc sont des valeurs de test du sujet.

Adaptation nécessaire pour l'appel :** le profil `default_ifc.xml` de PyHSS renvoie les messages vers un serveur d'applications et un SMSC qui n'existent pas ici, ce qui fait échouer l'INVITE (erreur 478). On le remplace par un profil sans serveur d'applications :

bash
python3 - << 'EOF'
import re
s = open("/opt/pyhss/default_ifc.xml").read()
open("/opt/pyhss/ifc_sans_as.xml", "w").write(re.sub(r"<InitialFilterCriteria>.*?</InitialFilterCriteria>", "", s, flags=re.S))
EOF
for i in 1 2; do curl -s -X PATCH http://127.0.0.1:8080/ims_subscriber/$i -H 'Content-Type: application/json' -d '{"ifc_path":"ifc_sans_as.xml"}'; done
for x in scscf pcscf; do systemctl restart kamailio-ims@$x; sleep 5; done
```

Tests de validation

Enregistrement jusqu'au défi AKA (SIPp)

bash
IP=$(hostname -I | awk '{print $1}')
sipp -sf scripts/reg401.xml $IP:5060 -i $IP -p 5090 -m 1 -trace_msg
```

Résultat attendu : un `401 Unauthorized - Challenging the UE` avec `algorithm=AKAv1-MD5`. Dans la capture (`tshark -r captures/reg.pcap -d tcp.port==3868,diameter`), on voit UAR/UAA puis MAR/MAA.

Enregistrement complet et appel (clients Python)

Le SIPp d'Ubuntu ne sait pas répondre au défi AKA. Les clients Python calculent la réponse avec l'algorithme Milenage à partir du Ki et de l'OPc.

bash
apt install -y python3-cryptography
python3 scripts/ue.py alice      # REGISTER, 401, REGISTER, 200 OK
python3 scripts/call.py          # Alice et Bob s'enregistrent, puis INVITE, 180, 200, ACK, BYE
```

Résultat attendu : `reponse : 401` puis `reponse : 200`, et à la fin de `call.py` : `APPEL COMPLET REUSSI`. Dans la capture, le Server-Assignment (cmd 301) apparaît juste avant les `200 OK (REGISTER)`.

Pour capturer le trafic :

bash
tshark -i any -w /root/capture.pcap -f "port 5060 or port 4060 or port 6060 or port 3868"
```

Adaptations de laboratoire

Adaptation	Raison
Rx et IPsec désactivés (P-CSCF)	Pas de cœur EPC ni de smartphone VoLTE
dispatcher.list du S-CSCF mis en commentaire	Passerelles d'un opérateur réel, injoignables
Profil iFC sans serveur d'applications	Les serveurs d'applications du profil par défaut n'existent pas (erreur 478)
udp_mtu_try_proto = UDP (P-CSCF)	Sinon le P-CSCF bascule en TCP au-delà de 1300 octets, et le client de test n'écoute qu'en UDP (erreur 477)
/etc/tmpfiles.d/kamailio.conf	Recrée /run/kamailio à chaque démarrage
Limites

•	Les clients sont des scripts de test, pas des terminaux IMS réels : ni IPsec ni QoS.
•	L'appel valide la **signalisation** seulement : aucun flux audio RTP n'est échangé, donc le relais média de RTPEngine n'est pas prouvé (seuls son démarrage, ses réponses au ping du P-CSCF et le passage du SDP le sont).
•	L'API de PyHSS écoute sur `127.0.0.1` malgré la valeur `0.0.0.0` du fichier de configuration.

Après un redémarrage de la machine

•	Vérifier l'adresse : `hostname -I`. Si elle a changé, la remplacer dans la zone DNS (avec un nouveau numéro de série), `resolved.conf.d/ims.conf`, `config.yaml` de PyHSS, `rtpengine.conf` et les fichiers `/etc/kamailio_`.
•	Relancer PyHSS (bloc de l'étape 4), puis les trois CSCF : `for x in icscf scscf pcscf; do systemctl restart kamailio-ims@$x; sleep 5; done`.

