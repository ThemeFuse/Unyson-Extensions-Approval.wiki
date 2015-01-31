## How to add new extension version to approval

1. Update version in `manifest.php`

2. Create tag

    ```sh
    git tag -a v1.2.3 -m 1.2.3
    git push origin --tags
    ```

    [Make sure](http://static.md/979ac5023d0dbf4f3769396875668ae7.png) it's a simple tag **NOT release!**

3. [Create issue](https://github.com/ThemeFuse/Unyson-Extensions-Approval/issues/new) with:

    * Title
    
        ```
        {Extension Name} v1.x.x | Release date DD.MM.2015
        ```
    
    * Content
    
        ```
        ## Chagelog
        
        * Change #1
        * Change #2
        * ...
        
        ## Test
        
        [Download](https://github.com/ThemeFuse/Unyson-{ExtensionName}-Extension/releases/tag/v1.x.x) 
        and extract in `framework/extensions/{extension-name}/`
        ```
