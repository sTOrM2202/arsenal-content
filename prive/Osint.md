---
title: Osint.md
description: Open Source Intelligence documentation
date: 2026-12-04
tags:
  - Passive reconnaissance
  - Active reconnaissance
  - Reconnaissance
  - Osint
  - Google Dorks
  - Tool
  - Internal tool
  - Project Discovery
draft: false
---
# Procédure Osint
## Phase 0: Tool interne utilisable
- [reconforge](https://gitlab.local.seculabs.ch/seculabs-pentesters/reconforge)
- ASMR - voir avec SAM pour les résultats

## Phase 1 - Enumération Passive
### 1. Identification de l'entreprise
- Filiale
- Nom commerciaux
- Prestataire / partenaire
- Historique (Fusion / acquisition)
- Implémentation géographique et site physique

### 2. Domaines et présence Web
- Domaine principal
- Domaine associés (Whois, reverse whois, filiales, marques)
- Typosquatting et domaine similaire
- Historique (Wayback machine)
- project discovery suite

### 3. Infra réseau
- Enregistrement DNS
- Historique demande de certificat
- Enum des sous domaines (wordlist)
- Plage IP et ASN
- Herbergeur, CDN et service cloud
- Services exposés

### 4. Surface d'attaque (voir pour utiliser ASMR)
- techno et version
- Scan de port et découverte d'app exposé (Portail VPN, webmail, SSO, extranet)
- Application métiers et API exposées
- Stockage cloud mal config (bucket, blobs)

### 5. Collaborateurs et leaks
- Checker pour leak de creds (dehashed / telewatcher / telegram / Breach Forums)
- Voir sur les sites de ransware genre Ransomlook

### 6. Code et document
- Google Dorks
- Github / gitlab / bitbucket exposé

## Phase 2 - Enumération Active
### 1. Validation de la surface
- Resolution et vérif des nom de domaine et sous domaine trouvées
- Identification des services Web (code http, title)
- Capture d'écran (Eyes Witness ou go wintness)

### 2. Scan de port et services (ASMR)
- scan nmap pour commun + complet et testssl pour les chiffrements supportés + validation certificat
- Analyse des en-tete de sécurité WEB
- Fingerprinting applicatif
- scrape des pages / directory de tout les sites trouvés

### 3. Scanner de vuln
- nuclei avec template chill

## Priorisation des résultats
- Priorisation des vecteurs d'attaque