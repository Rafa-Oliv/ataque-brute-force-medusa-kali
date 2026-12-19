# Simulando um Ataque de Brute Force de Senhas com Medusa e Kali Linux

Projeto prático desenvolvido para o desafio de código da **DIO**, com o objetivo de
simular cenários de ataque de força bruta em ambiente controlado e isolado,
utilizando **Kali Linux** e a ferramenta **Medusa**, contra alvos vulneráveis
(**Metasploitable 2** e **DVWA**), além de documentar as medidas de prevenção.

> ⚠️ **Aviso legal/ético:** todos os testes deste projeto foram realizados **exclusivamente**
> em máquinas virtuais próprias, em uma rede isolada (host-only), sem qualquer acesso à
> internet ou a sistemas de terceiros. Técnicas de força bruta nunca devem ser aplicadas
> contra sistemas sem autorização explícita.

## Objetivo

- Compreender ataques de força bruta em diferentes serviços (FTP, Web, SMB).
- Utilizar o Kali Linux e o Medusa para auditoria de segurança em ambiente controlado.
- Documentar processos técnicos de forma clara e estruturada.
- Reconhecer vulnerabilidades comuns e propor medidas de mitigação.

## Arquitetura do Laboratório

| Máquina        | Papel                | Sistema            | Rede                |
|----------------|-----------------------|---------------------|----------------------|
| Kali Linux     | Atacante (auditor)    | Kali Linux          | Host-only / Interna |
| Metasploitable 2 | Alvo vulnerável     | Linux (Ubuntu based)| Host-only / Interna |
| DVWA           | Alvo web vulnerável   | App web (PHP/MySQL) | Host-only / Interna |

As duas VMs (Kali e Metasploitable 2) foram criadas no **VirtualBox** e conectadas
por uma rede **host-only**, garantindo que o tráfego de ataque fique isolado da
rede real e da internet.

## 1. Configuração do Ambiente

*(preencha com o que você realmente fez)*

- [ ] VirtualBox instalado, com as VMs Kali Linux e Metasploitable 2.
- [ ] Rede host-only criada e configurada em ambas as VMs.
- [ ] Teste de conectividade entre as VMs (`ping`, `nmap`).
- [ ] DVWA configurado (na própria Metasploitable 2 ou em VM/container separado).

```bash
# Exemplo: descobrir o IP do alvo na rede host-only
ip a
ping -c 3 <IP_DO_ALVO>

# Exemplo: mapear portas e serviços abertos no alvo
nmap -sV <IP_DO_ALVO>
```

Evidência (rede/hosts): `images/01-ambiente-rede.png`

## 2. Criação de Wordlists

Wordlists simples foram criadas para simular listas de usuários e senhas comuns,
representativas de más práticas (senhas fracas, previsíveis ou reaproveitadas).

Arquivos: `wordlists/usuarios.txt`, `wordlists/senhas.txt`

```bash
# Exemplo de criação manual de wordlist de usuários
cat > wordlists/usuarios.txt << EOF
admin
msfadmin
user
root
test
EOF

# Exemplo de criação manual de wordlist de senhas
cat > wordlists/senhas.txt << EOF
123456
password
msfadmin
admin123
toor
EOF
```

Evidência: `images/02-wordlists.png`

## 3. Ataque de Força Bruta em FTP

*(preencha com o que você realmente executou)*

```bash
medusa -h <IP_DO_ALVO> -U wordlists/usuarios.txt -P wordlists/senhas.txt -M ftp
```

- Resultado observado:
- Credenciais válidas encontradas (se houver, em ambiente de laboratório):
- Observações:

Evidência: `images/03-ataque-ftp.png`

## 4. Ataque de Força Bruta em Formulário Web (DVWA)

*(preencha com o que você realmente executou)*

Identificação dos campos do formulário de login (usuário, senha, nome dos parâmetros,
mensagem de erro de login inválido) via inspeção do HTML/Burp/DevTools.

