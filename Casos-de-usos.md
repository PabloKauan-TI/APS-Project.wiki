# Casos de uso completos

## Gerenciar Catálogo 

**Sumário:** Este caso de uso descreve como o administrador pode gerenciar o catálogo de filmes no sistema. 

**Ator Primário:** Administrador.

**Precondições:**  
O administrador está autenticado no sistema.\
O sistema de gerenciamento de catálogo está operacional. 

**Fluxo Principal:**\
O administrador acessa a funcionalidade de gerenciamento de catálogo no sistema.\
O sistema exibe uma lista de opções de gerenciamento do catálogo, como adicionar novo filme, editar filme existente, ou remover filme do catálogo.\
O administrador seleciona a opção desejada para gerenciar o catálogo.\
O sistema processa as informações e atualiza o catálogo conforme as ações realizadas pelo administrador.

**Fluxo de Exceção:** 
Se o sistema encontrar algum problema ao processar as informações ou realizar as ações de gerenciamento do catálogo, será exibida uma mensagem de erro e o administrador será informado sobre o problema. 

**Pós-condições:** O catálogo de filmes é gerenciado com sucesso pelo administrador, com adição, edição ou remoção de filmes conforme necessário. Em caso de problemas no gerenciamento do catálogo, o sistema fornece feedback apropriado ao administrador. 


## Registrar Evento 

**Sumário:** Este caso de uso descreve como o administrador pode registrar um novo evento especial no sistema do cinema, como uma estreia de filme, uma sessão especial, uma prévia exclusiva, ou um evento promocional. 

**Ator Primário:** Administrador 

**Precondições:**  
O administrador está autenticado no sistema.\
O sistema de registro de eventos está operacional. 

**Fluxo Principal:**\
O administrador acessa a funcionalidade de registro de eventos no sistema.\
O sistema exibe um formulário de registro de evento, solicitando informações sobre o evento, como título, data, local, descrição, entre outros detalhes.\
O administrador preenche o formulário com as informações do evento.\ 
O administrador confirma o registro do evento.\
O sistema processa as informações e registra o evento no sistema.\

**Fluxo de Exceção:**
Se o sistema encontrar algum problema ao processar as informações ou registrar o evento, será exibida uma mensagem de erro e o administrador será informado sobre o problema. 

**Pós-condições:** O evento é registrado com sucesso no sistema pelo administrador. Em caso de problemas no registro do evento, o sistema fornece feedback apropriado ao administrador. 


## Visualizar Relatórios 

**Sumário:** Este caso de uso descreve como um Administrador pode visualizar os relatórios financeiros gerados pelo Financeiro do cinema. 

**Ator Primário:** Administrador 

**Precondições:**\
O administrador está autenticado no sistema.\
O sistema de geração de relatórios está operacional. 

**Fluxo Principal:**\
O Administrador acessa a funcionalidade de visualização de relatórios financeiros no sistema.\
O sistema exibe uma lista de relatórios financeiros disponíveis, como relatórios de vendas, receitas, despesas, lucros, entre outros. 
O Administrador seleciona o relatório específico que deseja visualizar.\
O sistema exibe o relatório selecionado na tela, mostrando os dados financeiros relevantes de acordo com os parâmetros do relatório.\
O sistema permite que o Administrador navegue entre diferentes relatórios ou retorne à lista de relatórios disponíveis.\

**Fluxo de Exceção:** 
Se o sistema encontrar algum problema ao gerar ou exibir o relatório, será exibida uma mensagem de erro e o administrador será informado sobre o problema. 

**Pós-condições:** O administrador visualiza com sucesso o relatório selecionado no sistema. Em caso de problemas na visualização do relatório, o sistema fornece feedback apropriado ao administrador. 

## Controlar Estoque de ingressos 

**Sumário:** Este caso de uso descreve como um Administrador pode controlar o estoque de ingressos disponíveis no sistema do cinema, monitorando a quantidade de ingressos vendidos e disponíveis para cada sessão de filme. 

