<img src="branding/tadiran_homebridge.png" width="500px">

# homebridge-tadiran-ac-extended

This repository is a maintained fork of [nitaybz/homebridge-tadiran-ac](https://github.com/nitaybz/homebridge-tadiran-ac). The original plugin remains the upstream source of truth; this fork exists to document and preserve the Tadiran-specific extensions that were added here.

[![Downloads](https://img.shields.io/npm/dt/homebridge-tadiran-ac.svg?color=critical)](https://www.npmjs.com/package/homebridge-tadiran-ac-extended)
[![Version](https://img.shields.io/npm/v/homebridge-tadiran-ac-extended)](https://www.npmjs.com/package/homebridge-tadiran-ac-extended)<br>

[Homebridge](https://github.com/homebridge/homebridge) plugin for Tadiran AC units controlled through the Tuya local protocol.

This is a focused hardware integration fork rather than a broad platform project. It is useful as a public repo because it shows careful maintenance of a real-world integration, explicit upstream attribution, and practical debugging documentation for a narrowly scoped plugin.

## 30-Second Overview

- This is a fork, not a rewrite.
- The plugin exposes Tadiran AC units in HomeKit through Homebridge.
- The current fork history focuses on Apollo, Sfera, and silent/turbo behavior tweaks.
- The repo stays intentionally small and hardware-specific.

## Fork Status

### Why this fork exists

The upstream plugin is still the canonical project. This fork is useful because it preserves Tadiran-specific work in one place and makes the supported configurations easier to understand from the README alone.

### What changed relative to upstream

- Tadiran Apollo support work was added in the fork history.
- Tadiran Sfera support is documented here as a supported configuration.
- Silent and turbo behavior on Apollo received follow-up tuning in recent commits.
- Configuration and setup notes were updated to be easier to follow.

### Should this stay pinned?

This fork should stay public and available, but it should only stay pinned if you want Homebridge or home automation to be one of the stronger signals on your profile. If the goal is to show breadth across several repos, this is better kept public than spotlighted.

## What This Fork Demonstrates

- Maintaining and documenting a fork without overstating authorship.
- Working with an existing Node.js plugin codebase and Homebridge conventions.
- Translating hardware-specific quirks into clearer installation and troubleshooting notes.
- Keeping a small utility repo usable with lightweight linting and issue templates.

## Supported Models

The README documents the configurations that are relevant to this fork:

- Tadiran Apollo
- Tadiran Sfera
- Tadiran Mini Central

Integration has been reported with the Tadiran app and the Tuya Smart app. Other Tuya-compatible apps may work, but that has not been verified here.

## Install and Configure

### Requirements

<img src="https://img.shields.io/badge/node-%3E%3D10.17-brightgreen"> &nbsp;
<img src="https://img.shields.io/badge/homebridge-%3E%3D0.4.4-brightgreen"> &nbsp;
<img src="https://img.shields.io/badge/iOS-%3E%3D11.0.0-brightgreen">

Check your versions with:

```sh
node -v
homebridge -V
```

### Install

If you use the published package:

```sh
npm install -g homebridge-tadiran-ac-extended
```

If you are testing this repository locally, follow the usual Homebridge plugin install flow for a git checkout.

### Configure

Add the plugin to your Homebridge config with the device details that Tuya exposes:

- Device ID
- Local key
- IP address
- Optional debug flag for troubleshooting

The repo includes `config-sample.json` and `config.schema.json` to show the expected shape.

## Project Structure

- `index.js` registers the plugin with Homebridge.
- `lib/` contains the accessory and Tuya communication logic.
- `config.schema.json` defines the Homebridge UI configuration schema.
- `config-sample.json` shows a minimal config example.
- `branding/` contains the README images for supported Tadiran hardware.

## Developer Workflow

Use the lightweight maintainer checks when editing the fork:

```sh
npm install
npm test
```

`npm test` runs the ESLint-based sanity check that backs the CI workflow.

## Fan Speeds and `AUTO`

Available fan speeds are `AUTO`, `LOW`, `MIDDLE`, and `HIGH`.

HomeKit exposes fan speed as a slider between `0` and `100`, so the plugin maps the Tadiran steps into that range. `100` is the highest fan speed, `1` is `AUTO`, and `0` powers the device off.

## Finding Your Device ID and Local Key

### Tuya IoT Developer Portal

The easiest way to find your local key is through the Tuya Developer Portal. If you have already used the built-in Tuya cloud integration or `localtuya`, you may already have the right account and device data.

For most devices, the steps are:

1. Open the Tuya Developer Portal.
2. Go to Cloud and list your devices.
3. Copy the Device ID values.
4. Use the API Explorer and query device details in bulk.
5. Read the `local_key` from the results.

Your device IP address usually comes from your router. A local Tuya client such as `tinytuya` can sometimes help discover it.

### Finding Device IDs and Local Keys with `tinytuya`

`tinytuya` can scan the network and help find devices that support local control. If your device is hub-dependent, you may also need the `node_id` value.

Before running the wizard, gather these values from the Tuya Developer Portal:

- Access ID / Client ID
- Access Secret / Client Secret
- Device ID
- Region

Then run:

```sh
python -m tinytuya wizard
```

## Issues and Debugging

If something is not working, open an issue in this repository and include the Homebridge logs, the Tadiran model, and the exact config snippet you are using.

If you want extra diagnostics, add `"debug": true` to your config.

### Troubleshooting Matrix

| Symptom | Likely cause | What to check |
| --- | --- | --- |
| Plugin does not appear in Homebridge | Install did not complete or Homebridge was not restarted | Re-run the install command, then restart Homebridge and confirm the plugin name in the config |
| Device shows up but does not respond | Device ID, local key, or IP address is incorrect | Re-check the Tuya values and confirm the device is on the same network |
| Fan speed or mode is missing | The device model is not one of the supported Tadiran configurations | Compare the model against the supported list above before opening an issue |
| Logs show pairing or authorization errors | Debugging is too limited or the local key is stale | Enable `"debug": true` and refresh the Tuya credentials from the portal |

## Limitations

- This fork is only documented for the Tadiran configurations listed above.
- The upstream plugin remains the best reference for broader maintenance history.
- Hardware behavior can vary by Tuya firmware and regional app setup, so not every Tadiran-branded unit is guaranteed to behave the same way.

## Recent Improvements

- Clarified that this repository is a fork of the upstream plugin.
- Updated the repository metadata so links point back to this GitHub repo.
- Tightened the README around the actual Tadiran models and setup flow.
- Added issue templates and a lightweight lint workflow for maintainers.
- Kept the original upstream credits and donation links intact.

## Support

`homebridge-tadiran-ac` is a free plugin under the MIT license and was originally developed by nitaybz for the Homebridge and HOOBS communities.

<a target="blank" href="https://www.paypal.me/nitaybz"><img src="https://img.shields.io/badge/PayPal-Donate-blue.svg?logo=paypal"/></a><br>
<a target="blank" href="https://www.patreon.com/nitaybz"><img src="https://img.shields.io/badge/PATREON-Become a patron-red.svg?logo=patreon"/></a><br>
<a target="blank" href="https://ko-fi.com/nitaybz"><img src="https://img.shields.io/badge/Ko--Fi-Buy%20me%20a%20coffee-29abe0.svg?logo=ko-fi"/></a>

## Credits

- CodeTheWeb - Original tuya repo
- Amoo-Miki - Tuya plugin core
- Rayan Khan - Tuya plugin improvements
- nitaybz - Upstream `homebridge-tadiran-ac`
