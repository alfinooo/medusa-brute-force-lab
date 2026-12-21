# FTP Analysis

## 1. Objetivo

Identificar e analisar os serviços FTP disponíveis no Metasploitable 2, observando suas versões, portas e banners de identificação.

## 2. Serviços identificados

| Porta | Serviço | Versão |
|---|---|---|
| 21 | vsftpd | 2.3.4 |
| 2121 | ProFTPD | 1.3.1 |

## 3. Metodologia

Foi utilizado o Nmap para identificar os serviços e suas versões.

```bash
nmap -sV -p 21,2121 192.168.56.101
```

Posteriormente, foi utilizado Netcat para observar os banners apresentados pelos servidores.

```bash
nc -nv 192.168.56.101 21
nc -nv 192.168.56.101 2121
```

## 4. Resultados

### vsftpd

Porta: 21

Banner identificado:

`220 (vsFTPd 2.3.4)`

### ProFTPD

Porta: 2121

Banner identificado:

`220 ProFTPD 1.3.1 Server (Debian)`

## 5. Análise de segurança

Foram identificadas duas implementações antigas de servidores FTP.

A exposição de versões e a utilização de serviços legados podem aumentar a superfície de ataque da infraestrutura.

A identificação das versões não representa, por si só, comprovação de exploração de vulnerabilidades.

## 6. Recomendações

- Atualizar os servidores FTP.
- Preferir SFTP ou FTPS para transferência segura.
- Desabilitar serviços desnecessários.
- Implementar autenticação adequada.
- Monitorar tentativas de autenticação.
- Aplicar políticas de limitação de tentativas.

## 7. Conclusão

O reconhecimento permitiu identificar dois servidores FTP distintos no mesmo host, demonstrando a importância da identificação de serviços e versões durante uma auditoria de segurança.
