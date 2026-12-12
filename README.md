# Projeto de Auditoria de Autenticação - Kali Linux

## Sobre o projeto

Neste projeto montei um laboratório utilizando Kali Linux, Metasploitable 2 e DVWA para praticar alguns conceitos de Segurança da Informação.

O objetivo foi conhecer ferramentas de reconhecimento, testar mecanismos de autenticação e identificar algumas falhas de segurança em serviços FTP, SMB e aplicações web.

Todos os testes foram realizados em ambiente virtual e controlado.

## Ambiente utilizado

- Kali Linux
- Metasploitable 2
- DVWA
- Docker
- VirtualBox
- Nmap
- Medusa
- smbclient

### Endereços IP do laboratório

| Máquina | IP |
| Windows | 192.168.127.1 |
| Kali Linux | 192.168.127.20 |
| Metasploitable 2 | 192.168.127.10 |

## 1. Reconhecimento com Nmap

Comecei utilizando o Nmap para identificar as portas abertas e os serviços disponíveis no Metasploitable 2.

nmap -sV -sC -oN reconhecimento.txt 192.168.127.10


Foram identificados diversos serviços, entre eles FTP, SSH, HTTP, SMB, MySQL e PostgreSQL.

## 2. Teste de autenticação FTP com Medusa

Depois de identificar o serviço FTP, fiz um teste manual de conexão e utilizei o Medusa para verificar uma lista de senhas de laboratório.

Comando utilizado:

medusa -h 192.168.127.10 -u msfadmin -P wordlists/ftp-senhas.txt -M ftp -t 2 -f


O teste encontrou uma combinação válida:

- Usuário: msfadmin
- Senha: msfadmin

Esse teste demonstrou como senhas fracas podem comprometer o acesso a serviços de rede.

## 3. Testes no DVWA

Utilizei o módulo Brute Force do DVWA para conhecer as diferenças entre os níveis de segurança Low, Medium, High e Impossible.

Também analisei os arquivos PHP responsáveis por cada nível.

Durante a análise, identifiquei:

- Low: não possui proteções adicionais contra tentativas automatizadas no código analisado.
- Medium: possui tratamento dos parâmetros e atraso de 2 segundos após falhas.
- High: utiliza token Anti-CSRF e atraso aleatório.
- Impossible: possui contador de tentativas, consultas preparadas e previsão de bloqueio por 15 minutos após 3 falhas.

No nível Impossible, identifiquei o mecanismo de bloqueio no código, mas não consegui confirmar seu funcionamento no teste prático.

Também observei que os níveis analisados utilizam MD5 para tratar as senhas.

## 4. Análise do serviço SMB

Utilizei o Nmap para verificar as portas 139 e 445 do Metasploitable 2.

Foram identificados:
- Suporte ao SMBv1.
- Assinatura SMB desabilitada.
- Serviço Samba disponível.

Depois utilizei o smbclient para listar os compartilhamentos:

smbclient -L //192.168.127.10 -N


Consegui realizar a enumeração sem informar usuário e senha.

Também testei o acesso ao compartilhamento tmp:

smbclient //192.168.127.10/tmp -N

A conexão foi estabelecida e consegui listar os arquivos disponíveis sem autenticação.

Não realizei testes de escrita ou exclusão de arquivos.

## 5. O que aprendi com o projeto

Com essa atividade consegui praticar:

- Reconhecimento de portas e serviços com Nmap.
- Auditoria de senhas utilizando Medusa.
- Análise de autenticação FTP.
- Comparação dos níveis de segurança do DVWA.
- Análise de código PHP.
- Identificação de configurações inseguras no SMB.
- Enumeração de compartilhamentos e acesso anônimo.

## 6. Conclusão

Esse laboratório foi importante para colocar em prática alguns conceitos de Segurança da Informação e entender melhor como funcionam as ferramentas utilizadas em uma auditoria.

Consegui identificar serviços expostos, validar uma credencial fraca no FTP, analisar os mecanismos de proteção do DVWA e identificar acesso anônimo a um compartilhamento SMB.

Foi uma boa oportunidade para aprender na prática e entender a importância de manter serviços atualizados, utilizar senhas fortes e configurar corretamente os controles de acesso.

**Projeto desenvolvido para fins educacionais, utilizando somente ambientes de laboratório.**