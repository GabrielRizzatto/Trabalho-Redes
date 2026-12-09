# Documentação das configurações – Laboratório de Redes G07RC2

## 1. Ambiente de rede

O laboratório foi realizado em máquinas virtuais utilizando Debian no VirtualBox.

Foram definidos os seguintes endereços:

| Equipamento | Endereço IP |
|---|---|
| Servidor Debian (DNS e Web) | `172.16.0.1` |
| Servidor de e-mail (Mail) | `172.16.0.2` |
| Rede | `172.16.0.0/16` |
| Máscara | `255.255.0.0` |
| Domínio | `g07rc2.com.br` |

No servidor Debian, foram identificadas duas interfaces de rede:

- `enp0s3`: `10.0.2.15` (interface NAT do VirtualBox).
- `enp0s8`: `172.16.0.1` (rede interna do laboratório).

## 2. Configuração do serviço DNS – BIND9

Foi utilizado o BIND9 para implementar o serviço DNS responsável pela resolução dos nomes do domínio `g07rc2.com.br`.

### 2.1. Configuração da zona direta

Foi criado e configurado o arquivo:

`/etc/bind/db.g07rc2.com.br`

Nesse arquivo foram definidos os registros DNS:

| Registro | Nome | Endereço ou destino |
|---|---|---|
| NS | `g07rc2.com.br` | `debian.g07rc2.com.br` |
| A | `g07rc2.com.br` | `172.16.0.1` |
| A | `debian.g07rc2.com.br` | `172.16.0.1` |
| A | `www.g07rc2.com.br` | `172.16.0.1` |
| A | `intranet.g07rc2.com.br` | `172.16.0.1` |
| A | `mail.g07rc2.com.br` | `172.16.0.2` |
| MX | `g07rc2.com.br` | `mail.g07rc2.com.br` |

O registro MX foi configurado com prioridade 10, direcionando as mensagens do domínio ao servidor de e-mail.

### 2.2. Configuração da zona reversa

Foi criado o arquivo:

`/etc/bind/db.172.rev`

A zona reversa foi configurada para a rede `172.16.0.0/16`, permitindo relacionar endereços IP aos respectivos nomes de domínio.

Foram adicionados os registros PTR:

- `172.16.0.1` → `debian.g07rc2.com.br`
- `172.16.0.2` → `mail.g07rc2.com.br`

### 2.3. Configuração do BIND9

O arquivo `/etc/bind/named.conf.local` foi editado para declarar as duas zonas:

- Zona direta: `g07rc2.com.br`.
- Zona reversa: `16.172.in-addr.arpa`.

Os arquivos foram validados utilizando:

```bash
named-checkzone g07rc2.com.br /etc/bind/db.g07rc2.com.br
```

```bash
named-checkzone 16.172.in-addr.arpa /etc/bind/db.172.rev
```

Ambos apresentaram resultado `OK`.

Após as alterações, o serviço foi recarregado:

```bash
systemctl reload bind9
```

### 2.4. Configuração do resolvedor DNS local

O arquivo `/etc/resolv.conf` foi editado para utilizar o próprio servidor Debian como resolvedor DNS:

```text
nameserver 127.0.0.1
```

Inicialmente, o arquivo apontava para `192.168.3.1`, o que impedia a resolução correta dos nomes internos do laboratório.

### 2.5. Testes DNS

Foram utilizadas consultas com o comando `dig`, por exemplo:

```bash
dig @127.0.0.1 intranet.g07rc2.com.br
```

Também foram realizadas consultas aos registros A, MX e PTR, além de testes com nomes inexistentes para verificar a resposta NXDOMAIN.

## 3. Configuração do servidor Web – Apache

Foi utilizado o Apache2 para disponibilizar dois sites diferentes no mesmo servidor e endereço IP.

Foram criados dois diretórios:

- `/var/www/www.g07rc2.com.br`
- `/var/www/intranet.g07rc2.com.br`

Cada diretório recebeu seu próprio arquivo `index.html`, com conteúdo específico.

### 3.1. Configuração dos Virtual Hosts

Foram criados dois arquivos de configuração:

- `/etc/apache2/sites-available/www.g07rc2.com.br.conf`
- `/etc/apache2/sites-available/intranet.g07rc2.com.br.conf`

Os Virtual Hosts foram configurados para que cada domínio apresentasse seu próprio conteúdo, mesmo utilizando o mesmo endereço IP.

