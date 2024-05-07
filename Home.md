# MessHouse Sviatlana

## GRORE Development

https://github.com/SViarbitskaya/grore-django-app

https://github.com/chris2fr/grore-django-app

https://grore.resdigita.com/en/

Update from root: 

`./upgrore.sh`

To get the django project:

```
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

## I am woman hear me roar (rymes with Grore)

I Am Woman  
Song by Helen Reddy

https://www.youtube.com/watch?v=ZrVLL7soS1U


> I am woman, hear me roar
> In numbers too big to ignore
> And I know too much to go back an' pretend
> 'Cause I've heard it all before
> And I've been down there on the floor
> And no one's ever gonna keep me down again
> Yes, I am wise
> But it's wisdom born of pain
> Yes, I've paid the price
> But look how much I've gained
> If I have to, I can do anything
> I am strong (strong)
> I am invincible (invincible)
> I am woman
> You can bend but never break me
> 'Cause it only serves to make me
> More determined to achieve my final goal
> And I come back even stronger
> Not a novice any longer
> 'Cause you've deepened the conviction in my soul
> Yes, I am wise
> But it's wisdom born of pain
> Yes, I've paid the price
> But look how much I've gained
> If I have to, I can do anything
> I am strong (strong)
> I am invincible (invincible)
> I am woman
> I am woman, watch me grow
> See me standing toe to toe
> As I spread my lovin' arms across the land
> But I'm still a little embryo
> With such a long, long way to go
> Until I make my brother understand
> Oh yes, I am wise
> But it's wisdom born of pain
> Yes, I've paid the price
> But look how much I've gained
> If I have to, I can face anything
> I am strong (strong)
> I am invincible (invincible)
> I am woman
> I am woman
> I am invincible
> I am strong
> I am woman
> I am invincible
> I am strong
> I am woman
> I am woman
> 


## Mess House Nixos Django Deployment

```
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

```
postgres=# GRANT CONNECT ON DATABASE grore to groreuser;
postgres=# GRANT ALL ON SCHEMA public TO groreuser;
postgres=# ALTER ROLE groreuser SET client_encoding TO 'utf8';
postgres=# ALTER ROLE groreuser SET default_transaction_isolation TO 'read committed';
postgres=# ALTER ROLE groreuser SET timezone TO 'UTC';
postgres=# GRANT ALL PRIVILEGES ON DATABASE grore TO groreuser;
postgres=# ALTER USER grore WITH PASSWORD 'asfhsofdzz';


```