**Ator Primário:** Administrador 

**Precondições:**\  
O administrador está autenticado no sistema.\
O sistema de controle de estoque de ingressos está operacional. 

**Fluxo Principal:**
O Administrador acessa a funcionalidade de controle de estoque de ingressos no sistema.\
O sistema exibe uma lista de sessões de filmes agendadas, juntamente com o número de ingressos disponíveis e vendidos para cada sessão.\
O Administrador pode optar por visualizar e adicionar ou remover ingressos.\
O sistema exibe atualizações do estoque de ingressos após qualquer adição ou remoção de ingressos.\

**Fluxo de Exceção:** 
Se o sistema encontrar algum problema ao processar as informações ou realizar as operações de controle de estoque de ingressos, será exibida uma mensagem de erro e o administrador será informado sobre o problema. 

**Pós-condições:** O estoque de ingressos é controlado com sucesso pelo administrador, com adição, remoção ou atualização de ingressos conforme necessário. Em caso de problemas no controle de estoque de ingressos, o sistema fornece feedback apropriado ao administrador. 


## Logar 

**Sumário:** Este caso de uso descreve como um cliente pode realizar o login no sistema, enquanto o administrador está disponível para suporte adicional ou para acessar funcionalidades administrativas, e um financeiro pode acessar funcionalidades relacionadas à gestão financeira. 

**Ator Primário:** Cliente 

**Ator Secundário:** Administrador 

**Ator Terciário:** Financeiro 

**Precondições:**\
O sistema de login está operacional.\
O cliente, o administrador e o financeiro possuem um registro no sistema com um nome de usuário e senha válidos. 

**Fluxo Principal:**\
O Cliente acessa a página de login do sistema.\
O Cliente insere seu nome de usuário e senha nos campos apropriados.\ 
O sistema valida as credenciais do cliente.\ 
O Cliente pode tentar fazer login novamente ou solicitar uma redefinição de senha, se necessário. 

**Fluxo Alternativo (Administrador):** 
O administrador acessa a página de login do sistema.\
O administrador insere suas credenciais de administrador nos campos apropriados.\ 
O sistema valida as credenciais do administrador.\ 
O administrador pode tentar fazer login novamente ou solicitar uma redefinição de senha, se necessário.\ 

**Fluxo Alternativo (Financeiro):**
O financeiro acessa a página de login do sistema.\
O financeiro insere suas credenciais de financeiro nos campos apropriados.\ 
O sistema valida as credenciais do financeiro.\ 
O financeiro pode tentar fazer login novamente ou solicitar uma redefinição de senha, se necessário.\ 

**Fluxo de Exceção:**\  
Se o sistema estiver temporariamente fora do ar ou indisponível, uma mensagem de erro será exibida, informando ao cliente ou administrador que o login não pode ser realizado no momento.\ 
Se ocorrer um erro durante o processo de autenticação, o sistema exibirá uma mensagem de erro genérica e solicitará ao usuário que tente novamente. 

**Pós-condições:** O usuário é autenticado com sucesso no sistema e pode acessar as funcionalidades correspondentes ao seu papel. Em caso de falha na autenticação, o sistema fornece feedback apropriado para o cliente ou administrador. 


## Cadastrar 

**Sumário:** Este caso de uso descreve como um cliente pode se cadastrar no sistema, enquanto o administrador está disponível para oferecer suporte adicional ou acessar funcionalidades administrativas relacionadas aos registros de usuários, e um financeiro pode realizar ações específicas relacionadas ao cadastro de clientes. 

**Ator Primário:** Cliente 

**Ator Secundário:** Administrador 

**Ator Terciário:** Financeiro 

**Precondições:**\
O sistema de cadastro está operacional.\ 
O Cliente, o Administrador e o Financeiro não possuem uma conta registrada no sistema.

