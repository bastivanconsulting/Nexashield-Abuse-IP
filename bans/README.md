# Liste des bannissements définitifs NexaShield

Toutes les adresses **bannies définitivement** par NexaShield sur l'infrastructure de Bastivan Consulting jusqu'au 2026-11-26. **Liste historique** : elle n'est plus alimentée depuis cette date (les bannissements actuels sont temporaires), seules des purges y sont appliquées. Date de génération dans l'en-tête de [`permaban.txt`](permaban.txt).

- **7336** entrées : **7243** IP et **93** plages CIDR (règle d'alors : une /24 n'était bannie qu'après plus de 100 IP hostiles vues dans la plage).
- Contrairement à [`lists/`](../lists/), ces adresses n'ont pas toutes fait l'objet d'un signalement à leur hébergeur : elles avaient été bannies sur détection automatique répétée (récidive, persistance sur plusieurs jours, campagne confirmée).
- Adresses privées ou réservées, infrastructure Bastivan et listes d'exception retirées avant publication.

| Fichier | Contenu |
|---|---|
| [`permaban.txt`](permaban.txt) | liste commentée |
| [`plain/all.txt`](plain/all.txt) | une entrée par ligne, sans commentaire (flux URL de pare-feu) |
| [`plain/ipv4.txt`](plain/ipv4.txt) / [`plain/ipv6.txt`](plain/ipv6.txt) | par famille d'adresses |

Retrait d'une adresse : [modèle d'issue](https://github.com/bastivanconsulting/Nexashield-Abuse-IP/issues/new?template=retrait-ip.yml) ou contact@bastivan.com. Méthodologie : [`docs/METHODOLOGIE.md`](../docs/METHODOLOGIE.md).
