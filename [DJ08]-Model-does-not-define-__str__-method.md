## Don't

```python
class Post:
    title = models.CharField()
```

## Do

```python
class Post:
    title = models.CharField()

    def __str__(self):
        return f'{self.title}'
```

## References

https://docs.djangoproject.com/en/3.0/ref/models/instances/#django.db.models.Model.__str__