# Relatório de Sessão - Missão 1

Inspirado no artigo de John Bach sobre Session-Based Test Management (2001)

 

| Data e Hora do Início | Nome do Testador | Módulo |
| :---- | :---- | :---- |
| 20/08/2025 13:45 | David Costa Souto | Membros |

 

**Test Charter:**  
 *Explore* a funcionalidade do endpoint Membros

*Com* Heurística de Testes com foco em Abordagem Contrária e Testes como experimentos

*Para descobrir* se a API funciona da forma esperada e mantém a integridade dos dados

 

**Tamanho da Sessão:**  
 15 minutos

 

**Notas\*:**

 (I) Na criação de um novo membro, o sistema permitiu que fosse criado com sucesso um membro que tem espaço em branco no email.

 (I) Repetindo a operação acima sem o espaço no e-mail obtive sucesso também.

(I) Foi observado que o campo password se informado um espaço em branco, permite a criação do membro.

 Foi permitido a autenticação usando a senha com espaço em branco.

 Criado um membro com e-mail totalmente em branco (contendo apenas um espaço)

(R) É possível criar usuário com nível de acesso de Admin com e-mail com espaço em branco.

 (R) Usando um token de admin, foi possível excluir a conta desse admin e usando o mesmo token, criar um novo usuário. 

**Defeitos:**

1\. Membro criado com sucesso após deixar o campo e-mail apenas com um espaço em branco.

2\.  API permite a criação de um membro com e-mail sem formatação correta (usuario.123).

3\. Mesmo com usuário excluído, é possível realizar todas as operações usando o seu token.

 

**Perguntas:**

1\.      A API deveria permitir deletar o usuário admin logado e usando o token do usuário excluído, criar um novo usuário?

2\.      Qual o comportamento da API com relação ao token após o usuário ter sido excluído?