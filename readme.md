Autoindexing prettyfier for NginX

We add footer.html to end of body tag. This file contains javascript code that renders the directory listing in a nice table and adds things such as crumbs to make the directory listing more easy to read.

Sort ordering for all columns

Document icons for certain file types

```
        location / {
                autoindex on;
                autoindex_format html;
                #add_before_body /autoindex/header.html;
                add_after_body /autoindex/footer.html;
                autoindex_exact_size on;
```
