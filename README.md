# MITNC-1.0 Project Template

A public GitHub template for projects that choose the MIT + NO CLAUDE License (MITNC-1.0).

## Start a new project

1. Select **Use this template** on GitHub and create your repository.
2. Review the `LICENSE` file. Its copyright line is set to `pionier2026`; update it for the actual copyright holder of the new work.
3. Keep the full license text with distributions and substantial copies. Review the notice, flow-down, exclusion, and disclaimer terms before using this license.

## Apply it to an existing project

Use the local `mitnc-init` command:

```sh
mitnc-init /path/to/project "Copyright Holder"
```

The command refuses to overwrite an existing `LICENSE`. After reviewing the current license and confirming the rights to relicense the work, use `mitnc-init --replace-existing /path/to/project "Copyright Holder"`.

## Important

MITNC-1.0 is a custom source-available license, not an OSI-approved open-source license. It withholds rights from Anthropic, PBC and the other Excluded Parties described in `LICENSE`. Apply it only to material whose copyright you control or are authorized to relicense; do not remove upstream or third-party license notices. Changing a repository's license does not necessarily revoke permissions already granted under an earlier license. This template is not legal advice.

The canonical license source is [the-shop/mitnc](https://github.com/the-shop/mitnc).