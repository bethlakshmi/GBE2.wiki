To reset a user password from the django shell:

    In [8]: from django.contrib.auth.models import User
    In [9]: user = User.objects.get(username__exact='rjones')
    In [10]: user.set_password('mysecretpassword')
    In [11]: user.save()


Password is now 'mysecretpassword'. 
