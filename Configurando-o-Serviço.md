# Na máquina do servidor

Comece instalando o nfs com o comando `apt install nfs-kernel-server`.

![image9](https://github.com/MtAraujo/Sistema-NFS/assets/70243609/df10310f-879d-4c46-bf5a-7c1ca2ae888f)

![image17](https://github.com/MtAraujo/Sistema-NFS/assets/70243609/6ba3d0e6-b05a-448e-afa4-2d2182290abc)

Crie a pasta a ser compartilhada com o comando `mkdir /intranet` e dê permissão geral para o diretório com o comando `chmod 777 intranet`

![image21](https://github.com/MtAraujo/Sistema-NFS/assets/70243609/31c44a27-72a3-4f33-8aff-ef44242f1d12)

![image18](https://github.com/MtAraujo/Sistema-NFS/assets/70243609/b1427627-0c97-4471-96c1-50de64fad9b2)

Agora entre no arquivo de configuração exports com o comando `nano /etc/exports`.

![image20](https://github.com/MtAraujo/Sistema-NFS/assets/70243609/aceb8374-884b-419e-bc36-ad6983d103b1)

![image7](https://github.com/MtAraujo/Sistema-NFS/assets/70243609/fcbf4a8b-1d7d-47b2-baca-2070b48641b2)

Insira o seguinte texto no arquivo `/intranet *(rw,sync,no_subtree_check,no_root_squash)` e salve.

![image23](https://github.com/MtAraujo/Sistema-NFS/assets/70243609/02af46b9-792d-49c1-9c35-32e5eafdfc12)

Agora entre no arquivo hosts.deny com o comando `nano /etc/hosts.deny`.

![image11](https://github.com/MtAraujo/Sistema-NFS/assets/70243609/a76178d2-5a42-4926-b1ba-1ac80930beca)

![image1](https://github.com/MtAraujo/Sistema-NFS/assets/70243609/4127b951-8356-404d-bec7-462c34087833)

Insira o seguinte texto no arquivo:

portmap: ALL 

lockd: ALL 

mountd: ALL 

rquotad: ALL

![image10](https://github.com/MtAraujo/Sistema-NFS/assets/70243609/a2494cf7-4998-42d3-8e86-b757fb044b97)

Salve e em seguida entre no arquivo hosts.allow com o comando `nano /etc/hosts.allow`.

![image14](https://github.com/MtAraujo/Sistema-NFS/assets/70243609/3a9d3d71-7cf3-454e-98f6-9e2241e838d8)

![image8](https://github.com/MtAraujo/Sistema-NFS/assets/70243609/76fab398-a988-45c1-b593-c971f387f131)

Insira o seguinte texto no arquivo

portmap: 192.168.0.0/24 

lockd: 192.168.0.0/24 

rquotad 192.168.0.0/24 

mountd: 192.168.0.0/24 

statd: 192.168.0.0/24

Mude para a range da sua rede, descubra ela utilizando o comando `ifconfig`. A minha range é 192.168.0.0.

![image24](https://github.com/MtAraujo/Sistema-NFS/assets/70243609/43101013-8515-4caa-9438-ebe9ccd098c7)

![image12](https://github.com/MtAraujo/Sistema-NFS/assets/70243609/3b3b7efb-bf88-47f6-93a1-eedf9cc06a92)

Salve o arquivo e reinicie o serviço com o seguinte comando `sudo /etc/init.d/nfs-kernel-server restart`.

![image25](https://github.com/MtAraujo/Sistema-NFS/assets/70243609/d7b3a9b0-7fd2-4d86-849a-08f7e341b33d)

![image16](https://github.com/MtAraujo/Sistema-NFS/assets/70243609/bab23350-1dee-4f67-b8a3-da824513a2c6)

Verifique se o serviço está funcionando com o comando `sudo /etc/init.d/nfs-kernel-server status`.

![image13](https://github.com/MtAraujo/Sistema-NFS/assets/70243609/0fe5c7d6-3e5b-4d97-9d0d-984cf20e001e)

Serviço está configurado e funcionando na máquina servidor, agora iremos configurar a máquina cliente.

# Na máquina cliente

No lado do cliente instale o pacote,  instale com `apt-get install nfs-common`, ele vai te perguntar se você realmente que instalar o pacote, só digite S ou Y.

![image12](https://github.com/MtAraujo/Sistema-NFS/assets/70243609/2cc727b3-237a-4a3a-b62c-163f7e857701)

Para verificar se foi instalado você pode buscar esse pacote para ver se já está instalado com `apt-cache search nfs-common`.

![image](https://github.com/MtAraujo/Sistema-NFS/assets/70243609/0c2dab27-ddcd-4ed1-bc2f-ba088869625a)

Criamos a pasta para o acesso `sudo mkdir /media/intranet`.

![image19](https://github.com/MtAraujo/Sistema-NFS/assets/70243609/1c9fbe5f-3259-4e22-8bb2-6f17646a588b)

Abrir arquivo /etc/fstab, arquivo de montagem das partições do linux, é um arquivo semelhante a imagem abaixo:

![image15](https://github.com/MtAraujo/Sistema-NFS/assets/70243609/9029d8d9-a8bc-44c4-b373-8cc5661ea7f1)

e adicionar nosso link do servidor. 
ip-servidor:/intranet /media/intranet nfs rw 0 0

Reinicie no serviço com `systemctl daemon-reload`.

Finalmente montar o diretório:
# `sudo mount 192.168.0.5:/intranet /media/intranet`.

Agora faça os testes de cópia entre Servidor-Cliente.

FILTRAGEM NO SERVIDOR
tcpdump -vvv | grep 192.168.0.0

watch | ls -l







