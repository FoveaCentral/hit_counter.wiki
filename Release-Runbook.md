## Releases

To release a new version of the gem:

1. Search and replace old version number with new.
2. Commit changes.
3. Open a PR and, if tests pass, merge.
4. Tag `master` with version from 1:
    ```sh
    git tag [version from 1]
    ```
5. Push tags:
    ```sh
    git push --tags
    ```

Or, if releasing without [Release Action](https://github.com/FoveaCentral/hit_counter/actions/workflows/release.yml):

4. Build gem using RubyGems credentials:
    ```bash
    gem build hit_counter.gemspec
    ```
5. Push gem (with version from 1):
    ```bash
    gem push hit_counter-[version from 1].gem
    ```

## Badges

* To update cached badges:
    ```bash
    curl -X PURGE [image URL]
    ```