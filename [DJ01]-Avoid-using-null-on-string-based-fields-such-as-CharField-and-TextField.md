It is considered a bad practice to allow `NULL` values in a string-based field. By allowing null values on a string-based field there would be two values that would indicate nothingness: `NULL` or an empty string. To avoid this issue, the Django convention is to use an empty string.

String-based fields include:

* CharField
* TextField
* EmailField
* URLField
* SlugField

## Don't

```python
from django.db import models


class Post(models.Model):
    title = models.CharField(max_length=150, null=True, blank=True)
```

## Do

```python
from django.db import models


class Post(models.Model):
    title = models.CharField(max_length=150, blank=True)
```

## References

https://docs.djangoproject.com/en/3.0/ref/models/fields/#django.db.models.Field.null