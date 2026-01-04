# Tempo 节点安装指南

本指南为想要从零开始安装 **Tempo** 节点的用户准备。按照以下步骤依次操作即可。

---

## 系统要求

| 组件     | 要求                   |
| -------- | --------------------- |
| **CPU**  | 至少 8 核              |
| **RAM**  | 最低 16 GB             |
| **磁盘** | 至少 400 GB 可用空间    |

---

## 1. 系统更新和必要软件包

```bash
sudo apt update && sudo apt -y upgrade
sudo apt install -y curl screen iptables build-essential git wget lz4 jq make gcc nano openssl \
automake autoconf htop nvme-cli pkg-config libssl-dev libleveldb-dev \
tar clang bsdmainutils ncdu unzip ca-certificates net-tools iputils-ping
```

---

## 2. 安装 Rust：

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

按1回车

source $HOME/.cargo/env
```

## 3. 安装 Tempo：

```bash
cargo install --git https://github.com/tempoxyz/tempo.git tempo --root /usr/local --force
```

示例输出：

---

## 4. 生成密钥：

```bash
mkdir -p $HOME/tempo/keys
```

```bash
export PATH=/usr/local/bin:$PATH
hash -r
which tempo
```

```bash
tempo consensus generate-private-key --output $HOME/tempo/keys/signing.key
```

- 输入以下命令后，确保看到如示例输出中的 "OK" 字样。

```bash
tempo consensus calculate-public-key --private-key $HOME/tempo/keys/signing.key
```

示例输出：

<img width="761" height="53" alt="Ekran görüntüsü 2025-12-31 180305" src="https://github.com/user-attachments/assets/89ade584-1037-49fa-bb9d-8ed9532bf11c" />

---

## 5. 下载快照

```bash
screen -S tempo
```

```bash
mkdir -p $HOME/tempo/data
tempo download --datadir /root/tempo/data
```

示例输出：

<img width="1659" height="122" alt="Ekran görüntüsü 2025-12-31 011738" src="https://github.com/user-attachments/assets/16871381-500c-4903-bf6a-67e608910595" />

---

## 6. 运行节点

```bash
tempo node --datadir /root/tempo/data \
  --chain testnet \
  --port 30303 \
  --discovery.addr 0.0.0.0 \
  --discovery.port 30303 \
  --consensus.signing-key /root/tempo/keys/signing.key \
  --consensus.fee-recipient 0x钱包地址
```

- 注意：将 `0x钱包地址` 替换为你自己的钱包地址。

示例命令输出：

<img width="604" height="117" alt="Ekran görüntüsü 2025-12-31 011934" src="https://github.com/user-attachments/assets/ce57fa05-0d58-4226-a0b4-89715b912506" />

示例日志输出：

<img width="686" height="154" alt="image" src="https://github.com/user-attachments/assets/fdd25c88-be5c-41c7-8bae-a63676d5f3fb" />

---

## 7. 必要的 Screen 命令

- 不关闭 Screen 会话退出：
```bash
Ctrl+a d
```

- 重新进入创建的 screen：
```bash
screen -r tempo
```

---

## 8. 仪表板 / 登录 / Peer ID

- 没有 Web 面板；状态跟踪通过日志进行。
- 同步和区块高度检查请访问浏览器：
  `https://explorer.tempo.xyz/`

---

## ✅ 附加说明 / 建议

- 验证者集管理由 Tempo 团队许可；要成为验证者，需要联系 `partners@tempo.xyz`。
- 验证者可能不会立即进入活跃集；通常需要 48-72 小时。
