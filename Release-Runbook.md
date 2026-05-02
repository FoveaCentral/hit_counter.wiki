## Releases

To release a new version of the gem:

1. Search and replace old version number with new.
2. Commit changes.
3. Open a PR and merge.
4. Tag 3 with version from 1.
5. Build gem using RubyGems credentials:
    ```bash
    gem build hit_counter.gemspec
    ```
6. Push gem (with version from 1):
    ```bash
    gem push hit_counter-1.0.0.gem
    ```

## Badges

* To update cached badges:
    ```bash
    curl -X PURGE [image URL]
    ```