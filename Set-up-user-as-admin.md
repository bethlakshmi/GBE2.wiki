Situation: you need to access the admin, but you don't have an admin account. You have a user, and you have access to the django shell. 

Do thusly:

    >>> from django.contrib.auth.models import User
    >>> User.objects.all()
    [<User: gbeahost>, <User: jpk>, <User: hunter>, <User: blaze>, <User: marcus>]
    >>> jpk = User.objects.all()[1]    # _[1] also works, since _ is the last object returned!
    >>> jpk.is_superuser=True
    >>> jpk.is_staff = True
    >>> jpk.save()

jpk is now a superuser with access to the admin. Note that is_superuser does not give admin access - admin access depends on is_staff. But it's good to be superuser, so do that.