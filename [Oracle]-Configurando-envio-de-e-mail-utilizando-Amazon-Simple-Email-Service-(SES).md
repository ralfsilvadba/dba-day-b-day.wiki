Recentemente ocorreu a necessidade configurar o envio de e-mail através do pacote UTL_SMTP do Oracle utilizando o Amazon Simple Email Service(SES) e estou deixando o procedimento aqui. Neste procedimento não abordo como efetuar a configuração do SES e de suas necessidades para uso. Este procedimento foi realizado no Oracle 12.1.0.2.

Resumo do procedimento

1. Criar um diretório para armazenar a Wallet;
2. Criar uma Wallet utilizando o orapki para armazenar o certificado;
3. Baixar o certificado da Amazon;
4. Adicionar o certificado confiável na Wallet;
5. Validar a inclusão do certificado na Wallet;
6. Adicionar o host no Network ACL;
7. Testar a implementação.


#### 1. Criar um diretório para armazenar a Wallet
````
mkdir -p $ORACLE_HOME/owm/wallets/oracle/aws-ses
````

#### 2. Criar uma Wallet utilizando o orapki para armazenar o certificado.
Utilizando o comando abaixo efetuamos a criação da Wallet onde será necessário informar uma senha definida por você.
````
orapki wallet create -wallet $ORACLE_HOME/owm/wallets/oracle/aws-ses -auto_login
````

#### 3. Baixar o certificado da Amazon.
Através do link abaixo encontramos a lista de certificados confiáveis da Amazon, no quadro **Root CAs** na coluna **Self-Signed Certificate** podemos baixar o certificado no formato DER que por sua vez é um arquivo *.cer, neste procedimento eu utilizei o certificado com o **Distinguished Name** igual a **CN=Amazon Root CA 1,O=Amazon,C=US**. Após o download é necessário enviar o arquivo *.cer para o servidor no qual foi criado a Wallet.

#### 4. Adicionar o certificado confiável na Wallet
`````
orapki wallet add -wallet $ORACLE_HOME/owm/wallets/oracle/aws-ses -trusted_cert -cert AmazonRootCA1.cer
`````

#### 5. Validar a inclusão do certificado na Wallet;
````
orapki wallet display -wallet $ORACLE_HOME/owm/wallets/oracle/aws-ses

O resultado deve ser semelhante a este

Oracle PKI Tool : Version 12.1.0.2
Copyright (c) 2004, 2014, Oracle and/or its affiliates. All rights reserved.

Enter wallet password:   
Requested Certificates: 
User Certificates:
Trusted Certificates: 
Subject:        CN=Amazon Root CA 1,O=Amazon,C=US
````

#### 6. Adicionar o host no Network ACL
Neste ponto é necessário saber qual o host responsável pelo o envio de e-mail na Amazon, essa informação pode ser coletada no ato da configuração do serviço e deve ser incluído no parametro **host** conforme demonstrado abaixo.
````
set serveroutput on
begin
   dbms_network_acl_admin.append_host_ace
   (
      host       => 'email-smtp.us-east-1.amazonaws.com',
      lower_port => null,
      upper_port => null,
      ace => xs$ace_type(
         privilege_list => xs$name_list('smtp'),
         principal_name => 'SMTP',
         principal_type => xs_acl.ptype_db
      )
   );
exception when others then
   dbms_output.put_line('Error while granting ACL :'|| sqlerrm);
end;
/
````

#### 7. Testar a implementação
Para testar a implementação irei utilizar um bloco anônimo encontrado em um post do Jared Still no blog da Pythian, o link do post também pode ser encontrado na referência deste procedimento. Neste passo necessitamos saber as credenciais de acesso, host do e-mail, caminho onde se encontra a Wallet criada e sua senha.
````
—-prototype for utl_smtp usage with Amazon AWS SES (Simple Email Service)
—-Basics on How to use UTL_SMTP (Doc ID 106513.1)
—-How to Send an Email Using SMTP over an SSL Connection (Doc ID 1323140.1)
—-https://docs.aws.amazon.com/ses/latest/DeveloperGuide/send-using-smtp-programmatically.html
set serveroutput on size unlimited
set term on feed on
DECLARE
  --AWS SES Host
   mailhost        VARCHAR2(64) := 'email-smtp.us-east-1.amazonaws.com';
  --email sender and recipient
   sender          VARCHAR2(64) := '<EMAIL_UTILIZADO_COMO_SENDER>';
   recipient       VARCHAR2(64) := '<EMAIL_QUE_RECEBERA_O_ENVIO_DE_TESTE>';
  --SES API Username and Password for AWS SES
  user_name       VARCHAR2(64) := '<USUARIO_SES_GERADO_A_PARTIR_DO_IAM>';
  user_pwd        VARCHAR2(64) := '<SENHA_DO_USUARIO_ACIMA>';
  -- structure/record returned for new connections
   mail_connection utl_smtp.connection;
  -- structure/record returned by several of the UTL_SMTP functions
   smtp_reply  utl_smtp.reply;
  -- wallet created from output of openssl cmd
  -- openssl s_client -host email-smtp.us-east-1.amazonaws.com -port 587 -prexit -showcerts -crlf -starttls smtp
   wallet_loc      VARCHAR2(100) := 'file:/u01/app/oracle/product/12.1.0.2/dbhome_1/owm/wallets/oracle/aws-ses';
   wallet_pwd      VARCHAR2(20) := '<SENHA_DA_WALLET>';
   procedure show_reply ( header_in varchar2, reply_rec_in utl_smtp.reply)
   is
   begin
      dbms_output.put_line('============ ' || header_in || ' ===============' );
      dbms_output.put_line('Code: ' || to_char(reply_rec_in.code));
      dbms_output.put_line('Text: ' || reply_rec_in.text);
   end;
