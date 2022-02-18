# Documentation

## Installation de debian

### VMware settings

Number of processors → 1.  
  Memory → 512 MB.  
  Network Connection → NAT.  
  Disk Size → Maximum disk size (SCSI) → 20.0 G.  
  
  Une fois la machine créé,   
	Enlever → USB Controller.  
    Enlever → Sound Card.  
    Enlever → Printer.  
    New CD/DVD (IDE) → Use ISO image DEBIAN → Connecter CD/DVD.  
	
### Configuration Globale

Après avoir booté sur l'iso,  
Choisir Install pour faire l'installation sans interface graphique.  
Choisir europe pour le continent.  
Choisir switzerland pour le pays.  
Choisir Swiss French pour le clavier.  
Choisir le nom de la machine.  
Laisser domain vide.  

### Configuration des utilisateurs

Choisir un mot de passe pour root.  
Choisir un nom pour l'utilisateur sans privilèges.  
Choisir le nom complet.  
Choisir le mot de passe.  

### Configuration du disque

Selectioner Manuel pour la partition des disques.  
Selectionner le disque sda.  
Selectionner yes pour la securité.  

#### Création de la partitions SWAP

Traditionnellement, on crée une partition avec un système de 
fichiers de type Swap de taille double ou triple de la taille de la 
mémoire vive quand celle-ci est inférieure à 256 Mo ou égale à la taille 
de la mémoire vive quand celle-ci est supérieure ou égale à 256 Mo.  

Sélectionnez Free space et appuyez sur Entrée pour continuer.  
Sélectionnez Create a new partition et appuyez sur Entrée pour continuer.  
Entrez la valeur 512M et appuyez sur Entrée pour continuer.  
Sélectionnez Primary et appuyez sur Entrée pour continuer.  
Sélectionnez Beginning et appuyez sur Entrée pour continuer.  
Sélectionnez Use as et appuyez sur Entrée pour continuer.  
Sélectionnez swap area et appuyez sur Entrée pour continuer.  
Sélectionnez done setting up the partition et appuyez sur Entrée pour continuer.  

#### Création de la partition / (racine)

La partition racine / est la partition qui contiendra le système et tous ses 
composants (programmes, paramètres systèmes, etc.)  

Sélectionnez free space et appuyez sur Entrée pour continuer.  
Sélectionnez Create a new partition et appuyez sur Entrée pour continuer.  
Entrez la valeur 10 GB et appuyez sur Entrée pour continuer.  
Sélectionnez Primary et appuyez sur Entrée pour continuer.  
Sélectionnez Beginning et appuyez sur Entrée pour continuer.  
Sélectionnez Use as et appuyez sur Entrée pour  
Sélectionnez ext4 journaling file system et appuyez sur Entrée pour continuer.  
Contrôlez que la valeur mount point soit égale à /  
Sélectionnez Bootable flag et appuyez sur Entrée. La valeur va passer à présent.  
Sélectionnez done setting up the partition et appuyez sur Entrée pour continuer.  

#### Création de la partition /home

La partition /home est la partition qui va contenir les données des utilisateurs.  

Sélectionnez free space et appuyez sur Entrée pour continuer.  
Sélectionnez Create a new partition et appuyez sur Entrée pour continuer.  
Laissez la valeur proposée et appuyez sur Entrée pour continuer.  
Sélectionnez Primary et appuyez sur Entrée pour continuer.  
Sélectionnez use as et appuyez sur Entrée pour continuer.  
Sélectionnez ext4 journaling file system et appuyez sur Entrée pour continuer.  
Contrôlez que la valeur mount point soit égale à /home  
Sélectionnez done setting up the partition et appuyez sur Entrée pour continuer.  

Selectionner finish partitionning and write change to disk  
Selectionner yes pour valider les changements du disque  

### Parametrage installation

Scan extra installation media ? --> NO  
selectionner go back  
continue without a network mirror ? --> YES  
participate in the package usage surevey ? --> NO  
deselectionner tous les paquets et continuer  
Install the GRUB boot loader ? Sélectionnez YES et sectionner /dev/sda
Selectionner continue pour rebooter la machine  

## Verification des sources

nano /etc/apt/sources.list  
	deb http://debian.ethz.ch/debian stable main contrib non-free  
apt-get upgrade  
apt-get update  

## Installation de sudo et création d'un utilisateur avec les droits sudo sans mot de passe

apt-get install sudo  
adduser ApacheAdmin  
usermod -aG sudo admin  
sudo visudo  
"ajouter la ligne << admin ALL=(ALL) NOPASSWD:ALL >> et enregistrer"  


## Installation d'un serveur SSH avec authorisation via certificats

se connecter avec apacheadmin
apt-get install openssh-server  
ssh-keygen -t rsa -b 4096  
ssh-copy-id apacheadmin@192.168.126.130  
copier le clé id_rsa de la machine linux sur le poste qui doit se connecter  

### Desactivation du SSH par mot de passe

nano /etc/ssh/sshd_config  

PasswordAuthentication --> no  
ChallengeResponseAuthentication --> no  
UsePAM --> no  

Le service doit être redemarre pour que les changements s'appliquent  

systemctl restart ssh  

## Schéma réseau

![schema](img/schema.png "image")  