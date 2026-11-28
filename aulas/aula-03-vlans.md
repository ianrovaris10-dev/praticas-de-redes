# Configuração de VLANs em Switches e Roteadores

Durante a aula prática no SENAI, realizei configurações de redes utilizando equipamentos Cisco, com foco na criação e segmentação de VLANs em switches e roteadores.

### Atividades realizadas

- Criação e identificação de VLANs:
  - VLAN 10 – ALUNOS
  - VLAN 20 – PROFESSORES
- Configuração de portas do switch no modo Access.
- Associação de portas às respectivas VLANs.
- Configuração de subinterfaces no roteador para comunicação entre diferentes VLANs.
- Implementação do protocolo IEEE 802.1Q utilizando encapsulamento `dot1Q`.
- Configuração de endereços IP nas subinterfaces:
  - VLAN 10: `192.168.10.1/24`
  - VLAN 20: `192.168.20.1/24`
- Ativação de interfaces utilizando `no shutdown`.
- Utilização de comandos de verificação e gerenciamento das configurações dos equipamentos.

### Conceitos praticados

**VLAN (Virtual Local Area Network):** permite dividir uma rede física em redes lógicas independentes, melhorando a organização e a segmentação da rede.

**Inter-VLAN Routing:** permite a comunicação entre dispositivos que pertencem a VLANs diferentes, utilizando um roteador.

**Trunk e IEEE 802.1Q:** permitem transportar o tráfego de múltiplas VLANs através de uma mesma conexão.

**Subinterfaces:** possibilitam configurar diferentes redes lógicas em uma única interface física do roteador.

### Objetivo da prática

Compreender na prática como funciona a segmentação de redes, a configuração de VLANs e a comunicação entre diferentes redes utilizando switches e roteadores Cisco.

**Tecnologias e ferramentas:** Cisco IOS, switches, roteadores, VLAN, IEEE 802.1Q e PuTTY.