**Fluxo Principal:**\
O cliente acessa a página de cadastro do sistema.\
O cliente preenche o formulário de registro com suas informações pessoais, incluindo nome, endereço de e-mail, senha, data de nascimento, entre outros.\
O sistema valida os dados inseridos pelo cliente, verificando se o endereço de e-mail é único e se a senha atende aos critérios de segurança estabelecidos.\
O sistema autentica automaticamente o cliente e redireciona para a página inicial do cliente. 

**Fluxo Alternativo (Administrador):**\
O administrador acessa a página de cadastro do sistema.\
O administrador preenche o formulário de registro com as informações do novo administrador, conforme solicitado.\
O sistema valida os dados inseridos pelo administrador.\
O sistema autentica automaticamente o Administrador e redireciona para a página inicial do Administrador. 

**Fluxo Alternativo (Financeiro):**\
O financeiro acessa a página de cadastro do sistema.\
O financeiro preenche o formulário de registro com as informações do novo financeiro, conforme solicitado.\
O sistema valida os dados inseridos pelo financeiro.\
O sistema autentica automaticamente o Financeiro e redireciona para a página inicial do Financeiro. 

**Fluxo de Exceção:**  
Se o sistema estiver temporariamente fora do ar ou indisponível, uma mensagem de erro será exibida, informando ao cliente ou administrador que o cadastro não pode ser realizado no momento. 
Se ocorrer um erro durante o processo de autenticação, o sistema exibirá uma mensagem de erro genérica e solicitará ao usuário que tente novamente. 

**Pós-condições:** O novo usuário é cadastrado com sucesso no sistema e pode acessar as funcionalidades disponíveis para usuários registrados. Em caso de falha no cadastro, o sistema fornece feedback apropriado para o cliente ou administrador. 

## Acessar Catálogo 

**Sumário:** Este caso de uso descreve como um cliente pode acessar o catálogo de filmes disponíveis no sistema, enquanto o administrador está disponível para oferecer suporte adicional ou acessar funcionalidades administrativas relacionadas ao catálogo. 

**Ator Primário:** Cliente 

**Ator Secundário:** Administrador 

**Precondições:**\ 
O sistema de acesso ao catálogo está operacional.\
O Cliente e o Administrador estão autenticados no sistema. 

**Fluxo Principal:**
O cliente acessa a página principal do sistema após o login.\
O cliente seleciona a opção "Catálogo" ou "Filmes" no menu de navegação.\
O sistema exibe uma lista de filmes disponíveis no catálogo, incluindo títulos, gêneros, classificações, sinopses e pôsteres.\
O cliente pode percorrer a lista de filmes, visualizar detalhes de cada filme e decidir quais filmes deseja assistir.\
Se o cliente decidir assistir a um filme específico, ele pode selecionar o filme para obter mais informações ou reservar ingressos, se disponíveis.\
O sistema redireciona o cliente para a página de detalhes do filme, onde ele pode visualizar informações adicionais, como horários de exibição, disponibilidade de ingressos e trailers.\
Se o cliente optar por reservar ingressos para o filme, ele pode selecionar a opção apropriada e seguir as instruções fornecidas pelo sistema para concluir a reserva.

**Fluxo Alternativo (Administrador):** 
Durante o processo de acesso ao catálogo, o sistema detecta que um administrador está tentando acessar a página do catálogo. 
O administrador acessa a página do catálogo do sistema.\
O sistema exibe a lista completa de filmes disponíveis no catálogo, incluindo informações detalhadas sobre cada filme.\
O administrador pode visualizar, editar ou adicionar novos filmes ao catálogo, conforme necessário, utilizando as funcionalidades administrativas disponíveis.\
Após realizar as alterações desejadas, o administrador pode sair da interface de administração e retornar à visualização padrão do catálogo.\

**Fluxo de Exceção:**
Se não houver filmes disponíveis no catálogo ou se ocorrer um erro ao acessar o catálogo, o sistema exibirá uma mensagem informando ao cliente que o catálogo não está disponível no momento. 

