# Heat (orchestration module)

## Overview
The Orchestration module (heat) provides a template-based orchestration (HOT) for describing 
a cloud application, by running OpenStack API calls to generate running 
cloud applications. 
The software integrates other core components of OpenStack into a one-file 
template system. The templates allow you to create most OpenStack resource types,
such as instances, floating IPs, volumes, security groups, users and so on ...   
It also provides advanced functionality, such as instance high availability, 
instance auto-scaling (with ceilometer), and nested stacks.   
This enables OpenStack core projects to receive a larger user base.
The service enables deployers to integrate with the Orchestration module 
directly or through custom plug-ins.

The Orchestration module consists of the following components:

- <b>heat command-line client</b>  
A CLI that communicates with the heat-api to run AWS CloudFormation APIs. End developers can directly use the Orchestration REST API.

- <b>heat-api component</b>  
An OpenStack-native REST API that processes API requests by sending them to the heat-engine over Remote Procedure Call (RPC).

- <b>heat-api-cfn component</b>  
An AWS Query API that is compatible with AWS CloudFormation. It processes API requests by sending them to the heat-engine over RPC.

- <b>heat-engine</b>  
Orchestrates the launching of templates and provides events back to the API consumer.


## Installation process

Heat database creation

<pre><code>
$ mysql -uroot -p
MariaDB [(none)]> CREATE DATABASE heat;
MariaDB [(none)]> GRANT ALL PRIVILEGES ON heat.* TO 'heat'@'localhost' IDENTIFIED BY 'HEAT_PASSWORD';
MariaDB [(none)]> GRANT ALL PRIVILEGES ON heat.* TO 'heat'@'%' IDENTIFIED BY 'HEAT_PASSWORD';
MariaDB [(none)]> FLUSH PRIVILEGES;
</code></pre>

Credentials creation logged as admin to keystone :

<pre><code>
$ keystone user-create --name heat --pass 'HEAT_PASSWORD'
+----------+----------------------------------+
| Property |              Value               |
+----------+----------------------------------+
|  email   |                                  |
| enabled  |               True               |
|    id    | 3ca71a3fd7f24909ac935373a688ad68 |
|   name   |             heat          	      |
| username |             heat                 |
+----------+----------------------------------+
</code></pre>

Add the admin role to heat user :

<pre><code>
$ keystone user-role-add --user heat --tenant service --role admin
</code></pre>

"heat_stack_owner" role creation :

<pre><code>
$ keystone role-create --name heat_stack_owner
+----------+----------------------------------+
| Property |              Value               |
+----------+----------------------------------+
|    id    | 8e0547724dd6401290a3bc4341d718af |
|   name   |         heat_stack_owner         |
+----------+----------------------------------+
</code></pre>


"heat_stack_user" role creation :

<pre><code>
$ keystone role-create --name heat_stack_user
+----------+----------------------------------+
| Property |              Value               |
+----------+----------------------------------+
|    id    | 5a10b0a9c45a461c89d2f32ba9223370 |
|   name   |         heat_stack_user          |
+----------+----------------------------------+
</code></pre>


Add the heat_stack_owner role to the demo tenant and user:
<code><pre>
$ keystone user-role-add --user demo --tenant demo --role heat_stack_owner
</code></pre>

Create the heat service entity on keystone :
<code><pre>
$ keystone service-create --name heat --type orchestration --description "Orchestration"
+-------------+----------------------------------+
|   Property  |              Value               |
+-------------+----------------------------------+
| description |          Orchestration           |
|   enabled   |               True               |
|      id     | e3814a1411124c8bad179dab5665e2ad |
|     name    |               heat               |
|     type    |          orchestration           |
+-------------+----------------------------------+
</code></pre>

The Orchestration service automatically assigns the heat_stack_user role to 
users that it creates during stack deployment. 
By default, this role restricts API operations. 
To avoid conflicts, do not add this role to users with the heat_stack_owner role.

Creation of heat and heat-cfn service entities:

