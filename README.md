# Laboratório de Brute Force com Kali Linux e Medusa

## Sobre o Projeto

Este projeto foi desenvolvido como parte do desafio prático da Digital Innovation One (DIO), com o objetivo de estudar e compreender ataques de força bruta (*Brute Force*), técnicas de enumeração e medidas de proteção em ambientes controlados.

Foram utilizadas as ferramentas Kali Linux, Medusa, Nmap e Enum4linux, juntamente com a máquina virtual Metasploitable 2 e a aplicação DVWA.

Todos os testes foram realizados em ambiente de laboratório, utilizando máquinas virtuais isoladas.

## Objetivos

- Compreender o funcionamento de ataques de força bruta.
- Utilizar o Medusa para auditoria de autenticação FTP.
- Analisar vulnerabilidades em aplicações web.
- Identificar serviços SMB e realizar enumeração de usuários.
- Conhecer medidas de prevenção contra ataques de autenticação.
- Documentar os procedimentos e resultados obtidos.

## Ambiente Utilizado

| Componente | Descrição |
|---|---|
| Sistema operacional principal | Windows 10 |
| Virtualização | Oracle VirtualBox |
| Máquina atacante | Kali Linux |
| Máquina vulnerável | Metasploitable 2 |
| Aplicação web | DVWA |
| Ferramenta de força bruta | Medusa |
| Enumeração de serviços | Nmap |
| Enumeração SMB | Enum4linux |

### Configuração de rede

As máquinas virtuais foram configuradas utilizando uma rede Host-Only no VirtualBox, permitindo a comunicação entre elas em ambiente isolado.

**Endereço IP do Metasploitable 2:** `192.168.194.3`

## Estrutura do Repositório

```text
lab-brute-force-kali-medusa/
├── README.md
└── images/
    ├── 01-medusa-ftp.png
    ├── 02-validacao-ftp.png
    ├── 03-dvwa-brute-force.png
    ├── 04-dvwa-codigo-fonte.png
    ├── 05-nmap-smb.png
    ├── 06-enum4linux-inicio.png
    ├── 07-enum4linux-usuarios.png
    ├── 08-enum4linux-listagem.png
    ├── 09-configuracao-kali.png
    ├── 10-configuracao-metasploitable.png
    └── 11-wordlist-senhas.png
```

## 1. Teste de força bruta no FTP com Medusa

O primeiro teste teve como objetivo verificar a resistência da autenticação FTP utilizando uma pequena wordlist criada manualmente.

### Criação da wordlist

Foi criado o arquivo `senhas.txt` no Kali Linux.

Comando utilizado:

```bash
nano senhas.txt
```

Conteúdo da wordlist:

```text
123456
password
msfadmin
```

### Execução do teste

Comando utilizado:

```bash
medusa -h 192.168.194.3 -u msfadmin -P senhas.txt -M ftp
```

### Resultado

O Medusa identificou uma combinação válida de usuário e senha:

- Usuário: `msfadmin`
- Senha: `msfadmin`
- Serviço: FTP
- Resultado: autenticação bem-sucedida.

O teste demonstrou como senhas fracas ou padrões conhecidos podem comprometer a segurança de serviços de autenticação.

### Validação do acesso FTP

Após identificar as credenciais, foi realizada a validação manual:

```bash
ftp 192.168.194.3
```

O acesso foi confirmado com sucesso, demonstrando que as credenciais identificadas eram válidas.

## 2. Análise do DVWA – Brute Force

O DVWA (Damn Vulnerable Web Application) foi utilizado para estudar vulnerabilidades relacionadas à autenticação em aplicações web.

Foi acessada a seção **Brute Force** da aplicação.

### Análise do código-fonte

Foi utilizada a opção View Source para analisar a implementação do formulário.

Durante a análise, foram identificados pontos importantes:

- Utilização do método GET para receber os dados.
- Transformação da senha utilizando MD5.
- Consulta ao banco de dados para validar as credenciais.
- Ausência de mecanismos evidentes de limitação de tentativas no código analisado.

Trecho observado no código:

```php
$user = $_GET['username'];
$pass = $_GET['password'];
$pass = md5($pass);
```

A análise permitiu compreender como uma implementação inadequada de autenticação pode facilitar ataques.

**Observação:** nesta etapa foi realizada a análise da aplicação e do código-fonte. Não foi documentada uma execução automatizada de força bruta contra o formulário.

