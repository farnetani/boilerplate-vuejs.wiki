# VSFTPD - Configuração Passo a Passo

## Melhor Tutorial:
https://www.digitalocean.com/community/tutorials/how-to-set-up-vsftpd-for-a-user-s-directory-on-ubuntu-16-04

## Outro Tutorial:
https://websiteforstudents.com/setup-vsftpd-ubuntu-17-04-17-10/


## Passos:

1. sudo apt-get install vsftpd

2. Arquivo de configuração: /etc/vsftpd.conf

3. vi /etc/vsftpd.conf, e deixar conforme abaixo

```
listen=YES
anonymous_enable=NO
write_enable=YES
dirmessage_enable=YES
use_localtime=YES
xferlog_enable=YES
connect_from_port_20=YES
ascii_upload_enable=YES
ascii_download_enable=YES
secure_chroot_dir=/var/run/vsftpd/empty
pam_service_name=vsftpd
rsa_cert_file=/etc/ssl/certs/ssl-cert-snakeoil.pem
rsa_private_key_file=/etc/ssl/private/ssl-cert-snakeoil.key
ssl_enable=NO

# Junior
user_sub_token=$USER
chroot_local_user=YES
chroot_list_enable=YES

# (default follows)
chroot_list_file=/etc/vsftpd.chroot_list
local_root=/home/$USER/ftp
ls_recurse_enable=YES
# para puxar a config do local_root de cada usuario
user_config_dir=/etc/vsftpd_user_conf

userlist_enable=YES
userlist_file=/etc/vsftpd.user_list
userlist_deny=NO
pasv_min_port=40000
pasv_max_port=50000

```

4. Ajustar o Firewall (ufw)

sudo ufw allow 20/tcp
sudo ufw allow 21/tcp
sudo ufw allow 990/tcp
sudo ufw allow 40000:50000/tcp
sudo ufw status

5. Adicionando um usuário

sudo adduser ftp_cliente

6. Preparando o diretório

sudo mkdir /home/ftp_cliente/ftp
sudo chown nobody:nogroup /home/ftp_cliente/ftp   (MUITO IMPORTANTE)
sudo chmod a-w /home/ftp_cliente/ftp

sudo ls -la /home/ftp_cliente/ftp

7. Preparando o diretório de upload (se for o caso)

sudo mkdir /home/ftp_cliente/ftp/upload
sudo chown ftp_cliente:ftp_cliente /home/ftp_cliente/ftp/upload

sudo ls -la /home/ftp_cliente/ftp

8. CASO queira dar permissão de escrita para alguns usuários em determinados diretórios

sudo chown clrecortes:clrecortes /home/ftp_cliente/ftp

## Aqui dará permissão de escrita para o usuário: clrecortes
sudo chmod u+w /home/ftp_cliente/ftp

## Aqui dará permissão de escrita para o grupo: clrecortes
sudo chmod g+w /home/ftp_cliente/ftp

## Aqui dará permissão para outros para escrita:
sudo chmod o+w /home/ftp_cliente/ftp

## Aqui dará TOTAL PERMISSÃO de escrita:
sudo chmod a+w /home/ftp_cliente/ftp

9. CONCEITOS IMPORTANTES:

No ftp, temos duas situações, uma que é a lista de usuários permitida para o acesso, então
sempre que adicionar um usuário novo, deve ser adicionado nessa lista: /etc/vsftpd.user_list. 

E a outra é a lista dos usuários que podem navegar nas pastas do linux (chroot), tem que estar 
o login deles cadastrado na lista: /etc/vsftpd.chroot_list

Independente disso, a permissão de escrita em determinado lugar vai se o usuário tem ou não
acesso, porém é perigoso dar acesso a chroot para outros usuários.

Seguindo esse raciocínio, uma excelente dica do site:
https://serverfault.com/questions/544850/create-new-vsftpd-user-and-lock-to-specify-home-login-directory

- Criar um usuário com o comando: 

useradd <nomedousuario>

- Mudar a senha: 

passwd <nomedousuario>

- Criar o diretório: /var/ftp
Fazer o bind do diretório:
- mount --bind /var/www/vhosts/domain.com/  /var/ftp/custom_name/
- Mudar o home do usuário:
usermod -d /var/ftp/custom_name/ nomedousuario

Assegurar que:
chroot_local_user=YES
chroot_list_enable=YES
chroot_list_file=/etc/vsftpd.chroot_list

- PULO DO GATO:
  chroot_local_user=YES no arquivo de configuração
  
  1. Criar um diretório chamado /etc/vsftpd_user_conf
  2. cd /etc/vsftpd_user_conf
  3. vi username
  4. Digitar: local_root=/home/ftp/username'
  
  
### FAZENDO:
mkdir /home/ftp
sudo chown nobody:nogroup /home/ftp
cd /home/ftp

- Criando os subdiretórios (para cada novo usuário deverá ser criado um novo subdiretório indpendente)
mkdir cliente_00001
mkdir cliente_00002
mkdir cliente_00003
mkdir farnetani
mkdir clrecortes
mkdir teste

- Mudando as permissões
sudo chown nobody:ftp /home/ftp/cliente_00001
sudo chown nobody:ftp /home/ftp/cliente_00002
sudo chown nobody:ftp /home/ftp/cliente_00003
sudo chown farnetani:farnetani /home/ftp/farnetani
sudo chown clrecortes:clrecortes /home/ftp/clrecortes
sudo chown nobody:ftp /home/ftp/teste