**Pós-condições:** O cliente pode acessar e navegar pelo catálogo de filmes disponíveis no sistema e o administrador pode visualizar e gerenciar o catálogo de filmes, adicionando, editando ou removendo filmes conforme necessário. 


## Visualizar Sinopse 

**Sumário:** Este caso de uso descreve como um cliente pode visualizar a sinopse de um filme no sistema, enquanto o administrador está disponível para suporte adicional. 

**Ator Primário:** Cliente 

**Ator Secundário:** Administrador 

**Precondições:**\ 
O sistema de visualização de filmes está operacional.\ 
O cliente e o administrador estão autenticados no sistema. 

**Fluxo Principal:**\
O cliente acessa a página principal do sistema após o login.\ 
O cliente navega até a seção de catálogo ou pesquisa pelo filme desejado.\ 
O cliente seleciona o filme desejado para visualizar detalhes.\
O sistema exibe informações detalhadas sobre o filme, incluindo título, gênero, classificação, horários de exibição e sinopse.\ 
O cliente lê a sinopse do filme.\

**Fluxo Alternativo (Administrador):**\ 
Durante o processo de visualização de filmes, o sistema detecta que um administrador está tentando acessar a sinopse de um filme.\ 
O administrador acessa a página de detalhes do filme.\
O sistema exibe informações detalhadas sobre o filme, incluindo título, gênero, classificação, horários de exibição e sinopse.\ 
O administrador lê a sinopse do filme e tem a opção de modifica-la.\ 

**Fluxo de Exceção:** 
Se o filme não estiver disponível no catálogo ou se ocorrer um erro ao acessar as informações do filme, o sistema exibirá uma mensagem informando ao cliente ou administrador que as informações não estão disponíveis no momento 

**Pós-condições:** O cliente ou administrador pode visualizar a sinopse do filme desejado. Em caso de falha na visualização da sinopse, o sistema fornece feedback apropriado para o cliente ou administrador. 


## Ver Carrinho 

**Sumário:** Este caso de uso descreve como um cliente pode visualizar e gerenciar os itens em seu carrinho de compras no sistema. 

**Ator Primário:** Cliente 

**Precondições:**\ 
O sistema de carrinho de compras está operacional.\ 
O cliente está autenticado no sistema. 

**Fluxo Principal:**\ 
O cliente acessa a página principal do sistema após o login.\ 
O cliente navega até a seção do carrinho de compras.\ 
O sistema exibe os itens atualmente presentes no carrinho do cliente, incluindo nome do filme, quantidade e preço unitário.\ 
O cliente visualiza os itens em seu carrinho e o total a pagar.\ 

**Fluxo de Adicionar ao Carrinho:**\ 
O cliente decide adicionar um novo item ao seu carrinho.\ 
O cliente navega até a página de detalhes do filme desejado.\ 
O cliente seleciona a opção "Adicionar ao Carrinho".\ 
O sistema adiciona o item ao carrinho do cliente. 

**Fluxo Remover do Carrinho:**\ 
O cliente decide remover um item do seu carrinho.\ 
O cliente navega até a seção do carrinho de compras.\ 
O cliente localiza o item que deseja remover e seleciona a opção "Remover".\ 
O sistema remove o item do carrinho do cliente. 

**Fluxo de Exceção:**\
Se o carrinho estiver vazio, o sistema exibe uma mensagem indicando que o carrinho está vazio e incentiva o cliente a adicionar itens.\ 
Se ocorrer um erro ao adicionar ou remover itens do carrinho, o sistema exibirá uma mensagem de erro e solicitará ao cliente que tente novamente. 

**Pós-condições:** O cliente pode visualizar os itens em seu carrinho de compras e realizar operações de adição e remoção de itens conforme desejado. Em caso de falha ao adicionar ou remover itens, o sistema fornece feedback apropriado para o cliente. 

 
## Realizar Pagamento 

