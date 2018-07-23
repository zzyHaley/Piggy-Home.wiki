>If this is not rendered correctly, see https://gitlab.com/gitlab-org/gitlab-ce/blob/master/doc/user/markdown.md#multiple-underscores-in-words


It is not reasonable to italicize just _part_ of a word, especially when you're dealing with code and names that often appear with multiple underscores. Therefore, GFM ignores multiple underscores in words:

```
perform_complicated_task

do_this_and_do_that_and_another_thing
```

perform_complicated_task      
do_this_and_do_that_and_another_thing
