#  Introdução
## 1.1 Finalidade
Este documento possui como finalidade a elucidação das questões relacionadas à implementação arquitetural do projeto Escola-X, desenvolvido nas disciplinas de Métodos de Desenvolvimento de Software e Gestão de Portfólios e Projetos de Software, que possui como cliente principal a diretoria da escola CEM 01 do Gama.

# 1.2 Escopo
 Este artefato documenta assuntos relacionados a visões de casos de uso e de lógica do projeto.
# 2. Visão dos Casos de Uso
![caso de uso drawio (1)](https://github.com/pardinhaa2999/controle-de-chaves/assets/163913385/066e14c8-711e-4396-96b6-35b4efd3022f)

# 2.1 Atores de Casos de Uso
|Ator|Descrição|
|----|---------|
|Usuário|É o perfil comum de acesso ao sistema: de alunos e terceirizados|
|servidor|docentes| e técnicos Administrativos.|
|vigilante|perfil responsável por gerenciar posse das chaves.|

2 Descrições de Casos de Uso

|Caso de uso|descrição|
|-----------|---------|
|UC01 -solicitar autorização|solicitar autorização da chave para o servidor|
|UC02 - consultar posse da chave| saber com quem esta a chave
|UC03 - cadastrar posse da chave|cadastrar a entrega da chave para o usuário
|UC04 - retirar posse da chave|cadastrar a devolução da chave do usuário|
|UC05 -transferir posse da chave|transferir a posse da chave do usuário para outro usuário|
|UC06 - autorizar posse da chave|autorizar a posse da chave para o usuário|
|UC07 - manter chave|consultar,autorizar e registrar a posse da chave|
# 3. visão Lógica
## 3.1 Classes 

![aula2 drawio (1)](https://github.com/user-attachments/assets/7cbaa56d-470d-41c7-9e09-1dfb1db77136)


## 3.2 Colaboração entre Classe
* O objetivo deste tópico é apresentar as principais colaborações entre as class para executar suas funções dentro do sisitema.
### 3.2.1 Cartão CRC
![Posse,Chave](https://github.com/user-attachments/assets/2bddedae-46ff-4798-b8ab-a6b2dab8fcb4)


## 3.2.2 Lógica das Responsabilidades
**Classe**: posse

**Responsabilidade**: cadastrar( ) - cadastrar a posse de uma chave para um usuário.
- Verificar se o usuário(matrícula) existe.
- Criar objeto usuário.
- Verificar se a chave(código) existe.
- Criar objeto chave.
- Verificar se a chave está disponível.
- Verificar se o usuário tem  autorização.
- Validar usuário com senha.
- Add data de entregada da chave.
- Mudar a chave para indisponível.

**Responsabilidade**: devolver() - retirar a posse da chave de um usuário.
- Verificar se a chave(código) existe.
- Add data de devolução de chave.
- Mudar a Chave para disponível.

**Responsabilidades**: pesquisar() - Pesquisar a posse da chave.
- Se uma chave foi informada,Verificar se a chave existe.
- Exibir os dados do Usuário que está com a chave.
- Caso contrário, se um usuário for informado,Verificar se esse usuário existe.
- Exibir os dados da chave que está de posse do usuário.

**Responsabilidades**: emAberto() - Listar todas as chaves não devolvidas.
- Filtrar as posses que não tem  data de devolução registrados.
- Retornar as posses que estão em aberto.

**Responsabilidades**: notificação() - Gerar notificação para todos os usuários que não devolveram as chaves.
- Exibir o registro onde todas as chaves retiradas são registradas.
- Caso a chave não for devolvida revise o registro de controle de chaves e identifique todas as chaves não devolvidas dentro do prazo.



**Responsabilidades**: transferir() - transferir a posse de uma chave para outro usuário.
- Certifique-se de que a pessoa que vai receber a chave está autorizada a possui-la.
- Tenha certeza se a pessoa que está recebendo a chave é de fato quem diz ser.