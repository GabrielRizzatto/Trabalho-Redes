# Guia de Reconstrução – Servidor de Correio Eletrônico (Postfix + Dovecot)

Este documento descreve os passos necessários para reconstruir o serviço de envio (SMTP) e recebimento (IMAP) de e-mails no ambiente de rede `g07rc2.com.br`, utilizando **Debian 12**.

> **Nota de segurança:** Este guia não contém senhas, hashes ou chaves privadas. As credenciais das contas de teste devem ser definidas localmente durante a criação dos usuários.

---

## 1. Pré-requisitos de Rede e Infraestrutura

Antes de iniciar a configuração do correio eletrônico, garanta que a máquina virtual `Debian-Mail` possua os seguintes parâmetros:

* **Sistema Operacional:** Debian 12
* **Hostname:** `mail.g07rc2.com.br`
* **Endereço IPv4:** `172.16.0.2/16` (estático)
* **Gateway:** `172.16.0.1`
* **Servidor DNS interno:** `172.16.0.1` (com registro `A` para `mail.g07rc2.com.br` apontando para `172.16.0.2` e registro `MX` para `g07rc2.com.br` apontando para `10 mail.g07rc2.com.br.`)

---

## 2. Configuração de Resolução DNS na VM `mail`

Configure o `/etc/resolv.conf` para utilizar o servidor DNS interno da rede como primário:

```bash
printf "nameserver 172.16.0.1\nnameserver 8.8.8.8\n" > /etc/resolv.conf
```

Valide a resolução do registro MX:

```bash
dig MX g07rc2.com.br +short
```

*Resultado esperado:* `10 mail.g07rc2.com.br.`

---

## 3. Instalação dos Pacotes

Atualize os repositórios e instale o **Postfix** e o **Dovecot** (com suporte a IMAP):

```bash
apt update
apt install -y postfix dovecot-core dovecot-imapd
```

Durante a instalação do Postfix (caso o assistente seja exibido):
* Selecione **Internet Site** (Site da Internet).
* Em *System mail name*, informe: `g07rc2.com.br`.

---

## 4. Criação das Contas de E-mail

Crie os usuários locais que serão utilizados para os testes de envio e recebimento. As senhas serão solicitadas interativamente:

```bash
adduser conta1
adduser conta2
```

---

## 5. Configuração do Postfix (SMTP / Submissão)

### 5.1. Parâmetros principais (`/etc/postfix/main.cf`)

Configure o domínio, o destino local (`mydestination`), o formato `Maildir` e a autenticação SASL via Dovecot:

```bash
postconf -e "myhostname = mail.g07rc2.com.br"
postconf -e "mydomain = g07rc2.com.br"
postconf -e "mydestination = \$myhostname, g07rc2.com.br, mail.g07rc2.com.br, localhost.g07rc2.com.br, localhost"
postconf -e "mynetworks = 172.16.0.0/16, 127.0.0.0/8 [::ffff:127.0.0.0]/104 [::1]/128"
postconf -e "inet_interfaces = all"
postconf -e "inet_protocols = all"
postconf -e "home_mailbox = Maildir/"

# Autenticação SASL integrada ao Dovecot
postconf -e "smtpd_sasl_auth_enable = yes"
postconf -e "smtpd_sasl_type = dovecot"
postconf -e "smtpd_sasl_path = private/auth"
postconf -e "smtpd_sasl_security_options = noanonymous"
postconf -e "broken_sasl_auth_clients = yes"
postconf -e "smtpd_tls_auth_only = yes"

# Restrições de relay
postconf -e "smtpd_relay_restrictions = permit_mynetworks permit_sasl_authenticated defer_unauth_destination"
```

*(Nota: por padrão no Debian, o Postfix utiliza o certificado autoassinado `ssl-cert-snakeoil` para TLS. Caso deseje utilizar certificados emitidos pela CA interna, aponte `smtpd_tls_cert_file` e `smtpd_tls_key_file` para os respectivos arquivos.)*

