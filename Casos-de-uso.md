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


## Logar UC004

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


## Cadastrar UC003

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

## Acessar Catálogo UC001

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


## Visualizar Sinopse UC002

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


***
***
# Casos de uso resumidos

## Gerenciar Catálogo 

**Sumário:**\
Este caso de uso descreve como o administrador pode gerenciar o catálogo de filmes do sistema.\ 
Como funcionalidade principal deste tópico, o administrador deve acessar a funcionalidade de gerenciar catálogo no sistema. Logo em seguida o sistema exibe uma lista de opções para o gerenciamento do catálogo, como adicionar novo filme, editar filme, ou remover filme. O sistema irá atualizar as informações e exibir um novo catálogo conforme o administrador pediu.\ 
Caso o sistema apresente problemas ao processar informações ou realizar alguma ação no gerenciamento do catálogo, o próprio sistema irá apresentar uma mensagem de erro para o administrador informando o problema. Caso não ocorra nenhum problema, as alterações serão feitas e o usuário terá acesso quando consultar o catálogo. 


## Registrar Evento 

**Sumário:**\
Este caso de uso descreve como o administrador pode registrar um novo evento especial no sistema do cinema.\
Para executar esta funcionalidade o administrador deve acessar a parte de registro de eventos no sistema, ao acessar a ferramenta o sistema irá exibir um formulário de registro de evento, solicitando informações sobre o evento, como título, data, local, descrição, e etc. O administrador deverá preencher o formulário com as informações do evento, logo sem seguida o sistema pedirá para o administrador confirmar o registro do evento, e logo após confirmado o sistema irá processar as informações e registrar o evento no sistema.\
Caso ocorra algum erro, o sistema irá exibir uma mensagem informando o erro para o administrador. Caso ocorra tudo certo será registrado no sistema. 


## Visualizar Relatórios 

**Sumário:** 
Este caso de uso descreve como um Administrador pode visualizar os relatórios financeiros gerados pelo financeiro do cinema.\
O Administrador deve acessar a funcionalidade de visualização de relatórios financeiros no sistema,  logo aós acessar o sistema irá exibir uma lista de relatórios financeiros disponíveis permitindo o Administrador navegar entre diferentes relatórios, após isso o administrador poderá selecionar o relatório específico que deseja visualizar. Após selecionar o relatório, o sistema irá exibi-lo na tela, mostrando os dados financeiros que contém no relatório.\
Caso haja algum erro ao gerar ou exibir um relatório, o Administrador será informado sobre tal erro a partir de uma mensagem. Caso contrario, o administrador terá acesso ao relatório desejado. 

 
## Controlar Estoque de Ingressos 

**Sumário:**\
Este caso descreve como um Administrador pode controlar o estoque de ingressos disponíveis no sistema do cinema.\
O administrador deve acessar a funcionalidade de controle de estoque de ingressos no sistema.\
Logo após isso o sistema irá exibir uma lista de sessões de filmes agendadas, juntamente com o numero de ingressos disponíveis e vendidos para cada sessão. O administrador poderá optar por visualizar, adicionar ou remover ingressos. O sistema irá exibir atualizações de estoque de ingressos após qualquer adição ou remoção de ingressos.\
Caso encontre algum problema o sistema irá informar através de mensagens de erro e o administrador será avisado. Caso contrario as atualizações feitas pelo administrador serão processadas. 

 

## Logar 

**Sumário:**
Este caso de uso descreve como um cliente pode realizar o login no sistema, enquanto o administrador está disponível para suporte adicional ou para acessar funcionalidades administrativas, e um financeiro pode acessar funcionalidades relacionadas à gestão financeira.\

