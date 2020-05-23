## Don't

```python
class Model:
    name = models.CharField(null=True, blank=True)
```

## Do

```python
class Model:
    name = models.CharField(blank=True)
```