### 5.2. Habilitação da porta 587 (`submission`) em `/etc/postfix/master.cf`

Edite `/etc/postfix/master.cf` e descomente (ou adicione) o bloco `submission` para permitir o envio autenticado na porta TCP `587`:

```text
submission inet n       -       y       -       -       smtpd
  -o syslog_name=postfix/submission
  -o smtpd_tls_security_level=encrypt
  -o smtpd_sasl_auth_enable=yes
  -o smtpd_tls_auth_only=yes
  -o smtpd_recipient_restrictions=permit_sasl_authenticated,reject
```

### 5.3. Sincronização do DNS no ambiente *chroot* do Postfix

Copie o `/etc/resolv.conf` para dentro do diretório *chroot* do Postfix:

```bash
cp /etc/resolv.conf /var/spool/postfix/etc/resolv.conf
```

---

## 6. Configuração do Dovecot (IMAP e Socket SASL)

### 6.1. Formato da caixa postal (`/etc/dovecot/conf.d/10-mail.conf`)

Altere a diretiva `mail_location` para utilizar o formato `Maildir`, alinhado ao Postfix:

```text
mail_location = maildir:~/Maildir
```

### 6.2. Socket de autenticação para o Postfix (`/etc/dovecot/conf.d/10-master.conf`)

Dentro do bloco `service auth { ... }`, configure o `unix_listener` para o Postfix:

```text
  # Postfix smtp-auth
  unix_listener /var/spool/postfix/private/auth {
    mode = 0660
    user = postfix
    group = postfix
  }
```

---

## 7. Validação e Reinicialização dos Serviços

Valide as configurações e reinicie ambos os serviços:

```bash
doveconf -n > /dev/null && systemctl restart dovecot
postfix check && systemctl restart postfix
```

Verifique se o *socket* SASL foi criado com as permissões corretas e se o `mail_location` está ativo:

```bash
ls -la /var/spool/postfix/private/auth
doveconf mail_location
systemctl is-active postfix dovecot
```

*Resultados esperados:*
* Socket exibido como `srw-rw---- 1 postfix postfix ... /var/spool/postfix/private/auth`.
* `mail_location = maildir:~/Maildir`.
* Ambos os serviços retornando `active`.

---

## 8. Configuração do Cliente (Mozilla Thunderbird)

Na estação cliente (`Debian-Cliente`, IP `172.16.0.50`), configure as contas `conta1@g07rc2.com.br` e `conta2@g07rc2.com.br` com os seguintes parâmetros:

* **Servidor de Entrada (IMAP):**
  * Servidor: `mail.g07rc2.com.br`
  * Porta: `143` (STARTTLS) ou `993` (SSL/TLS)
  * Autenticação: Normal password
  * Usuário: `conta1` (ou `conta2`)
* **Servidor de Saída (SMTP):**
  * Servidor: `mail.g07rc2.com.br`
  * Porta: `587`
  * Segurança: STARTTLS
  * Autenticação: Normal password
  * Usuário: `conta1` (ou `conta2`)

*Dica de configuração no Thunderbird:* Em **Account Settings > Server Settings**, defina a opção de exclusão (*When I delete a message*) para remover a mensagem diretamente, evitando conflitos com pastas de lixeira não mapeadas no IMAP.

---

## 9. Testes de Validação

1. Envie um e-mail de `conta1@g07rc2.com.br` para `conta2@g07rc2.com.br` pelo Thunderbird.
2. Verifique o recebimento na **Inbox** da `conta2@g07rc2.com.br`.
3. No servidor `mail`, confirme a entrega no sistema de arquivos e nos logs:

```bash
ls -la /home/conta2/Maildir/new /home/conta2/Maildir/cur
journalctl -u postfix -u dovecot -n 40 --no-pager
```

Procure nos logs pelas confirmações de autenticação (`sasl_username=conta1`), entrega local (`status=sent (delivered to maildir)`) e leitura IMAP (`imap-login: Login: user=<conta2>`).