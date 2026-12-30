# Ansible

This ansible repo contains all of the playbooks to replicate my home server.

## Requirements

- Ansible
- Server

## Configurations

In this project there is a vault.yml that is used this vault contains all the variables that are used to setup the server, this includes passwords configurations such as what domains, Etc.

## playbooks

This playbook configures my server and connects with the NAS so that it is added as a network drive.

```bash
ansible-playbook -Kk playbook.yml
```

This playbook is for deploying all my docker containers to my server.
```bash
ansible-playbook -Kk deploy.yml
```

This playbook installs k3s on the server. Everything inside the cluster is managed by Argo CD from the [homelab-gitops](https://github.com/tobinstultiens/homelab-gitops) repo; the kubeconfig is written to `~/.kube/homeserver.yaml`.
```bash
ansible-playbook -K k3s.yml
```

While services move over, docker traefik keeps ports 80/443 and forwards the hosts listed in `vars/k3s.yml` to the cluster.

## Seerr: requests from inside Jellyfin

`docker/seerr.yml` runs [Seerr](https://docs.seerr.dev) at `seerr.<DOMAIN>`, behind Authelia. It handles films and series, not music. It takes the place of Ombi, which stays until Seerr is in use. The request button inside Jellyfin comes from the plugin [Jellyfin Enhanced](https://github.com/n00bcodr/Jellyfin-Enhanced), which calls Seerr through the Jellyfin server.

Set up once, by hand:

1. Open `seerr.<DOMAIN>`, choose Jellyfin and sign in with a Jellyfin administrator: address `jellyfin`, port `8096`, no SSL. Pick the libraries and scan them.
2. Add Radarr (`vpn`, port `7878`) and Sonarr (`vpn`, port `8989`), no SSL, each as the default server. Their API keys are under Settings → General in each. The root folder has to be the one Jellyfin's library reads.
3. Settings → Users: turn on "Enable Jellyfin Sign-In" and give new users the permission to request. Then Users → "Import Jellyfin Users".
4. Jellyfin: Dashboard → Plugins → Repositories → add `https://raw.githubusercontent.com/n00bcodr/jellyfin-plugins/main/manifest.json`, install "Jellyfin Enhanced" from the catalog and restart Jellyfin.
5. Dashboard → Plugins → Jellyfin Enhanced → Seerr: turn on "Enable Seerr integration", URL `http://seerr:5055`, the API key from Seerr's Settings → General, "Test", "Apply". Under "Advanced URL Mappings", enter `https://jellyfin.<DOMAIN>|https://seerr.<DOMAIN>`, so that links open.

The button shows in the browser and in the Android and iOS apps. Native TV apps (Android TV, Roku) draw their own screens and do not load it. LG's app does load Jellyfin's web page, but the plugin needs webOS newer than 6. The plugin supports Jellyfin 12 only, and Watchtower updates Jellyfin by itself: check the plugin before Jellyfin 13.

## Raspberry Pi: Home Assistant at home

The NUC and the NAS stand in the old office. `pi.yml` puts a second Home Assistant on a Raspberry Pi (Raspberry Pi OS / Debian) at home, for the devices and automations on that network. It installs Tailscale and Docker, joins the Pi to the tailnet the NUC is on, and starts Home Assistant with host networking (so that it finds devices on the home network) and Watchtower. Docker traefik on the NUC keeps 80/443 and TLS and forwards `pi.<DOMAIN>` to the Pi over Tailscale (`vars/pi.yml`, `local/traefik/pi-routes.yml`). `homeassistant.<DOMAIN>` stays the one on the NUC; the two are not linked.

The Pi has its own inventory, `pi-hosts`, because almost every other playbook here targets `all` and is written for the NUC: never add the Pi to `hosts`. Its user, port and config directory are in `group_vars/pi.yml`.

```bash
ansible-playbook -i pi-hosts -kK pi.yml
ansible-playbook -i pi-hosts -kK system-update.yml   # apt upgrade, reboot when needed
```

### First run

1. Get the Pi onto the tailnet, one of two ways:
   - **With a key:** <https://login.tailscale.com/admin/settings/keys> → "Generate auth key" (not reusable, not ephemeral). Put the `tskey-auth-…` value in `vars/vault.yml` as `tailscale_authkey`. It is only read on this first run.
   - **Without a key:** leave `tailscale_authkey` empty and run `pi.yml`; it installs Tailscale and then stops. Run `sudo tailscale up` on the Pi, open the link it prints and log in.
2. Run `pi.yml` (again). It ends with what is left to do.
3. Run `docker/traefik.yml` and `docker/gatus.yml` for the NUC. While the NUC does not know the Pi on the tailnet there is no route and no health check.
4. `pi.<DOMAIN>` needs a DNS record that points at the NUC, like the other names.
5. Open `http://raspberrypi:8123` (plain `http`, not `https`) from the home network and create the owner account. This has to happen from the home network: until an account exists, anyone who opens the page can make one.
6. In the Tailscale admin console, turn off key expiry for the Pi (and the NUC). Otherwise the link drops when the node key expires, after 180 days by default.

Neither machine's Tailscale address is written down: each asks its own Tailscale for the other's by name (`tailscale ip -4 <name>`). The names are in `vars/pi.yml` (`raspberrypi`, which `pi.yml` sets, and `nucserver`).

Things to know:

- **Login.** `pi.<DOMAIN>` is not behind Authelia: Home Assistant does its own login, which keeps the companion app working. Unlike the one on the NUC it has no Authelia SSO; turn on two-factor login in the Home Assistant profile.
- **Proxy trust.** Home Assistant on the Pi only accepts proxied requests from the NUC's Tailscale address, and answers 400 to any other proxy. `pi.yml` sets this in `.storage/http`, edited in place as `docker/homeassistant.yml` does. On a new install it waits up to five minutes for Home Assistant to write that store; where it says the trust is not set, run it again.
- **If `pi.<DOMAIN>` answers 502 or times out**, Traefik's container cannot reach the Pi's Tailscale address. Check from the NUC: `curl -I http://$(tailscale ip -4 raspberrypi):8123`, then the same from inside a container on the `proxy` network.
- **USB sticks** (Zigbee, Z-Wave) are not passed to the container yet; that needs a `devices:` entry in `pi.yml`.

### Automations

The automations kept in git are in `local/pi-homeassistant/automations.yaml`. `pi.yml` copies that file to the Pi as `automations_ansible.yaml` and adds one line to Home Assistant's `configuration.yaml` to read it in; Home Assistant restarts when either changed. They show up in the web interface with the others, but can only be changed in the file. Automations made in the web interface stay in Home Assistant's own `automations.yaml`, which `pi.yml` leaves alone.

### Dashboard

The dashboard "Home" in the sidebar is `local/pi-homeassistant/dashboard.yaml`: a tab with shortcuts and controls, a tab with every automation next to the things it watches, and a tab with the energy use that the plugs and the air conditioners measure. `pi.yml` copies it to the Pi as `dashboard_ansible.yaml`; `local/pi-homeassistant/lovelace.yaml` puts it in the sidebar. It cannot be edited in the web interface: change the file, run `pi.yml` and reload the page (no restart needed for that). The dashboards made in the web interface, "Overview" included, are left alone. A second one, "Thermometer" (`dashboard_thermometer.yaml`), works the same way.

### Matter

Home Assistant's Matter integration needs a Matter server next to it. `pi.yml` starts one as the container `matter-server` ([matter.js server](https://github.com/matter-js/matterjs-server), provided without support for container installs), with its data in `matter-server` under the Pi's config directory. That folder holds the keys of every paired device: losing it means pairing them all again.

Linking it is done once, by hand: Settings → Devices & services → Add integration → "Matter", with the address `ws://localhost:5580/ws`.

Devices that use Matter over Thread (IKEA's sensors, for one) also need a Thread border router on the home network. The Pi is not one.

### Daikin air conditioner

The air conditioner's built-in Wi-Fi adapter has no local API, so Home Assistant's own "Daikin AC" integration refuses it. `pi.yml` installs the [Daikin Onecta](https://github.com/jwillemsen/daikin_onecta) custom integration instead, which goes through Daikin's cloud. Its version is pinned in `pi.yml` (`pi_daikin_onecta_version`) and raised by hand; version 6 needs Home Assistant 2026.12 or newer.

Linking the account is done once, by hand:

1. Log in at <https://developer.cloud.daikineurope.com> with the same login method and email address as the Onecta app, and create an application with redirect URI `https://my.home-assistant.io/redirect/oauth`. Copy its client ID and secret.
2. In Home Assistant: Settings → Devices & services → Add integration → "Daikin Onecta". Fill in a name, the client ID and the secret, then agree and link the account.
3. If the redirect back fails, My Home Assistant does not know this instance yet: open <https://my.home-assistant.io> and set the instance URL to `https://pi.<DOMAIN>`.

Daikin's cloud allows a limited number of calls a day; the integration's default polling stays within it.

### ThermoWorks thermometer

The RFX Gateway sends its readings to ThermoWorks' cloud. `pi.yml` installs the [ThermoWorks Cloud](https://github.com/a2hill/ha-thermoworks-cloud) custom integration, which reads the gateway and the probes from there. Its version is pinned in `pi.yml` (`pi_thermoworks_version`) and raised by hand.

Linking the account is done once, by hand:

1. Log in at <https://cloud.thermoworks.com> with the account of the ThermoWorks app and create an API key under Settings → Account Settings → Integrations. It is shown only once.
2. In Home Assistant: Settings → Devices & services → Add integration → "ThermoWorks Cloud" → "ThermoWorks Cloud (US)", and paste the key. An account on ETI's cloud (<https://cloud.etiltd.com>) has no key: choose "ETI Cloud (UK/International)" and log in with email address and password.
3. On the integration's page, Configure → set the scan interval to 60 seconds. The default is 30 minutes, too slow for cooking. A free key allows 3,000 requests a day and one poll is one request, so do not go below 30 seconds.

An API key can be limited to certain devices, so give it all of them. A probe added later only shows up after a reload of the integration (its page → ⋮ → Reload), and has to be added by hand to the dashboards, `input_number.yaml`, `input_boolean.yaml` and the automation "Thermometer messages" in `local/pi-homeassistant`.

The dashboard "Thermometer" has a target temperature and an alert for each probe. With the alert on, the phone gets a message when the core temperature reaches the target, or when the probe has not been heard for twenty minutes. These are Home Assistant's own: nothing is sent to the probes, and the alarms in the ThermoWorks app work separately.
