# Plano e Estratégia de Testes Adaptada

Baseado na ISO-29119-3.

**1\. Épico e Estimativa Geral de Esforço em Testes**

Épico: Gerenciamento de Membros  
Estimativa: 10h

 **2\. User Stories e Estimativa de Esforço em Testes**

| Código | Descrição | Esforço |
| :---: | :---- | :---: |
| US-001 | Autenticação | 1 |
| US-002 | Criação de membros | 3 |
| US-003 | Consultar membros | 1 |
| US-004 | Atualizar informações de membro | 3 |
| US-005 | Exclusão de membro | 1 |

 

**3\. Condições de Teste e Camadas**

**US-001: Autenticação**

| ID | Condição | Resultado Esperado | Camada |
| :---- | :---- | :---- | :---- |
| **CT-001** | Realizar autenticação | Token gerado | API |

 

**US-002 – Criação de Membros**

| ID | Condição | Resultado Esperado | Camada |
| :---- | :---- | :---- | :---- |
| **CT-001** | Realizar criação de membro com perfil admin | Membro admin criado | API |
| **CT-002** | Realizar criação de membro com perfil comum | Membro comum criado | API |

 

**US-003: Consultar Membros**

| ID | Condição | Resultado Esperado | Camada |
| :---- | :---- | :---- | :---- |
| **CT-001** | Consultar todos os membros | Lista de membros retornada | API |
| **CT-002** | Consultar um membro por id | Membro consultado retornado | API |

 

**US-004: Atualizar Informações de Membro**

| ID | Condição | Resultado Esperado | Camada |
| :---- | :---- | :---- | :---- |
| **CT-001** | Atualizar todos os dados do membro | Informações atualizadas | API |
| **CT-002** | Atualizar uma informação do cadastro | Informação atualizada | API |

 

**US-005: Exclusão de membro**

| ID | Condição | Resultado Esperado | Camada |
| :---- | :---- | :---- | :---- |
| **CT-001** | Excluir membro | Membro excluído | API |

 

**4\. Missões de Teste Exploratório**

[_Missão 1_](https://github.com/davidcsouto/worship-manager/wiki/Teste-Explorat%C3%B3rio-Baseado-em-Sess%C3%A3o#relat%C3%B3rio-de-sess%C3%A3o---miss%C3%A3o-1)
*  *Explore* a funcionalidade do endpoint Membros  
   *Com* Heurística de Testes com foco em Abordagem Contrária e Testes como experimentos  
   *Para descobrir* se a API funciona da forma esperada e mantém a integridade dos dados

 

**5\. Automação de Testes**

Automação de testes visando garantir os principais fluxos dentro do endpoint de Membros.

| ID | Condição | Resultado Esperado | Camada |
| :---- | :---- | :---- | :---- |
| **CT-001** | Realizar autenticação | Token gerado | API |
| **CT-002** | Realizar criação de membro com perfil admin | Membro admin criado com sucesso | API |
| **CT-003** | Realizar criação de membro com perfil comum | Membro comum criado | API |
| **CT-004** | Consultar um membro | Membro retornado | API |
| **CT-005** | Consultar um membro por id | Membro consultado retornado | API |
| **CT-006** | Atualizar todos os dados do membro | Informações atualizadas | API |
| **CT-007** | Atualizar uma informação do cadastro | Informação atualizada | API |
| **CT-007** | Excluir membro | Membro excluído | API |

**6\. Mapeamento dos Dados de Teste**

| Dado | Tipo | Responsável | Status |
| :---- | :---- | :---- | :---- |
| Email e password | Usuário Admin | David Costa Souto | Feito |

 

**7\. Defeitos Conhecidos** 

| ID | Defeito | Camada |
| :---- | :---- | :---- |
| **DEF-001** | Membro criado com sucesso com espaço em branco no e-mail. | API |
| **DEF-002** | Membro criado com sucesso usando e-mail sem formatação correta. | API |
| **DEF-003** | Token de usuário excluído continua válido para realizar operações de CRUD. | API |