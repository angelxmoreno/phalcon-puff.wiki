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

I think it is ridiculous ( and an unnecessary cost ) to have to make changes to Controllers  just to be able to make design alterations or changes. 98% of the time, my front-end team do not know PHP OOP, much less the PHP frameworks I usually work in. My keeping your presentation layer and your controllers completely decouple ( to the best of your ability ) you gain the ability to empower the front-end team with full autonomy of the presentation layer. Not to mention it makes it easier to employ front-end developers that are exceptional at their job ( rather than those that are just above "ok" but at least they know PHP ).