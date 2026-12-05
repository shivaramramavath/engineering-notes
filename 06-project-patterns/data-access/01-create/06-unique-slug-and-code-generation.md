# Unique Slug and Short-Code Generation

> **Intent:** Generate collision-free short codes or URL slugs (`my-post-a3f9`) without pre-checking `SELECT EXISTS`.

## Pattern
```pseudo
FUNCTION createWithUniqueSlug(repo, id, baseTitle)
    FOR attempt FROM 1 TO 5
        suffix = IF attempt == 1 THEN "" ELSE "-" + RANDOM_HEX(4)
        slug = SLUGIFY(baseTitle) + suffix
        row = CALL repo.insertIfSlugFree(id, slug)   // INSERT ... ON CONFLICT (slug) DO NOTHING RETURNING *
        IF row IS NOT NULL -> RETURN row
    END FOR
    THROW Error("Could not allocate unique slug after 5 attempts")
END FUNCTION
```
- **1 round trip** in 99%+ of calls; bounded retry on rare collision; `UNIQUE (slug)` index guarantees zero duplicates.