- Para conferir: ls -al

- Agora, dar as devidas permissoes, antes remover tudo:
sudo chmod a-w /home/ftp/cliente_00001
sudo chmod a-w /home/ftp/cliente_00002
sudo chmod a-w /home/ftp/cliente_00003
sudo chmod a-w /home/ftp/farnetani
sudo chmod a-w /home/ftp/clrecortes
sudo chmod a-w /home/ftp/teste

- Agora, dar as permissões de escrita para o grupo que quiser:
sudo chmod g+w /home/ftp/cliente_00001
sudo chmod g+w /home/ftp/cliente_00002
sudo chmod g+w /home/ftp/cliente_00003
sudo chmod g+w /home/ftp/farnetani
sudo chmod g+w /home/ftp/clrecortes
sudo chmod g+w /home/ftp/teste

- Agora, dar as permissões de escrita para o usuario que quiser:
sudo chmod u+w /home/ftp/cliente_00001
sudo chmod u+w /home/ftp/cliente_00002
sudo chmod u+w /home/ftp/cliente_00003
sudo chmod u+w /home/ftp/farnetani
sudo chmod u+w /home/ftp/clrecortes
sudo chmod u+w /home/ftp/teste

- Removendo os acessos das pastas dos clientes
sudo chmod o-rwx /home/ftp/cliente_00001
sudo chmod o-rwx /home/ftp/cliente_00002
sudo chmod o-rwx /home/ftp/cliente_00003
sudo chmod o-rwx /home/ftp/farnetani
sudo chmod o-rwx /home/ftp/clrecortes
sudo chmod o-rwx /home/ftp/teste

- Agora o pulo no GATO:

  1. Criar um diretório chamado /etc/vsftpd_user_conf
  2. cd /etc/vsftpd_user_conf
  3. vi username
  4. Digitar: local_root=/home/ftp/username'

#### IMPORTANTE : precisa dar permissão para o usuário na pasta dele e remover o acesso a escrita e esse for o desejo:
sudo chown cliente_00001:ftp /home/ftp/cliente_00001
sudo chmod u-w /home/ftp/cliente_00001
sudo chmod g+w /home/ftp/cliente_00001

Fazendo isso, daremos acesso a escrita apenas para o GRUPO ftp (usuários: farnetani e clrecortes e root, ou usuários que estiverem nesse grupo)

############################################################################################
#### CRIANDO um usuário do zero: usuario = cliente_00002

01 - Criando o usuário
useradd cliente_00002
passwd cliente_00002 : senha = cliente02*

02 - Atribuindo o shell pra ele
sudo usermod cliente_00002 -s /bin/ftponly
vi /etc/vsftpd.user_list : adicionar o usuário: cliente_00002 na listagem

NÃO COLOCÁ-LO no chroot_list
05 - Criando o diretório
mkdir /home/ftp/cliente_00002

06 - Mudar o home do usuário:
usermod -d /home/ftp/cliente_00002/ cliente_00002

07 - Atribuir o usuario = nomedousuario:grupo = ftp (o grupo ftp terá permissão de escrita)
sudo chown cliente_00002:ftp /home/ftp/cliente_00002

08 - Removendo a permissão de escrita do usuário (ficará somente leitura)
sudo chmod u-w /home/ftp/cliente_00002

09 - Dando permissão de escrita para o grupo FTP setado anteriormente  no passo: 07.
sudo chmod g+w /home/ftp/cliente_00002

10) Removendo o acesso de outros:
sudo chmod o-rwx /home/ftp/cliente_00002

- Restartar o serviço
11) sudo systemctl restart vsftpd
##############################################################################################



## Entedendo a SEGURANÇA DO LINUX:

ls -al

dr-xrwxr-x =  dr-x | rwx | r-x|   r-x (usuario) | rwx (grupo) | r-x (outros)
d = apenas diretório 
r = ler
- bloqueado para w (escrita)
x liberado para leitura

drwxrwxr-x = d = diretorio, rxw = usuario pode (ler,escrever,executar), grupo pode (ler, escrever, executar), outros pode (ler, NÃO GRAVAR, executar)

sudo chmod o-rwx /home/ftp/farnetani   => vai ficar: drwxrwx--- (lembrar que é dividido em 3 grupos de 3 propriedades (r = read,w = write,x = execução)


10. DESABILITAR O ACESSO AO SHELL

sudo vi /bin/ftponly

Adicionar nesse arquivo:

#!/bin/sh
echo "Esta conta é limitada apenas para o acesso via FTP!"

- Converter ele para executável
sudo chmod a+x /bin/ftponly

- Abrir a lista de shells validas:
vi /etc/shells

- Atualizar a shell do usuário:
sudo usermod USUARIO -s /bin/ftponly

- TESTAR: ssh USUARIO@ipdoservidor

Terá que resultar a msg: Esta conta é limitada apenas para o acesso via FTP!


11. Testando

ftp <IP do servidor>
Testar o usuário: anonymous (tem que ser negado)

Testar o usuário criado: login e depois a senha

Comando para sair = bye (enter)

12. Restartar o serviço
sudo systemctl restart vsftpd

### PARA LIBERAR uma pasta para escrita
cd /home/cliente_00001
mkdir upload
chown cliente_00001:ftp upload
chmod a+w upload
