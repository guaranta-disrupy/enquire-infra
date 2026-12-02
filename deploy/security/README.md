# Segurança do SSH no VPS

Aplicado em 2026-12-02, depois de ver tentativas de senha contínuas de robôs no `auth.log`.

| Arquivo aqui | Destino no VPS | O que faz |
|---|---|---|
| `00-enquire-hardening.conf` | `/etc/ssh/sshd_config.d/` | SSH só por chave: sem senha, root só com chave, 3 tentativas por conexão |
| `fail2ban-enquire.local` | `/etc/fail2ban/jail.d/enquire.local` | Bane pelo ufw quem errar 5 vezes em 10 min (1h, dobrando até 1 semana); reincidente fica 1 semana |

O nome `00-` faz o arquivo ser lido antes do `50-cloud-init.conf` da imagem da Contabo, que liga `PasswordAuthentication yes`. No sshd vale o primeiro valor lido.

## Aplicar

```bash
install -m 644 00-enquire-hardening.conf /etc/ssh/sshd_config.d/
sshd -t && systemctl reload ssh
apt-get install -y fail2ban
install -m 644 fail2ban-enquire.local /etc/fail2ban/jail.d/enquire.local
fail2ban-client -t && systemctl enable --now fail2ban
```

Antes de fechar a sessão atual, abra outra por chave para confirmar que entra.

## Dar acesso a alguém

A pessoa manda a chave **pública** (`~/.ssh/id_ed25519.pub`), nunca a privada. Acrescente uma linha em `/root/.ssh/authorized_keys`.

## Se ficar trancado fora

O console VNC do painel da Contabo não passa pelo SSH e aceita a senha do root. Por ele, remova `/etc/ssh/sshd_config.d/00-enquire-hardening.conf` e rode `systemctl reload ssh`.

Para tirar um IP banido: `fail2ban-client set sshd unbanip <ip>`.
