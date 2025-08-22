# Requisitos Funcionais

**RF01 \- Autenticação com Token**	

**Descrição**: O sistema deve realizar autenticação utilizando token JWT, protegendo todas as operações.

**RF02 \-	Gerenciar Níveis de Acesso**	

**Descrição**: O sistema deve permitir que apenas o Administrador crie e altere o nível de acesso dos membros.

**RF03 \- Criar Membro**

**Descrição**: O sistema deve permitir o cadastro de novos membros com campos: Nome e Tipo de Voz ou Instrumento.

**RF04 \- Atualizar Membro**

**Descrição**: O sistema deve permitir a atualização dos dados de um membro existente, incluindo alteração de nível de acesso.

**RF05 \- Consultar Membro**

**Descrição**: O sistema deve permitir a consulta de membros cadastrados, incluindo a consulta por ID

**RF06 \- Excluir Membros**

**Descrição**: O sistema deve permitir a exclusão de um membro (ação restrita apenas a membros com perfil de Administrador).

**RF07 \- Categorização de Membros**	

**Descrição**: O sistema deve permitir a categorização de membros por tipo de voz ou instrumento.

**RF08 \- Restrição de Gerenciamento de Membros**

**Descrição**: Apenas o perfil de Administrador poderá gerenciar (criar, editar, excluir) os membros.

**RF09 \- Gerenciamento de Músicas**

**Descrição**: O sistema deve permitir criar, editar, excluir e listar músicas.

**RF10 \- Campos da Música**

**Descrição**: O cadastro de músicas deve conter: Nome da música, Tonalidade, Link de versão, Letra e Solista (membro cadastrado).

**RF11 \- Criar Escala**

**Descrição**: O sistema deve permitir a criação de escalas selecionando músicas e solista previamente cadastrados.

**RF12 \- Listar Escalas**	

**Descrição**: O sistema deve permitir a listagem das escalas cadastradas.

**RF13 \- Atualizar Escala**

**Descrição**: O sistema deve permitir a atualização de escalas existentes.

**RF14 \- Excluir Escala**

**Descrição**: O sistema deve permitir a exclusão de escalas cadastradas.  
