**namespace Famework\View**

This is an interface:

```php
interface Famework_View_Frame_Controller {

    public function renderTop();

    public function renderBottom();
}
```

| Parameter | Purpose                                     |
| --------- | ------------------------------------------- |
| **renderTop()** | This method will get called before the view script |
| **renderBottom()** | This will method will get called after the view script |

Implement this interface to add reappearing content to your website.

Call [```setFrameController()```](Famework_View#setframecontroller) in your Controller's or Action's init method.
