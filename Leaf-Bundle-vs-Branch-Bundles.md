# How to layout basic crag

Here are the two likely ways. The first means the url will only need to be `/horseshoe/`

The second means the horseshoe home page will be a leaf bundle and contain images and other resources.

The best way IS THE FIRST WAY. Images and other files for the first page would be stored at the same level as `_index.md`. That would be a branch bundle. Simples. See [the docs](https://gohugo.io/content-management/page-bundles/).

### Using multiple content files for each page

Here the main wall page is made up of two content files. These could be brought into the main file using `range`.


```yaml
/horseshoe/
  |
  |——— /home/
          |
          |——— _index.md #list page
          |
          |——— /access/
          |       |—— index.md
          |       |—— siteplan.png
          |
          |—— /main-wall/
          |       |—— index.md
          |       |—— main-wall-left_s1.md
          |       |—— main-wall-right_s2.md
          |       |—— main-wall-left-topo.jpg
          |
          |____ image.jpg # can be accessed by the list/start page (branch bundle)
          |____ image2.jpg
```
Alternatively:

```yaml
/Horseshoe/
    |
    |—— _index.md #homepage
    |
    |—— /access/
    |       |——index.md
    |
    |—— /mainwall/
           |
           |—— index.md
  ```
  ⊢ /next page/index.md

or with no crag list page at all AND all leaf branches:

```yaml
/Horseshoe/
  |
  ⊢ /home/
        ⊢ index.md

  ⊢ /access/
        ⊢ index.md

  ⊢ /firstpage/
         ⊢ index.md

  ⊢ /nextpage/
         ⊢ index.md
```