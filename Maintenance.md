This page is for maintainers of CosmJS only.

## How to publish a new release

**Login**

1. Create Granular Access Token at https://www.npmjs.com/settings/~/tokens
2. Put it in `~/.yarnrc.yml` like this
   ```
   npmRegistries:
     "https://registry.npmjs.org":
       npmAuthToken: npm_34gh0334jg034j
   ```

**For every release**

3. Update `CHANGELOG.md` and ensure it is properly formatted (see [fc676968ee](https://github.com/cosmos/cosmjs/commit/fc676968ee295d764e213dac52cc46dd5bc6299c)). We will commit this in step 5.
4. `export NEW_COSMJS_VERSION="0.26.0-alpha.1"`
5. Run
   ```
   git clean -xdf ./packages && yarn install \
     && yarn format-text && yarn build \
     && yarn workspaces foreach --all exec 'yarn version --immediate "$NEW_COSMJS_VERSION"' \
     && git add CHANGELOG.md packages/ && git commit -m "Set version $NEW_COSMJS_VERSION" && git tag "v$NEW_COSMJS_VERSION"
   ```
6. Publish to npm using one of

   | Release type   | Command                  | npm tag              |
   | -------------- | ------------------------ | -------------------- |
   | Latest stable  | `yarn publish-latest`    | `latest`             |
   | Pre-release    | `yarn publish-next`      | `next`               |
   | Backport       | `yarn publish-backports` | `backports-unsorted` |

7. `git push && git push --tags`

## Yarn

### Upgrade yarn

1. `yarn set version latest`
2. Check: `yarn --version`
3. Ensure lockfile and pnp files are up-to-date: `yarn install`

## Remove npm tag

When no current pre-release exists, the `next` tag should be deleted:

```
$ ./node_modules/.bin/lerna exec --no-private -- npm dist-tag rm "\$LERNA_PACKAGE_NAME" next
```

**TODO: Update. Lerne is not used anymore. I can't easily find a replacement for $LERNA_PACKAGE_NAME but we can probably get it with jq from package.json**