Os sites foram habilitados com:

```bash
a2ensite www.g07rc2.com.br.conf
```

```bash
a2ensite intranet.g07rc2.com.br.conf
```

O site padrão do Apache foi desabilitado:

```bash
a2dissite 000-default.conf
```

A configuração foi conferida com:

```bash
apache2ctl -S
```

O comando confirmou o reconhecimento dos dois Virtual Hosts.

### 3.2. Configuração de HTTPS

Foi habilitado o módulo SSL do Apache:

```bash
a2enmod ssl
```

Também foi habilitado o módulo rewrite:

```bash
a2enmod rewrite
```

Foi utilizada a ferramenta OpenSSL para criar uma autoridade certificadora local (CA), responsável por assinar o certificado utilizado pelo servidor.

Foram criados os seguintes arquivos no diretório `/etc/apache2/ssl/`:

- `ca.key`: chave privada da autoridade certificadora.
- `ca.crt`: certificado público da autoridade certificadora.
- `server.key`: chave privada do servidor Web.
- `server.csr`: solicitação de assinatura do certificado.
- `server.crt`: certificado do servidor assinado pela CA.
- `server.ext`: arquivo com as extensões do certificado.

A CA foi criada com:

```bash
openssl genrsa -out /etc/apache2/ssl/ca.key 4096
```

```bash
openssl req -x509 -new -nodes -key /etc/apache2/ssl/ca.key -sha256 -days 3650 -out /etc/apache2/ssl/ca.crt
```

Em seguida, foi criada a chave privada do servidor:

```bash
openssl genrsa -out /etc/apache2/ssl/server.key 2048
```

Foi gerada a solicitação de assinatura:

```bash
openssl req -new -key /etc/apache2/ssl/server.key -out /etc/apache2/ssl/server.csr
```

O certificado foi configurado para reconhecer os dois nomes de domínio:

- `www.g07rc2.com.br`
- `intranet.g07rc2.com.br`

Esses nomes foram adicionados ao campo Subject Alternative Name (SAN), no arquivo `server.ext`.

O certificado do servidor foi assinado pela autoridade certificadora local utilizando:

```bash
openssl x509 -req -in /etc/apache2/ssl/server.csr -CA /etc/apache2/ssl/ca.crt -CAkey /etc/apache2/ssl/ca.key -CAcreateserial -out /etc/apache2/ssl/server.crt -days 365 -sha256 -extfile /etc/apache2/ssl/server.ext -extensions server_cert
```

### 3.3. Configuração dos Virtual Hosts HTTPS

Os dois sites foram configurados para aceitar conexões HTTPS pela porta 443, utilizando o mesmo certificado e a respectiva chave privada.

Os arquivos de configuração receberam as diretivas:

```apache
SSLEngine on
SSLCertificateFile /etc/apache2/ssl/server.crt
SSLCertificateKeyFile /etc/apache2/ssl/server.key
```

### 3.4. Redirecionamento HTTP para HTTPS

Foi configurado o redirecionamento permanente das conexões HTTP para HTTPS nos dois sites.

No Virtual Host da porta 80, foram utilizadas as diretivas:

```apache
Redirect permanent / https://www.g07rc2.com.br/
```

Para a intranet:

```apache
Redirect permanent / https://intranet.g07rc2.com.br/
```

Os testes realizados com `curl -I` retornaram o código HTTP `301 Moved Permanently`, confirmando o redirecionamento.

### 3.5. Instalação da autoridade certificadora no sistema

Para que o Debian confiasse no certificado emitido pela CA local, o certificado público foi copiado para o diretório de autoridades certificadoras confiáveis:

```bash
cp /etc/apache2/ssl/ca.crt /usr/local/share/ca-certificates/g07rc2-ca.crt
```

Depois foi executado:

```bash
update-ca-certificates
```

Com isso, foi possível testar os sites com HTTPS sem utilizar a opção `-k` do curl, confirmando a confiança do certificado no próprio servidor Debian.

## 4. Configuração dos logs do Apache

Foram configurados arquivos de log separados para os dois sites.

No site público:

- `www_access.log`: registra os acessos.
- `www_error.log`: registra os erros.

Na intranet:

- `intranet_access.log`: destinado aos registros de acesso.
- `intranet_error.log`: registra os erros.

Os arquivos foram configurados por meio das diretivas `ErrorLog` e `CustomLog` nos respectivos Virtual Hosts.

