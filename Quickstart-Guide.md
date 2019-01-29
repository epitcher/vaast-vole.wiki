# Quickstart Guide,

### Starting project

- `mkdir <Your_new_project_name>` ( Creates directory for your project )
- `cd <Your_new_project_name>` ( Navigate to directory vaast-vole should be installed into. )
- `git clone github.com/epitcher/vaast-vole.git .` ( Download vaast-vole into working directory )


### Creating a page

Here we assume you are still within project's top level directory.
- `touch ./site/Product.php` ( Create new file "Product.php" within /site directory )
- `nano ./site/Product.php` ( Open new file "Product.php" in nano text editor ) 
```
<?php

namespace app\site;

use vole\Controller;

class Product extends Controller
{
    public function actionIndex( $productId=NULL )
    {
        return "This is product : " . $productId;
    }
}
```
( This content should be pasted into nano text editor )
- `Ctrl - o` ( Write the content pasted into nano )
- `Ctrl - x` ( Exit nano )
- `nano ./config/config.php`
```
# Add this line under "routes"
...
    "/product/{{productId}}" => "product/index"
...
```
( This content should be added in nano editor under "routes" associative array )
( Adds a new route, which expects a variable to be passed with it, to application configuration )

**vaast-vole will now correctly serve a "product" page if placed in a correctly configured apache2 directory**
*URL <server_location>/product/123*

### Server configuration ( May or may not be required )

**TODO** ( Difficult to write due to differing server locations per install )**
