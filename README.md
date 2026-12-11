# Auditoria de autenticação em laboratório com Kali Linux, Medusa e DVWA

Projeto prático desenvolvido como atividade de aprendizagem da DIO. O objetivo foi montar um laboratório isolado com Kali Linux e Metasploitable 2, observar serviços vulneráveis e documentar técnicas de reconhecimento, enumeração e auditoria de autenticação.

> **Aviso de segurança:** todos os testes descritos foram direcionados ao laboratório virtual próprio (`192.168.194.3`). Não execute varreduras, enumeração ou testes de credenciais em sistemas de terceiros sem autorização expressa. Mantenha máquinas vulneráveis isoladas da rede pública.

## Objetivos

- Identificar serviços de rede disponíveis no Metasploitable 2.
- Observar o funcionamento do Medusa em uma auditoria controlada de FTP.
- Validar manualmente o resultado do teste FTP.
- Analisar o formulário e o código-fonte do módulo Brute Force do DVWA.
- Identificar informações de usuários expostas pelo serviço SMB.
- Registrar riscos e recomendações de mitigação.

## Ambiente utilizado

| Componente | Informação documentada |
|---|---|
| Sistema hospedeiro | Windows 10 |
| Virtualização | Oracle VirtualBox |
| Máquina de auditoria | Kali Linux |
| Máquina vulnerável | Metasploitable 2 |
| Aplicação web | DVWA |
| IP do alvo | `192.168.194.3` |
| Rede | Laboratório virtual isolado |

As versões exatas do Kali Linux, VirtualBox e Metasploitable 2 não foram registradas nas evidências deste projeto.

## Estrutura do repositório

```text
projeto-medusa-dio/
├── README.md
└── images/
    ├── 01-medusa-ftp.png
    ├── 02-validacao-ftp.png
    ├── 03-dvwa-brute-force.png
    ├── 04-dvwa-codigo-fonte.png
    ├── 05-nmap-smb.png
    ├── 06-enum4linux-inicio.png
    ├── 07-enum4linux-usuarios.png
    └── 08-enum4linux-listagem.png
```

## Evidências da configuração do laboratório

As capturas do VirtualBox mostram as duas máquinas virtuais cadastradas e desligadas no momento do registro:

- **Kali Linux:** a captura mostra aproximadamente 21.405 MB de memória, dois processadores, Adaptador 1 em rede Host-only e Adaptador 2 em NAT.
- **Metasploitable 2:** a captura mostra 2.048 MB de memória e Adaptador 1 em rede Host-only.

Evidências:
- [configuração da VM Kali Linux](images/09-configuracao-kali.png);
- [configuração da VM Metasploitable 2](images/10-configuracao-metasploitable.png).

A captura do Kali mostra que ele possui também um adaptador NAT. Para manter o alvo vulnerável isolado, confirme que a VM Metasploitable 2 permanece conectada somente à rede Host-only e evite expor seus serviços à rede externa.

## Wordlist utilizada no teste FTP

A wordlist `senhas.txt` foi criada na pasta pessoal do usuário `kali`, em `/home/kali/senhas.txt`. A captura registra a verificação do arquivo com `ls -l` e a visualização do conteúdo com `cat`.

Conteúdo registrado na evidência:

```text
123456
password
msfadmin
```

Evidência: [wordlist utilizada no teste FTP](images/11-wordlist-senhas.png).

## 1. Auditoria de FTP com Medusa

Foi criada uma wordlist simples chamada `senhas.txt` no Kali Linux. A evidência mostra as tentativas com as entradas `123456`, `password` e `msfadmin`.

Comando utilizado:

```bash
medusa -h 192.168.194.3 -u msfadmin -P senhas.txt -M ftp
```

Resumo dos parâmetros:

- `-h`: endereço do host do laboratório.
- `-u`: usuário que será verificado.
- `-P`: arquivo de wordlist.
- `-M ftp`: módulo FTP do Medusa.

**Resultado observado:** o Medusa exibiu `ACCOUNT FOUND` e `[SUCCESS]` para a conta `msfadmin`.

Evidência: [resultado do Medusa](images/01-medusa-ftp.png).

### Validação manual

Em seguida, foi iniciada uma conexão FTP:

```bash
ftp 192.168.194.3
```

A autenticação com a conta de laboratório `msfadmin` foi aceita pelo servidor, que respondeu:

```text
230 Login successful.
```

Evidência: [conexão FTP e validação](images/02-validacao-ftp.png).

### Análise e mitigação

O teste demonstra o risco de contas com senhas fracas ou padrão. Em ambientes reais, recomenda-se:

- remover ou alterar credenciais padrão;
- utilizar senhas longas, exclusivas e armazenadas de forma segura;
- desabilitar FTP sem criptografia e preferir SFTP ou FTPS conforme a necessidade;
- restringir o acesso ao serviço por firewall e segmentação de rede;
- monitorar falhas de autenticação e aplicar controles de tentativas.

## 2. Análise do módulo Brute Force do DVWA