```bash
medusa -h <IP_DO_ALVO> -U wordlists/usuarios.txt -P wordlists/senhas.txt \
  -M http -m DIR:/dvwa/login.php -m FORM:"username=^USER^&password=^PASS^&Login=Login" \
  -m DENY_SIGNAL:"login.php"
```

> Ajuste os parâmetros do módulo `http`/`web-form` conforme a versão do Medusa e
> a estrutura real do formulário do DVWA utilizado.

- Resultado observado:
- Observações:

Evidência: `images/04-ataque-dvwa.png`

## 5. Enumeração SMB e Password Spraying

*(preencha com o que você realmente executou)*

```bash
# Enumeração de usuários via SMB
enum4linux -U <IP_DO_ALVO>
# ou
smbclient -L //<IP_DO_ALVO>/ -N

# Password spraying (poucas senhas, muitos usuários, evitando bloqueio de conta)
medusa -h <IP_DO_ALVO> -U wordlists/usuarios.txt -p 'SenhaComum123' -M smbnt
```

- Resultado observado:
- Observações:

Evidência: `images/05-smb-spray.png`

## 6. Validação de Acesso

*(preencha com o que você realmente fez: login com credenciais obtidas,
acesso a compartilhamento SMB, painel do DVWA, etc.)*

Evidência: `images/06-validacao-acesso.png`

## 7. Conceitos

**Brute force (força bruta):** tentativa sistemática de todas as combinações
possíveis de usuário/senha (ou de uma wordlist) até encontrar uma credencial válida.

**Password spraying:** variação do brute force em que se testa **uma senha comum**
contra **muitos usuários**, em vez de muitas senhas contra um usuário só — reduz o
risco de bloqueio de conta por tentativas excessivas no mesmo login.

**Dictionary attack (ataque de dicionário):** uso de uma lista pré-definida de
senhas prováveis (wordlist), em vez de combinações puramente aleatórias.

## 8. Recomendações de Mitigação

- Política de senhas fortes (tamanho mínimo, complexidade, proibição de senhas comuns).
- Autenticação multifator (MFA) em todos os serviços expostos.
- Bloqueio/atraso progressivo de conta após N tentativas falhas (account lockout).
- Rate limiting e CAPTCHA em formulários de login web.
- Desabilitar ou restringir serviços legados/sem criptografia (FTP, Telnet) por IP/VPN.
- Monitoramento e alertas de logs (SIEM) para múltiplas tentativas de login falhas.
- Segmentação de rede e princípio do menor privilégio para contas de serviço.
- Rotação de credenciais e eliminação de usuários/senhas padrão de fábrica.

## 9. Ferramentas Utilizadas

- **Kali Linux** — distribuição para testes de segurança.
- **Medusa** — ferramenta de força bruta paralela para múltiplos serviços.
- **Nmap** — varredura de portas e identificação de serviços.
- **Metasploitable 2** — máquina intencionalmente vulnerável.
- **DVWA (Damn Vulnerable Web Application)** — aplicação web intencionalmente vulnerável.
- **VirtualBox** — virtualização das VMs em rede host-only isolada.

## 10. Estrutura do Repositório

```
.
├── README.md
├── images/        # capturas de tela organizadas do processo
├── wordlists/      # wordlists de usuários e senhas utilizadas
└── scripts/        # scripts auxiliares (se houver)
```

## 11. Conclusão

*(escreva sua reflexão final: o que aprendeu, dificuldades encontradas,
e a importância de testar isso apenas em ambientes autorizados)*

## Referências

- [Kali Linux – Site Oficial](https://www.kali.org/)
- [DVWA – Damn Vulnerable Web Application](https://github.com/digininja/DVWA)
- [Medusa – Documentação](https://github.com/jmk-foofus/medusa)
- [Nmap – Manual Oficial](https://nmap.org/book/man.html)
