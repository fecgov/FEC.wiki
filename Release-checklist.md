_Hint: copy this template into a [new issue](https://github.com/18F/FEC/issues/new?title=Release:%20Sprint%20%23&body=Copy%20the%20release%20checklist%20from%20https://github.com/18F/FEC/wiki/release-checklist) to track the current release._

## Documentation
- [ ] Write simplified release notes for FEC with instructions for review
- [ ] Update documentation in any relevant repo
- [ ] Generate changelog for API [instructions](https://github.com/18F/openFEC/blob/develop/README.md)

### Communciations
- [ ] Are there communications around this release from 18F or FEC?

## Reviews
- [ ] 18F QA review on staging
- [ ] FEC QA review on staging
- [ ] File accessibility review request [here](https://github.com/18F/Accessibility_Reviews/issues/new)
- [ ] Verify all issues and pull requests marked "before release" are resolved

## Deployment
- [ ] Update fec-style and publish to npm as necessary
- [ ] Run update scripts in standalone app if necessary
  - [ ] Allocate additional resources for the database to help with the processing before starting if need be.
- [ ] Make sure local copies of `master`, `develop`, and `release/[release name]` branches are up-to-date.
- [ ] Checkout the `release/[release name]` branch.
- [ ] Run `git flow release finish [release name]`
- [ ] Run `git push --follow-tags`
- [ ] Confirm that the new `web` app is up and running successfully.
- [ ] Delete the `web-a` and `web-b` apps.
- [ ] Test the site.

## After release
- [ ] Review changes on production
- [ ] Alert #fec-partners of the successful release