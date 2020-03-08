Marketing
=========

Índice
------

1. [Geral](#geral)
   1. [Ideia deste Front](#ideia-deste-front)
   2. [Artes a serem produzidas](#artes-a-serem-produzidas)
   3. [Páginas/Canais de Divulgação](#p%C3%A1ginascanais-de-divulga%C3%A7%C3%A3o)
2. [Arte Impressa](#arte-impressa)
   1. [Onde imprimir](#onde-imprimir)
      1. [Imprensa Universitária](#imprensa-universit%C3%A1ria)
3. [Ferramentas](#ferramentas)
   1. [Inkscape](#inkscape)
      1. [Fazendo desenhos com curvas](#fazendo-desenhos-com-curvas)
      2. [Adicionado preenchimento à forma](#adicionando-preenchimento-%C3%A0-forma)
      3. [Editando a curva](#editando-a-curva)

Geral
-----

### Ideia deste Front

Este é, definitivamente, um dos fronts mais estressantes, então por favor seja
cuidadoso com prazos: cobre dos contatos que as infos dos palestrantes,
ministrantes e empresas estejam entregues não mais do que duas semanas antes da
semana. Lidar com material de divulgação quando as informaçẽos estão atrasadas
é **complicado**, visto que tem tempo para fabricar as artes, avaliá-las com
toda a comissão junto, preencher as informações nelas, poder imprimir, escrever
textos dos posts (e publicá-los), e por aí vai. E, infelizmente, o histórico é -
às vezes por culpa da comissão, às vezes por culpa de entidades não
relacionadas - as informações atrasarem.

A ideia é que toda divulgação e tarefas relacionadas fiquem por parte do
Marketing, por exemplo:
- Postar chamadas para animar as pessoas para o que terá na SECCOM;
- Postar sobre algum palestrante/empresa/ministrante confirmado;
- Definir qual será o tema (em termos de Design Gráfico) da SECCOM, ex: "este
  ano a arte imitará circuitos", "este ano terá um estilo que lembre jogos",
  "este ano faremos algo _flat_ usando pequenos cubinhos como detalhes", etc.
- Modelar e desenhar as artes - ou ver com quem terceirizar essa parte
  (pagando, por favor! Valorize a profissão alheia);

Então sejam criativos, brinquem com ideias, vejam os modelos das SECCOMs
anteriores, apresentem suas ideias aos outros membros da comissão, divirtam-se!

### Artes a serem produzidas

> **Dica:** Copie a lista abaixo e crie uma issue com ela.

Artes digitais:
- [ ] Modelos de post para facebook:
  - [ ] Posts de avisos gerais;
  - [ ] Posts de palestrante/ministrante confirmados;
  - [ ] Posts de empresa patrocinadora confirmada;
  - [ ] Posts de atrações (CTF, Maratona, etc.).

Artes impressas:
- [ ] Banner;
- [ ] Cartaz (para colar nas paredes do RU, quadros de divulgação, etc.);
- [ ] Folder com a programação.

Outras:
- [ ] Camisetas.

### Páginas/Canais de divulgação

- Facebook: https://fb.com/seccom.ufsc
- Telegram: https://t.me/seccomufsc

No Facebook, você pode ver quem é dono atual da página indo em "Sobre" ->
"Membros da Equipe" (na coluna à direita). Se não tiver, veja se há na
[documentação do facebook](https://www.facebook.com/help/1318804834897643).

Se você for ficar responsável pela página, veja quem é o membro atual e peça-o
para adicioná-lo como membro da equipe. Não tem muito problema deixar membros
antigos ainda gerenciando a página (afinal é possível ver qual admin fez qual
ação/postou o que, e alguém trabalhando na SECCOM é duvidoso que vá sabotar),
então pode ser interessante ter um membro como _"backup"_ para caso - por seja
lá qual for o motivo - se perca contato com o membro atual e a página fique num
limbo eterno.

No Telegram, é questão de ver a CO do ano anterior mesmo (potencialmente será a
mesma pessoa que gerenciou a página do Facebook), mas o processo é o mesmo:
conversar com quem está mantendo o canal e pedir para ser adicionado.


Arte impressa
-------------

### Onde imprimir

#### Imprensa Universitária

A imprensa universitária é bem conveniente, já que é material da universidade
para a universidade, porém precisa ver de alguém pagar. Para isso, é possível
ver com o CTC ou o INE se eles conseguem bancar ao menos parte das artes (ou
seja, envie um e-mail à/ao chefe do centro ou do departamento perguntando - os
contatos estão nas páginas da UFSC deles).

- Na página de [serviços gráficos](https://iu.ufsc.br/servicos-graficos/) estão
  listadas os tipos de artes que eles imprimem.
- Há também uma página de [formatos e
  arquivos](https://iu.ufsc.br/2013/11/12/formatos-e-arquivos/) que eles
  trabalham.

Ferramentas
-----------

Primeiro de tudo: busque qualidade, ou seja...faça as arte utilizando um
**programa de desenho vetorial**. Nada de GIMP/Photoshop, por mais que eles não
sejam programas ruins: eles não servem para desenho vetorial, e sim desenhos
_bitmapped_. Isso significa que eles não vão se adaptar bem a trocas de
tamanho/resolução, não vão ser tão precisos em algoritmos de anti-aliasing, e
não vão guardar informações da estrutura das suas imagens vetoriais (ou vão
tornar o gerenciamento delas mais difícil do que precisaria - coisa que um
desenho vetorizado facilita muito).

### Inkscape

É recomendado fortemente utilizar o Inkscape: não somente ele é de graça, como
faz um bom trabalho. Conhecendo alguns poucos comandos já é possível fazer um
desenho interessante, como o do Capture The Flag da SECCOM 2019, feito em uma
única noite: https://www.facebook.com/seccom.ufsc/posts/2550502768303433.

Para quem está acostumado com Corel talvez pareça estranho de primeira, mas
brinque um pouco, por exemplo...

#### Fazendo desenhos com curvas:

- Tecle `Shift+F6`;
- Clique em um ponto do _canvas_;
- Clique **e, sem soltar o botão do mouse, arraste** em outro ponto;
- Faça isso o quanto quiser;
- Clique com o botão direito quando tiver terminado seu desenho cheio de
  curvas.

E pronto, você acaba de criar uma forma geométrica feita de curvas de Bezier
simples.

#### Adicionando preenchimento à forma

Selecione ela e:
- `Ctrl+Shift+F` para abrir a janela de preenchimento;
- Na aba "Fill", clique no quadrado _"plano"_ (_"Flat color"_);
- Pronto, agora você preencheu a sua forma geométrica!

#### Editando a curva

Se precisar editar os nós (i.e. os diferentes pontos que você clicou para fazer
sua forma geométrica, tecle F2 e clique em qualquer um dos pontos (talvez você
precise selecionar a forma antes). Perceba que você também pode, assim, editar
o grau de curvatura de entrada e de saída delas.