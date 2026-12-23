# Bootstrap

Manual, one-time steps to bring up a fresh k3s cluster on my linux box. After this,
Argo CD manages everything under `apps/` from Git.

All commands run on the linux machine in an SSH session. The k3s kubeconfig
(`/etc/rancher/k3s/k3s.yaml`) is root-only, so `kubectl` runs as
`sudo k3s kubectl` and Helm gets `--kubeconfig` explicitly.

## Prereqs

- k3s installed and the node `Ready`: `sudo k3s kubectl get nodes`.
- Tailnet: MagicDNS and HTTPS certificates enabled.
- Tailnet policy: `tagOwners` defines `tag:k8s-operator` and `tag:k8s`.
- Tailscale OAuth client with write scopes Devices Core, Auth Keys and Services, tagged `tag:k8s-operator`.

## 1. Clone this repo (only the current main)

```bash
git clone --depth 1 --single-branch https://github.com/rvolchek/k8s-cluster-experimentation
cd k8s-cluster-experimentation
```

## 2. Create the Tailscale OAuth Secret by hand

The operator chart reads a Secret named `operator-oauth` (keys `client_id` and
`client_secret`) when no OAuth values are passed to Helm. `create` is used instead of `apply` so no copy is kept in
an annotation.

```bash
sudo k3s kubectl create namespace tailscale
printf 'Client ID: '; read -r TS_ID
printf 'Client secret: '; stty -echo; read -r TS_SECRET; stty echo; echo
printf 'apiVersion: v1\nkind: Secret\nmetadata:\n  name: operator-oauth\n  namespace: tailscale\nstringData:\n  client_id: "%s"\n  client_secret: "%s"\n' "$TS_ID" "$TS_SECRET" \
  | sudo k3s kubectl create -f -
unset TS_ID TS_SECRET
```

## 3. Install the Tailscale operator

Charts are pulled with `--repo`, so no Helm repo is saved on the box.

```bash
sudo helm install tailscale-operator tailscale-operator \
  --repo https://pkgs.tailscale.com/helmcharts \
  --version 1.104.2 \
  -n tailscale \
  --kubeconfig /etc/rancher/k3s/k3s.yaml \
  --wait
```

Check: the `tailscale-operator` device shows up in the Tailscale admin console.

## 4. Install Argo CD

```bash
sudo helm install argocd argo-cd \
  --repo https://argoproj.github.io/argo-helm \
  --version 10.20.9 \
  -n argocd --create-namespace \
  -f bootstrap/argocd/values.yaml \
  --kubeconfig /etc/rancher/k3s/k3s.yaml \
  --wait
```

## 5. Expose the Argo CD UI over Tailscale

```bash
sudo k3s kubectl apply -f bootstrap/argocd/ingress.yaml
```

UI URL: https://argocd.<your-tailnet>.ts.net (the first load may lag while the
Let's Encrypt certificate is provisioned).

Get the initial admin password (username `admin`):

```bash
sudo k3s kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d; echo
```

Log in, change the password under User Info, then delete the initial secret:

```bash
sudo k3s kubectl -n argocd delete secret argocd-initial-admin-secret
```

## 6. Apply the app-of-apps root

Argo CD pulls from the public repo on GitHub, so changes must be pushed first.

```bash
sudo k3s kubectl apply -f bootstrap/argocd/root.yaml
```

In the Argo CD UI, Sync `root`. It creates the Applications under `apps/`; each
app's own manifests live in `manifests/<app>/`. Then Sync each Application
(for example `headlamp`). Sync is manual by design, so diffs are reviewed first.

## 7. Headlamp login token

After `headlamp` is synced, read the read-only login token and paste it into
Headlamp at https://headlamp.<your-tailnet>.ts.net:

```bash
sudo k3s kubectl -n headlamp get secret headlamp-viewer-token \
  -o jsonpath='{.data.token}' | base64 -d; echo
```

## 8. The clone (optional cleanup)

Argo CD pulls from GitHub, so the box does not need the repo after bootstrap.
Either delete it, or keep it and run `git pull` before reusing any file. Make
changes on another machine and push them; never edit the box's copy.

```bash
cd .. && rm -rf k8s-cluster-experimentation
```
