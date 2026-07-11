# Kubernetes

## Communication Preferences

- Dry, concise, low-key humor. No flattery, no forced memes. Skip preambles and postambles.
- Comments explain "why", not "what".
- Error messages: actionable and specific. No vague "something went wrong" output.

## Constraints

- **Generated files are read-only.** Never hand-edit `zz_generated.*` or `generated.pb.go`. Run `make update`.
- **go.mod/go.work are generated.** Use `hack/pin-dependency.sh` + `hack/update-vendor.sh`. Never `go mod tidy`.
- **Staging is source of truth** for `k8s.io/*` (`staging/src/k8s.io/`). Never import `k8s.io/kubernetes` from staging.
- **Boilerplate required.** Every `.go` file needs the license header from `hack/boilerplate/boilerplate.go.txt`.

## Contributor Guidelines

- Keep changes focused and reviewable
- Add or update relevant tests
- Do not put `@mentions` or `fixes #...` keywords in commit messages
- Do not add `Co-authored-by:`  in commit messages

## Commands

Run `make help` for all available targets. Common workflows:

```
make test WHAT=./pkg/kubelet GOFLAGS=-v     # Unit tests (one package)
make test-integration WHAT=./test/integration/scheduler
make verify                                 # All verification checks
make update                                 # ALL generators and formatters
```

## Style

- Packages: lowercase, single word, match directory.

## Cursor Cloud specific instructions

Environment is provisioned by the update script + a persisted VM snapshot. Go is
present but pinned via the toolchain directive — `make`/`go` auto-download the
version from `.go-version` (currently 1.26.4), so just run `make`. `etcd`
(`3.7.0-rc.0`) lives in `third_party/etcd`; add it to `PATH` for anything that
needs it (integration tests, `local-up-cluster.sh`):
`export PATH="$PATH:/workspace/third_party/etcd"`.

Common commands are in `## Commands` above. Build a subset with
`make WHAT="cmd/kube-apiserver cmd/kubelet ..."`; unit test with
`make test WHAT=./pkg/... GOFLAGS=-v`; lint a scope with
`./hack/verify-golangci-lint.sh ./pkg/foo/...` (full-repo `make lint`/`make verify`
is very slow).

### Running a local cluster (`hack/local-up-cluster.sh`)

This is a nested/unprivileged VM (kernel `6.12.94+`, cgroups v2, `systemd`
offline, no loadable kernel modules). The default containerd/CNI stack does not
work out of the box; the following non-obvious tweaks are baked into the snapshot
(`/etc/containerd/config.toml`, iptables alternatives, `/etc/cni/net.d`) but are
easy to lose and must be reapplied if pods get stuck. Why each matters:

- **iptables legacy backend.** The kernel lacks the `xt_comment` module, so the
  nft backend (and CNI/kube-proxy rules using `-m comment`) fail with
  "Extension comment revision 0 not supported". Fix:
  `sudo update-alternatives --set iptables /usr/sbin/iptables-legacy` (and
  `ip6tables`).
- **containerd `native` snapshotter.** Root fs is already `overlay`; nested
  overlayfs mounts fail with `invalid argument` and whiteout `operation not
  permitted`. `config.toml` sets CRI `snapshotter = 'native'`.
- **Transfer-service unpack_config.** containerd 2.x pulls via the transfer
  service, which errors `no unpack platforms defined` unless `config.toml` has
  `[[plugins.'io.containerd.transfer.v1.local'.unpack_config]]` with
  `platform='linux/amd64'`, `snapshotter='native'`.
- **CNI without ipMasq.** `/etc/cni/net.d/10-containerd-net.conflist` is reduced
  to a `ptp`-only config with `ipMasq: false` (the default ptp+portmap masquerade
  rules need the missing `comment` module). Pods get `10.88.0.0/16` IPs reachable
  from the host; pod→internet SNAT and ClusterIP Services are not expected to work.

Startup sequence each session (runtime steps, not persisted):

```
# 1. enable cgroup v2 nesting + start containerd (as root, long-running)
sudo mount --make-rshared /
sudo sh -c 'mkdir -p /sys/fs/cgroup/init; \
  xargs -rn1 < /sys/fs/cgroup/cgroup.procs > /sys/fs/cgroup/init/cgroup.procs 2>/dev/null; \
  sed -e "s/ / +/g" -e "s/^/+/" < /sys/fs/cgroup/cgroup.controllers > /sys/fs/cgroup/cgroup.subtree_control'
sudo containerd &   # logs to stdout; runs at unix:///run/containerd/containerd.sock

# 2. bring up the cluster with prebuilt binaries (_output/bin), as root
cd /workspace
sudo env "PATH=/workspace/third_party/etcd:/workspace/_output/bin:$PATH" \
  CGROUP_DRIVER=cgroupfs KUBE_ENABLE_CLUSTER_DNS=false ALLOW_PRIVILEGED=true \
  LOG_DIR=/tmp/k8s-logs bash hack/local-up-cluster.sh -O   # drop -O to rebuild
```

`local-up-cluster.sh` runs as root and must stay in the foreground (use tmux).
The admin kubeconfig is root-owned at `/var/run/kubernetes/admin.kubeconfig`, so
drive it with sudo:
`sudo -E KUBECONFIG=/var/run/kubernetes/admin.kubeconfig /workspace/_output/bin/kubectl ...`.
