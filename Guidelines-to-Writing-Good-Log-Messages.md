# Guidelines

* Give context (don't be cryptic)
* Explain what is being done (use verbs)
* Be concise (short sentences)
* Check your spelling
* Assign levels:
  * Error: something bad _just_ happened
  * Warning: something bad _is about to_ happen
  * Info: whatever might interest the _user_
  * Trace/Debug: whatever might interest the _developer_ (e.g tracing the execution flow)

# Examples

Don't: `info "init V4L2 Camera -SUCCESS! camera fd = %d"`
 * Not clear (bad grammar)

Do: `info "v4l2 camera: successfully initialized with fd %d"`

***

Don't: `info "buffer register"`
 * No verb describing what is being done

Do: `info "registering buffer"`

***

Don't: `info "i=%d", i`
 * No context (what does `i` indicate?)

Do: `info "processing user #%d" i`

***

Don't: `error "adding %d to the list. size is now %d", x, list->size`
 * Wrong level

Do: `trace "adding %d to the list. size is now %d", x, list->size`

***
