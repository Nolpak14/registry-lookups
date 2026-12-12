# Privacy policy - registry lookups plugin

Applies to the `getregdata-registry-lookups` Claude plugin, published by getregdata (getregdata.com). Last updated 2026-12-12.

## What the plugin is

The plugin is a set of instruction files (skills) for Claude. It has no server, no MCP server, no hooks, no scripts and no analytics. The publisher runs nothing that the plugin talks to.

## What the publisher collects

Nothing. The plugin does not send any data to getregdata or to anyone acting for getregdata. getregdata does not receive your prompts, the names or identifiers you look up, or the answers.

## What is sent, and to whom

When you ask Claude a question that a skill covers, Claude contacts the public source named in that skill directly from your session: for example the Polish KRS API, the Czech ARES API, EU VIES, GLEIF or SEC EDGAR. The README lists every source. A request carries what is needed for the lookup, usually the company name or identifier.

Three skills send more because the source requires it:

- `sec-edgar-us` sends a User-Agent header with a contact name and e-mail address. The SEC requires this; Claude asks you which name and address to use.
- `vies-vat-validation` sends your own VAT number only if you ask for a consultation number as proof of the check.
- `gleif-lei-lookup` sends a generic User-Agent header.

Each source handles requests under its own privacy policy and terms of use. The publisher has no control over them.

## What is stored

The plugin stores nothing. Files that a skill downloads (for example a public sanctions list) are saved in your own session, where you can delete them.

## Personal data in results

Public registers can return personal data, such as the names of board members. Use it only for a lawful purpose, under the law that applies to you.

## Children

The plugin is not intended for people under 18.

## Contact

Questions about this policy: open an issue at https://github.com/Nolpak14/registry-lookups/issues.
