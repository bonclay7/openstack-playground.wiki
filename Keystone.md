<img src="http://iriguchiukuleles.com/wp-content/uploads/2012/02/keystone_01.png" alt="keystone" />
<a href="http://docs.openstack.org/juno/install-guide/install/apt/content/keystone-concepts.html" target="_blank">http://docs.openstack.org/juno/install-guide/install/apt/content/keystone-concepts.html</a>

<p>Oui vous l'avez deviné ! il s'agit de l'installation et la configuration de <strong>keystone</strong>.
<strong>Keystone</strong>,  ou encore, <strong>OpenStack Identity Service</strong>, est le service qui est chargé de gérer tout ce qui est lié à l'identification sur OpenStack, et constitue ainsi le noeud central de l'environnement OpenStack.
Ses fonctions principales sont :
<ul>
   <li>Le suivi, la gestion de utilisateurs et de leurs permissions</li>
   <li>La mise à disposition d'un catalogue de services disponibles avec les URL associées à leurs API</li>
</ul>
Lors de l'installation des services (modules) OpenStack, vous observerez que l'une des étapes préalables consiste à les enregistrer dans keystone.

<img src="http://allthingsopendotcom.files.wordpress.com/2014/07/keystone.png" alt="keystone details" />
</p>
<h2>Installation et configuration</h2>
Le processus d'installation des services OpenStack respecte globalement le meme schéma : 
Préparation de la base de données (creation des tables) -> 
<h5>Configuration de la base de données</h5>
<pre><code>
# mysql -uroot -p
MariaDB [(none)]> CREATE DATABASE keystone;
MariaDB [(none)]> GRANT ALL PRIVILEGES ON keystone.* TO 'keystone'@'localhost' IDENTIFIED BY 'KEYSTONE_PASS';
MariaDB [(none)]> GRANT ALL PRIVILEGES ON keystone.* TO 'keystone'@'%' \ IDENTIFIED BY 'KEYSTONE_PASS';
MariaDB [(none)]> FLUSH PRIVILEGES;
MariaDB [(none)]> exit;
</code></pre>

<h5>Installation</h5>
<pre><code>
# apt-get install keystone python-keystoneclient
</code></pre>

Il faut maintenant éditer le fichier de configuration de keystone. 
Mais avant cela il est nécéssaire de générer un token qui servira de token d'administration initial pour la phase d'installation de keystone. Une fois keystone en place, il assurera cette gestion de tokens.
<pre><code>
# openssl rand -hex 10
5d215d3bc0e5c320964d
</code></pre>

<h5>Fichier de configuration</h5>

La configuration doit contenir les éléments ci-dessous, en autre, la chaine de connection SQLAlchemy à la source de données (user, password, host) : 
<pre><code>
# /etc/keystone/keystone.conf
[DEFAULT]
admin_token=5d215d3bc0e5c320964d
verbose=True

[database]
connection=mysql://keystone:B1ng0!45@localhost/keystone

[revoke]
driver=keystone.contrib.revoke.backends.sql.Revoke

[token]
provider=keystone.token.providers.uuid.Provider
driver=keystone.token.persistence.backends.sql.Token
</code></pre>

<h5>Finalisation de la configuration</h5>
Il faut à présent mettre à jour la base de données de keystone, avec cette commande :
<pre><code>
# su -s /bin/sh -c "keystone-manage db_sync" keystone
</code></pre>

Ensuite, redémarrer le service, supprimer le fichier SQLite qui constitue la source de données par défaut, et enfin configurer un cron (tache programmée) pour supprimer les token expirés :
<pre><code>
# service keystone restart
# rm -f /var/lib/keystone/keystone.db
# (crontab -l -u keystone 2>&1 | grep -q token_flush) || echo '@hourly /usr/bin/keystone-manage token_flush > /var/log/keystone/keystone-tokenflush.log 2>&1'  >> /var/spool/cron/crontabs/keystone
</code></pre>

<strong>Keystone</strong> devrait être fonctionnel à présent

<h5>Utilisateurs, tenants et rôles</h5>

