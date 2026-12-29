# static-s3-site

## Description

Ce projet a été réalisé dans le cadre de la préparation à la certification **Terraform Associate**. Il permet de déployer sur AWS l'infrastructure nécessaire à l'hébergement d'un site web statique.

Le site est stocké dans Amazon S3 et diffusé aux visiteurs via Amazon CloudFront, afin de bénéficier d'une distribution rapide et d'une connexion HTTPS.

## Architecture

```mermaid
flowchart LR
    U[Utilisateur] --> CF[Amazon CloudFront]
    CF --> S3[Amazon S3<br/>Site statique]

    T[Terraform] -. provisionne .-> S3
    T -. configure .-> CF
```
