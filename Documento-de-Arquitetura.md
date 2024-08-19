# 1. Introdução
##1.1 Finalidade
Este documento possui como finalidade a elucidação das questões relacionadas à implementação arquitetural do projeto controle da chave, desenvolvido nas disciplinas Análise de Desemvolvimento de Sistemas, que possui como cliente principal a diretoria da escola CEM 01 do Gama.
## 1.2 Escopo
Este artefato documenta assuntos relacionados a visões de casos de uso e de lógica do projeto.
# 2. Visão dos Casos de Uso
![aps drawio](https://github.com/kaue012/projeto-de-controle-de-chaves/assets/164079758/adc200e4-76d6-403a-b1b2-4a729b25a767)
# 2.1 Atores de Casos de Uso
|Autor|Descrição|
|-----|---------|
|Adm(Diretor)|O adm irá manter os dados do corpo docente, dos alunos e poderá consultar os dados dos alunos|
|Aluno|O aluno irá registrar sua entrada e saída e poderá consultar seus dados|
|Responsável|O responsável pode consultar os dados do aluno e será notificado da sua entrada e saída|
|Professor|O professor pode consultar dados dos alunos e gerar notificação|
|Secretário|O secretário pode registrar nota e consultar dados dos aluno|
# 2.2 Descrições de Casos de Uso
|Caso de Uso|Descrição|
|-----------|---------|
|UC01 - Cadrastrar posse da Chave|Cadrastar entrga da chave pra um usuário.|
|UC02 - Consultar posse da chave.|Saber quem esta com a chave, local hora é data.|
|UC03 - Transferir posse da Chave|Somente usuários autorizados podem fazer esta ação.|
|UC04 - Solicitar uma autorização|Usuario faz uma requisição para ter a autorização da posse da chave.|
|UC05 - Atualizar posse da chave.|Saber qual usuário esta com a chave.|
|UC06 - Retirar posse da Chave|Tempo de entrega alcançada e o usuário perderá a posse da chave.|
|UC07 - Manter Chave|Fazer uma solicitação para continuar com a posse da chave.|
|UC08 - Visualizar Boletim|Acessar o boletim de um determinado aluno.|
|UC09 - Visualizar advertências/suspensões|Acessar o número de advertências/suspensões de um determinado aluno.|
|UC10 - Dar nota|Adicionar notas dos alunos.|
|UC11 - Registrar entrada/saída|Registrar a hora de entrada ou saída do aluno.|
|UC12 - Notificar os Responsáveis|Mandar SMS para os responsáveis após entrada/saída do aluno.|
|UC13 - Manter corpo docente|Criar, alterar ou deletar um membro do corpo docente.|
|UC14 - Fazer login|Acessar funcionalidades do sistema.|
# 3 Visão Lógica
## 3.1 Classe
![kaue](https://github.com/user-attachments/assets/6e146699-e27c-4d88-b66b-2ead48415160)
## 3.2 Colobração entre Classes
* O objetivo deste tópico é apresentar as principais colobração entre as classes para executar suas funções dentro  do sistema.
### 3.2.1 Cartão CRC
