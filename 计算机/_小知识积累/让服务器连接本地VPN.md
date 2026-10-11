# 让服务器连接本地VPN

## 用ssh

*每次都得操作，麻烦*

本地:

```bash
ssh -N -T -o ExitOnForwardFailure=yes -R 127.0.0.1:1899:127.0.0.1:11304 user@服务器公网IP
```

1899 是服务器端口，11304 是本地VPN代理端口。

服务器:

```bash
export http_proxy=http://127.0.0.1:1899
export https_proxy=http://127.0.0.1:1899
export HTTP_PROXY=http://127.0.0.1:1899
export HTTPS_PROXY=http://127.0.0.1:1899
```

docker

```bash
sudo mkdir -p /etc/systemd/system/docker.service.d

# 若有之前的“禁用代理”配置，先备份移走
if [ -f /etc/systemd/system/docker.service.d/disable-proxy.conf ]; then
  sudo mv /etc/systemd/system/docker.service.d/disable-proxy.conf "/root/docker-disable-proxy.conf.bak.$(date +%Y%m%d%H%M%S)"
fi

# 备份现有代理配置
if [ -f /etc/systemd/system/docker.service.d/proxy.conf ]; then
  sudo cp -p /etc/systemd/system/docker.service.d/proxy.conf "/root/docker-proxy.conf.bak.$(date +%Y%m%d%H%M%S)"
fi

sudo tee /etc/systemd/system/docker.service.d/proxy.conf >/dev/null <<'EOF'
[Service]
Environment="HTTP_PROXY=http://127.0.0.1:1899"
Environment="HTTPS_PROXY=http://127.0.0.1:1899"
Environment="http_proxy=http://127.0.0.1:1899"
Environment="https_proxy=http://127.0.0.1:1899"
Environment="NO_PROXY=localhost,127.0.0.1,::1,10.0.0.0/8,172.16.0.0/12,192.168.0.0/16"
Environment="no_proxy=localhost,127.0.0.1,::1,10.0.0.0/8,172.16.0.0/12,192.168.0.0/16"
EOF
sudo systemctl daemon-reload
sudo systemctl restart docker
docker info --format 'HTTP={{.HTTPProxy}} HTTPS={{.HTTPSProxy}}'
```

## Tailscale

**缺点是，ssh登陆不了服务器，要VNC登录才行，所以记得关闭**
关闭是: `sudo tailscale set --exit-node=`

前面用一次就可以安装 

```bash
curl -fsSL https://tailscale.com/install.sh | sh
```

如果是腾讯的 OpenCloudOS

```bash
curl -fsSL https://pkgs.tailscale.com/stable/centos/9/tailscale.repo \
  -o /etc/yum.repos.d/tailscale.repo

dnf install -y tailscale \
  --disablerepo='copr:copr.fedorainfracloud.org:maxg1:shadowsocks-libev'
```

之后

```bash
systemctl enable --now tailscaled
tailscale up
tailscale status
```

假设回复:

```
~ ❯ tailscale status
100.**.**.102   duguyifei-rog         DuGuYifei@  windows  idle; offers exit node
100.**.**.103  vm-16-17-opencloudos  DuGuYifei@  linux    -
```

windows可以靠UI设置 run exit node，linux可以用命令

```bash
sudo tailscale set --advertise-exit-node
```

服务器:

```bash
sudo tailscale set --exit-node=100.**.**.102
```

| 命令                                      | 作用                           |
| ----------------------------------------- | ------------------------------ |
| tailscale set --advertise-exit-node       | 将当前设备设置为出口节点       |
| tailscale set --exit-node=100.101.102.103 | 让当前设备使用指定设备作为出口 |
| tailscale set --exit-node=                | 取消使用出口节点               |
| tailscale set --advertise-exit-node=false | 取消当前设备的出口节点通告     |