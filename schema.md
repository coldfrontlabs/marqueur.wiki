# Pages

Pages store the contents of each note.

Pages are Markdown files stored in the `/pages` directory. The filenames *must* only contain lowercase letters, numbers, underscore, or dashes, *must* end in `.md`, and *must* be unique.  The page filename *should* be a UUID with `.md` appened.

# Index

The index stores the hierarchy of the pages.

The index is stored in a file named `/index.json`.

It stores an object indexing the pages.

```
[
  {
       "title": "My first page",
       "page": "/pages/uuid1.md",
       "children": [
         {
            "title": "My sub page",
            "page": "/pages/uuid3.md",
            "children": [], 
         },
       ], 
  },
  {
       "title": "My second page",
       "page": "/pages/uuid2.md",
       "children": [], 
  },
]
```

# Extending the backend

```
/pages/uuid1.md
/pages/uuid2.md
/pages/uuid3.md
/index.json
/media.json
/tags.json
/authors.json
/resources/images/uuid4.jpg
/resources/video/uuid5.avi
```