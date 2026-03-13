# Responsabilidades da Frente de estrutura

## Reserva de Salas e Laboratórios

**Pré-requisito:** Antes de solicitar qualquer reserva, tenha em mãos as **especificações técnicas** de cada atividade, a comissão de programação deverá enviar isso.
> *Exemplo:* Um minicurso pode exigir um software específico ou versão de SO que não está instalada por padrão nos laboratórios da UFSC.

### INE (Salas, Labs e Auditórios)
O processo interno costuma ser mais ágil através do professor tutor.
* **Como fazer:** O Professor Tutor do PET tem permissão para realizar essas reservas. Basta repassar a ele a lista de salas, horários e especificações necessárias.
> **Cuidado**: para abrir a sala no dia, tem que ter a permissão do professor, ele deve ir presencialmente retirar a chave.

### CTC (Blocos A e B)
Este processo é externo e exige mais atenção aos detalhes burocráticos e técnicos.

#### 1. Reserva Administrativa
* **Onde:** Coordenação do CTC (prédio acima da cantina "A Lanchonete").
* **Procedimento:** É necessário preencher uma ficha de inscrição física para **cada sala**.
* **Dica:** Embora seja possível consultar a disponibilidade no site da UFSC, o ideal é conversar pessoalmente com a equipe da coordenação sobre o evento ao entregar as fichas, para criar um relacionamento e garantir que entenderam a demanda.

#### 2. Validação Técnica 
* **Onde:** Sala dos Técnicos de TI do CTC (3º andar do prédio da Portaria/Segurança do CTC).
* **Procedimento:** Após a reserva, você **deve** confirmar com o técnico se os laboratórios reservados possuem (ou suportam) o que foi pedido pelo ministrante da atividade.
* **Atenção:** Não pule esta etapa. Já ocorreram problemas graves em edições anteriores por falta de alinhamento sobre a infraestrutura dos labs.

---

A forma mais eficiente de lidar com a burocracia do CTC é listar todas as necessidades com antecedência e fazer tudo em uma única viagem. Isso evita o desgaste de ter que voltar várias vezes para resolver pendências de uma sala por vez.

Coffee Break
---------------

Na Semana, uma pessoa deverá ser designada especificamente para lidar isso, ou seja, na escalação, todos os dias ela só fará isso!

#### Contatos
- Entrar em contato com empresas e requisitar preços e se entregam no local
- Fazer pedido com no mínimo uma semana de antecedência
- Criar Planilha de acompanhamento juntamente com o fornecedor 
- Pedir as entregas para no mínimo 15 minutos antes do coffee break

#### Organização do espaço
- Levar mesas (se precisar) no primeiro dia da SECCOM e antes da primeira palestra
- Começar a organizar os coffe breaks do dia ao menos 30 minutos antes
- Deixar os refrigerantes na geladeira no dia anterior
- Levar os refrigerantes no começo da organização do coffee break
- Servir os refrigerantes apenas 5 minutos antes do fim da palestra
- Levar copos, guardanapo e sacos de lixo, e um pano de chão para imprevistos.
- Ter ao menos uma pessoa esperando pelos salgados com o dinheiro

#### Pagamento
- Sacar o dinheiro para o pagamento dos coffee breaks do dia antes do início das palestras
- Fazer o pagamento assim que receber os salgados
- Caso a empresa queira pagar diretamente deve-se passar os dados (conta, valor) nescessários
- Caso a empresa queira usar um serviço de coffee break próprio devemos assistir na organização e com as informações necessárias
- Pedir notas fiscais para cada coffee break

O Site
---------------

O Site da Seccom é o lugar onde centraliza todas as informações do evento. O site deve conter:
 - A os dias em que a Seccom acontece
 - Quem serão os palestrantes
 - O Calendário da semana detalhando os eventos

### O Repositório
O Repositório do site pode ser encontrado [aqui](https://github.com/seccom-ufsc/seccom-ufsc.github.io). A branch principal será usada como template e deve ser criado branch's separadas para uso no evento.

### Principais Mudanças que devem ser feitas
- Título, resumo e datas da home
- Calendário da programação
- Carrossel de palestrantes
- Formulários de eventos
- Imagens dos Patrocinadores
- Cores e decorações gerais

### O Calendário da Programação
O Calendário da programação é editado através de uma integração com um calendário do google através da lib `FullCalendar`.