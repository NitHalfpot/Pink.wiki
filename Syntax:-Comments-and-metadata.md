# Comments
Comments start with `# ` (note the space) and last until the end of the line.
```
# this is a comment
this isn't
```

There are currently no multi-line comments, and the space after `#` is required since otherwise it's considered metadata.

An `@` can technically be used instead of a `#` for commenting purposes, but it's frowned on for stylistic reasons (see metadata below, comments fit the `#` form better).


# Metadata
Metadata lines start with either a `#` or a `@` followed by something *other than* a space. They typically look like functions that happen to start with special characters.
```
#fixme(this function doesn't handle collection.capacity=0 correctly)
@contract(require length>0)
```

Which one to use depends on convention, inspired by social media.

The hashtag form is meant for broadcast metadata. It's kind of an FYI type of thing. There may be a lot of tools interested and listening, or maybe nobody is listening because nobody cares. Hashtag form should only be used if it's okay to be ignored.

The mention form is meant for targeted metadata. It's more like a "hey, take care of this!" thing. There *must* be *exactly* one tool listening for every piece of targeted metadata. Mention form should be used when it's important that something be taken care of.