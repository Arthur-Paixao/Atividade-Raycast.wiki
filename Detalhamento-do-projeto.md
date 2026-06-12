## Descrição da Cena
A cena é simples, um local fechado, feita de paredes, chão e teto de metal enferrujados (planos), com uma máquina que faz os produtos, que são prefabes instanciados dentro da máquina, e saem pela esteira. Esteira essa, que leva eles para fora da máquina. Do outro lado da fábrica, tem uma caixa, onde o jogador deve soltar o produto, nessa caixa, o produto é avaliado, em cima da caixa, tem um telão, que mostra o valor do produto e sua qualidade.
<img width="700" height="394" alt="WhatsApp Image 2026-06-11 at 23 45 38" src="https://github.com/user-attachments/assets/6099f05f-22b5-4107-8132-72fb6033e365" />




## Conceito dos Raycasts usados
Os raycasts foram usados de três maneiras diferentes no projeto.
### 1. PlayerController - Detecção de Chão
Primeiro, foi utilizado primeiro no playercontrller, onde foi usado para detectar se o jogador estava de fato no chão, permitindo que o jogo saiba quando o personagem pode ou não pular.

<img width="607" height="101" alt="Função1" src="https://github.com/user-attachments/assets/326ced79-782e-4448-bde2-c76a49518144" />

### 2. Sistema de Pegar Itens
A segunda forma que o raycast foi usado, foi para o sistema de pegar itens, onde um ray do centro da tela, detecta os produtos no chão, e assim permite que eles sejam pegos pelo jogador.

<img width="579" height="394" alt="Função2" src="https://github.com/user-attachments/assets/82ffed1e-7463-4ac4-99c9-5cb3a4de4101" />

### 3. Sistema da Recebedora
E então vem o terceiro raycast, que foi utilizado para destruir os produtos.
<img width="609" height="257" alt="WhatsApp Image 2026-06-11 at 23 33 53" src="https://github.com/user-attachments/assets/72f231d9-ce92-4165-b06d-9f63e8206a07" />

<img width="393" height="99" alt="WhatsApp Image 2026-06-11 at 23 34 28" src="https://github.com/user-attachments/assets/96b6b610-e5de-492f-a5fd-ebc279ea306f" />

### 4. Instanciando Prefabs
Aqui foram instanciandos os prefabs, produtos que saem da tuneladora
<img width="595" height="370" alt="WhatsApp Image 2026-06-11 at 23 35 29" src="https://github.com/user-attachments/assets/383a6cc5-b779-45cb-a796-05d35e0de53d" />



## Referências dos Assets Usados
- [Texturas](#texturas)
  - [Ferro Enferrujado](https://www.magnific.com/es/fotos-premium/textura-metal-viejo-primer-plano-oxido-corrosion-fotofono_29204980.htm)
  - [Ferro Enferrujado 2](https://pixabay.com/pt/photos/ferrugem-textura-metal-4669828/)
  - [Ferro Enferrujado 3](https://br.pinterest.com/pin/1125968742378514/sent/?invite_code=e33b3aa4c92d4eb18441c3738f944cb8&sender=613897130364647599&sfo=1)
  - [Grade Ferro](https://www.magnific.com/free-photo/industrial-metal-grid-texture_426433985.htm#fromView=keyword&page=7&position=3&uuid=2ae38a4b-db5d-4091-a31c-da7a0da3d6fc&query=Metal+grate+texture+seamless)
  - [Pedras](https://stock.adobe.com/pt/images/stone-wall-design-for-pattern-and-background-vector-illustration/516626674)
  - [Vidro Quebrado](https://www.istockphoto.com/br/foto/fundo-de-textura-de-vidro-quebrado-gm1400336339-453944685)                