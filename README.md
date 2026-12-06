# ApiTest-RestfulBooker


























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
      <td>GET</td>
      <td><code>/booking/{id}</code></td>
      <td>Consultar reserva após exclusão</td>
      <td>Resposta de não encontrado</td>
    </tr>
  </tbody>
</table>
</div>
