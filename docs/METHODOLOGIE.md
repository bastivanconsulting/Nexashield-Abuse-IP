# Méthodologie de NexaShield Abuse IP

[English](METHODOLOGY.md) · [Retour au README](../README.md)

Cette page décrit ce que fait réellement le programme qui publie ce dépôt : d'où viennent les adresses, quelles preuves sont exigées, ce qui est exclu, combien de temps une adresse reste listée et comment la faire retirer. Elle ne revendique aucune certification.

## 1. D'où viennent les observations

Toutes les adresses viennent d'attaques **entrantes** contre des serveurs que nous exploitons nous-mêmes. Aucune adresse n'est recopiée d'une autre liste de réputation.

Les capteurs sont :

- des **agents EDR** sur nos serveurs, qui remontent les journaux système, d'authentification (SSH), des serveurs web et de messagerie ;
- une **sonde IDS réseau** qui analyse le trafic entrant ;
- un **pare-feu applicatif web (WAF)** devant nos sites ;
- nos **pare-feu**, qui bannissent automatiquement une adresse après une rafale d'attaques.

Ces capteurs alimentent un SIEM. Chaque alerte porte une adresse source, une règle de détection, un niveau de gravité (échelle de 0 à 15) et des groupes qui en décrivent la nature.

## 2. Nature d'une attaque

