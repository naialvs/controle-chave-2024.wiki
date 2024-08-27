# 1. Introdução
## 1.1 Finalidade
Este documento possui como finalidade a elucidação das questões relacionadas à implementação arquitetural do projeto Controle das Chaves, desenvolvido na disciplina de Análise de projeto de Sistema, que possui como cliente principal a diretoria do Instituto Federal do Piauí - Campus Angical.

## 1.2 Escopo
Este artefato documenta assuntos relacionados a visões de casos de uso e de lógica do projeto.

# 2. Visão dos Casos de Uso

![Diagrama sem nome drawio](https://github.com/naialvs/controle-chave-2024/assets/165203366/497fcde9-c1b8-4b3a-b251-a8cbbe7b1df6)

## 2.1 Atores de Caso de Uso
|Atores|Descrição|
|------|---------|
|**Usuário**|É o perfil comum de acesso ao sistema: alunos e terceirizados.|
|**Servidor**|Docentes e Técnicos Administrativos.| 
|**Vigilante**|Perfil responsável por gerenciar posse das chaves.|

## 2.2 Descrições de Casos de Uso
|Caso de uso|Descrição|
|-----------|---------|
|UC01 Solicitar posse da chave|o usuário solicita ao sistema os dados da chave que precisa no momento.|
|UCO2 Consultar posse da chave|ao fornecer os dados, o usuário consulta com quem está a chave solicitada.|
|UC03 Cadastrar posse da chave|após verificar, o vigilante faz o cadastro.|
|UC04 Retirar posse da chave| retirar a autorização do usuário sobre a chave.|
|UC05 Transferir posse da chave| transfere de um usuário para o outro.|

# 3. Visão Lógico
## 3.1 Classe
![n](https://github.com/user-attachments/assets/7b709eb7-6ff9-4bb7-8ef4-e70855978372)

## 3.2 Colaboração entre Classes
* O objetivo deste tópico é apresentar as principais colaborações entre as classes para executar suas funções dentro do sistema.

### 3.2.1 Cartão CRC
![Captura de tela de 2024-08-20 16-30-12](https://github.com/user-attachments/assets/572bf169-17e2-4d61-a1ea-2b87c7009eb9)

### 3.2.2 Lógica das Responsabilidades
**Classe**: Posse

**Responsabilidade**: cadastrar() - Cadastrar a posse de uma chave para um usuário.
- Verificar se o usuário(matrícula) existe.
- Criar objeto usuário.
- Verificar se a chave(código) existe.
- Criar objeto chave.
- Verificar se a chave está disponível.
- Verificar se o usuário tem autorização.
- Adicionar data de entrega da chave.
- Mudar a chave para indisponível.

**Responsabilidade**: devolver() - Retirar a posse da chave de um usuário.
- Verificar se a chave(código) existe.
- Adicionar data de de devolução da chave
- Mudar a chave para disponível. 

**Responsabilidade**: pesquisar() - pesquisar a posse da chave.
- Se uma chave for informada, verificar se a chave existe.
- Exibir os dados do usuário que está com a chave.
- Caso contrário, se um usuário for informado, verificar se esse usuário existe.
- Exibir os dados da chave que está de posse do usuário.

**Responsabilidade**: emAberto() - lista todas as chaves não devolvidas.
- Filtrar as posses que não tem data de devolução registradas.
- Retornar as posses que estão em aberto.

**Responsabilidade**: notificação() - gerar notificação para todos os usuários que não devolveram as chaves
- Verificar se a chave foi devolvida, se não, notificar o usuário sobre a data da devolução.

**Responsabilidade**: transferir() - transferir a posse de uma chave para outro usuário.
- Verificar se a chave existe.
- Verificar usuário que está com a posse.
- Fazer a transferência para outro usuário.