The following examples show how links inside wikis behave.

# Wiki - Direct page link 
A link which just includes the slug for a page will point to that page, at the base level of the wiki.
This snippet would link to a `documentation` page at the root of your wiki:

```
[Link to Documentation](documentation)
```

# Wiki - Direct file link 
Links with a file extension point to that file, _relative_ to the current _page_.
If this snippet was placed on a page at `<your_wiki>/documentation/related`, it would link to `<your_wiki>/documentation/file.md`:


```
[Link to File](file.md)
```

# Wiki - Hierarchical link 
A link can be constructed relative to the current wiki page using `./<page>`, `../<page>`, etc.

* If this snippet was placed on a page at `<your_wiki>/documentation/main`, it would link to `<your_wiki>/documentation/related`:


```
[Link to Related Page](./related)
```

* If this snippet was placed on a page at `<your_wiki>/documentation/related/content`, it would link to `<your_wiki>/documentation/main`:

```
[Link to Related Page](../main)
```

* If this snippet was placed on a page at `<your_wiki>/documentation/main`, it would link to `<your_wiki>/documentation/related.md`:

```
[Link to Related Page](./related.md)
```
* If this snippet was placed on a page at `<your_wiki>/documentation/related/content`, it would link to `<your_wiki>/documentation/main.md`:

```
[Link to Related Page](../main.md)
```
# Wiki - Root link 
A link starting with a `/` is relative to the wiki root.
* This snippet links to `<wiki_root>/documentation`:

```
[Link to Related Page](/documentation)
```

* This snippet links to `<wiki_root>/miscellaneous.md`:

```
[Link to Related Page](/miscellaneous.md)
```