**Cliente:** o cliente deverá acessar a página de login do sistema, logo em seguida insira nome de usuário e senha nos campos apropriados. Logos aós o sistema irá validar as credenciais do cliente. Logo após a verificação o cliente poderá tentar fazer o login novamente ou solicitar a redefinição de senha, caso necessário.\
**Administrador:** o Administrador deverá acessar a página de login do sistema, logo em seguida insira nome de usuário e senha nos campos apropriados. Logos aós o sistema irá validar as credenciais do Administrador. Logo após a verificação o Administrador poderá tentar fazer o login novamente ou solicitar a redefinição de senha, caso necessário.\ 
**Financeiro:** o financeiro deverá acessar a página de login do sistema, logo em seguida insira nome de usuário e senha nos campos apropriados. Logos aós o sistema irá validar as credenciais do financeiro. Logo após a verificação o financeiro poderá tentar fazer o login novamente ou solicitar a redefinição de senha, caso necessário.\
Caso ocorra algum erro, o sistema irá avisar através de uma mensagem de erro. Caso contrario o login será efetuado. 


## Cadastrar 

**Sumário:**\
Este caso de uso descreve como um cliente pode realizar o cadastro no sistema, enquanto o administrador está disponível para suporte adicional ou para acessar funcionalidades administrativas, e um financeiro pode acessar funcionalidades relacionadas à gestão financeira.

**Cliente:** o cliente acessa a página de cadastro do sistema, logo em seguida o cliente deve preencher o formulário com suas informações pessoais. O sistema irá validar os dados inseridos pelo cliente. O sistema autentica automaticamente o cliente e redireciona para a página inicial do cliente. 
**Administrador:** o Administrador acessa a página de cadastro do sistema, logo em seguida o Administrador deve preencher o formulário com suas informações pessoais. O sistema irá validar os dados inseridos pelo Administrador. O sistema autentica automaticamente o Administrador e redireciona para a página inicial do Administrador. 
**Financeiro:** o financeiro acessa a página de cadastro do sistema, logo em seguida o financeiro deve preencher o formulário com suas informações pessoais. O sistema irá validar os dados inseridos pelo financeiro. O sistema autentica automaticamente o financeiro e redireciona para a página inicial do financeiro.\
Caso ocorra algum erro, o sistema irá avisar através de uma mensagem de erro, caso contrário o cadastro será efetuado.


## Acessar Catálogo 

**Sumário:**\
Este caso de uso descreve como um cliente pode acessar o catálogo de filmes disponíveis no sistema, enquanto o administrador está disponível para oferecer suporte adicional ou acessar funcionalidades administrativas relacionadas ao catálogo. 

**Cliente:** o cliente acessa a página principal do sistema após o login. Logo após o cliente deverá seleciona a opção "Catálogo" ou "Filmes" no menu de navegação.\ 
O sistema exibe uma lista de filmes disponíveis no catálogo. O cliente pode percorrer a lista de filmes, visualizar detalhes de cada filme e decidir quais filmes deseja assistir.\ 
Se o cliente decidir assistir a um filme específico, ele pode selecionar o filme para obter mais informações ou reservar ingressos, se disponíveis.\ 
O sistema redireciona o cliente para a página de detalhes do filme, onde ele pode visualizar informações adicionais, como horários de exibição, disponibilidade de ingressos e trailers.\ 
Se o cliente optar por reservar ingressos para o filme, ele pode selecionar a opção apropriada e seguir as instruções fornecidas pelo sistema para concluir a reserva.\ 
**Administrador:** durante o processo de acesso ao catálogo, o sistema detecta que um administrador está tentando acessar a página do catálogo. O administrador acessa a página do catálogo do sistema.\
O sistema exibe a lista completa de filmes disponíveis no catálogo, incluindo informações detalhadas sobre cada filme.\
O administrador pode visualizar, editar ou adicionar novos filmes ao catálogo, conforme necessário, utilizando as funcionalidades administrativas disponíveis.\
Após realizar as alterações desejadas, o administrador pode sair da interface de administração e retornar à visualização padrão do catálogo.\
Caso ocorra algum erro, o sistema avisará por menagens de erro, caso contrário o catálogo será mostrado normalmente. 


## Visualizar Sinopse 