**Sumário:** Este caso de uso descreve como um cliente pode realizar o pagamento de sua compra no sistema, tendo as opções de pagamento por PIX, cartão de crédito/débito ou boleto bancário. 

**Ator Primário:** Cliente 

**Precondições:**\ 
O cliente possui itens em seu carrinho de compras.\
O cliente está autenticado no sistema. 

**Fluxo Principal:**\
O cliente acessa a página de pagamento após visualizar os itens em seu carrinho.\ 
O sistema exibe os detalhes da compra, incluindo a lista de itens, o total a pagar e as opções de pagamento disponíveis.\ 
O cliente seleciona a forma de pagamento desejada entre as opções: PIX, cartão de crédito/débito ou boleto bancário.\ 
O cliente fornece as informações necessárias conforme o método de pagamento selecionado.\ 
Para pagamento por PIX, o cliente paga pelo código gerado no sistema.\ 
Para pagamento por cartão de crédito/débito, o cliente insere os dados do cartão, como número, validade e código de segurança, e confirma a transação.\ 
Para pagamento por boleto bancário, o sistema gera o boleto com os detalhes da compra, que o cliente pode imprimir ou pagar online através do seu banco.\ 
O sistema verifica e confirma o pagamento.\ 
O sistema atualiza o status da compra para "Pago".\
O sistema exibe uma confirmação de pagamento bem-sucedido ao cliente. 

**Fluxo de Exceção:**\
Se o cliente desistir do pagamento antes de concluir a transação, o sistema cancela o processo e mantém os itens no carrinho de compras.\ 
Se ocorrer um erro durante o processo de pagamento, o sistema exibirá uma mensagem de erro e fornecerá instruções para o cliente tentar novamente ou escolher uma forma de pagamento diferente. 

**Pós-condições:** O cliente realiza o pagamento com sucesso e os itens da compra são processados para entrega ou disponibilização. Em caso de falha no pagamento, o sistema fornece feedback apropriado para o cliente. 

 
## Gerenciar Gastos 

**Sumário:** Este caso de uso descreve como o ator financeiro pode gerenciar os gastos do sistema, tendo as opções de adicionar prejuízos e remover prejuízos. 

**Ator Primário:** Financeiro 

**Precondições:**\
O financeiro está autenticado no sistema.\
O sistema de gerenciamento de gastos está operacional. 

**Fluxo Principal:**\
O financeiro acessa a funcionalidade de gerenciamento de gastos no sistema.\
O sistema exibe os gastos atuais, incluindo lucros e prejuízos.\
O financeiro seleciona a opção de adicionar prejuízo.\
O sistema solicita que o financeiro insira os detalhes do prejuízo, como valor e descrição.\
O financeiro insere os detalhes do prejuízo e confirma a adição.\
O sistema registra o prejuízo adicionado e atualiza os registros de gastos.\
O sistema exibe uma confirmação de que o prejuízo foi adicionado com sucesso. 

**Fluxo de Adicionar Prejuízo:**\
O ator financeiro acessa a funcionalidade de gerenciamento de gastos no sistema.\ 
O sistema exibe os gastos atuais, incluindo lucros e prejuízos.\ 
O ator financeiro seleciona a opção de adicionar prejuízo.\ 
O sistema solicita que o ator financeiro insira os detalhes do prejuízo, como valor e descrição.\ 
O ator financeiro insere os detalhes do prejuízo e confirma a adição.\ 
O sistema registra o prejuízo adicionado e atualiza os registros de gastos.\ 
O sistema exibe uma confirmação de que o prejuízo foi adicionado com sucesso. 

**Fluxo de Remover Prejuízo:**\ 
O financeiro acessa a funcionalidade de gerenciamento de gastos no sistema.\ 
O sistema exibe os gastos atuais, incluindo lucros e prejuízos.\ 
O financeiro seleciona a opção de remover prejuízo.\ 
O sistema exibe uma lista dos prejuízos registrados.\ 
O financeiro seleciona o prejuízo que deseja remover.\
O sistema solicita confirmação para remover o prejuízo selecionado.\ 
O financeiro confirma a remoção do prejuízo.\ 
O sistema remove o prejuízo selecionado dos registros de gastos.\ 
O sistema exibe uma confirmação de que o prejuízo foi removido com sucesso. 

