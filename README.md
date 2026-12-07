# Enumeração com Nmap: Kali Linux + Metasploitable 2

Estudo prático de descoberta de hosts, varredura de portas e identificação de serviços e sistema operacional, em laboratório próprio no VirtualBox.

> ⚠️ **Aviso:** todos os testes foram feitos em um ambiente isolado (rede interna `homelab`), contra uma VM propositalmente vulnerável. Esse tipo de varredura só deve ser feito em sistemas próprios ou com autorização explícita.

## 🧪 Ambiente

| Item | Descrição |
|---|---|
| Virtualização | VirtualBox |
| Máquina de testes | Kali Linux |
| Alvo | Metasploitable 2 (`192.168.56.101`) |
| Rede | Rede interna `homelab` |

![Laboratório com o Metasploitable 2](imagens/01-lab-metasploitable.png)

## 🔧 Problemas encontrados e soluções

| Problema | Causa | Solução |
|---|---|---|
| `No bootable option or device was found` | VM com EFI e TPM 2.0; o Metasploitable 2 inicia em BIOS legado | Desabilitar EFI e TPM, usar tipo Linux / Ubuntu 32-bit |
| `Kernel panic: IO-APIC + timer doesn't work` | Kernel antigo incompatível com o IO-APIC do VirtualBox | Desmarcar I/O APIC e usar 1 CPU (ou `noapic` no boot) |
| Varredura só encontrava o próprio Kali | VMs em redes diferentes (interna e host-only) | Colocar as duas na mesma rede interna |
| `Destination Host Unreachable` | IP na interface errada | Identificar a placa pelo MAC e corrigir |
| `nano` não salvava o arquivo de rede | Caminho sem a barra inicial (havia também um erro de digitação no IP) | Usar `/etc/network/interfaces` e corrigir o IP |

## 🔎 Varreduras e evidências

### 1. Descoberta de hosts

```bash
nmap -v -sn 192.168.56.100-110 | grep 192 > varredura.txt
```

Host `192.168.56.101` ativo, com MAC de placa virtual (`08:00:27:EE:F2:0A`).

![Varredura de rede](imagens/02-varredura-de-rede.png)
![Varredura concluída com sucesso](imagens/03-varredura-ok.png)

### 2. Portas TCP (SYN scan)

```bash
sudo nmap -v -T5 -sS --open 192.168.56.0/24
```

No alvo: **23 portas abertas** e 977 fechadas.

![Portas abertas](imagens/04-portas.png)
![Enumeração](imagens/05-enum.png)

### 3. Portas UDP

```bash
sudo nmap -v -sU 192.168.56.101 -p 21,22,23,445,3306
```

Todas as portas testadas estavam fechadas.

### 4. Detecção de sistema operacional

```bash
sudo nmap -O 192.168.56.101
```

Linux 2.6.x (palpites entre 2.6.9 e 2.6.33), sem correspondência exata.

![Identificação do sistema operacional](imagens/06-sistema-operacional.png)

### 5. Versões dos serviços (portas 21 a 445)

```bash
sudo nmap -v -sS -sV -T5 -p 21-445 192.168.56.101
```

| Porta | Serviço | Versão |
|---|---|---|
| 21 | FTP | vsftpd 2.3.4 |
| 22 | SSH | OpenSSH 4.7p1 Debian 8ubuntu1 |
| 23 | Telnet | Linux telnetd |
| 25 | SMTP | Postfix smtpd |
| 53 | DNS | ISC BIND 9.4.2 |
| 80 | HTTP | Apache httpd 2.2.8 (Ubuntu) DAV/2 |
| 111 | rpcbind | RPC #100000 |
| 139 / 445 | SMB | Samba smbd 3.X - 4.X |

![Varredura por faixa de portas](imagens/07-range-de-portas.png)

**Outras portas abertas:** 512-514 (exec/login/shell), 1099 (rmiregistry), 1524 (ingreslock), 2049 (NFS), 2121 (ccproxy-ftp), 3306 (MySQL), 5432 (PostgreSQL), 5900 (VNC), 6000 (X11), 6667 (IRC), 8009 (AJP) e 8180 (não identificado).

## 📚 Aprendizados

- `-sn` descobre hosts; `-sS` e `-sU` descobrem portas; `-sV` e `-O` identificam serviços e sistema operacional.
- `-v` detalha a saída, `-T5` acelera, `--open` mostra só portas abertas e `-p` define as portas.
- "Host seems down" pode indicar host inacessível ou bloqueio de ping (nesse caso, usar `-Pn`).
- NAT, host-only e rede interna são redes diferentes no VirtualBox.
- `ifconfig -a` mostra também as interfaces inativas.
- IP definido com `ifconfig` se perde no reboot; para persistir, editar `/etc/network/interfaces`.