## 3. Identificação de serviços com Nmap

Foi utilizada a ferramenta Nmap para identificar os serviços disponíveis na máquina Metasploitable 2.

Comando utilizado:

```bash
nmap -p 139,445 -sV 192.168.194.3
```

### Resultado

Foram identificadas as seguintes portas:

| Porta | Serviço | Resultado |
|---|---|---|
| 139/tcp | NetBIOS-SSN | Aberta |
| 445/tcp | SMB | Aberta |

A identificação dessas portas permitiu avançar para a etapa de enumeração SMB.

## 4. Enumeração de usuários SMB com Enum4linux

Foi utilizada a ferramenta Enum4linux para identificar informações disponíveis no serviço SMB da máquina vulnerável.

Comando utilizado:

```bash
enum4linux -U 192.168.194.3
```

Durante o procedimento, foram identificados:

- Nome do grupo de trabalho: `WORKGROUP`.
- Informações do serviço SMB.
- Contas de usuários existentes no sistema.

Entre os usuários identificados estavam:

- root
- user
- msfadmin
- postgres
- mysql
- ftp
- daemon
- nobody

### Resultado

A enumeração demonstrou que informações de usuários podem ser expostas por serviços SMB mal configurados.

**Observação:** foi realizada a enumeração de usuários. O password spraying em SMB não foi executado nesta etapa do laboratório.

## 5. Evidências do Projeto

As capturas de tela dos procedimentos estão organizadas na pasta `images`.

### Configuração do ambiente

![Configuração do Kali Linux](images/09-configuracao-kali.png)

![Configuração do Metasploitable 2](images/10-configuracao-metasploitable.png)

### Testes e análises

![Ataque FTP com Medusa](images/01-medusa-ftp.png)

![Validação do acesso FTP](images/02-validacao-ftp.png)

![DVWA Brute Force](images/03-dvwa-brute-force.png)

![Código-fonte DVWA](images/04-dvwa-codigo-fonte.png)

![Identificação SMB com Nmap](images/05-nmap-smb.png)

![Enumeração SMB](images/06-enum4linux-inicio.png)

![Usuários identificados](images/07-enum4linux-usuarios.png)

![Listagem de usuários](images/08-enum4linux-listagem.png)

### Wordlist utilizada

![Wordlist senhas.txt](images/11-wordlist-senhas.png)

## 6. Medidas de Mitigação

Durante os estudos, foram identificadas algumas medidas importantes para prevenir ataques de força bruta:

- Utilizar senhas fortes e exclusivas.
- Implementar bloqueio temporário após várias tentativas inválidas.
- Utilizar autenticação multifator (MFA).
- Monitorar tentativas de login suspeitas.
- Desabilitar serviços desnecessários.
- Restringir o acesso ao SMB por meio de regras de firewall.
- Evitar exposição desnecessária de informações de usuários.
- Utilizar algoritmos modernos de hash de senhas, com salt, como Argon2id ou bcrypt.
- Implementar mecanismos de proteção em formulários de autenticação.

## 7. Aprendizados

Com a realização deste laboratório, foi possível compreender na prática:

- Como funciona um ataque de força bruta.
- Como utilizar o Medusa para testar autenticações FTP.
- Como criar e utilizar uma wordlist.
- Como validar credenciais identificadas.
- Como identificar serviços utilizando Nmap.
- Como realizar enumeração de usuários SMB.
- Como analisar o código-fonte de uma aplicação vulnerável.
- Como documentar testes e evidências técnicas.

O projeto também reforçou a importância de utilizar ambientes controlados para estudar vulnerabilidades e compreender como proteger sistemas contra ataques.

## Aviso de Segurança

Este projeto possui finalidade exclusivamente educacional.

Todos os testes foram realizados em máquinas virtuais configuradas para laboratório. As técnicas apresentadas não devem ser utilizadas contra sistemas, redes ou serviços sem autorização expressa dos responsáveis.

## Autor

**Kenji Caique**

Projeto desenvolvido como parte do desafio de cibersegurança da Digital Innovation One (DIO).

GitHub: https://github.com/KenjiCaique/lab-brute-force-kali-medusa

---

**#KaliLinux #Medusa #CyberSecurity #BruteForce #Nmap #SMB #DVWA #EthicalHacking #DIO**