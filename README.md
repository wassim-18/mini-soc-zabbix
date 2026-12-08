# Zabbix : voir quels équipements répondent

**Un laboratoire de supervision pour suivre depuis une seule console des hôtes Linux et un pare-feu.** Le tableau d’hôtes permet de repérer les équipements déclarés et d’identifier ceux dont les données remontent.

![Capture du laboratoire : vue des hôtes dans Zabbix](screens/dashboard.png)

*Capture de la console du laboratoire. Elle montre la vue des hôtes à un instant donné, pas un résultat de disponibilité à long terme.*

## Ce que j’ai mis en pratique

| Composant | Rôle dans le laboratoire |
|---|---|
| Serveur Zabbix | Centraliser les données et afficher l’état des hôtes |
| Agents Zabbix | Remonter les mesures des systèmes Linux |
| Pare-feu | Limiter les flux au périmètre du laboratoire |
| Déclencheurs | Faire remonter un changement d’état à examiner |

```mermaid
flowchart LR
    H["Hôtes du labo"] --> Z["Serveur Zabbix"]
    Z --> D["Console de supervision"]
    Z --> A["Déclencheurs et événements"]
```

## Vérifier une installation de test

1. Déployer le serveur et les agents en suivant la documentation adaptée à la version choisie. Les notes du dépôt correspondent à Debian 12 et à un montage Zabbix 6.4.
2. Adapter les noms d’hôtes, les adresses et les règles de pare-feu au réseau privé. Remplacer les identifiants d’exemple et stocker les secrets localement.
3. Associer un modèle à un hôte de test. Confirmer que des données récentes arrivent avant de conclure que l’agent est opérationnel.
4. Documenter un événement de test, son heure et le retour à l’état normal. Une capture du tableau ne suffit pas à valider les notifications externes.

[Capture plein format](screens/dashboard.png) · [Notes d’installation du laboratoire](install/INSTALL.md)

**Périmètre :** revue du dépôt et de la capture. Aucun redéploiement ni nouvel essai de notification effectué.
