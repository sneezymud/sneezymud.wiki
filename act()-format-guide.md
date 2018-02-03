### types

There are weird corner cases when `actor == victim` for these flags & the format codes, from someone's attempt to wear the pants of fanciness.

    TO_CHAR     - only viewer is actor
    TO_VICT     - only viewer is victim
    TO_ROOM     - viewers are everyone but actor
    TO_NOTVICT  - viewers are everyone but actor or victim

### args

`actor` is required, but `obj` or `vict` may be `nullptr`. The code is happy to accept a `TObj` as actor, e.g. a weapon emitting flavor text. This lets us use a single `act(..., TO_ROOM)` as it doesn't matter if an object fails to receive its own flavor.

        sstring   str     - the string to print, required
          bool    hide    - whether to require that the viewer can see the actor
        TThing    actor   - entity initiating the action (nullable)
          TThing  obj     - object the action is related to (nullable)
        TThing    vict    - entity receiving the action (nullable)
    actToParmT    type    - who will view the action
        char *    color   - color code for the whole action
        int       tslevel - only display to viewers of this level or above

### format codes

    n   actor's full name if visible else "someone" if TBeing else "something"

    P
    N   victim's full name if visible else "someone" if TBeing else "something"
        TO_CHAR and actor == victim:
            "$N" -> "you" if at start of format string, else "yourself"
            "$N's" -> "your"
            "$N is" -> "you are"
        TO_NOTVICT and actor == victim
            "$N's " -> "(him/her/it)self"
            "$N" -> "his/hers/its"

    g   Name of ground in actor's room
    G   Name of ground in victim's room

    d   Name of actor's deity, first person if receiver is actor, else second/third person
    D   Name of victim's deity, first person if receiver is victim, else second/third person

    q   "are" if obj is plural else "is"

    Q   "s" if obj is plural else ""

    r   "are" if actor is plural else "is"

    R   "s" if actor is plural else ""

    m   actor's "him/her/it" if visible else "someone"

    M   "yourself" if TO_CHAR and actor == victim else
        victim's "him/her/it" if visible else "someone"

    s   actor's "his/hers/its" if visible else "their"

    S   victim's "his/her/its" if visible else "their"

    e   actor's "he/she/it" if visible else "it"

    E   victim's "he/she/it" if visible else "it"

    o   object's first name if visible else "someone" if TBeing else "something"

    O   victim's first name if visible else "someone" if TBeing else "something"

    p   object's name if visible else "someone" if TBeing else "something"
        * capitalized if at the start of the string
        * colorized with COLOR_MOBS if TBeing else COLOR_OBJECTS

    a   object's "a/an"

    A   victim's "a/an"

    T   victim ptr as string via cast to const char*

    F   first name of (victim ptr as string via cast to const char*)
