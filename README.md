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
        <th>GET</th>
        <th>/booking</th>
        <th>Consultar reservas</th>
        <th>Status de sucesso; corpo com lista de IDs</th>
      </tr>
    </tbody>
    </table>
			
			
GET	/booking/{id}	Consultar ID existente	Status de sucesso; campos e tipos esperados
GET	/booking/{id}	Consultar ID inexistente	Resposta de não encontrado
POST /auth	Criar token com credenciais válidas	Token presente na resposta
POST	/auth	Credenciais inválidas ou ausentes	Resposta de erro; sem token válido
POST	/booking	Criar reserva com dados válidos	Status de criação; ID e dados da reserva
POST	/booking	Enviar campo obrigatório ausente ou tipo inválido	Erro ou validação compatível com a API
PUT	/booking/{id}	Atualizar reserva com autenticação	Status de sucesso; resposta reflete a atualização
PUT	/booking/{id}	Atualizar sem autenticação	Acesso negado ou erro esperado
GET	/booking/{id}	Consultar depois de atualizar	Dados atualizados
DELETE	/booking/{id}	Excluir reserva com autenticação	Status de exclusão esperado
GET	/booking/{id}	Consultar após exclusão	Não encontrado
</div>
