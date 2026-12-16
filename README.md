# Simulando um Ataque de Brute Force de Senhas com Medusa e Kali Linux

## Construindo o Ambiente
Nesse Laboratório, o objetivo é usar duas máquinas, com o intuito de simular um ataque pelo kali linux, com uma máquina vulnerável que é a metasploitable2. 

Antes de tudo é necessário baixar as duas imagens das respectivas ISOs para começar o laboratório, o ambiente utilizado para criar as máquinas virtuais será o VirtualBox, depois de instalarmos as duas máquinas no VirtualBox, precisamos fazer algo necessário para tornar o ataque possível, deixar as duas máquinas na mesma rede, para que possam comunicar entre si. Para isso, deve-se ir em configurações no VirtualBox, em
Rede, logo na opção de Adaptador1, escolher a opção de placa de rede exclusiva para hospedeiro9host-only), isso para as duas máquinas, assim possibilitando a comunicação entre as duas máquinas. Para verificar se estão comunicando entre si deve ser realizado o seguinte comando:

``` ping <ip_da_maquina_alvo> ```
no

Se como saída der que a maioria dos pacotes forem entregues significa que é possível a comunicação entre os dois. (Lembrando que nesse tipo de cenário, estamos imaginando que ambas as máquinas estão na mesma rede).

## Reconhecimento

Na vida real, um ataque não começa com a entrega de um payload no devido alvo, mas sim na etapa de reconhecimento do alvo. Como atacar um alvo em que você nem sabe o que têm de vulverável nele em questão?
Então temos a ferramenta certa utilizada nesse caso o `NMAP`, que de forma resumida é uma ferramenta com o objetivo de scanear quais serviços estão disponíveis da máquina e quais não estão. Como já é uma ferramenta que já está instalada no kali linux, já podemos utiliza-lá, para entender o que o nmap faz, com seus respectivos argumentos para que seja feito de forma correta conforme os parâmetros definidos, podemos utilizar o comando:

```nmap -v -sV 192.168.1.3```

nmap

