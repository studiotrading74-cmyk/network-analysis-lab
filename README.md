# Network Analysis Lab – Nmap & Wireshark

Laboratorio pratico di analisi di rete e traffico su ambiente locale Windows 11.
Strumenti utilizzati: Nmap 7.98 (Zenmap GUI) e Wireshark.

---

## Obiettivo

Documentare l'uso di strumenti fondamentali per la network reconnaissance 
e l'analisi del traffico, applicati su rete locale reale.

---

## 1. Scansione di rete con Nmap / Zenmap

### 1.1 Ping Scan – Discovery host attivi
**Comando:** `nmap -sn 192.168.1.0/24`
![Ping Scan](zenmap_ping_scan.jpg)

Scansione dell'intera subnet locale per identificare gli host attivi.
Risultato: 2 host trovati su 256 indirizzi in 8.49 secondi.
- `192.168.1.254` – Router/modem (MAC vendor: ZTE)
- `192.168.1.52` – Macchina locale (Windows 11)

**Nota:** i dispositivi mobile connessi in wireless non sono stati rilevati
a causa della funzione MAC address randomization presente nei sistemi 
Android/iOS moderni, che impedisce il rilevamento tramite ping scan.

### 1.2 Quick Scan
**Comando:** `nmap -T4 -F 192.168.1.52`

![Quick Scan](zenmap_quick_scan.jpg)

Scansione rapida delle porte più comuni. Porte aperte rilevate:
- `135/tcp` – msrpc
- `139/tcp` – netbios-ssn
- `445/tcp` – microsoft-ds (SMB)

### 1.3 Intense Scan
**Comando:** `nmap -T4 -A -v 192.168.1.52`

![Intense Scan 1](zenmap_intense_scan_1.jpg)
![Intense Scan 2](zenmap_intense_scan_2.jpg)

Scansione completa con OS detection, service version detection e 
NSE scripts. Risultati principali:
- OS rilevato: **Windows** (confermato da Service Info)
- SMB2 security mode: signing enabled and required
- TCP Sequence Prediction: Difficulty=261
- Le porte 135, 139 e 445 (SMB) risultano esposte sulla rete locale.

**Nota di sicurezza:** la porta 445 (SMB) è storicamente associata a 
vulnerabilità critiche come EternalBlue (MS17-010), sfruttata da 
WannaCry nel 2017. La sua esposizione in rete locale rappresenta 
una superficie di attacco da monitorare.

---

## 2. Analisi del traffico con Wireshark

### 2.1 Traffico HTTPS (TLS)
**Filtro:** `tcp.port==443`

![Wireshark HTTPS TLS](wireshark_https_tls.jpg)

Cattura di traffico HTTPS in uscita verso Amazon AWS (`174.129.244.210`)
e CDN esterni. Il protocollo utilizzato è TLSv1.2.

**Osservazione chiave:** il filtro `tcp contains "google"` non restituisce 
risultati perché il payload è cifrato da TLS. Il contenuto dei pacchetti 
HTTPS non è ispezionabile senza la chiave di sessione — questa è 
esattamente la funzione della crittografia end-to-end.

### 2.2 Traffico DNS
**Filtro:** `dns`

![Wireshark DNS](wireshark_dns.jpg)

Cattura delle query DNS generate dalla navigazione verso google.com.
Il DNS viaggia in chiaro sulla porta 53 — è possibile leggere 
direttamente i domini contattati:

- Query A: `signaler-pa.clients6.google.com`
- Response: IP `142.251.209.42` (Google)
- Query AAAA: risoluzione IPv6 dello stesso dominio

**Osservazione chiave:** a differenza del traffico HTTPS, il DNS è 
completamente leggibile. Questo dimostra perché esiste il protocollo 
DNS over HTTPS (DoH) — per cifrare anche la fase di risoluzione dei 
nomi e impedire l'intercettazione dei domini visitati.

---

## Ambiente di test
- OS: Windows 11
- Rete: LAN domestica (192.168.1.0/24)
- Nmap: 7.98
- Wireshark: versione corrente
- Target scansioni: macchina locale e router (dispositivi propri)

---

## Strumenti correlati
- [Zenmap](https://nmap.org/zenmap/) – GUI ufficiale per Nmap
- [Wireshark](https://www.wireshark.org/)
