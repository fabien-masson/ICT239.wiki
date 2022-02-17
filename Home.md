# Documentation

Installation de sudo et création d'un utilisateur avec les droits sudo sans mot de passe

su
apt-get install sudo
adduser admin
usermod -aG sudo admin
su - admin
sudo visudo
"ajouter la ligne << admin ALL=(ALL) NOPASSWD:ALL >> et enregistrer"

Sources : 
https://www.digitalocean.com/community/tutorials/how-to-create-a-new-sudo-enabled-user-on-ubuntu-18-04-quickstart-fr
https://www.moyens.net/linux/comment-utiliser-sudo-sans-mot-de-passe-sous-linux/

## Schéma réseau

![schema](img/schema.png "image")