BEGIN
  --Make a secure connection using the SSL port configured with your SMTP server
  --Note The sample code here uses the default of 465 but check your SMTP server settings
begin
  mail_connection := utl_smtp.open_connection
  (
    host                          => mailhost,
    -- port must be one of 25, 465 or 587
    -- I do not yet know the difference between ports
    -- so far only 587 works with what has been configured
    port                          => 587,
    wallet_path                   => wallet_loc,
    wallet_password               => wallet_pwd,
    secure_connection_before_smtp => FALSE
  );
exception when others then
  dbms_output.put_line('Error in creating connection: '|| sqlerrm);
  raise;
end;
begin
   show_reply('Starting TLS', utl_smtp.starttls(mail_connection));
exception when others then
  dbms_output.put_line('Error in starting TLS: '|| sqlerrm);
  raise;
end;
  -- Call the Auth procedure to authorized a user for access to the mail server
  -- Schemes should be set appropriatelty for your mail server
  -- See the UTL_SMTP documentation for a list of constants and meanings
begin
   show_reply (
      'Authorizing',
      UTL_SMTP.AUTH(
         c        => mail_connection,
         username => user_name,
         password => user_pwd,
         schemes  => 'LOGIN'
      )
   );
exception when others then
  dbms_output.put_line('Error in authentication: '|| sqlerrm);
  raise;
end;
begin
  -- Set up and make the the basic smtp calls to send a test email
  show_reply( 'Helo', utl_smtp.helo(mail_connection, mailhost));
  show_reply( 'Mail', utl_smtp.mail(mail_connection, sender));
  show_reply( 'Rcpt', utl_smtp.rcpt(mail_connection, recipient));
  show_reply( 'Open Data', utl_smtp.open_data(mail_connection));
  utl_smtp.write_data(mail_connection, 'This is a test message using SSL with SMTP.' || chr(13));
  utl_smtp.write_data(mail_connection, 'This test requires an Oracle Wallet be properly configured.' || chr(13));
  show_reply( 'Close Data', utl_smtp.close_data(mail_connection));
  show_reply( 'Quit', utl_smtp.quit(mail_connection));
exception when others then
  dbms_output.put_line('Error in sending: '|| sqlerrm);
  raise;
end;
exception when others then
  dbms_output.put_line('Error in the anonymous plsql block: '|| sqlerrm);
end;
/
````
A bloco anônimo acima deve informar se todos os pontos foram configurados corretamente. Caso nenhuma problema seja encontrado devemos ter um resultado parecido com o texto abaixo.
````
============ Starting TLS ===============
Code: 220
Text: Ready to start TLS
============ Authorizing ===============
Code: 235
Text: Authentication successful.
============ Helo ===============
Code: 250
Text: email-smtp.amazonaws.com
============ Mail ===============
Code: 250
Text: Ok
============ Rcpt ===============
Code: 250
Text: Ok
============ Open Data ===============
Code: 354
Text: End data with <CR><LF>.<CR><LF>
============ Close Data ===============
Code: 250
Text: Ok 010001735d3f924a-6336c0ee-f998-400f-9be6-8fd64e77f6e0-000000
============ Quit ===============
Code: 221
Text: Bye
````

### Referências
https://blog.pythian.com/oracle-and-amazon-simple-email-service/

https://docs.aws.amazon.com/ses/latest/DeveloperGuide/smtp-connect.html

**Basics on How to use UTL_SMTP (Doc ID 106513.1)**

**How to Send an Email Using SMTP over an SSL Connection (Doc ID 1323140.1)**