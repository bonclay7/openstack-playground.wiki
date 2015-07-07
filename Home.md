Welcome to the openstack-playground wiki!
This is mainly a description of installing OpenStack manually.

### Setting up the environment

Ce article sera donc divisé en plusieurs parties selon les différents modules à installer.
<h2>Architecture</h2>
Selon la <a title="documentation officielle" href="http://docs.openstack.org/juno/install-guide/install/apt/content/ch_preface.html">documentation officielle</a>, OpenStack s'installe de façon optimale sur plusieurs noeuds (2 ou 3 dans la doc), pour séparer <strong>network - compute - storage</strong>. Voici le graphe qui liste toutes les dépendances

<img alt="OpenStack modules architecture" src="http://docs.openstack.org/juno/install-guide/install/apt/content/figures/1/a/common/figures/openstack_havana_conceptual_arch.png" />

Pour mettre en place tous ces éléments, nous disposons, d'une seule machine, physique.
<h2>Configuration matérielle</h2>
<h4>Compute</h4>
Ubuntu Server 14.04.2 LTS (trusty)
6G RAM
TODO : cpu
<h4>Network</h4>
2 interfaces, 1 up with internet connectivity (192.168.1.84)
<h4>Storage</h4>
Disk /dev/sda: 73.3 GB, 73284976640 bytes
Disk /dev/sdb: 299.9 GB, 299881201664 bytes
<h2>Etapes de mise en place</h2>
<ul>
	<li><a href="#getting_started">Préparation de l'environnement</a></li>
	<li>OpenStack Identity Service : <strong><a href="http://54.200.72.126/wordpress/?p=63">keystone</a></strong></li>
	<li>OpenStack Image Service : <strong>glance</strong></li>
	<li>OpenStack Compute Service : <strong>nova</strong></li>
	<li>OpenStack Networking Service : <strong>neutron</strong></li>
	<li>OpenStack Dashboard : <strong>horizon</strong></li>
	<li>OpenStack Telemetry : <strong>Ceilometer</strong></li>
	<li>OpenStack Object Storage : <strong>swift</strong></li>
</ul>
Je rappelle toutefois que ce travail est ma synthèse et compréhension personnelle du gros travail de la communauté OpenStack dont la documentation officille est disponible <a href="http://docs.openstack.org/juno/install-guide/install/apt/content/ch_preface.html" title="ici" target="_blank">ici</a>
<img class="aligncenter" alt="let's play" src="http://www.desiglitters.com/wp-content/uploads/2012/08/Lets-play.gif" />

<h2><a id="getting_started">Préparation de l'environnement</a></h2>
<p>Il est nécéssaire d'avoir une connectivité internet (pour le téléchargement des paquets) et une interface réseau dédiée aux instances.</p>

<h5>Configuration du temps</h5>
Les différences de modules devant communiquer entre eux sur une base horaire exacte, il est nécéssaire de mettre en place un serveur NTP.
<pre><code>
# apt-get install vim ntp
</code></pre>
Nous n'avons pas besoin de configurer le serveur NTP, étant donné que tous les composants de OpenStack seront installés sur la même machine physique.
Vous aurez aussi besoin d'avoir votre editeur de texte préféré pour les fichiers de configurations, j'ai choisi <strong>vim !</strong> 

<h5>Configuration & mise à jour des dépôts</h5>
<pre><code>
# sudo apt-get install ubuntu-cloud-keyring
# sudo echo "deb http://ubuntu-cloud.archive.canonical.com/ubuntu" "trusty-updates/juno main" > /etc/apt/sources.list.d/cloudarchive-juno.list
# apt-get update && apt-get dist-upgrade
</code></pre>

<h5>Serveur de base de données</h5>
Les composants de OpenStack ont besoin de garder de façon persistante des informations (clés, sessions, utilisateurs, ...). Par défaut, ils sont configurés pour fonctionner avec SQLite. Mais nous allons utiliser un serveur MySQL, ou plus précisément <a href="https://mariadb.org/" title="MariaDB" target="_blank">MariaDB</a>, qui est un fork de MySQL.
Les services OpenStack utilisent <a href="http://www.sqlalchemy.org/" title="SQLAlchemy" target="_blank">SQLAlchemy</a> pour se connecter aux sources de données, ils supportent ainsi tous les serveurs de base de données de <a href="http://www.sqlalchemy.org/" title="SQLAlchemy" target="_blank">SQLAlchemy</a> (SQLite, MySQL, PostgreSQL, ...)
<pre><code>
# apt-get install mariadb-server python-mysqldb
</code></pre>
Il n'est pas nécéssaire de configurer le fichier /etc/mysql/my.cnf, mais cela aurait pu être nécéssaire si MySQL devait accepter des connexions de serveurs distants.
Un outil peut être indispensable si vous voulez "securiser" l'installation de MySQL
<pre><code>
# mysql_secure_installation
</code></pre>

<h5>Serveur de file d'attente de messages (broker de messages)</h5>
Les services OpenStack fonctionnent avec un système de mise en queue des opérations pour les coordonner et éviter par exemple qu'une opération de longue durée (temps CPU) ne gèle le fonctionnement de tout le système. 
Il existe plusieurs solutions de type broker de messages : 
<ul>
 <li><a href="http://www.rabbitmq.com/" title="RabbitMQ" target="_blank">RabbitMQ</a></li>
 <li><a href="http://qpid.apache.org/" title="Qpid" target="_blank">Qpid</a></li>
 <li><a href="http://zeromq.org/" title="ZeroMQ" target="_blank">ZeroMQ</a></li>
</ul>
Notre choix s'est porté sur <strong>RabbitMQ</strong>, qui est celle de la documentation officielle de OpenStack, mais aussi, la plus connue et la plus utilisée.

<pre><code>
# apt-get install rabbitmq-server
# rabbitmqctl change_password RABBIT_PASSWORD
</code></pre>

Pour vérifier l'installation : 
<pre><code>
# rabbitmqctl status | grep rabbit
</code></pre>

