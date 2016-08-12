I like my Controllers thin and ( to the best of my ability ) completely decoupled from the presentation and decoration of the view layer. In order to do this, I have gone as far as creating View Helpers that empower front-end teams to GTFO of my controllers. An example of this can be found in this App. 


When using Phalcon, why do this:
```php
public function indexAction()
{
    $this->assets
        ->addCss('//netdna.bootstrapcdn.com/twitter-bootstrap/2.3.1/css/bootstrap-combined.min.css', false)
        ->addCss('css/style.css', true);
}
```

when you can just as easily do this in your view:
```html
{% do assets
    .addCss('//netdna.bootstrapcdn.com/twitter-bootstrap/2.3.1/css/bootstrap-combined.min.css', false)
    .addCss('css/style.css', true)
%}
```