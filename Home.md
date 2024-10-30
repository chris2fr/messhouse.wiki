# MessHouse Sviatlana

## Setup Continuous Integration

Created .github/worflows/up.yml

Needs secret GRORE_SSH_KEY

![image](https://github.com/user-attachments/assets/fca5e7cb-9175-416b-a23a-f7981fa68687)

![image](https://github.com/user-attachments/assets/4c9f0745-8c16-4bd0-8b47-99cbd0e4ff57)

ssh-keygen -t rsa

use grore_ssh instead of default name

cat grore_ssh # The private key and into the repository secret



![image](https://github.com/user-attachments/assets/22c8147e-1b98-4c8f-ac90-34be9c74ede2)

![image](https://github.com/user-attachments/assets/dae99a19-d93c-402e-b83d-d686b57d2158)

Put the grore_ssh.pub in the authorized_keys on grore-images.com

cat grore_ssh.pub

And on the distant machine

echo "ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABgQCzHBtSaEeQFuGGs2wclOHy0ac+4xKxkK5vn/HUbCUvk/SaRVUhsWKHarY+Knl8qhrFVxOkbrt6KeXN2Q2+ome7S3deLHucF/ut25ZwZ+jWdNn3V9coyuzpThvjapFGXRmc8ip4MxAs6m2aBWBvlyr0u1TWZudS938+AkTNjNFyDdZ7m0+mSNk5q9So5AVDx1TqoS8khxB48kiLV7WaaRzM/3durwNgNMmtMv24DnUPiZOQ7901BWTOqAEpefu7ZAJyIf7DdeYwIuwbrAe9pFdLiT4zswoDYcWtVCtmB+AthHnuwfQlliBCO+uUjanXsWBrKVHCL2crHU+uTQGYFnbbDwEyY3RZJhfRJkYpZp22mtetOMDsl1W51+3EPR4D/xJ+Q9x/3yWyXjQ7COrSxqShg2vYJtV8rQ1bGyOj7iCy3aSEdGBzYDeFNo5+iyJ0cE2WTSWwvKR6G3cuiGUMjp8rfkqheEtf1nQAfbFD68nSzWlav+7XUjaqk/5JjNr5I5c=" >> /home/django/.ssh/authorized_keys




## New Grore Installation Strategy

We use NIXPKGS and not NIXOS. To install Nixpkgs (multi-user daemon) :

https://nixos.org/download/#download-nix

for me this is 

`sh <(curl -L https://nixos.org/nix/install) --daemon`

Restart the terminal 

in the same folder as `nix.shell`, run 

`nix-shell`

then a typical python virtual environment

`python -m venv venv`

activate the venv

`source venv/bin/activate`

create and edit the .env configuration file:

`cp sample.env .env`  
puis modifier .env selon les belsoins

start the database from docker (if dev)  
`docker compose up -d`  
which is set to port 15432
or provision a working database if production

Copy the settings    
`cp grore/settings.py grore/settings_local.py`  
and modify parameters as required 


## GRORE Development

https://github.com/SViarbitskaya/grore-django-app

https://github.com/chris2fr/grore-django-app

https://grore.resdigita.com/en/

Update from root: 

`./upgrore.sh`

To get the django project:

```bash
systemctl stop django
su - django
source /home/django/venv/bin/activate
cd grore-django-app
git pull
python manage.py makemigrations
python manage.py migrate
exit 
systemctl start django
```

### settings.py

```python

ALLOWED_HOSTS = [
  'localhost',
  '127.0.0.1',
]


# Deactivate Debug Toolbar

#    'debug_toolbar.middleware.DebugToolbarMiddleware',
#                'django.template.context_processors.debug',

# Adjust static URL et Root

STATIC_URL = '/static/'
STATIC_ROOT =  os.path.join(BASE_DIR, 'static')
#STATICFILES_DIRS = [
#  '/home/django/grore-django-app/static',
#]


CSRF_TRUSTED_ORIGINS = ['https://grore.resdigita.com']
```

https://github.com/chris2fr/grore-django-app/commit/83ddd6737d037a631d305daa492963838bf89877

https://github.com/chris2fr/grore-django-app/commit/08a8b7fea451a293fd5240d8ae8272078a15a882

## MESSHOUSE

Accès développement:  
`ssh django@grore.resdigita.com`  
`ssh root@grore.resdigita.com`



Les utilisateurs sont root, django et grore. 

Django is installed as a system service `django` and can be checked by `systemctl status django`.

Repository for the configuration du serveur:  
https://github.com/chris2fr/messhouse

Informations on configuration in the wiki:  
https://github.com/chris2fr/messhouse/wiki

Spécifications su serveur:  
https://www.mann.fr/documents/5/doc-20240507-config-server-django-grore.pdf

Tabelau de bord pour le serveur (pour Chris):  
https://vpsadmin.vpsfree.cz/



## Mess House Nixos Django Deployment

```bash
[nix-shell:~/messhouse]# su - django

[django@nixos:~]$ python3 --version
Python 3.11.8

[django@nixos:~]$ python3 -m venv venv

6: venet0@if105: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default qlen 1000
    link/ether e2:af:3a:ed:7c:10 brd ff:ff:ff:ff:ff:ff link-netnsid 0
    inet 37.205.14.63/32 scope global venet0
       valid_lft forever preferred_lft forever
    inet6 2a03:3b40:fe:7d7::1/64 scope global
       valid_lft forever preferred_lft forever
    inet6 fe80::e0af:3aff:feed:7c10/64 scope link proto kernel_ll
       valid_lft forever preferred_lft forever



IP v4: 37.205.14.63

IP v6: 2a03:3b40:fe:7d7::1

ssh django@37.205.14.63

git clone https://www.github.com/SViarbitskya/grore-django-app

source ./venv/bin/activate

cd grore-django-app

pip install -r requirements.txt

git pull

git branch origin develop

[django@nixos:~]$ source venv/bin/activate
(venv)
[django@nixos:~]$ pip install gunicorn
Collecting gunicorn
  Downloading gunicorn-21.2.0-py3-none-any.whl.metadata (4.1 kB)
Collecting packaging (from gunicorn)
  Using cached packaging-24.0-py3-none-any.whl.metadata (3.2 kB)
Downloading gunicorn-21.2.0-py3-none-any.whl (80 kB)
   ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 80.2/80.2 kB 3.8 MB/s eta 0:00:00
Using cached packaging-24.0-py3-none-any.whl (53 kB)
Installing collected packages: packaging, gunicorn
Successfully installed gunicorn-21.2.0 packaging-24.0
(venv)


```


Postgres

```psql
GRANT CONNECT ON DATABASE grore to groreuser;
GRANT ALL ON SCHEMA public TO groreuser;
ALTER ROLE groreuser SET client_encoding TO 'utf8';
ALTER ROLE groreuser SET default_transaction_isolation TO 'read committed';
ALTER ROLE groreuser SET timezone TO 'UTC';
GRANT ALL PRIVILEGES ON DATABASE grore TO groreuser;
ALTER USER grore WITH PASSWORD 'CHANGE_ME';
```









