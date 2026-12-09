# Testes de API — Restful Booker
<div>
![Testes](https://github.com/HitaloPatricioAraujo/ApiTest-RestfulBooker/actions/workflows/api-tests.yml/badge.svg)

Projeto de automação de testes de API com Postman e Newman.
</div>

## Objetivo

<div>
Validar endpoints de reservas e autenticação, incluindo cenários positivos e negativos,
status HTTP, estrutura das respostas, tipos de dados e autorização.
</div>

## Tecnologias
<div>
- Postman
- Newman
- GitHub Actions
- GitHub Pages
</div>

## Matriz de cenários

<div>
  <table>
  <thead>
    <tr>
      <th>Método</th>
      <th>Endpoint</th>
      <th>Cenário</th>
      <th>Resultado a validar</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>GET</td>
      <td><code>/booking</code></td>
      <td>Consultar reservas</td>
      <td>Status de sucesso; corpo da resposta com uma lista de IDs</td>
    </tr>
    <tr>
      <td>GET</td>
      <td><code>/booking/{id}</code></td>
      <td>Consultar uma reserva existente</td>
      <td>Status de sucesso; campos e tipos esperados</td>
    </tr>
    <tr>
      <td>GET</td>
      <td><code>/booking/{id}</code></td>
      <td>Consultar uma reserva inexistente</td>
      <td>Resposta de não encontrado</td>
    </tr>
    <tr>
      <td>POST</td>
      <td><code>/auth</code></td>
      <td>Criar token com credenciais válidas</td>
      <td>Token presente na resposta</td>
    </tr>
    <tr>
      <td>POST</td>
      <td><code>/auth</code></td>
      <td>Enviar credenciais inválidas ou ausentes</td>
      <td>Resposta de erro; nenhum token válido</td>
    </tr>
    <tr>
      <td>POST</td>
      <td><code>/booking</code></td>
      <td>Criar reserva com dados válidos</td>
      <td>Status de criação; ID e dados da reserva na resposta</td>
    </tr>
    <tr>
      <td>POST</td>
      <td><code>/booking</code></td>
      <td>Enviar campo obrigatório ausente ou tipo inválido</td>
      <td>Erro ou validação compatível com a API</td>
    </tr>
    <tr>
      <td>PUT</td>
      <td><code>/booking/{id}</code></td>
      <td>Atualizar reserva com autenticação</td>
      <td>Status de sucesso; resposta reflete a atualização</td>
    </tr>
    <tr>
      <td>PUT</td>
      <td><code>/booking/{id}</code></td>
      <td>Atualizar reserva sem autenticação</td>
      <td>Acesso negado ou erro esperado</td>
    </tr>
    <tr>
      <td>PATCH</td>
      <td><code>/booking/{id}</code></td>
      <td>Atualizar parcialmente reserva com autenticação</td>
      <td>Status de sucesso; resposta reflete a atualização</td>
    </tr>
    <tr>
      <td>PATCH</td>
      <td><code>/booking/{id}</code></td>
      <td>Atualizar parcialmente reserva sem autenticação</td>
      <td>Acesso negado ou erro esperado</td>
    </tr>
    <tr>
      <td>GET</td>
      <td><code>/booking/{id}</code></td>
      <td>Consultar reserva após atualização</td>
      <td>Dados atualizados</td>
    </tr>
    <tr>
      <td>DELETE</td>
      <td><code>/booking/{id}</code></td>
      <td>Excluir reserva com autenticação</td>
      <td>Status de exclusão esperado</td>
    </tr>
    <tr>
      <td>DELETE</td>
      <td><code>/booking/{id}</code></td>
      <td>Excluir reserva sem autenticação</td>
      <td>Acesso negado ou erro esperado</td>
    </tr>
    <tr>
      <td>GET</td>
      <td><code>/booking/{id}</code></td>
      <td>Consultar reserva após exclusão</td>
      <td>Resposta de não encontrado</td>
    </tr>
    <tr>
      <td>GET</td>
      <td><code>/ping</code></td>
      <td>Verificação de health check</td>
      <td>Resposta de Criado ping</td>
    </tr>
  </tbody>
</table>
</div>

## Como executar localmente

<div>
1. Instale Node.js.
2. Execute `npm ci`.
3. Execute `npm run test:api`.
4. Abra `reports/api-report.html`.
</div>

## CI e relatório

<div>
Os testes são executados a cada push pelo GitHub Actions.
Relatório: [Ver relatório](https://hitalopatricioaraujo.github.io/ApiTest-RestfulBooker/)
</div>
## Limitações
<div>
A API usada é pública e de demonstração; disponibilidade e dados podem variar.
Os testes não fazem carga nem usam dados pessoais ou credenciais reais.
</div>
