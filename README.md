# Steel Control - Sistema de Gestão de Estoque para loja de Ferramentas 

O **Steel Control** é uma aplicação web desenvolvida em PHP para gerenciar o almoxarifado de uma fabricante de ferramentas manuais. O sistema soluciona desafios críticos de controle ao registrar entradas e saídas, evitando custos elevados com excesso de estoque e falta de materiais na produção. A ferramenta garante rastreabilidade e transparência, mantendo um histórico completo das operações e emitindo alertas de estoque mínimo.

---

## Especificação de Requisitos de Software
Especificação dos Requisitos de Software (SRE)  
Estrutura Baseada na ISO/IEC/IEEE 29148:2018

## 1. Introdução

#### 1.1 Escopo do Sistema
Este documento define os requisitos para a aplicação **Steel Control**, que tem como escopo o gerenciamento informatizado de estoque de ferramentas. A plataforma será responsável por organizar produtos com grande variação de especificidades, como martelos com diferentes cabeças e chaves de fenda com revestimentos variados. 

O sistema permitirá ao usuário cadastrar itens, visualizar dados e registrar a entrada e saída de materiais de forma intuitiva. Além disso, contará com um mecanismo de alerta automático acionado sempre que um produto atingir o nível abaixo do estoque mínimo configurado. Toda a aplicação será construída com **PHP** e **PostgreSQL**.

#### 1.2 Propósito
O projeto Steel Control tem como propósito modernizar e dar transparência aos processos do almoxarifado, que atualmente enfrenta problemas pela ausência de um sistema informatizado. A aplicação visa garantir a rastreabilidade total dos itens, identificando o responsável e a data de cada movimentação de estoque, mitigando o risco de obsolescência e a falta de produtos em momentos cruciais.

---

## 2. Descrição Global

#### 2.1 Prototipagem Figma - Média Fidelidade
*[O link para a prototipagem visual será inserido aqui quando o design for criado]*

#### 2.2 Funções do Sistema
O sistema deve realizar as seguintes funções principais:
* Autenticar usuários através de uma interface de login, informando o motivo em caso de falha de acesso.
* Exibir o nome do usuário logado na interface principal e permitir que ele faça logout de forma segura.
* Cadastrar dados de novos produtos/ferramentas no banco de dados.
* Consultar produtos através de uma listagem carregada automaticamente, permitindo buscar itens específicos por meio de um campo de busca.
* Editar ou excluir o registro de produtos já existentes no banco de dados.
* Validar a inserção de dados, exibindo alertas em caso de ausência ou preenchimento inválido nos formulários.
* Gerenciar o estoque selecionando produtos para registrar movimentações de "entrada" ou "saída", informando a data da operação.
* Emitir uma verificação e alerta automático a cada saída caso o produto atinja um nível de estoque abaixo do mínimo.
* Gravar no histórico o responsável e a data de cada operação realizada no sistema.

#### 2.3 Características dos Usuários

| Usuário | Descrição |
| :--- | :--- | 
| **Administrador (Gerente)** | Usuário que possui acesso total ao sistema. Embora o escopo inicial foque no almoxarifado, este perfil gerencia os usuários, define os limites de estoque mínimo e audita o histórico completo de movimentações. |
| **Usuário (Funcionário)** | Usuário operacional e principal ator do sistema. É responsável por cadastrar os produtos, buscar itens na listagem e gerenciar de forma intuitiva o fluxo diário de entradas e saídas de ferramentas. |

---

