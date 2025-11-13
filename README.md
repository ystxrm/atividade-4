# Compilação e Instalação de Kernel Linux – Relatório

Este repositório documenta minha experiência compilando e instalando um kernel Linux personalizado, incluindo decisões de configuração, problemas encontrados e soluções aplicadas.

# Visão Geral

Compilei o kernel Linux 6.6.x LTS, escolhido por ser uma versão estável, amplamente suportada e com manutenção prolongada. A versão LTS garante atualizações por mais tempo e tende a ser mais adequada para uso diário.

# Modificações Realizadas no Kernel

Durante o processo, utilizei o menuconfig para ajustar algumas opções. A principal alteração foi desabilitar drivers de rede sem fio que não fazem parte do meu hardware.
Essa decisão teve dois objetivos:

reduzir o tamanho final do kernel;

evitar a carga de módulos desnecessários, economizando memória e tempo de inicialização.

A expectativa era deixar o sistema mais enxuto e eficiente sem comprometer funcionalidades essenciais.

# Problemas Encontrados na Compilação

Ao compilar o kernel pela primeira vez, encontrei erros relacionados à falta de dependências, incluindo:

bc: command not found

erros envolvendo bibliotecas OpenSSL

A solução foi instalar os pacotes necessários:

sudo apt install build-essential libncurses-dev bison flex libssl-dev bc


Depois da instalação, a compilação prosseguiu corretamente.
Caso surgisse algum erro adicional, eu realizaria o procedimento padrão: revisar a mensagem, pesquisar a biblioteca ausente e instalar o pacote correspondente.

# Riscos e Benefícios de Usar um Kernel Personalizado

Compilar seu próprio kernel tem vantagens claras, mas também envolve riscos.

# Benefícios

Controle total sobre quais recursos e drivers fazem parte do sistema.

Kernel mais leve e otimizado.

Possibilidade de habilitar recursos novos antes do suporte oficial da distribuição.

# Riscos

Configurações incorretas podem impedir o sistema de inicializar.

Necessidade de manutenção manual a cada nova atualização.

Ausência de suporte direto da distribuição para esse kernel customizado.

# Quando Vale a Pena Compilar Seu Próprio Kernel?

Alguns cenários justificam um kernel customizado:

Sistemas embarcados ou IoT, onde economia de espaço e desempenho são essenciais.

Hardware muito recente, não suportado pelo kernel padrão da distribuição.

Estudo, pesquisa ou desenvolvimento de novas funcionalidades no kernel.

# Plano de Contingência

Caso o novo kernel impedisse o sistema de inicializar, meu procedimento seria:

Tentar inicializar usando o kernel anterior através do menu do GRUB.

Caso necessário, usar um Live USB, montar a partição do sistema e fazer chroot:

sudo mount /dev/sdaX /mnt
sudo chroot /mnt


Reinstalar o kernel oficial da distribuição ou corrigir a instalação do GRUB.

Como último recurso, restaurar um backup ou snapshot (Btrfs/ZFS).
