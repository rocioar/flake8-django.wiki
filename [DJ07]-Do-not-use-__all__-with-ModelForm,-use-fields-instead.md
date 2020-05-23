When using a `ModelForm` it is possible to specify the fields that you want to exclude from the form by using the `exclude` attribute within the form's inner `Meta`.

Even though it is practical to use the `exclude` attribute, it is not recommended due to security concerns. Mostly because, any new field that is added to the model will be automatically exposed for modification.

Use the `fields` attribute instead to specify the exact fields that you want to expose.

## Don't

```python
class PostForm(ModelForm):
    class Meta:
        model = Post
        exclude = ['author']
```

## Do

```python
from django.forms import ModelForm

class PostForm(ModelForm):
    class Meta:
        model = Post
        fields = ['title', 'content', '']
```

## Reference

https://docs.djangoproject.com/en/3.0/topics/forms/modelforms/#selecting-the-fields-to-use