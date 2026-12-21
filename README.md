# Medusa Brute Force Lab

## Sobre o projeto

Este projeto tem como objetivo estudar a segurança de mecanismos de autenticação em serviços de rede e aplicações web, utilizando Kali Linux, Medusa, Metasploitable 2 e DVWA.

O laboratório foi desenvolvido em ambiente virtual isolado, permitindo compreender os riscos associados a senhas fracas, tentativas repetidas de autenticação e configurações inadequadas de permissões.

## Objetivos

- Compreender o funcionamento de ataques de força bruta.
- Estudar autenticação em serviços FTP, SMB e aplicações web.
- Conhecer a ferramenta Medusa.
- Identificar configurações inseguras.
- Analisar mecanismos de proteção.
- Documentar resultados e medidas de mitigação.

## Ambiente utilizado

| Componente | Descrição |
|---|---|
| Kali Linux | Sistema de auditoria |
| Metasploitable 2 | Máquina vulnerável |
| DVWA | Aplicação web vulnerável |
| VirtualBox | Virtualização |
| Medusa | Ferramenta de auditoria de autenticação |
| Nmap | Reconhecimento de serviços |

## Cenários estudados

### 1. FTP
Análise de autenticação, riscos de senhas fracas e recomendações de segurança.

### 2. DVWA
Estudo de formulários de autenticação e mecanismos de proteção contra tentativas automatizadas.

### 3. SMB
Análise de compartilhamentos, enumeração de recursos, permissões e riscos relacionados à autenticação.

## Medidas de mitigação

- Utilização de senhas fortes e exclusivas.
- Implementação de políticas de bloqueio ou limitação de tentativas.
- Monitoramento de eventos de autenticação.
- Restrição de acessos desnecessários.
- Utilização de protocolos seguros.
- Aplicação do princípio do menor privilégio.

## Conclusão

O laboratório permitiu compreender os riscos relacionados aos mecanismos de autenticação e a importância de implementar medidas preventivas em serviços de rede e aplicações web.

## Aviso

Todos os estudos foram realizados em ambiente virtual controlado, destinado exclusivamente à aprendizagem e à análise de segurança.
