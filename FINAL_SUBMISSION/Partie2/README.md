# Partie 2 - Playbook Ansible

## Fichiers:
1. `create_users_complete.yml` - Playbook complet avec les 9 exigences + emails
2. `users_data.yml` - Données des utilisateurs au format YAML
3. `hosts` - Fichier d'inventaire (localhost)
4. `create_users.yml` - Version simplifiée

## Exigences implémentées:

### 1-9. Toutes les exigences du TP (identique à Partie 1):
- Création groupe students-inf-361
- Création utilisateurs avec toutes informations
- Vérification/installation shells
- Mots de passe hashés SHA-512
- Forcer changement mot de passe
- Ajout au groupe sudo + blocage 'su'
- Message de bienvenue (WELCOME.txt + .bashrc)
- Quota disque 15GB
- Limite mémoire 20% RAM

### Exigence supplémentaire Ansible:
- Envoi email personnalisé à chaque utilisateur
- Email inclut:
  * Adresse IP du serveur
  * Port SSH
  * Nom d'utilisateur
  * Mot de passe initial
  * Commande SSH de connexion
  * Commande transfert clé publique (Linux/Mac/Windows)

## Limitations actuelles:
1. Nécessite Ansible installé (pas présent sur ce serveur)
2. Configuration SMTP requise pour emails réels
3. Permissions sudo nécessaires pour exécution complète

## Pour tester:
```bash
# Installer Ansible
sudo apt update
sudo apt install ansible -y

# Tester le playbook
ansible-playbook -i hosts create_users_complete.yml --check
