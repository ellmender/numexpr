# Maintaining this fork

This is the ellmender's unofficial fork of [pydata/numexpr](https://github.com/pydata/numexpr). Favor small fixes and upstream changes that preserve NumExpr's existing API and supported environments.

The distribution name is `ellmender-numexpr`. Keep the Python import name `numexpr` and preserve the upstream license and attribution. Version 2.14.3 is available on [PyPI](https://pypi.org/project/ellmender-numexpr/2.14.3/) and [TestPyPI](https://test.pypi.org/project/ellmender-numexpr/2.14.3/). Both indexes received the same build from the `v2.14.3` tag.

## Security advisories

Create draft advisories through the [repository advisory API](https://docs.github.com/en/rest/security-advisories/repository-advisories#create-a-repository-security-advisory). The ellmender GitHub App and its repository-scoped job token both need the **Repository security advisories** write permission. The app owner must update the live app settings and approve the permission on the organization installation. The [app manifest](https://github.com/ellmender/ellmender/blob/master/deploy/terraform/github/github-app.json) and [job token permissions](https://github.com/ellmender/ellmender/blob/master/crates/core/src/github.rs) are maintained in the ellmender service repository.

The expression sanitization bypass affects the inherited `v2.14.2` source tag. The fork's `v2.14.3` tag includes fix `0577f26` and is the first production release under `ellmender-numexpr`. Use the fork source tags when recording affected versions for this advisory.