**Fluxo de Exceção:** 
Se não houver prejuízos registrados para remover, o sistema exibirá uma mensagem indicando que não há prejuízos a serem removidos.\ 
Se ocorrer um erro durante o processo de adição ou remoção de prejuízos, o sistema exibirá uma mensagem de erro e fornecerá instruções para o ator financeiro tentar novamente. 

**Pós-condições:** O financeiro adiciona ou remove prejuízos com sucesso, e os registros de gastos são atualizados conforme as operações realizadas. Em caso de falha na adição ou remoção de prejuízos, o sistema fornece feedback apropriado para o financeiro. 


## Visualizar Dashboard 

**Sumário:** Este caso de uso descreve como o financeiro pode visualizar o dashboard do sistema, que fornece uma visão geral dos dados financeiros e estatísticas relevantes. 

**Ator Primário:** Financeiro 

**Precondições:**\  
O financeiro está autenticado no sistema.\ 
O sistema de dashboard está operacional. 

**Fluxo Principal:**\
O financeiro acessa a funcionalidade de visualização de dashboard no sistema.\ 
O sistema gera e exibe o dashboard, que contém diferentes gráficos, tabelas e métricas relacionadas às finanças do sistema.\ 
O financeiro analisa as informações apresentadas no dashboard, como receitas, despesas, lucros, prejuízos, tendências de vendas, entre outros.\
O financeiro pode interagir com os elementos do dashboard, como filtrar por períodos específicos, visualizar detalhes adicionais dos dados e exportar relatórios, se necessário. 

**Fluxo de Exceção:**  
Se o sistema encontrar algum problema ao gerar o dashboard, como falha na conexão com a fonte de dados ou indisponibilidade temporária, será exibida uma mensagem de erro e o financeiro será informado sobre o problema. 

**Pós-condições:** O financeiro visualiza com sucesso o dashboard do sistema, obtendo insights sobre a situação financeira e o desempenho do negócio. Em caso de problemas na geração do dashboard, o sistema fornece feedback apropriado ao financeiro. 


## Gerar Relatório 

**Sumário:** Este caso de uso descreve como o financeiro pode gerar um relatório específico no sistema para analisar dados financeiros e estatísticas relevantes. 

**Ator Primário:** Financeiro 

**Precondições:**\  
O financeiro está autenticado no sistema.\ 
O sistema de geração de relatórios está operacional. 

\Fluxo Principal:**\
O financeiro acessa a funcionalidade de geração de relatório no sistema.\ 
O sistema exibe uma lista de opções de relatórios disponíveis para o financeiro escolher.\ 
O financeiro seleciona o tipo de relatório que deseja gerar, como relatório de receitas, despesas, lucros, prejuízos, entre outros.\ 
O sistema solicita que o financeiro especifique os parâmetros do relatório, como período de tempo, categorias específicas, ou outros critérios de filtragem.\ 
O financeiro fornece os parâmetros necessários para a geração do relatório.\ 
O sistema processa as informações e gera o relatório conforme os parâmetros especificados.\
O sistema exibe o relatório gerado para o financeiro, apresentando os dados de forma clara e organizada. 

**Fluxo de Exceção:**  
Se o sistema encontrar algum problema ao gerar o relatório, como falta de dados ou erro de processamento, será exibida uma mensagem de erro e o financeiro será informado sobre o problema. 

**Pós-condições:** O financeiro obtém com sucesso o relatório gerado, permitindo análise detalhada dos dados financeiros conforme necessário. Em caso de problemas na geração do relatório, o sistema fornece feedback apropriado ao financeiro. 