O módulo **Brute Force** do DVWA foi aberto no navegador. A evidência mostra a página no nível de segurança `low` e a mensagem de área protegida para o usuário `admin`.

Evidência: [página Brute Force do DVWA](images/03-dvwa-brute-force.png).

A opção **View Source** foi utilizada para inspecionar o código PHP fornecido pelo próprio DVWA.

Pontos observados no código:

1. Os valores de `username` e `password` são recebidos por parâmetros `$_GET`.
2. A senha recebida é transformada com `md5()`.
3. Os valores são concatenados diretamente em uma consulta SQL.
4. O resultado da consulta é usado para decidir se o login foi aceito.

Evidência: [código-fonte do módulo DVWA](images/04-dvwa-codigo-fonte.png).

### Riscos e recomendações

- **Parâmetros GET:** podem expor valores em URLs e históricos. Use HTTPS e métodos adequados ao fluxo de autenticação; não dependa apenas do método HTTP para proteger credenciais.
- **MD5 para senhas:** não é apropriado para armazenamento de senhas. Use funções próprias para hash de senhas, como Argon2id ou bcrypt, com parâmetros adequados.
- **SQL montado por concatenação:** pode permitir SQL Injection. Use consultas parametrizadas/prepared statements.
- **Tentativas repetidas:** implemente limitação de taxa, atrasos progressivos, monitoramento e autenticação multifator quando aplicável.

**Limite do teste documentado:** as evidências registram a inspeção do formulário e do código-fonte. Não há evidência de execução de automação de tentativas contra o formulário web; portanto, este relatório não afirma que um teste automatizado de força bruta web foi concluído.

## 3. Reconhecimento do serviço SMB com Nmap

Comando utilizado:

```bash
nmap -p 139,445 -sV 192.168.194.3
```

Resultado observado:

| Porta | Estado | Serviço/identificação |
|---|---|---|
| `139/tcp` | `open` | `netbios-ssn`, Samba smbd 3.X–4.X |
| `445/tcp` | `open` | `netbios-ssn`, Samba smbd 3.X–4.X |

O resultado também mostrou o workgroup `WORKGROUP`.

Evidência: [resultado do Nmap para SMB](images/05-nmap-smb.png).

### Análise e mitigação

As portas abertas indicam que o serviço estava acessível na rede do laboratório. Recomenda-se desativar SMB quando não for necessário, restringir seu acesso a redes e hosts autorizados, manter o Samba atualizado e revisar compartilhamentos e permissões.

## 4. Enumeração de usuários SMB com enum4linux

Comando utilizado:

```bash
enum4linux -U 192.168.194.3
```

A saída identificou o workgroup `WORKGROUP` e listou diversas contas, incluindo `root`, `msfadmin`, `user`, `www-data`, `mysql`, `postgres`, `ftp` e outras contas de serviço.

Evidências:
- [início da enumeração](images/06-enum4linux-inicio.png);
- [lista de usuários — parte 1](images/07-enum4linux-usuarios.png);
- [lista de usuários — parte 2](images/08-enum4linux-listagem.png).

**Interpretação:** a enumeração identificou nomes de contas disponibilizados pelo serviço. Isso não significa que as respectivas senhas foram descobertas ou que todas as contas permitem login remoto.

### Relação com password spraying

A enumeração pode ajudar um auditor autorizado a compreender quais contas existem, mas **não foi realizado password spraying neste projeto**. Não há evidência de tentativas de autenticação SMB com uma senha comum contra várias contas. O resultado documentado limita-se à enumeração.

### Recomendações

- restringir SMB por firewall e segmentação;
- desabilitar contas e compartilhamentos desnecessários;
- aplicar privilégio mínimo e revisar permissões;
- utilizar senhas fortes e autenticação adequada;
- monitorar falhas e padrões anormais de autenticação;
- manter o Samba e o sistema operacional atualizados.

## 5. Conclusão

O laboratório permitiu observar, de forma controlada, como credenciais fracas podem comprometer um serviço FTP, como um formulário web vulnerável pode expor más práticas de implementação e como o SMB pode revelar informações sobre contas locais.

Os testes documentados foram:

- auditoria FTP com Medusa e validação manual;
- inspeção do módulo e do código-fonte do DVWA;
- identificação das portas SMB com Nmap;
- enumeração de usuários SMB com enum4linux.

As evidências não demonstram automação de força bruta no formulário web nem password spraying em SMB. Esses itens foram mantidos como limites do escopo executado, sem apresentar atividades não realizadas como concluídas.

## Ferramentas e referências

- [Kali Linux](https://www.kali.org/)
- [Medusa](http://www.foofus.net/jmk/medusa/medusa.html)
- [DVWA](https://github.com/digininja/DVWA)
- [Nmap](https://nmap.org/book/)
- [enum4linux](https://github.com/CiscoCXSecurity/enum4linux)

---

**Projeto acadêmico — DIO | Segurança da Informação**

Adicione aqui seu nome, turma/formação e a data de conclusão, se desejar.
