# authentik integration icons

Icons for [authentik integrations](https://integrations.goauthentik.io/), served from `https://integration-icons.goauthentik.io/icons/<slug>/icon_<theme>`.

## Contributing

See the [integration guide contribution documentation](https://docs.goauthentik.io/developer-docs/docs/writing-integration-guides/#add-an-integration-icon) for full instructions, file naming, and image requirements.

In short:

1. Add your icon file(s) under `manual/<slug>/` (at minimum `icon_light.svg` or `icon_light.png`).
2. Open a pull request — CI validates your files and rebuilds the generated `icons/` assets automatically (on the pull request for in-repo branches, or via an automated follow-up pull request after merge for forks). Do not edit `icons/` directly.

## Attribution

Icons not stored in `manual/` are fetched from upstream collections:

- [Dashboard Icons](https://github.com/homarr-labs/dashboard-icons) (Apache-2.0)
- [Simple Icons](https://simpleicons.org) (CC0-1.0)