Le publieur classe chaque alerte dont la source est une adresse publique selon les groupes de la règle qui l'a produite, dans l'ordre de priorité du tableau (la première nature qui correspond l'emporte) :

| Nature | Code | Groupes de règle reconnus |
|---|---|---|
| Infrastructure botnet / C2 connue | `c2` | c2, threatfox |
| Réseau listé Spamhaus DROP | `spamhaus` | spamhaus |
| Balayage de ports | `scan` | recon, scan, portscan (ou « scan » dans la description) |
| Force brute SSH | `ssh` | sshd, pam |
| Force brute SMTP / IMAP | `mail` | postfix, dovecot, sendmail, exim, mail, messagerie web |
| Charge d'injection bloquée par le WAF | `waf` | modsecurity, waf, groupes de notre WAF |
| Exploitation (CVE, RCE, injection) | `exploit` | ids, suricata, exploit, sql_injection, xss, rce, web_scan |
| Requêtes HTTP abusives | `web` | web, accesslog, apache, nginx |

Une alerte sans nature reconnue n'est jamais comptée. Les alertes de connexion **réussie**, les alertes de réponse automatique et les alertes internes du SIEM sont ignorées.

## 3. Seuils de preuve (adresses publiées depuis le 2026-12-07)

Une adresse est publiée si l'une des deux conditions est remplie :

1. **Au moins une alerte de niveau 10 ou plus** venant de cette adresse, avec une nature reconnue. Exemple : au niveau 10, la force brute SSH est une corrélation de plusieurs échecs d'authentification en peu de temps, pas un échec isolé.
2. **Un bannissement automatique sur nos pare-feu**. Les bannissements sont déclenchés par des rafales : échecs SSH répétés, échecs d'authentification SMTP répétés, rafales de requêtes web en erreur ou d'attaques web (injection SQL, XSS), force brute ou balayage détectés par la sonde réseau. Pour une adresse bannie, toutes ses alertes de nature reconnue comptent, quel que soit leur niveau ; si elle n'en a aucune, la nature est déduite de la règle qui a déclenché le bannissement (force brute SSH, force brute SMTP, rafale web, balayage réseau) ; à défaut, l'adresse n'est pas publiée.

Le nombre d'**événements** d'une adresse est le nombre d'alertes de nature reconnue qu'elle a produites (tous niveaux confondus), ajouté à l'historique publié avant la reprise.

**Aucun signalement à l'hébergeur n'est envoyé depuis le 2026-12-07.** Le champ `reported` des nouvelles adresses vaut « not reported (detection evidence) », et leur fiche indique qu'elles sont publiées sur preuve de détection seulement.

### Adresses publiées avant le 2026-12-07

Elles viennent du système précédent, dont les seuils publiés à l'époque étaient : 1 contact C2, 2 exploitations, 5 requêtes web malveillantes ou 10 échecs SSH, avec signalement au contact abuse du réseau ; s'y ajoutaient les adresses bannies définitivement. Ce système n'est plus en service et ses seuils ne peuvent plus être revérifiés sur le code : nous les citons tels qu'ils étaient publiés. Une adresse signalée porte une date dans `reported` ; les autres portent « not reported (permanent ban) ».

## 4. Ce qui est exclu

Ces exclusions s'appliquent à **toutes** les listes publiées (`lists/`, `lists/recent/`, liste haute confiance, `bans/`), historique compris :

- **nos propres réseaux** (liste interne d'adresses et de plages, relue à chaque publication) ;
- **les adresses non publiques** : privées, CGNAT, boucle locale, lien local, réservées, documentation, multicast ;
- **les adresses retirées sur demande** : jamais republiées.

S'appliquent en plus aux adresses publiées depuis le 2026-12-07 :

- **les CDN** : systèmes autonomes AS13335 et AS209242 (Cloudflare), AS20940 et AS16625 (Akamai), AS54113 (Fastly), ou un opérateur dont le nom contient Cloudflare, Akamai ou Fastly ;
- **les scanners de recherche connus** : AS398324 et AS398705, AS10439, AS211298, AS6939, ou un opérateur dont le nom contient Censys, Shodan, Shadowserver, Rapid7, BinaryEdge, Stretchoid, Onyphe, LeakIX, Internet Measurement, Criminal IP, Palo Alto, Xpanse ou ReCyber.

## 5. Confiance et fraîcheur

Chaque adresse porte, dans `abuse-ip.json` et `abuse-ip.csv` :

- `derniere_activite` : date (UTC) de la dernière alerte observée ;
- `confiance` :
  - **haute** si les trois conditions sont réunies : dernière activité de 30 jours au plus ; preuves étalées sur au moins 3 jours (entre la première et la dernière alerte) ; et soit une preuve applicative (`exploit`, `ssh`, `web`, `waf` ou `mail`), soit au moins 100 événements. Un balayage de ports (`scan`), une correspondance avec une liste C2 (`c2`) ou un réseau Spamhaus ne suffisent pas seuls ;
  - **moyenne** dans tous les autres cas.

| Liste | Contenu | Usage conseillé |
|---|---|---|
| [`lists/blocklist-haute-confiance.txt`](../lists/blocklist-haute-confiance.txt) | confiance haute | blocage automatique |
| [`lists/recent/7j.txt`](../lists/recent/7j.txt) | dernière activité sur 7 jours | attaquants actifs |
| [`lists/recent/30j.txt`](../lists/recent/30j.txt), [`90j.txt`](../lists/recent/90j.txt) | dernière activité sur 30 ou 90 jours | blocage large |
| [`lists/plain/all.txt`](../lists/plain/all.txt) et formats dérivés | toutes les adresses | journalisation, SIEM, chasse |

Les sous-listes sont toujours incluses dans la liste complète, et la liste haute confiance dans la liste 30 jours. Le contrôle qualité du dépôt (`tools/ci/validate_lists.py`) le vérifie à chaque publication.

## 6. Durée de vie d'une adresse

- **Liste complète** : une adresse publiée y reste **sans limite de durée**, sauf retrait sur demande. C'est pour cela que nous recommandons les sous-listes pour le blocage.
- **Listes par récence et haute confiance** : une adresse en sort d'elle-même quand sa dernière activité dépasse la fenêtre (7, 30 ou 90 jours).
- **`bans/`** : liste historique des bannissements définitifs jusqu'au 2026-11-26, plus alimentée depuis ; seules des purges y sont appliquées.

## 7. Publication et vérification

- Le publieur s'exécute **toutes les heures**. Il ne publie que si les données ont changé, et seulement après le contrôle qualité (adresses valides et publiques, pas de doublon, cohérence entre tous les formats, empreintes justes). En cas d'échec, rien n'est publié.
- Chaque jour, une **release datée** `liste-AAAA-MM-JJ` fige l'état de la liste, avec les IP ajoutées et retirées depuis la release précédente et un fichier `SHA256SUMS` : [releases](https://github.com/bastivanconsulting/Nexashield-Abuse-IP/releases).
- [`lists/SHA256SUMS`](../lists/SHA256SUMS) donne l'empreinte de chaque fichier de `lists/` : `sha256sum -c --ignore-missing SHA256SUMS`.
- Pays et réseau : base DB-IP (CC BY 4.0) pour les adresses publiées avant le 2026-12-07, puis pays d'enregistrement et système autonome fournis par RIPEstat.

## 8. Demander un retrait

- Ouvrez une [demande de retrait](https://github.com/bastivanconsulting/Nexashield-Abuse-IP/issues/new?template=retrait-ip.yml) (publique), ou écrivez à [contact@bastivan.com](mailto:contact@bastivan.com) si vous préférez la discrétion.
- Chaque demande est examinée par une personne. Une adresse retirée disparaît de toutes les listes au passage suivant et n'est jamais republiée.
- Une faille dans un script : [politique de sécurité](../SECURITY.md), jamais en public.
