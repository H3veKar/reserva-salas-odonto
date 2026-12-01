# Reserva de Salas — Faculdade de Odontologia (UFG)

Site que mostra, num só lugar, a disponibilidade dos 15 espaços da Faculdade de Odontologia da
Universidade Federal de Goiás. Professores e técnicos veem se uma sala está livre antes de pedir a
reserva, sem precisar procurar a agenda de cada espaço.

Desenvolvido por mim durante o estágio na Faculdade de Odontologia (2026), onde está em uso.

<!-- Adicione aqui um print da tela: salve em docs/tela.png e descomente a linha abaixo -->
<!-- ![Tela do sistema de reserva de salas](docs/tela.png) -->

## Funcionalidades

- Menu com os 15 espaços em 5 grupos: ambulatórios, laboratórios, salas de aula, espaços coletivos e coordenação.
- Agenda de cada espaço em três visões: semana, mês e lista.
- Botão para abrir a agenda do espaço direto no Google Agenda.
- Link direto para cada sala (por exemplo `index.html#labpat`), que pode ser compartilhado.
- Relógio com o horário de Goiânia e avisos enquanto a agenda carrega.
- Layout responsivo: no celular, o menu vira uma lista recolhível.
- Acessível: botões com `aria-pressed` e `aria-current`, navegação por teclado.

## Tecnologias

- HTML, CSS e JavaScript puro, sem frameworks nem build.
- Google Agenda: cada espaço tem uma agenda pública, exibida com o modo de incorporação (`embed`).

## Como funciona

A lista de espaços fica no array `GRUPOS` em [`script.js`](script.js). Cada sala tem um `id`,
um nome e o identificador da sua agenda no Google. Ao escolher uma sala, o script monta a URL de
incorporação com o fuso `America/Sao_Paulo` e a visão escolhida, e carrega no `iframe`.

Para adicionar um espaço novo, basta criar a agenda no Google, deixá-la pública e incluir uma
linha no grupo certo de `GRUPOS`.

## Como rodar

Não precisa instalar nada:

```bash
git clone https://github.com/H3veKar/reserva-salas-odonto.git
cd reserva-salas-odonto
# abra o index.html no navegador, ou sirva a pasta:
python3 -m http.server 8000
```

## O que aprendi

- Resolver um problema real de quem usa o sistema, conversando com a coordenação.
- Integrar um serviço externo (Google Agenda) sem precisar de back-end.
- Cuidar de acessibilidade e de uso no celular desde o começo.