### 4.1. Teste de falha HTTP

Para demonstrar o funcionamento dos registros, foi realizada uma requisição a uma página inexistente:

```bash
curl -I https://www.g07rc2.com.br/pagina-inexistente
```

O servidor retornou:

```text
HTTP/1.1 404 Not Found
```

A ocorrência foi localizada no arquivo de acesso do site público:

```bash
tail -n 10 /var/log/apache2/www_access.log
```

O registro permitiu identificar a requisição, o endereço de origem, o horário, o caminho solicitado e o código de resposta HTTP 404.

## 5. Configuração do serviço DHCP

O serviço DHCP foi configurado no servidor Debian utilizando o pacote `isc-dhcp-server`.

O serviço foi verificado com:

```bash
systemctl status isc-dhcp-server
```

O resultado apresentado foi `active (running)`, indicando que o serviço estava em execução.

O arquivo de configuração utilizado foi:

`/etc/dhcp/dhcpd.conf`

Foi identificada a seguinte configuração para a rede do laboratório:

```conf
subnet 172.16.0.0 netmask 255.255.0.0 {
    range 172.16.0.100 172.16.0.200;
    option subnet-mask 255.255.0.0;
    option domain-name-servers 172.16.0.1;
    option domain-search "g07rc2.com.br";
    option routers 172.16.0.1;
    option broadcast-address 172.16.255.255;
}
```

Essa configuração define:

- Faixa de endereços IP: `172.16.0.100` até `172.16.0.200`.
- Máscara de rede: `255.255.0.0`.
- Servidor DNS: `172.16.0.1`.
- Domínio de pesquisa: `g07rc2.com.br`.
- Gateway: `172.16.0.1`.
- Endereço de broadcast: `172.16.255.255`.

A sintaxe do arquivo foi validada com:

```bash
dhcpd -t -cf /etc/dhcp/dhcpd.conf
```

A validação foi concluída sem erros.

## 6. Testes gerais realizados

Durante a configuração dos serviços, foram utilizados os seguintes comandos:

| Comando | Finalidade |
|---|---|
| `systemctl status bind9` | Verificar o serviço DNS |
| `systemctl status apache2` | Verificar o serviço Web |
| `systemctl status isc-dhcp-server` | Verificar o serviço DHCP |
| `named-checkzone` | Validar as zonas DNS |
| `dig` | Testar consultas DNS |
| `apache2ctl -S` | Conferir os Virtual Hosts |
| `apache2ctl configtest` | Validar a configuração do Apache |
| `curl -I` | Testar respostas HTTP e HTTPS |
| `tail` | Consultar os registros dos logs |
| `dhcpd -t -cf` | Validar a configuração DHCP |

## 7. Situação final e pontos pendentes

Ao final das configurações, foram obtidos os seguintes resultados:

- DNS direto e reverso configurados e validados.
- Registros A, MX e PTR adicionados.
- Apache configurado com dois Virtual Hosts.
- Sites público e intranet disponibilizados no mesmo servidor.
- Certificado HTTPS emitido por uma autoridade certificadora local.
- Certificado instalado como confiável no Debian.
- Redirecionamento HTTP para HTTPS configurado nos dois sites.
- DHCP em execução e configuração validada.
- Falha HTTP 404 gerada e identificada no log de acesso do site público.

Alguns pontos ainda precisam de atenção:

1. **Autenticação da intranet:** a configuração de autenticação básica foi iniciada, mas não foi concluída. Portanto, a proteção por usuário e senha ainda precisa ser implementada e testada.
2. **Log de acesso da intranet:** a diretiva `CustomLog` está presente na configuração, mas o arquivo `intranet_access.log` não foi criado durante os testes. É necessário investigar essa questão.
3. **Teste DHCP em cliente:** a configuração do servidor foi validada, mas ainda é necessário confirmar em uma máquina cliente a obtenção automática de endereço IP, gateway e DNS.
4. **Confiança da CA nos clientes:** a autoridade certificadora foi instalada no servidor Debian. Para que outros computadores reconheçam o certificado sem avisos, também será necessário importar o certificado público da CA nesses clientes.

## 8. Conclusão

Foram implementados os principais serviços de infraestrutura de rede do laboratório, incluindo DNS, servidor Web com HTTPS e DHCP, com seus respectivos arquivos de configuração e testes de funcionamento.