<code><pre>
$ keystone service-create --name heat --type orchestration --description "Orchestration"
+-------------+----------------------------------+
|   Property  |              Value               |
+-------------+----------------------------------+
| description |          Orchestration           |
|   enabled   |               True               |
|      id     | cc2e04ecc31140edb1c20648bb1c54ea |
|     name    |               heat               |
|     type    |          orchestration           |
+-------------+----------------------------------+
$ keystone service-create --name heat-cfn --type cloudformation --description "Orchestration"
+-------------+----------------------------------+
|   Property  |              Value               |
+-------------+----------------------------------+
| description |          Orchestration           |
|   enabled   |               True               |
|      id     | 8e6d0037c26243f090442836a053bca9 |
|     name    |             heat-cfn             |
|     type    |          cloudformation          |
+-------------+----------------------------------+
</code></pre>

Creation of heat API endpoints :
<code><pre>
$ keystone endpoint-create \
  --service-id $(keystone service-list | awk '/ orchestration / {print $2}') \
  --publicurl http://$(hostname -f):8004/v1/%\(tenant_id\)s \
  --internalurl http://$(hostname -f):8004/v1/%\(tenant_id\)s \
  --adminurl http://$(hostname -f):8004/v1/%\(tenant_id\)s \
  --region regionOne
+-------------+----------------------------------------------------------+
|   Property  |                          Value                           |
+-------------+----------------------------------------------------------+
|   adminurl  | http://server95.infra.opensteak.fr:8004/v1/%(tenant_id)s |
|      id     |             bfe0fcda52824be88ebdaa043a1f4953             |
| internalurl | http://server95.infra.opensteak.fr:8004/v1/%(tenant_id)s |
|  publicurl  | http://server95.infra.opensteak.fr:8004/v1/%(tenant_id)s |
|    region   |                        regionOne                         |
|  service_id |             cc2e04ecc31140edb1c20648bb1c54ea             |
+-------------+----------------------------------------------------------+
$ keystone endpoint-create \
  --service-id $(keystone service-list | awk '/ cloudformation / {print $2}') \
  --publicurl http://$(hostname -f):8000/v1 \
  --internalurl http://$(hostname -f):8000/v1 \
  --adminurl http://$(hostname -f):8000/v1 \
  --region regionOne
+-------------+--------------------------------------------+
|   Property  |                   Value                    |
+-------------+--------------------------------------------+
|   adminurl  | http://server95.infra.opensteak.fr:8000/v1 |
|      id     |      4c5f005bd587458a866f25217829e279      |
| internalurl | http://server95.infra.opensteak.fr:8000/v1 |
|  publicurl  | http://server95.infra.opensteak.fr:8000/v1 |
|    region   |                 regionOne                  |
|  service_id |      8e6d0037c26243f090442836a053bca9      |
+-------------+--------------------------------------------+
</code></pre>

Installation and configuration of networking, and cli components

<code><pre>
$ sudo apt-get install heat-api heat-api-cfn heat-engine python-heatclient
</code></pre>


## Configuration

Your /etc/heat/heat.conf should look like this :
<code><pre>
[DEFAULT]
verbose = True
rpc_backend = rabbit
rabbit_host = localhost
rabbit_password = RABBIT_PASSWORD
heat_metadata_server_url = http://server95.infra.opensteak.fr:8000
heat_waitcondition_server_url = http://server95.infra.opensteak.fr:8000/v1/waitcondition
[keystone_authtoken]
auth_uri = http://server95.infra.opensteak.fr:5000/v2.0
identity_uri = http://server95.infra.opensteak.fr:35357
admin_tenant_name = service
admin_user = heat
admin_password = B1ng0!45
[ec2authtoken]
auth_uri = http://server95.infra.opensteak.fr:5000/v2.0
[database]
connection = mysql://heat:B1ng0!45@localhost/heat
</code></pre>

Populate database
<pre><code>
# su -s /bin/sh -c "heat-manage db_sync" heat
# service heat-api restart
# service heat-api-cfn restart
# service heat-engine restart
# rm -f /var/lib/heat/heat.sqlite #if you don't use SQLite
</code></pre>