Welcome to the autocreate_users wiki!

## Qu'est ce que autocreate_users ?
## autocreate_users est un script Python pour automatiser l'ajout d'utilisateurs dans l'Active Directory depuis un fichier .txt.
## Il est possible d'ajouter autant d'utilisateurs que nécessaire.
## Il est également possible de modifier le script pour utiliser les paramètres voulus. Ici, nous utiliserons le paramètre 'username' pour l'ouverture d'une session sur le domaine, le paramètre 'employee_id' pour la fonction de l'utilisateur dans l'entreprise, le paramètre 'display_name' pour le nom complet de l'utilisateur. le paramètre 'mustchpwd yes' est aussi activé pour autoriser l'utilisateur à changer son mot de passe à l'ouverture de la session. Un mot de passe par défaut est attribuer à la création du compte.

1. Importer les modules nécessaires au bon fonctionnement du script.
Le module ldap-python:
Ce module va initialiser une connexion avec l'active afin de pouvoir la modifier. Il est impératif de se connecter avec le compte Administrateur pour les modification de l'AD. 
https://www.python-ldap.org/en/python-ldap-3.3.0/installing.html

Le module datetime:
Ce module informera sur la date et l'heure auxquelles les utilisateurs ont été créés.

Le module os:
Le module os servira pour l'envoie de la commande 'dsadd user' avec ses paramètre vers le DOS(cmd). Il peut également pour se positionner dans le répertoire du projet.

2.Le 1er bloc pour initialiser la connexion à l'AD via ldap.
# Le script est lancé depuis le serveur disposant lui-même du service Active Directory. Vous pouvez tester votre connexion ldap depuis internet explorer en entrant l'adresse de votre serveur avec le protocole ldap, ici: ldap://127.0.0.1

conn = ldap.initialize('ldap://127.0.0.1')

# Nous utilisons le module python_ldap-3.3.1 donc la version 3.
conn.protocol_version = 3

# Pour pouvoir s'authentifier.
conn.set_option(ldap.OPT_REFERRALS, 0)

# Nous nous connectons avec le compte Administrateur et son mot de passe.
conn.simple_bind_s('Administrateur@ledomaine.com','password')

3.
