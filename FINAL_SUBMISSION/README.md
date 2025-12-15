# TP INF 361 - Administration Systèmes et Réseaux
# Automatisation de la création d'utilisateurs sous Linux

## Structure
- Partie0/ : Réponses sécurité SSH
- Partie1/ : Script Bash
- Partie2/ : Playbook Ansible (à faire)
- Partie3/ : Terraform (à faire)

## Exécution Partie 1
cd Partie1/
./create_users.sh

## Permissions
Le compte user26 a des permissions sudo limitées:
- Peut: usermod, passwd, groupmod, pkill
- Ne peut pas: useradd, groupadd, setquota

Le script génère les commandes nécessaires.
Exécuter manuellement les commandes possibles.
