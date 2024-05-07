Welcome to the messhouse wiki!
# MessHouse Sviatlana


## GRORE Development

https://grore.resdigita.com/en/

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

Configuration du serveur:  
https://github.com/chris2fr/messhouse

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






