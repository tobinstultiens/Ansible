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
5. Open `http://raspberrypi.local:8123` from the home network and create the owner account. This has to happen from the home network: until an account exists, anyone who opens the page can make one.
6. In the Tailscale admin console, turn off key expiry for the Pi (and the NUC). Otherwise the link drops when the node key expires, after 180 days by default.

Neither machine's Tailscale address is written down: each asks its own Tailscale for the other's by name (`tailscale ip -4 <name>`). The names are in `vars/pi.yml` (`raspberrypi`, which `pi.yml` sets, and `nucserver`).

Things to know:

- **Login.** `pi.<DOMAIN>` is not behind Authelia: Home Assistant does its own login, which keeps the companion app working. Unlike the one on the NUC it has no Authelia SSO; turn on two-factor login in the Home Assistant profile.
- **Proxy trust.** Home Assistant on the Pi only accepts proxied requests from the NUC's Tailscale address, and answers 400 to any other proxy. `pi.yml` sets this in `.storage/http`, edited in place as `docker/homeassistant.yml` does. On a new install it waits up to five minutes for Home Assistant to write that store; where it says the trust is not set, run it again.
- **If `pi.<DOMAIN>` answers 502 or times out**, Traefik's container cannot reach the Pi's Tailscale address. Check from the NUC: `curl -I http://$(tailscale ip -4 raspberrypi):8123`, then the same from inside a container on the `proxy` network.
- **USB sticks** (Zigbee, Z-Wave) are not passed to the container yet; that needs a `devices:` entry in `pi.yml`.
