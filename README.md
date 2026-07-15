# new_nvidia_drivers_install
Tutorial rápido do novo método de instalação dos drivers Nvidia para placas GTX

### Explicação

Quando fui reinstalar meu Archlinux da última vez, percebi que a maneira antiga de instalação dos drivers Nvdia no Archlinux mudaram para placas GTX. Antes instalávamos os drivers por meio do comando 'pacman', mas agora precisamos instalar os drivers por meio do AUR, dificultando um pouco o processo de instalação. Então se você, assim como eu, tem uma placa da geração GTX e está com dificuldade para instalar os drivers, vou deixar um tutorial de instalação para te ajudar. Lembrando que caso sua placa for RTX você pode seguir o processo de instalação antigo.

**Obs**:. Recomendo a utilização do 'yay'(Gerenciador de pacotes do AUR) para este tutorial
Caso não tenha instalado, vou deixar os comandos em ordem abaixo para você instalar facilmente:

1. sudo pacman -S --needed git base-devel
2. git clone https://aur.archlinux.org/yay.git
3. cd yay
4. makepkg -si

Agora você pode instalar programas pelo AUR usando o comando: **yay -S (nome do pacote)** ;)

### Começando

Primeiro atualize o seu sitema com 'pacman -Syu' e reinicie o sistema

Agora vamos precisar ter o conhecimento de qual família a sua placa de vídeo está.

Entre nesse link e procure a sua placa de vídeo

https://nouveau.freedesktop.org/CodeNames.html

Deixei um exemplo aqui para maior entendimento:

<img width="1185" height="874" alt="Image" src="https://github.com/user-attachments/assets/6b758117-93fa-4697-a65e-23f0c8a03d68" />

Agora precisamos instalar o driver correspondente a nossa família

Lembrando que caso seu kernel seja lts, você vai precisar instalar somente o driver **nvidia-open-lts**

Para descubrir se o seu kernel é lts use o comando **uname -r** caso o seu sistema for lts irá aparecer **lts** no final da versão

Também não recomendo a instalação do driver **nvidia-open-dkms**, somente instale o mesmo caso o driver proprietário da sua placa não funcionar,e somente claro se o seu driver proprietário seja ele, como por exemplo acontece com a família **Blackwell**

Agora tendo o entendimento da explicação acima entre nesse link e vá até a tabela do exemplo que deixei logo abaixo

https://wiki.archlinux.org/title/NVIDIA

Exemplo abaixo:

<img width="900" height="479" alt="Image" src="https://github.com/user-attachments/assets/f64d4cbd-b119-491a-ad5c-870c91b03eb8" />

Para instalar use o comando de exemplo: **yay -S nvidia-580xx-utils**
(trocando o 'nvidia-580xx-utils' pelo seu driver correspondente)

Você também vai precisar do pacote **lib32-nvidia-utils** para aplicações em 32bits (mesmo se o seu linux for lts),do pacote **nvidia-utils** do pacote **nvdia-settings** para ver e alterar algums elementos da sua placa de vídeo

Instale com: **yay -S nvidia-utils lib32-nvidia-utils nvidia-settings**

Agora vamos instalar os headers

Instale com o comando: **yay -S linux-headers**

Caso o seu kernel seja lts, instale com: **yay -S linux-lts-headers**

### Configurações necessárias

Agora vamos deixar tudo liso pronto para o driver começar a funcionar

Primeiro vamos adicionar os módulos ao mkinitcpio

Caso esteja usando o **nano** como editor de texto use o comando: **sudo nano /etc/mkinitcpio.conf** para entrar na pasta de configuração do mkinitcpio

Agora procure a linha: **MODULES=()**, dentro desses parênteses você vai precisar colar a seguinte linha: **nvidia nvidia_modeset nvidia_uvm nvidia_drm**

A linha deve ficar assim: **MODULES=(nvidia nvidia_modeset nvidia_uvm nvidia_drm)**

Gere novamente a initramfs com: **sudo mkinitcpio -P**

Agora vamos adicionar um parâmetro ao boot

Vamos editar o GRUB com: **sudo nano /etc/default/grub**

Na linha: **GRUB_CMDLINE_LINUX_DEFAULT=** adicione: nvidia_drm.modeset=1

Exemplo de como deve ficar: **GRUB_CMDLINE_LINUX_DEFAULT="quiet splash nvidia_drm.modeset=1"**

Agora use o comando **sudo grub-mkconfig -o /boot/grub/grub.cfg** para gerar novamente o menu de inicialização

Caso você use Wayland (Hyprland, KDE Wayland, GNOME Wayland) assim como eu, você vai precisar instalar o **egl-wayland** com o comando: **sudo pacman -S egl-wayland**

Obs:. Caso você tenha instalando o ArchLinux apartir do **archinstall**, provavelmente o egl-wayland já veio instalado por padrão, mas é sempre bom confirmar com o comando: **pacman -Qs egl-wayland**

### Finalizando

Pra finalizar reinicie seu sistema usando o comando **reboot** 
E logo após no terminal use o comando **nvidia-smi** para verificar se o driver carregou

Você tem que ver algo como:

------------------------
NVIDIA-SMI 580.xx

Driver Version: 580.xx

GPU Name: GTX 1050 Ti

-------------------------
Também é bom verificar o comando: **lsmod | grep nvidia**

Você vai ver algo como:

nvidia
nvidia_uvm
nvidia_modeset
nvidia_drm

Se você seguiu todos os passos corretamente deve estar tudo funcionando como deveria

Caso tenha alguma dúvida pode mandar que vou responder :)

Lembrando que pra esse tutorial me baseei no <https://wiki.archlinux.org/title/NVIDIA> então caso tenha alguma dúvida também pode checar esse link ;)