**Sumário:**\
Este caso de uso descreve como um cliente pode visualizar a sinopse de um filme no sistema, enquanto o administrador está disponível para suporte adicional.\

**Cliente:** o cliente acessa a pagina principal do sistema após o login. Logo após isso o cliente poderá navegar até a seção de catálogo ou pesquisar pelo filme desejado, podendo selecionar o filme desejado para visualizar a sinopse.\ 
**Administrador:** durante o processo de visualização de filmes, o administrador acessa a página de detalhes do filme.\ 
O sistema exibe informações detalhadas sobre o filme, incluindo título, gênero, classificação, horários de exibição e sinopse. O administrador lê a sinopse do filme e tem a opção de modificá-la.\
Caso o filme não esteja disponível no catálogo ou se ocorrer algum tipo de erro ao acessar informações do filme, o sistema irá exibir uma mensagem informando o erro.
 

## Ver Carrinho 

**Sumário:**\
Este caso de uso descreve como um cliente pode visualizar e gerenciar os itens em seu carrinho de compras no sistema.\
O cliente acessar a página principal do sistema após o login, caso deseja reservar uma seção o cliente poderá selecionar sua cadeira e comprar o ingresso, para realizar a compra o cliente adicionará o item ao carrinho, no carrinho, irá ser exibido o preço do ingresso, nome do filme. Tendo também  as opções de remover e adicionar outros itens caso deseje.\
Caso ocorra qualquer tipo de erro o sistema irá exibir uma mensagem informando o erro. 


## Realizar Pagamento 

**Sumário:**\
Este caso de uso descreve como um cliente pode realizar o pagamento de sua compra no sistema, tendo as opções de pagamento por PIX, cartão de crédito/débito ou boleto bancário.\
O cliente após adicionar o os itens pode acessar a aba de pagamento, onde o sistema irá exibir em detalhes as formas de pagamento disponíveis, além de informar valor, opções de parcelamento. Ficando a critério do cliente escolher como deseja efetuar o pagamento e a forma.\
Caso ocorra algum erro na transação, o sistema irá informar o cliente. 

 
## Gerenciar gastos 

**Sumário:**\
Este caso de uso descreve como o ator financeiro pode gerenciar os gastos do sistema, tendo as opções de adicionar prejuízos e remover prejuízos.\
O financeiro poderá acessar a funcionalidade de gerenciamento de gastos no sistema. O sistema possui funcionalidades de exibir os gastos atuais, incluindo o lucro e o prejuízo. O financeiro poderá selecionar a opção que deseja alterar, como atualizar dados de lucro ou prejuízo.\
Em caso de ocorrer algum erro, o sistema irá exibir uma mensagem na tela exibindo o erro. 
 

## Visualizar Dashboard 

**Sumário:**\
Este caso de uso descreve como o financeiro pode visualizar o dashboard do sistema, que fornece uma visão geral dos dados financeiros e estatísticas relevantes.\
O financeiro acessa a funcionalidade de visualização de dashboard, logo em seguida o sistema gera e exibe a o dashboard, contendo diversos gráficos, tabelas e métrica sobre as finanças do sistema. O financeiro poderá interagir e atualizar os dados do dashboard de acordo com os dados apurados.\
Caso haja algum erro na geração ou exibição do dashboard, o sistema avisará. 
 

## Gerar relatório 

**Sumário:**\
 Este caso de uso descreve como o financeiro pode gerar um relatório específico no sistema para analisar dados financeiros e estatísticas relevantes.\
O financeiro acessa a funcionalidade de geração de relatório no sistema. O sistema exibe uma lista de opções de relatórios disponíveis para escolher, caso algum relatório seja selecionado o sistema irá pedir que especifique o parâmetro do relatório, como período de tempo, categorias específicas e etc. O financeiro deve informar todos esses dados ao sistema, e logo em seguida o relatório será gerado.\
Caso ocorra algum erro, o sistema avisará através de uma mensagem de erro. 