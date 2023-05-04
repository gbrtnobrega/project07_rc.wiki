## Softwares e sistemas operacionais utilizados neste guia:

Máquina _host_:
* Windows 10 22H2 19045.2846 [(Link para download)](https://www.microsoft.com/pt-br/software-download/windows10)

Máquina _guest_:
* Ubuntu 22.04.2 LTS (Jammy Jellyfish) [(Link para download)](https://releases.ubuntu.com/jammy/ubuntu-22.04.2-live-server-amd64.iso)

Software de virtualização:
* VirtualBox 7.0.8 [(Link para download)](https://download.virtualbox.org/virtualbox/7.0.8/VirtualBox-7.0.8-156879-Win.exe)

***

# Instalando e configurando uma máquina virtual com Ubuntu Server

Baixe a .iso do Ubuntu Server e o VirtualBox, e siga os passos abaixo.

## 1. Instalando o VirtualBox

Para a instalação do programa, usaremos todas as configurações padrão.

### 1.1. Clique em `Next >`:

![Instalando o VirtualBox - passo 01](https://github.com/Teclaf25/project07_rc/blob/main/Assets/1%20-%20Instala%C3%A7%C3%A3o%20do%20VirtualBox/inst_vbox01.png)

### 1.2. Clique em `Next >`:

![Instalando o VirtualBox - passo 02](https://github.com/Teclaf25/project07_rc/blob/main/Assets/1%20-%20Instala%C3%A7%C3%A3o%20do%20VirtualBox/inst_vbox02.png)

### 1.3. Clique em `Yes`:

![Instalando o VirtualBox - passo 03](https://github.com/Teclaf25/project07_rc/blob/main/Assets/1%20-%20Instala%C3%A7%C3%A3o%20do%20VirtualBox/inst_vbox03.png)

### 1.4. Clique em `Yes`:

![Instalando o VirtualBox - passo 04](https://github.com/Teclaf25/project07_rc/blob/main/Assets/1%20-%20Instala%C3%A7%C3%A3o%20do%20VirtualBox/inst_vbox04.png)

### 1.5. Clique em `Install`:

![Instalando o VirtualBox - passo 05](https://github.com/Teclaf25/project07_rc/blob/main/Assets/1%20-%20Instala%C3%A7%C3%A3o%20do%20VirtualBox/inst_vbox05.png)

### 1.6. Espere a instalação terminar...

![Instalando o VirtualBox - passo 06](https://github.com/Teclaf25/project07_rc/blob/main/Assets/1%20-%20Instala%C3%A7%C3%A3o%20do%20VirtualBox/inst_vbox06.png)

### 1.7. Clique em `Finish`:

![Instalando o VirtualBox - passo 07](https://github.com/Teclaf25/project07_rc/blob/main/Assets/1%20-%20Instala%C3%A7%C3%A3o%20do%20VirtualBox/inst_vbox07.png)

Após isso, ele deve abrir automaticamente a tela do VirtualBox.

## 2. Configuração inicial do VirtualBox

### 2.1. Clique em `Novo`:

![Configuração inicial do VirtualBox - passo 01](https://github.com/Teclaf25/project07_rc/blob/main/Assets/2%20-%20Configura%C3%A7%C3%A3o%20do%20VirtualBox/conf_vbox01.png)

### 2.2. Sob "Imagem ISO", selecione `Outro`:

![Configuração inicial do VirtualBox - passo 02](https://github.com/Teclaf25/project07_rc/blob/main/Assets/2%20-%20Configura%C3%A7%C3%A3o%20do%20VirtualBox/conf_vbox02.png)

### 2.3. Navegue até o diretório onde o arquivo .iso do Ubuntu Server foi baixado, selecione-o e clique em `Abrir`:

![Configuração inicial do VirtualBox - passo 03](https://github.com/Teclaf25/project07_rc/blob/main/Assets/2%20-%20Configura%C3%A7%C3%A3o%20do%20VirtualBox/conf_vbox03.png)

### 2.4. Sob `Nome`, escolha o nome desejado para o servidor, pressione `Pular Instalação Desassistida` e pressione em `Próximo`:

![Configuração inicial do VirtualBox - passo 04](https://github.com/Teclaf25/project07_rc/blob/main/Assets/2%20-%20Configura%C3%A7%C3%A3o%20do%20VirtualBox/conf_vbox04.png)

### 2.5. Selecione a quantidade desejada de memória RAM e núcleos da máquina virtual. 

![Configuração inicial do VirtualBox - passo 05](https://github.com/Teclaf25/project07_rc/blob/main/Assets/2%20-%20Configura%C3%A7%C3%A3o%20do%20VirtualBox/conf_vbox05.png)

É altamente recomendável alocar uma quantia igual ou inferior à `metade de toda a memória RAM física do sistema`. Um exemplo: se o seu computador possui 8 GB de RAM, aloque no máximo 4 GB para a máquina virtual. Exagerar na RAM alocada para a máquina virtual pode levar a máquina hospedeira a `travar` e, por consequência, `a máquina virtual também apresentará sérios problemas de funciomanento`. 

Também é altamente recomendável alocar uma quantia igual ou inferior à `metade de threads do seu processador`. No meu caso, o processador do meu computador possui quatro _threads_, e achei adequado alocar duas para a máquina virtual. Nosso servidor será bastante leve em recursos, então isso não representa um problema futuro.

> Para saber quantas threads seu processador possui, `abra o gerenciador de tarefas e clique na aba "Desempenho"`. A quantidade de threads é informada em "Processadores lógicos". Se a informação não aparecer, estique a janela para que ela apareça. 

> ![Aba "Desempenho" do gerenciador de tarefas](https://github.com/Teclaf25/project07_rc/blob/main/Assets/3%20-%20Informa%C3%A7%C3%B5es%20extras/1%20-%20Threads.png)

Feito isso, clique em `Próximo`.

### 2.6. Selecione a quantidade máxima de armazenamento que a máquina virtual poderá usar.

Para o nosso servidor, recomendo deixar o **padrão** de 25 GB. É mais do que o suficiente.

![Configuração inicial do VirtualBox - passo 06](https://github.com/Teclaf25/project07_rc/blob/main/Assets/2%20-%20Configura%C3%A7%C3%A3o%20do%20VirtualBox/conf_vbox06.png)

### 2.7. Verifique as informações e clique em `Finalizar`.

![Configuração inicial do VirtualBox - passo 07](https://github.com/Teclaf25/project07_rc/blob/main/Assets/2%20-%20Configura%C3%A7%C3%A3o%20do%20VirtualBox/conf_vbox07.png)