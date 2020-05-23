The [`locals()`](https://docs.python.org/3/library/functions.html#locals) function it's a builtin function that returns a dictionary containing all the symbols available at the current scope. It is sometimes used to save lines of code when using the `[render](https://docs.djangoproject.com/fr/2.2/topics/http/shortcuts/#render)` function.

Even though it could save you from writing a few lines of code, it's considered a dangerous practice, since it could potentially expose variables that you don't want to expose. Explicitly defining each of the values in the context it's not only less dangerous, but also much better in terms of readability.

## Don't

```python
from django.shortcuts import render

def index(request):
    posts = Post.objects.all()
    return render(request, 'blog/index.html', locals())
```

## Do

```python
from django.shortcuts import render

def index(request):
    posts = Post.objects.all()
    context = {'posts': posts}
    return render(request, 'blog/index.html', context)
```

