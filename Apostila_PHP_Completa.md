# Sumário da Apostila de PHP: Do Zero ao Intermediário

## Apresentação

## Prefácio

## Módulo 01: Introdução ao PHP
- Apresentação do curso
- O que é PHP
- História do PHP
- Como funciona uma aplicação Web
  - Cliente vs. Servidor
  - HTTP
- Instalação do XAMPP
- Instalação do VS Code
- Estrutura de pastas de um projeto PHP
- Primeiro programa PHP
- Integrando HTML + PHP
- Exercícios
- Projeto Prático do Módulo
- Resumo do Módulo
- Checklist de Aprendizagem

## Módulo 02: Variáveis e Tipos de Dados
- Variáveis
  - Declaração e atribuição
  - Regras de nomenclatura
  - Escopo de variáveis (introdução)
- Constantes
  - `define()` vs. `const`
- Tipos de dados
  - Inteiros (`int`)
  - Ponto flutuante (`float`/`double`)
  - Strings (`string`)
  - Booleanos (`bool`)
  - Arrays (`array`)
  - Objetos (`object` - introdução)
  - `NULL`
  - Recursos (`resource`)
- Conversão de tipos (Type Casting)
  - Implícita e explícita
- Operadores
  - Aritméticos
  - Atribuição
  - Comparação
  - Lógicos
  - Incremento/Decremento
  - Concatenação
- Entrada e Saída de Dados
  - `echo` e `print`
  - Leitura de dados (introdução a formulários)
- Boas Práticas: PSR-12 (introdução)
- Exercícios
- Projeto Prático do Módulo
- Resumo do Módulo
- Checklist de Aprendizagem

## Módulo 03: Formulários HTML e PHP
- HTML Forms: A base da interação web
  - Elementos de formulário (`<form>`, `<input>`, `<textarea>`, `<select>`, `<button>`)
  - Atributos `action` e `method`
- Método GET
  - Envio de dados via URL
  - Quando usar GET
  - Acessando dados GET no PHP (`$_GET`)
- Método POST
  - Envio de dados via corpo da requisição
  - Quando usar POST
  - Acessando dados POST no PHP (`$_POST`)
- Validação de Dados
  - Por que validar?
  - Validação básica no PHP (empty, isset, is_numeric, etc.)
  - Mensagens de erro
- Sanitização de Dados
  - Por que sanitizar?
  - Funções de sanitização (`htmlspecialchars`, `strip_tags`, `filter_var`)
- Construindo Formulários Completos
  - Exemplo prático: Formulário de contato
- Projeto Prático do Módulo: Sistema de Cadastro Simples
- Exercícios
- Resumo do Módulo
- Checklist de Aprendizagem

## Módulo 04: Estruturas Condicionais
- `if`
  - Sintaxe básica
  - Blocos de código
- `else`
  - Condição alternativa
- `elseif` (ou `else if`)
  - Múltiplas condições
- `switch`
  - Comparação de valores exatos
  - `break` e `default`
- `match` (PHP 8+)
  - Expressão de correspondência
  - Diferenças e vantagens sobre `switch`
- Operador Ternário
  - Sintaxe concisa para condições simples
- Exercícios
- Projeto Prático do Módulo: Sistema de Notas com Condicionais
- Resumo do Módulo
- Checklist de Aprendizagem

## Módulo 05: Estruturas de Repetição
- `while`
  - Repetição baseada em condição
- `do-while`
  - Garante a execução de pelo menos uma vez
- `for`
  - Repetição com contador
  - Inicialização, condição e incremento
- `foreach`
  - Iteração sobre arrays
  - Com valores e com chaves/valores
- `break`
  - Interrompendo loops
- `continue`
  - Pulando iterações
- Exercícios
- Projeto Prático do Módulo: Gerador de Tabuada Dinâmico
- Resumo do Módulo
- Checklist de Aprendizagem

## Módulo 06: Arrays e Manipulação de Dados
- Arrays Indexados
  - Criação e acesso
  - Adição e remoção de elementos
- Arrays Associativos
  - Chaves personalizadas
  - Uso em dados estruturados
- Arrays Multidimensionais
  - Arrays de arrays
  - Representação de tabelas e estruturas complexas
- Funções de Arrays
  - `count()`, `sizeof()`
  - `array_push()`, `array_pop()`, `array_shift()`, `array_unshift()`
  - `sort()`, `rsort()`, `asort()`, `arsort()`, `ksort()`, `krsort()`
  - `in_array()`, `array_search()`
  - `array_keys()`, `array_values()`
  - `array_merge()`, `array_diff()`, `array_intersect()`
- Exercícios
- Projeto Prático do Módulo: Lista de Alunos com Operações CRUD (em memória)
- Resumo do Módulo
- Checklist de Aprendizagem

## Módulo 07: Funções
- Declaração de Funções
  - Sintaxe básica
  - Boas práticas de nomenclatura
- Parâmetros de Funções
  - Passagem por valor e por referência
  - Parâmetros opcionais e valores padrão
  - Parâmetros variádicos (`...`)
- Retorno de Funções
  - `return`
  - Retornando múltiplos valores (arrays)
- Escopo de Variáveis
  - Local e Global
  - A palavra-chave `global`
  - Funções anônimas (closures) e `use`
- Tipagem de Funções (PHP 7+)
  - Declaração de tipos para parâmetros e retorno
  - Tipos escalares e de retorno
- Funções de Seta (Arrow Functions - PHP 7.4+)
- Exercícios
- Projeto Prático do Módulo: Calculadora Completa com Funções
- Resumo do Módulo
- Checklist de Aprendizagem

## Módulo 08: Strings e Datas
- Manipulação de Strings
  - Concatenação
  - Funções de string: `strlen()`, `strpos()`, `substr()`, `str_replace()`, `trim()`, `strtoupper()`, `strtolower()`, `ucfirst()`, `ucwords()`
  - Heredoc e Nowdoc
- Expressões Regulares Básicas
  - Padrões simples
  - Funções `preg_match()`, `preg_replace()`
- Datas e Horas
  - Função `date()`
  - `mktime()`, `strtotime()`
- Objeto `DateTime` (PHP 5.2+)
  - Criação e formatação
  - Cálculos com datas (`DateInterval`)
  - Fusos horários (`DateTimeZone`)
- Exercícios
- Projeto Prático do Módulo: Agenda de Eventos Simples
- Resumo do Módulo
- Checklist de Aprendizagem

## Módulo 09: Organização do Código e Boas Práticas
- Inclusão de Arquivos
  - `include` e `require`
  - `include_once` e `require_once`
  - Diferenças e quando usar cada um
- Estrutura de Projetos
  - Organização de pastas e arquivos
  - Separação de responsabilidades
- Introdução ao Padrão MVC (Model-View-Controller)
  - Conceitos básicos
  - Aplicação de um MVC simples
- Boas Práticas Modernas
  - PSR-12 (revisão e aprofundamento)
  - Comentários de código (PHPDoc)
  - Convenções de nomenclatura
  - Segurança básica (evitar injeção de código, XSS)
- Exercícios
- Projeto Prático do Módulo: Refatorando um Projeto Existente com Boas Práticas
- Resumo do Módulo
- Checklist de Aprendizagem

## Módulo 10: Sessões, Cookies e Autenticação
- Sessões
  - O que são sessões e por que usá-las
  - `session_start()`, `$_SESSION`
  - Destruindo sessões (`session_destroy()`, `unset()`)
- Cookies
  - O que são cookies e por que usá-los
  - `setcookie()`
  - Acessando cookies (`$_COOKIE`)
  - Expirando cookies
- Autenticação de Usuários
  - Fluxo de login e logout
  - Armazenamento seguro de senhas (`password_hash()`, `password_verify()`)
  - Proteção contra ataques comuns (CSRF, XSS - revisão)
- Projeto Prático do Módulo: Sistema de Login e Logout
- Exercícios
- Resumo do Módulo
- Checklist de Aprendizagem

## Módulo 11: Introdução a Banco de Dados com MySQL e PDO
- Introdução a Banco de Dados
  - O que é um banco de dados relacional
  - Conceitos de tabelas, colunas, linhas, chaves primárias e estrangeiras
- MySQL
  - Breve introdução ao MySQL
  - Ferramentas de gerenciamento (phpMyAdmin, MySQL Workbench - introdução)
- Modelagem de Dados Básica
  - Entidades e atributos
  - Relacionamentos (1:N, N:N)
- Operações CRUD (Create, Read, Update, Delete) com SQL
  - `INSERT`, `SELECT`, `UPDATE`, `DELETE`
- PHP Data Objects (PDO)
  - Por que usar PDO
  - Conexão com o banco de dados
  - Executando consultas
- Prepared Statements
  - Prevenção de SQL Injection
  - `prepare()`, `bindValue()`, `execute()`
- Tratamento de Erros com PDO
- Exercícios
- Projeto Prático do Módulo: Gerenciador de Tarefas com Banco de Dados
- Resumo do Módulo
- Checklist de Aprendizagem

## Módulo 12: Projeto Integrador Final
- Sistema Escolar Completo
  - Requisitos e funcionalidades
  - Estrutura do projeto (revisão MVC)
  - Módulos:
    - Login e Autenticação
    - Gerenciamento de Alunos (CRUD)
    - Gerenciamento de Professores (CRUD)
    - Gerenciamento de Disciplinas (CRUD)
    - Lançamento e Consulta de Notas
    - Relatórios Simples
- Boas Práticas Finais e Considerações de Segurança
  - Revisão de código
  - Implantação (conceitos básicos)
- Exercícios
- Resumo do Módulo
- Checklist de Aprendizagem

## Apêndices
- Gabaritos Comentados dos Exercícios
- Glossário de Termos Técnicos
- Referências Bibliográficas e Links Úteis
- Índice Remissivo
# Apresentação da Apostila de PHP: Do Zero ao Intermediário

Bem-vindo(a) à sua jornada no mundo do desenvolvimento web com PHP! Esta apostila foi cuidadosamente elaborada para ser o seu guia completo, do zero ao nível intermediário, no aprendizado de uma das linguagens de programação mais populares e poderosas para a criação de aplicações web dinâmicas.

Nosso objetivo é desmistificar o PHP, tornando-o acessível a todos, especialmente a estudantes do Ensino Médio e iniciantes absolutos na programação. Acreditamos que o aprendizado deve ser uma experiência clara, progressiva e, acima de tudo, prática. Por isso, cada conceito é introduzido de forma didática, explicando não apenas *o que* fazer, mas *por que* fazemos, utilizando analogias do cotidiano para facilitar a compreensão.

Ao longo desta apostila, você não apenas aprenderá a sintaxe e os recursos do PHP, mas também desenvolverá o raciocínio lógico e as boas práticas que são essenciais para se tornar um(a) desenvolvedor(a) competente. Abordaremos desde a configuração do ambiente de desenvolvimento com XAMPP e VS Code, passando pelos fundamentos da linguagem, manipulação de dados, interação com formulários, até a integração com bancos de dados MySQL e os princípios da programação orientada a objetos.

Cada módulo é estruturado para garantir uma aprendizagem sólida, incluindo:

- **Teoria Detalhada:** Explicações claras e aprofundadas de cada tópico.
- **Exemplos de Código:** Trechos de código comentados e explicados linha por linha.
- **Analogias e Ilustrações:** Recursos visuais e comparações com o dia a dia para fixar o conhecimento.
- **Caixas de Destaque:** `Dica`, `Atenção`, `Curiosidade`, `Na Prática` e `Erros Comuns` para enriquecer seu aprendizado.
- **Exercícios:** Guiados e propostos, com desafios e gabaritos comentados para você praticar e testar seus conhecimentos.
- **Projetos Práticos:** Ao final de cada módulo, um projeto para aplicar tudo o que foi aprendido.
- **Checklist de Aprendizagem:** Para você acompanhar seu progresso e garantir que nenhum conceito foi deixado para trás.

Adotaremos as versões mais recentes do PHP (8+), o editor de código VS Code, o ambiente de desenvolvimento XAMPP e o sistema de gerenciamento de banco de dados MySQL. Além disso, focaremos em boas práticas de codificação, como a PSR-12, e na organização de projetos, preparando você para os desafios do mercado de trabalho.

Prepare-se para construir suas primeiras aplicações web dinâmicas e dar os primeiros passos em uma carreira promissora. Sua jornada começa agora!

---

# Prefácio

Prezado(a) leitor(a),

É com grande entusiasmo que apresentamos esta apostila, fruto de um esforço dedicado a preencher uma lacuna no material didático de programação web em português do Brasil. Nosso compromisso é oferecer um conteúdo de alta qualidade, com a profundidade e a clareza que você encontraria em instituições de ensino renomadas como o SENAI, SENAC e os Institutos Federais.

No cenário tecnológico atual, a capacidade de desenvolver aplicações web é uma habilidade cada vez mais valorizada. O PHP, em particular, tem sido a espinha dorsal de milhões de sites e sistemas em todo o mundo, desde pequenos blogs até grandes plataformas de e-commerce. Sua curva de aprendizado amigável e sua vasta comunidade tornam-no uma excelente porta de entrada para o universo da programação.

Esta obra foi concebida pensando em você, que está começando. Sabemos que os primeiros passos podem ser desafiadores, e é por isso que nos empenhamos em criar um material que não apenas ensine, mas também inspire e motive. Cada capítulo foi desenhado para construir o conhecimento de forma incremental, garantindo que você compreenda os fundamentos antes de avançar para tópicos mais complexos.

Mais do que apenas ensinar uma linguagem, queremos que você desenvolva o pensamento computacional, a capacidade de resolver problemas e a paixão por criar. Acreditamos que, ao entender o *porquê* por trás de cada conceito, você estará mais apto(a) a adaptar-se a novas tecnologias e a inovar.

Esperamos que esta apostila seja um recurso valioso em sua formação e que ela o(a) impulsione a explorar todo o potencial do desenvolvimento web. Que cada linha de código escrita seja um passo em direção aos seus objetivos.

Com os melhores votos de sucesso,

**Manus AI**
*Seu Tutor de Programação*
# Módulo 01: Introdução ao PHP

Bem-vindo(a) ao primeiro módulo da nossa jornada no mundo do PHP! Aqui, você dará os seus primeiros passos com esta poderosa linguagem de programação, entendendo o seu propósito, sua história e como ela se encaixa no vasto universo do desenvolvimento web. Prepare-se para configurar seu ambiente e escrever seu primeiro código!

## 1.1. Apresentação do Curso e Objetivos

Este curso foi desenhado para ser o seu ponto de partida no desenvolvimento web com PHP. Nosso objetivo principal é capacitá-lo(a) a construir aplicações web dinâmicas, interativas e robustas, partindo do zero e alcançando um nível intermediário de proficiência. Ao final desta jornada, você será capaz de:

- **Compreender** os fundamentos da programação e da lógica por trás do PHP.
- **Configurar** seu próprio ambiente de desenvolvimento local.
- **Desenvolver** aplicações web que interagem com usuários e bancos de dados.
- **Aplicar** boas práticas de codificação e organização de projetos.
- **Resolver** problemas comuns de desenvolvimento web.
- **Criar** projetos práticos que consolidam o conhecimento adquirido.

Cada módulo é uma peça fundamental neste quebra-cabeça, e a dedicação aos exercícios e projetos práticos será crucial para o seu aprendizado. Lembre-se: a prática leva à perfeição!

## 1.2. O que é PHP?

PHP é um acrônimo recursivo para **P**HP: **H**ypertext **P**reprocessor. Em termos simples, o PHP é uma linguagem de script de código aberto, de uso geral, que é especialmente adequada para o desenvolvimento web e pode ser incorporada ao HTML [1].

Imagine a internet como uma grande biblioteca. Quando você acessa um site, é como se estivesse pedindo um livro. Muitos sites que você visita diariamente, como Facebook, Wikipedia e WordPress, são construídos com PHP. Ele é a 
linguagem que permite que esses sites sejam dinâmicos, ou seja, que o conteúdo mude de acordo com a interação do usuário, o horário, ou informações de um banco de dados.

### Por que o PHP existe?

No início da internet, as páginas eram estáticas, ou seja, eram apenas documentos HTML que exibiam sempre o mesmo conteúdo para todos os visitantes. Se um site precisasse mostrar informações diferentes para cada usuário (como um perfil pessoal ou um carrinho de compras), era necessário criar uma página HTML separada para cada cenário, o que era inviável. A necessidade de gerar conteúdo dinâmico, que pudesse ser personalizado e interagir com bancos de dados, levou ao desenvolvimento de linguagens de programação do lado do servidor, e o PHP surgiu como uma solução elegante e eficiente para esse problema.

> **Analogia:** Imagine que você tem um cardápio em um restaurante. Um cardápio estático seria uma folha de papel impressa que nunca muda. Se um prato acaba, você teria que imprimir um novo cardápio. Um cardápio dinâmico, como o que o PHP ajuda a criar, seria um tablet onde o garçom pode atualizar os pratos disponíveis em tempo real, e cada cliente pode ver as opções personalizadas, como os pratos do dia ou promoções especiais. O PHP é o "cozinheiro" que prepara o prato (a página web) na hora, de acordo com o seu pedido (a sua requisição).

## 1.3. História do PHP

A história do PHP é fascinante e reflete a evolução da própria web. Ele foi criado em 1994 por **Rasmus Lerdorf** [2]. Inicialmente, não era uma linguagem de programação completa, mas sim um conjunto de scripts CGI (Common Gateway Interface) escritos em C, que Rasmus usava para rastrear visitas ao seu currículo online. Ele chamou esse conjunto de scripts de "Personal Home Page Tools", ou **PHP Tools**.

Em 1995, Rasmus liberou o código-fonte do PHP Tools para o público, permitindo que outros desenvolvedores o utilizassem e contribuíssem. A partir daí, a ferramenta evoluiu rapidamente. Em 1997, dois desenvolvedores, Zeev Suraski e Andi Gutmans, reescreveram o parser do PHP, formando a base do PHP 3.0 e dando origem ao nome que conhecemos hoje: **PHP: Hypertext Preprocessor**.

Com o lançamento do PHP 4 em 2000, a linguagem ganhou um motor (engine) mais robusto, o Zend Engine 1.0, que melhorou significativamente o desempenho e a modularidade. O PHP 5, lançado em 2004, trouxe um modelo de objetos muito mais completo e poderoso, aproximando o PHP de outras linguagens orientadas a objetos e solidificando sua posição no desenvolvimento web.

As versões mais recentes, especialmente o **PHP 7** (lançado em 2015) e o **PHP 8** (lançado em 2020), trouxeram melhorias drásticas de performance, novas funcionalidades de linguagem, como a tipagem de retorno e o operador `null coalescing` (PHP 7), e o operador `match`, atributos e JIT (Just In Time) compiler (PHP 8), tornando o PHP ainda mais rápido, seguro e moderno [3].

> **Curiosidade:** Você sabia que o logotipo original do PHP era um elefante azul? Ele foi criado por Vincent Pontier e se tornou um símbolo icônico da comunidade PHP. Embora o logotipo oficial tenha evoluído, o elefante azul ainda é amplamente reconhecido e amado pelos desenvolvedores PHP.

## 1.4. Como Funciona uma Aplicação Web

Para entender como o PHP atua, é fundamental compreender o fluxo básico de uma aplicação web. Quando você digita um endereço em seu navegador e aperta Enter, uma série de eventos acontece nos bastidores. Esse processo envolve dois atores principais: o **Cliente** e o **Servidor**.

### 1.4.1. Cliente vs. Servidor

- **Cliente:** É o seu navegador (Chrome, Firefox, Edge, Safari, etc.) e o dispositivo que você está usando (computador, celular, tablet). O cliente é responsável por enviar requisições e exibir o conteúdo que recebe do servidor.

- **Servidor:** É um computador poderoso que está sempre ligado e conectado à internet, esperando por requisições de clientes. Ele armazena os arquivos do site (HTML, CSS, JavaScript, imagens, e os scripts PHP) e é responsável por processar essas requisições e enviar as respostas de volta para o cliente.

> **Analogia:** Pense em um restaurante novamente. Você, como cliente, faz um pedido (requisição) ao garçom (navegador). O garçom leva seu pedido para a cozinha (servidor). Na cozinha, o cozinheiro (PHP) prepara o prato (página web dinâmica) e o garçom o traz de volta para você (resposta do servidor).

### 1.4.2. HTTP

**HTTP** (Hypertext Transfer Protocol) é o protocolo de comunicação que permite a troca de informações na World Wide Web. É a linguagem que clientes (navegadores) e servidores usam para "conversar" entre si [4].

Quando você digita um URL no navegador, ele envia uma **requisição HTTP** para o servidor. Essa requisição contém informações como o método (GET, POST, etc.), o caminho do recurso solicitado e outros cabeçalhos. O servidor, ao receber a requisição, processa-a (se for um arquivo PHP, o PHP entra em ação), e envia uma **resposta HTTP** de volta para o navegador. Essa resposta inclui o status (se a requisição foi bem-sucedida ou não), cabeçalhos e o corpo da resposta, que geralmente é o código HTML da página que será exibida.

> **Diagrama Sugerido:** Um diagrama simples mostrando o fluxo de requisição-resposta HTTP entre Cliente (Navegador) e Servidor (com PHP processando no meio).

## 1.5. Instalação do XAMPP

Para desenvolver aplicações PHP em seu computador local, você precisará de um ambiente de desenvolvimento que simule um servidor web. O **XAMPP** é uma das soluções mais populares e fáceis de usar para isso. XAMPP é um acrônimo para:

- **X**: Cross-platform (funciona em Windows, macOS e Linux)
- **A**: Apache (o servidor web)
- **M**: MySQL (o sistema de gerenciamento de banco de dados)
- **P**: PHP (a linguagem de programação)
- **P**: Perl (outra linguagem de script, que não usaremos neste curso)

O XAMPP instala e configura todos esses componentes para você, permitindo que você execute seus scripts PHP e gerencie bancos de dados MySQL em sua máquina local, sem a necessidade de um servidor online.

### Por que usar o XAMPP?

O XAMPP simplifica enormemente o processo de configuração de um ambiente de desenvolvimento web. Em vez de instalar e configurar o Apache, PHP e MySQL separadamente (o que pode ser complexo para iniciantes), o XAMPP oferece um pacote "tudo em um" que funciona "out of the box". Isso permite que você se concentre no aprendizado do PHP, em vez de gastar tempo com configurações de servidor.

### Passos para a Instalação:

1.  **Download:** Acesse o site oficial do Apache Friends (https://www.apachefriends.org/pt/index.html) e baixe a versão mais recente do XAMPP para o seu sistema operacional.
2.  **Execução do Instalador:** Execute o arquivo baixado. Durante a instalação, você pode aceitar as configurações padrão na maioria dos casos. Preste atenção à pasta de instalação; o padrão geralmente é `C:\xampp` no Windows ou `/Applications/XAMPP` no macOS.
3.  **Conclusão:** Após a instalação, inicie o **XAMPP Control Panel**. Você verá os módulos Apache e MySQL. Clique em `Start` ao lado de cada um para iniciá-los. Se tudo estiver correto, eles ficarão verdes.
4.  **Teste:** Abra seu navegador e digite `http://localhost/`. Você deverá ver a página de boas-vindas do XAMPP, indicando que o Apache está funcionando corretamente.

> **Dica:** Se você tiver problemas para iniciar o Apache ou MySQL, verifique se outras aplicações não estão usando as mesmas portas (por exemplo, Skype pode usar a porta 80). Você pode alterar as portas no arquivo de configuração do Apache (`httpd.conf`) ou fechar as aplicações conflitantes.

## 1.6. Instalação do VS Code

O **Visual Studio Code (VS Code)** é um editor de código-fonte gratuito, leve e poderoso, desenvolvido pela Microsoft. Ele oferece suporte a uma vasta gama de linguagens de programação, incluindo PHP, e possui um ecossistema rico em extensões que aumentam sua produtividade.

### Por que usar o VS Code?

Embora você possa escrever código PHP em qualquer editor de texto simples, o VS Code oferece recursos que facilitam muito o desenvolvimento, como:

- **Realce de Sintaxe:** Cores diferentes para diferentes partes do código, tornando-o mais legível.
- **Autocompletar (IntelliSense):** Sugere nomes de funções, variáveis e classes enquanto você digita.
- **Depuração:** Ajuda a encontrar e corrigir erros no seu código.
- **Integração com Git:** Controle de versão diretamente no editor.
- **Extensões:** Uma vasta biblioteca de extensões para PHP que adicionam funcionalidades como formatação de código, análise estática e integração com servidores.

### Passos para a Instalação:

1.  **Download:** Acesse o site oficial do VS Code (https://code.visualstudio.com/) e baixe a versão para o seu sistema operacional.
2.  **Instalação:** Execute o instalador e siga as instruções. É recomendável marcar a opção "Adicionar 'Abrir com Code' ao menu de contexto do Explorer" (Windows) ou "Adicionar ao PATH" para facilitar o acesso.
3.  **Extensões Essenciais para PHP:** Após instalar o VS Code, abra-o e vá para a aba de Extensões (ícone de quadrados no lado esquerdo ou `Ctrl+Shift+X`). Pesquise e instale as seguintes extensões:
    - **PHP Intelephense:** Oferece autocompletar, navegação de código, validação de sintaxe e muito mais para PHP.
    - **PHP Debug:** Permite depurar seu código PHP (requer configuração adicional com XDebug, que veremos mais adiante).
    - **Prettier - Code formatter:** Ajuda a manter seu código formatado de forma consistente.

> **Atenção:** A instalação de extensões é crucial para ter uma experiência de desenvolvimento produtiva com PHP no VS Code. Certifique-se de instalar as extensões recomendadas.

## 1.7. Estrutura de Pastas de um Projeto PHP

Quando você instala o XAMPP, ele cria uma pasta especial onde todos os seus projetos web devem ser armazenados para que o Apache possa servi-los. Essa pasta é chamada `htdocs`.

- **No Windows:** `C:\xampp\htdocs`
- **No macOS:** `/Applications/XAMPP/htdocs`
- **No Linux:** `/opt/lampp/htdocs`

Dentro da pasta `htdocs`, você criará uma pasta para cada um dos seus projetos. Por exemplo, se você criar uma pasta chamada `meu_primeiro_projeto`, o caminho para acessá-la no navegador será `http://localhost/meu_primeiro_projeto/`.

### Por que essa estrutura?

O servidor web Apache é configurado para "olhar" dentro da pasta `htdocs` (ou `www` em outros servidores) para encontrar os arquivos que ele deve servir aos navegadores. Ao organizar seus projetos em subpastas dentro de `htdocs`, você mantém tudo organizado e acessível através do `localhost`.

> **Na Prática:** Crie uma pasta chamada `apostila_php` dentro de `htdocs`. Dentro dela, crie uma subpasta para cada módulo, por exemplo, `modulo_01`. Assim, seus arquivos do Módulo 1 estarão em `C:\xampp\htdocs\apostila_php\modulo_01` (Windows) e serão acessíveis via `http://localhost/apostila_php/modulo_01/`.

## 1.8. Primeiro Programa PHP: "Olá, Mundo!"

Tradicionalmente, o primeiro programa que se escreve em qualquer linguagem é o "Olá, Mundo!". Ele serve para verificar se o ambiente está configurado corretamente e para ter o primeiro contato com a sintaxe básica da linguagem.

### Teoria:

Um script PHP é um arquivo de texto que contém código PHP. Para que o servidor web (Apache) saiba que um arquivo contém código PHP e precisa ser processado pelo interpretador PHP, usamos as tags de abertura e fechamento `<?php` e `?>`. Tudo o que estiver entre essas tags será interpretado como código PHP. Fora delas, o conteúdo é tratado como HTML puro.

A função `echo` é uma das construções mais básicas do PHP e é usada para exibir (imprimir) strings ou valores na saída. No contexto web, essa saída é enviada para o navegador do cliente.

### Código:

Crie um novo arquivo dentro da pasta `C:\xampp\htdocs\apostila_php\modulo_01` (ou o caminho equivalente no seu sistema) e salve-o como `ola_mundo.php`.

```php
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Meu Primeiro Programa PHP</title>
</head>
<body>

    <h1>Olá, Mundo com PHP!</h1>

    <?php
        echo "<p>Este é o meu primeiro script PHP!</p>";
    ?>

</body>
</html>
```

### Explicação Linha a Linha:

- `<!DOCTYPE html>`, `<html lang="pt-br">`, `<head>`, `<body>`: São as tags HTML básicas que definem a estrutura de uma página web. O PHP pode ser inserido em qualquer lugar dentro de um documento HTML.
- `<h1>Olá, Mundo com PHP!</h1>`: Um título HTML comum.
- `<?php`: Esta tag marca o início de um bloco de código PHP. Tudo o que vier depois dela será processado pelo interpretador PHP.
- `echo "<p>Este é o meu primeiro script PHP!</p>";`: Esta é a instrução PHP. A função `echo` imprime a string "<p>Este é o meu primeiro script PHP!</p>" na saída. Note que a string contém tags HTML, que serão renderizadas pelo navegador. O ponto e vírgula (`;`) no final da linha é obrigatório para indicar o fim de uma instrução em PHP.
- `?>`: Esta tag marca o fim do bloco de código PHP. O que vier depois dela será tratado novamente como HTML.

### Para Executar:

1.  Certifique-se de que o Apache está rodando no XAMPP Control Panel.
2.  Abra seu navegador e digite `http://localhost/apostila_php/modulo_01/ola_mundo.php`.

Você deverá ver a frase "Olá, Mundo com PHP!" como título e "Este é o meu primeiro script PHP!" como um parágrafo abaixo.

> **Erros Comuns:**
> - **Ponto e vírgula ausente:** Esquecer o `;` no final de uma instrução PHP é um erro muito comum e resultará em um erro de sintaxe.
> - **Apache não iniciado:** Se você vir uma mensagem de "Site não pode ser alcançado" ou similar, verifique se o Apache está rodando no XAMPP.
> - **Caminho incorreto:** Verifique se o nome do arquivo e da pasta no URL correspondem exatamente ao que você criou.

## 1.9. Integrando HTML + PHP

Uma das grandes vantagens do PHP é a sua capacidade de ser facilmente incorporado em documentos HTML. Isso significa que você pode ter código HTML estático e, em pontos específicos, inserir blocos de código PHP para gerar conteúdo dinâmico.

### Teoria:

O PHP é um pré-processador de HTML. Isso significa que, antes que a página seja enviada para o navegador do usuário, o servidor executa todo o código PHP presente no arquivo. O resultado dessa execução (qualquer coisa que o PHP "imprima" com `echo` ou `print`) é inserido no lugar do bloco PHP, e o navegador recebe apenas o HTML final.

### Código:

Crie um novo arquivo chamado `integracao.php` na mesma pasta `modulo_01`:

```php
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Integração HTML e PHP</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #f4f4f4;
            color: #333;
            text-align: center;
            padding-top: 50px;
        }
        .container {
            background-color: #fff;
            margin: 20px auto;
            padding: 30px;
            border-radius: 8px;
            box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
            max-width: 600px;
        }
        h2 {
            color: #0056b3;
        }
        p {
            font-size: 1.1em;
        }
        .data-atual {
            font-weight: bold;
            color: #28a745;
        }
    </style>
</head>
<body>

    <div class="container">
        <h1>Página com Conteúdo Dinâmico</h1>
        <p>Esta é uma página HTML que utiliza PHP para exibir informações dinamicamente.</p>

        <?php
            // Definindo uma variável PHP
            $nome = "Aluno";
            $hora_atual = date("H:i:s"); // Obtém a hora atual
            $data_atual = date("d/m/Y"); // Obtém a data atual
        ?>

        <h2>Bem-vindo(a), <?php echo $nome; ?>!</h2>
        <p>A hora atual no servidor é: <span class="data-atual"><?php echo $hora_atual; ?></span></p>
        <p>A data de hoje é: <span class="data-atual"><?php echo $data_atual; ?></span></p>

        <?php
            // Exemplo de um bloco PHP que gera HTML condicionalmente
            $idade = 17;
            if ($idade >= 18) {
                echo "<p>Você é maior de idade.</p>";
            } else {
                echo "<p>Você é menor de idade.</p>";
            }
        ?>

        <p>Obrigado por visitar!</p>
    </div>

</body>
</html>
```

### Explicação Linha a Linha:

- **Bloco HTML inicial:** A estrutura básica da página, incluindo um pouco de CSS para estilização.
- `<?php ... ?>`: O primeiro bloco PHP define três variáveis:
    - `$nome = "Aluno";`: Cria uma variável `$nome` e atribui a ela a string "Aluno". Variáveis em PHP sempre começam com `$`. (Veremos mais sobre variáveis no próximo módulo).
    - `$hora_atual = date("H:i:s");`: Usa a função `date()` do PHP para obter a hora atual formatada (horas:minutos:segundos) e armazena na variável `$hora_atual`.
    - `$data_atual = date("d/m/Y");`: Similarmente, obtém a data atual formatada (dia/mês/ano) e armazena em `$data_atual`.
- `<h2>Bem-vindo(a), <?php echo $nome; ?>!</h2>`: Aqui, o PHP é usado *dentro* de uma tag HTML. O `<?php echo $nome; ?>` será substituído pelo valor da variável `$nome` ("Aluno") antes da página ser enviada ao navegador.
- `<p>A hora atual no servidor é: <span class="data-atual"><?php echo $hora_atual; ?></span></p>` e `<p>A data de hoje é: <span class="data-atual"><?php echo $data_atual; ?></span></p>`: Da mesma forma, os valores das variáveis `$hora_atual` e `$data_atual` são impressos dinamicamente.
- **Segundo bloco PHP:**
    - `$idade = 17;`: Define uma variável `$idade`.
    - `if ($idade >= 18) { ... } else { ... }`: Uma estrutura condicional (que exploraremos em detalhes mais adiante). Dependendo do valor de `$idade`, uma das duas mensagens será impressa na página. Se `$idade` for 17, a mensagem "Você é menor de idade." será exibida.

### Para Executar:

1.  Certifique-se de que o Apache está rodando.
2.  Abra seu navegador e digite `http://localhost/apostila_php/modulo_01/integracao.php`.

Você verá uma página com a saudação personalizada, a hora e a data atuais, e a mensagem sobre a idade, tudo gerado dinamicamente pelo PHP.

> **Dica:** Você pode ver o código-fonte da página no navegador (clique com o botão direito e selecione "Exibir código-fonte da página" ou "Inspecionar"). Você notará que não há código PHP visível; apenas o HTML final que o PHP gerou.

## 1.10. Exercícios

### Exercícios Guiados

1.  **Crie seu próprio "Olá, Mundo!" personalizado:**
    - Crie um novo arquivo PHP chamado `meu_nome.php` na pasta `modulo_01`.
    - Dentro dele, use PHP para exibir a mensagem "Olá, meu nome é [Seu Nome]!" onde `[Seu Nome]` deve ser o seu nome.
    - Adicione também a data e hora atuais, como no exemplo de integração.
    - **Gabarito Comentado:** (Disponível no Apêndice)

2.  **Página de Boas-Vindas Simples:**
    - Crie um arquivo `boas_vindas.php`.
    - Use PHP para definir uma variável `$usuario` com o valor "Visitante".
    - Exiba uma mensagem "Seja bem-vindo(a), Visitante!" usando a variável PHP.
    - Adicione um pequeno parágrafo HTML explicando o que é PHP.
    - **Gabarito Comentado:** (Disponível no Apêndice)

### Exercícios Propostos

1.  **Calculadora de Soma Simples:**
    - Crie um arquivo `soma.php`.
    - Defina duas variáveis PHP, `$numero1` e `$numero2`, com valores inteiros de sua escolha.
    - Use PHP para calcular a soma desses dois números e exiba o resultado na página, por exemplo: "A soma de 10 e 5 é 15."

2.  **Informações do Servidor:**
    - Crie um arquivo `info_servidor.php`.
    - Use a função `phpinfo();` (sem aspas) dentro de um bloco PHP. Esta função exibe uma página completa com todas as informações de configuração do PHP no seu servidor. É uma ferramenta muito útil para depuração.
    - **Atenção:** Nunca deixe `phpinfo();` em um ambiente de produção, pois ele expõe informações sensíveis do seu servidor.

### Desafio

1.  **Cartão de Visitas Dinâmico:**
    - Crie um arquivo `cartao_visitas.php`.
    - Use PHP para definir variáveis como `$nome`, `$profissao`, `$empresa`, `$email`, `$telefone`.
    - Crie uma estrutura HTML para um cartão de visitas e use as variáveis PHP para preencher as informações dinamicamente.
    - Adicione um pouco de CSS (dentro da tag `<style>` no HTML) para estilizar o cartão e deixá-lo visualmente atraente.

## 1.11. Projeto Prático do Módulo: Gerador de Mensagem Personalizada

**Objetivo:** Criar uma página web que exiba uma mensagem de saudação personalizada baseada na hora do dia e no nome do usuário.

**Requisitos:**

1.  A página deve ter um título claro e uma breve descrição.
2.  O PHP deve determinar a hora atual do servidor.
3.  Com base na hora, o PHP deve exibir uma saudação apropriada:
    - "Bom dia!" (entre 0h e 11h59)
    - "Boa tarde!" (entre 12h e 17h59)
    - "Boa noite!" (entre 18h e 23h59)
4.  A saudação deve incluir um nome de usuário (você pode definir uma variável PHP para isso, por exemplo, `$usuario = "Visitante";`).
5.  A página deve exibir a data completa atual (dia da semana, dia do mês, mês e ano).
6.  Utilize CSS básico para estilizar a página e a mensagem.

**Passos Sugeridos:**

1.  Crie uma nova pasta `projeto_modulo_01` dentro de `apostila_php`.
2.  Crie o arquivo `index.php` dentro dessa pasta.
3.  Estruture o HTML básico da página.
4.  Dentro de um bloco PHP, obtenha a hora atual e a data atual.
5.  Use estruturas condicionais (`if`, `elseif`, `else`) para determinar a saudação correta com base na hora.
6.  Exiba a saudação e a data na página.
7.  Adicione CSS para melhorar a aparência.

## 1.12. Resumo do Módulo

Neste primeiro módulo, você deu os primeiros passos cruciais no mundo do PHP. Vimos que o PHP é uma linguagem de script do lado do servidor, essencial para criar páginas web dinâmicas. Exploramos sua história, desde suas origens como "Personal Home Page Tools" até as versões modernas (PHP 8+) que oferecem alta performance e recursos avançados.

Compreendemos o funcionamento básico de uma aplicação web, distinguindo o papel do cliente (navegador) e do servidor, e como eles se comunicam através do protocolo HTTP. Configuramos nosso ambiente de desenvolvimento instalando o XAMPP (Apache, MySQL, PHP) e o VS Code, um editor de código poderoso e repleto de recursos. Aprendemos a organizar nossos projetos na pasta `htdocs` e escrevemos nosso primeiro programa "Olá, Mundo!", além de ver como o PHP se integra perfeitamente ao HTML para gerar conteúdo dinâmico. A prática com os exercícios e o projeto final consolidou esses conhecimentos iniciais, preparando o terreno para os próximos módulos.

## 1.13. Checklist de Aprendizagem

Ao final deste módulo, você deve ser capaz de:

- [ ] Explicar o que é PHP e sua importância no desenvolvimento web.
- [ ] Descrever a evolução histórica do PHP.
- [ ] Entender a diferença entre cliente e servidor em uma aplicação web.
- [ ] Explicar o papel do protocolo HTTP.
- [ ] Instalar e configurar o XAMPP em seu sistema operacional.
- [ ] Iniciar e parar os serviços Apache e MySQL no XAMPP Control Panel.
- [ ] Instalar o Visual Studio Code e as extensões essenciais para PHP.
- [ ] Criar e organizar pastas de projetos PHP dentro do diretório `htdocs` do XAMPP.
- [ ] Escrever um script PHP básico com a função `echo`.
- [ ] Inserir código PHP em um documento HTML para gerar conteúdo dinâmico.
- [ ] Executar scripts PHP em seu navegador local (`http://localhost/`).
- [ ] Identificar e corrigir erros comuns de sintaxe e configuração inicial.

---

### Referências

[1] PHP.net. *What is PHP?*. Disponível em: [https://www.php.net/manual/en/intro-whatis.php](https://www.php.net/manual/en/intro-whatis.php). Acesso em: 02 jul. 2026.
[2] Wikipedia. *Rasmus Lerdorf*. Disponível em: [https://en.wikipedia.org/wiki/Rasmus_Lerdorf](https://en.wikipedia.org/wiki/Rasmus_Lerdorf). Acesso em: 02 jul. 2026.
[3] PHP.net. *PHP 8.0.0 Release Announcement*. Disponível em: [https://www.php.net/releases/8.0/en.php](https://www.php.net/releases/8.0/en.php). Acesso em: 02 jul. 2026.
[4] Mozilla. *HTTP overview*. Disponível em: [https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview](https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview). Acesso em: 02 jul. 2026.
# Módulo 02: Variáveis e Tipos de Dados

No módulo anterior, você deu os primeiros passos com PHP, configurou seu ambiente e escreveu seu primeiro programa. Agora, vamos mergulhar nos blocos de construção fundamentais de qualquer linguagem de programação: as **variáveis** e os **tipos de dados**. Eles são essenciais para armazenar e manipular informações em seus programas.

## 2.1. Variáveis

Imagine que você está organizando uma festa e precisa guardar o nome dos convidados, a data da festa e o número de pessoas confirmadas. Você não vai simplesmente jogar essas informações em qualquer lugar; você as anotaria em etiquetas ou em uma lista, certo? Em programação, as **variáveis** funcionam de forma muito semelhante: são "contêineres" ou "espaços de memória" nomeados que usamos para armazenar dados temporariamente enquanto o programa está em execução.

### Por que as variáveis existem?

As variáveis são cruciais porque permitem que nossos programas sejam **dinâmicos** e **flexíveis**. Sem elas, teríamos que escrever o mesmo valor repetidamente em nosso código, e qualquer alteração nesse valor exigiria que modificássemos cada ocorrência. Com variáveis, podemos armazenar um valor uma vez e referenciá-lo pelo seu nome em várias partes do código. Se o valor precisar ser alterado, basta modificá-lo no local onde a variável foi definida.

> **Analogia:** Pense em uma variável como uma caixa com um rótulo. O rótulo é o nome da variável, e o conteúdo dentro da caixa é o valor que ela armazena. Você pode colocar e tirar coisas da caixa (mudar o valor), mas o rótulo (o nome da variável) permanece o mesmo.

### 2.1.1. Declaração e Atribuição

Em PHP, as variáveis são declaradas usando o símbolo de cifrão (`$`) seguido pelo nome da variável. A atribuição de um valor a uma variável é feita usando o operador de atribuição (`=`).

**Teoria:**

Quando você escreve `$nome = "Maria";`, você está fazendo duas coisas:
1.  **Declarando** uma variável chamada `$nome`.
2.  **Atribuindo** o valor "Maria" a essa variável.

O PHP é uma linguagem de tipagem dinâmica, o que significa que você não precisa declarar o tipo de dado que a variável irá armazenar (como `string` ou `int`) antecipadamente. O PHP infere o tipo automaticamente com base no valor atribuído.

**Código:**

Crie um arquivo `variaveis.php` na pasta `modulo_02`:

```php
<?php
    // Declaração e atribuição de variáveis
    $nome = "João Silva"; // Variável do tipo string
    $idade = 30;         // Variável do tipo inteiro
    $altura = 1.75;      // Variável do tipo ponto flutuante
    $is_estudante = true; // Variável do tipo booleano

    // Exibindo os valores das variáveis
    echo "Nome: " . $nome . "<br>";
    echo "Idade: " . $idade . " anos<br>";
    echo "Altura: " . $altura . " metros<br>";
    echo "É estudante? " . ($is_estudante ? "Sim" : "Não") . "<br>";

    // Reatribuindo um valor a uma variável
    $idade = 31;
    echo "Nova idade: " . $idade . " anos<br>";

    // Variável sem valor atribuído (NULL)
    $sobrenome;
    echo "Sobrenome: " . (isset($sobrenome) ? $sobrenome : "Não definido") . "<br>";
?>
```

**Explicação Linha a Linha:**

- `<?php ... ?>`: Bloco de código PHP.
- `$nome = "João Silva";`: Declara a variável `$nome` e atribui a string "João Silva" a ela.
- `$idade = 30;`: Declara a variável `$idade` e atribui o número inteiro `30`.
- `$altura = 1.75;`: Declara a variável `$altura` e atribui o número decimal `1.75`.
- `$is_estudante = true;`: Declara a variável `$is_estudante` e atribui o valor booleano `true`.
- `echo "Nome: " . $nome . "<br>";`: Usa o operador de concatenação (`.`) para juntar a string "Nome: " com o valor da variável `$nome` e uma tag HTML `<br>` para quebrar a linha. O resultado é impresso na tela.
- `($is_estudante ? "Sim" : "Não")`: É um operador ternário. Se `$is_estudante` for `true`, imprime "Sim"; caso contrário, imprime "Não". Isso é feito porque `true` e `false` são convertidos para `1` e `0` (ou string vazia) respectivamente quando impressos diretamente, o que não é muito legível.
- `$idade = 31;`: Demonstra que o valor de uma variável pode ser alterado (reatribuído) a qualquer momento durante a execução do programa.
- `$sobrenome;`: Declara uma variável sem atribuir um valor inicial. Em PHP, variáveis não inicializadas têm o valor `NULL`.
- `(isset($sobrenome) ? $sobrenome : "Não definido")`: Usa a função `isset()` para verificar se a variável `$sobrenome` foi definida e não é `NULL`. Se não for, imprime seu valor; caso contrário, imprime "Não definido".

### 2.1.2. Regras de Nomenclatura

Para que seus programas sejam claros e fáceis de entender (por você e por outros desenvolvedores), é fundamental seguir algumas regras e convenções ao nomear variáveis:

-   **Início:** Todas as variáveis em PHP devem começar com o símbolo de cifrão (`$`).
-   **Primeiro Caractere:** Após o `$`, o nome da variável deve começar com uma letra (a-z, A-Z) ou um underscore (`_`).
-   **Caracteres Seguintes:** Os caracteres seguintes podem ser letras, números (0-9) ou underscores.
-   **Sensibilidade a Maiúsculas/Minúsculas:** Os nomes de variáveis em PHP são *case-sensitive*. Isso significa que `$nome` é diferente de `$Nome` e de `$NOME`.
-   **Espaços:** Nomes de variáveis não podem conter espaços.
-   **Palavras Reservadas:** Não use palavras reservadas do PHP (como `if`, `else`, `while`, `echo`, `class`, etc.) como nomes de variáveis.

**Boas Práticas (PSR-12):**

A PSR-12 (PHP Standard Recommendation) é um conjunto de recomendações de estilo de código que visa padronizar a forma como o código PHP é escrito, tornando-o mais legível e consistente. Para nomes de variáveis, a PSR-12 recomenda o uso de `camelCase` (começa com letra minúscula e cada nova palavra dentro do nome começa com maiúscula) ou `snake_case` (todas as letras minúsculas, com palavras separadas por underscore), sendo `camelCase` mais comum para variáveis em PHP.

| Regra           | Exemplo Correto      | Exemplo Incorreto    | Motivo do Erro             |
| :-------------- | :------------------- | :------------------- | :------------------------- |
| Inicia com `$`  | `$nomeUsuario`       | `nomeUsuario`        | Falta o `$`                |
| Letra ou `_`    | `$idade`             | `$1idade`            | Inicia com número          |
| Sem espaços     | `$totalVendas`      | `$total vendas`      | Contém espaço              |
| Case-sensitive  | `$produto` e `$Produto` | (São diferentes)     | Case-sensitive             |

> **Dica:** Escolha nomes de variáveis que sejam descritivos e reflitam o propósito do dado que elas armazenam. Evite nomes muito curtos e genéricos como `$a`, `$b`, `$x`, a menos que seja em um contexto muito específico e limitado (como em um loop `for`).

### 2.1.3. Escopo de Variáveis (Introdução)

O **escopo** de uma variável define onde ela pode ser acessada e utilizada dentro do seu programa. Em PHP, existem diferentes escopos, mas para começar, vamos focar no escopo global e local.

-   **Escopo Global:** Variáveis declaradas diretamente no script principal (fora de qualquer função) têm escopo global. Elas podem ser acessadas de qualquer lugar no script, *exceto* dentro de funções, a menos que sejam explicitamente importadas.
-   **Escopo Local:** Variáveis declaradas dentro de uma função têm escopo local. Elas só podem ser acessadas e utilizadas dentro daquela função. Uma variável local com o mesmo nome de uma variável global é tratada como uma variável completamente diferente.

**Teoria:**

Entender o escopo é fundamental para evitar erros e garantir que suas variáveis estejam disponíveis onde você precisa delas. A razão para a existência de escopos é organizar o código e evitar conflitos de nomes. Se todas as variáveis fossem globais, seria muito fácil sobrescrever acidentalmente o valor de uma variável importante em outra parte do código.

**Código:**

```php
<?php
    $mensagem_global = "Olá do escopo global!"; // Variável global

    function minhaFuncao() {
        $mensagem_local = "Olá da função!"; // Variável local
        echo $mensagem_local . "<br>";
        // echo $mensagem_global; // Isso causaria um erro ou não exibiria nada, pois $mensagem_global não está no escopo local da função
    }

    minhaFuncao(); // Chama a função
    echo $mensagem_global . "<br>"; // Acessa a variável global
    // echo $mensagem_local; // Isso causaria um erro, pois $mensagem_local não está no escopo global
?>
```

**Explicação:**

-   `$mensagem_global` é definida fora de qualquer função, tornando-a global.
-   `$mensagem_local` é definida dentro de `minhaFuncao()`, tornando-a local a essa função.
-   A função `minhaFuncao()` pode acessar `$mensagem_local`.
-   O script principal pode acessar `$mensagem_global`.
-   Tentar acessar `$mensagem_global` dentro de `minhaFuncao()` sem a palavra-chave `global` (que veremos mais adiante) ou `$GLOBALS` não funcionaria diretamente.
-   Tentar acessar `$mensagem_local` fora de `minhaFuncao()` resultaria em um erro, pois ela não existe nesse escopo.

> **Atenção:** Embora seja possível usar a palavra-chave `global` ou o array `$GLOBALS` para acessar variáveis globais dentro de funções, o uso excessivo dessas práticas pode tornar o código mais difícil de entender e manter. É geralmente preferível passar variáveis como parâmetros para funções.

## 2.2. Constantes

Enquanto as variáveis armazenam dados que podem mudar durante a execução do programa, as **constantes** armazenam dados que, uma vez definidos, **não podem ser alterados**. Elas são úteis para valores que permanecem fixos, como configurações de banco de dados, chaves de API ou valores matemáticos como PI.

### Por que as constantes existem?

As constantes existem para garantir a integridade de valores importantes que não devem ser modificados acidentalmente. Se você tem um valor que nunca deve mudar, defini-lo como uma constante oferece uma camada de segurança e clareza no código, indicando a outros desenvolvedores (e a você mesmo no futuro) que aquele valor é fixo.

> **Analogia:** Se uma variável é uma caixa com um rótulo onde você pode trocar o conteúdo, uma constante é uma caixa com um rótulo e um cadeado. Uma vez que você coloca algo dentro e fecha o cadeado, o conteúdo não pode ser alterado.

### 2.2.1. `define()` vs. `const`

Em PHP, existem duas maneiras principais de definir constantes:

1.  **`define()` (função):** É a forma mais antiga e flexível. Pode ser usada para definir constantes em tempo de execução (dentro de um `if`, por exemplo).
2.  **`const` (palavra-chave):** Introduzida no PHP 5.3, é a forma preferida para definir constantes em nível de classe e globalmente. É mais performática e o nome da constante é resolvido em tempo de compilação.

**Teoria:**

-   **Nomenclatura:** Por convenção, nomes de constantes são escritos em letras maiúsculas, com palavras separadas por underscore (`_`).
-   **Acesso:** Constantes são acessadas diretamente pelo nome, sem o símbolo `$`.

**Código:**

```php
<?php
    // Definindo constantes com define()
    define("NOME_APLICACAO", "Minha App PHP");
    define("VERSAO_APLICACAO", 1.0);

    // Definindo constantes com const (preferencial para constantes globais e de classe)
    const MAX_USUARIOS = 100;
    const PI = 3.14159;

    echo "Nome da Aplicação: " . NOME_APLICACAO . "<br>";
    echo "Versão: " . VERSAO_APLICACAO . "<br>";
    echo "Máximo de Usuários: " . MAX_USUARIOS . "<br>";
    echo "Valor de PI: " . PI . "<br>";

    // Tentativa de redefinir uma constante (causará um erro ou aviso)
    // define("NOME_APLICACAO", "Outro Nome"); // Fatal error: Constant NOME_APLICACAO already defined
    // const MAX_USUARIOS = 200; // Parse error: Cannot redeclare constant MAX_USUARIOS
?>
```

**Explicação Linha a Linha:**

-   `define("NOME_APLICACAO", "Minha App PHP");`: Define uma constante chamada `NOME_APLICACAO` com o valor "Minha App PHP". O primeiro argumento é o nome da constante (string) e o segundo é o seu valor.
-   `const MAX_USUARIOS = 100;`: Define uma constante `MAX_USUARIOS` com o valor `100`. Note que `const` não usa aspas para o nome da constante.
-   `echo "Nome da Aplicação: " . NOME_APLICACAO . "<br>";`: As constantes são acessadas diretamente pelo seu nome, sem o `$`. O PHP as substitui pelo seu valor.
-   As linhas comentadas demonstram que tentar redefinir uma constante resultará em um erro, reforçando a natureza imutável das constantes.

> **Dica:** Use `const` para constantes que são conhecidas em tempo de compilação (ou seja, você sabe o valor delas quando escreve o código) e `define()` para constantes que podem ser definidas em tempo de execução (por exemplo, com base em alguma condição ou valor lido de um arquivo de configuração).

## 2.3. Tipos de Dados

Em PHP, assim como em outras linguagens de programação, os dados que manipulamos podem ser de diferentes tipos. Um tipo de dado indica a natureza do valor que uma variável armazena, como um número inteiro, um texto, um valor verdadeiro/falso, etc. Entender os tipos de dados é fundamental porque eles determinam quais operações podem ser realizadas com esses valores e como eles são armazenados na memória.

### Por que os tipos de dados existem?

Os tipos de dados são importantes por várias razões:

1.  **Eficiência de Memória:** Diferentes tipos de dados exigem diferentes quantidades de memória para serem armazenados. Ao categorizá-los, a linguagem pode gerenciar a memória de forma mais eficiente.
2.  **Validação de Operações:** Cada tipo de dado tem um conjunto de operações válidas. Por exemplo, você pode somar dois números, mas não faz sentido "somar" duas palavras. Os tipos de dados ajudam a linguagem a identificar operações inválidas.
3.  **Clareza e Previsibilidade:** Ao saber o tipo de dado de uma variável, o programador pode prever o comportamento do código e evitar erros.

O PHP possui oito tipos de dados primitivos, divididos em quatro categorias:

-   **Tipos Escalares:** `int`, `float`, `string`, `bool`
-   **Tipos Compostos:** `array`, `object`
-   **Tipos Especiais:** `resource`, `null`

Vamos explorar cada um deles.

### 2.3.1. Inteiros (`int`)

**Teoria:**

Representam números inteiros, positivos ou negativos, sem casas decimais. O tamanho de um inteiro depende da plataforma (32 ou 64 bits), mas geralmente o PHP lida com isso de forma transparente. Exemplos: `10`, `-5`, `0`, `100000`.

**Código:**

```php
<?php
    $idade = 25;
    $quantidade = -10;
    $ano = 2024;

    echo "Idade: " . $idade . "<br>";
    echo "Quantidade: " . $quantidade . "<br>";
    echo "Ano: " . $ano . "<br>";

    // Verificando o tipo de dado
    echo "Tipo de idade: " . gettype($idade) . "<br>";
?>
```

**Explicação:**

-   As variáveis `$idade`, `$quantidade` e `$ano` armazenam números inteiros.
-   `gettype()` é uma função útil para verificar o tipo de dado de uma variável em tempo de execução.

### 2.3.2. Ponto Flutuante (`float`/`double`)

**Teoria:**

Representam números com casas decimais, também conhecidos como números de ponto flutuante ou "floats". São usados para valores monetários, medidas, etc. Exemplos: `3.14`, `0.5`, `-19.99`.

**Código:**

```php
<?php
    $preco = 19.99;
    $pi = 3.14159;
    $temperatura = -2.5;

    echo "Preço: R$ " . $preco . "<br>";
    echo "PI: " . $pi . "<br>";
    echo "Temperatura: " . $temperatura . "°C<br>";

    echo "Tipo de preço: " . gettype($preco) . "<br>";
?>
```

**Explicação:**

-   As variáveis `$preco`, `$pi` e `$temperatura` armazenam números de ponto flutuante.
-   O PHP usa `float` ou `double` de forma intercambiável para este tipo.

### 2.3.3. Strings (`string`)

**Teoria:**

Representam sequências de caracteres, ou seja, textos. Podem ser delimitadas por aspas simples (`'`) ou aspas duplas (`"`). Há uma diferença importante: strings com aspas duplas interpretam variáveis e caracteres de escape, enquanto aspas simples não.

**Código:**

```php
<?php
    $nome = "Ana";
    $sobrenome = 'Silva';
    $frase_dupla = "Olá, $nome $sobrenome!"; // Variáveis são interpretadas
    $frase_simples = 'Olá, $nome $sobrenome!'; // Variáveis NÃO são interpretadas

    echo "Nome completo (aspas duplas): " . $frase_dupla . "<br>";
    echo "Nome completo (aspas simples): " . $frase_simples . "<br>";

    // Caracteres de escape
    $caminho = "C:\\xampp\\htdocs"; // Duas barras para escapar uma
    $quebra_linha = "Primeira linha.\nSegunda linha."; // \n para quebra de linha

    echo "Caminho: " . $caminho . "<br>";
    echo "Quebra de linha: " . nl2br($quebra_linha) . "<br>"; // nl2br converte \n em <br>

    echo "Tipo de nome: " . gettype($nome) . "<br>";
?>
```

**Explicação:**

-   `$frase_dupla` demonstra a interpolação de variáveis em strings com aspas duplas.
-   `$frase_simples` mostra que a interpolação não ocorre com aspas simples.
-   `$caminho` e `$quebra_linha` exemplificam o uso de caracteres de escape. Note que `nl2br()` é usado para que a quebra de linha (`\n`) seja renderizada como `<br>` no HTML.

### 2.3.4. Booleanos (`bool`)

**Teoria:**

Representam valores lógicos: `true` (verdadeiro) ou `false` (falso). São fundamentais para estruturas condicionais e de controle de fluxo. Em PHP, `true` e `false` são palavras-chave e não precisam de aspas.

**Código:**

```php
<?php
    $esta_logado = true;
    $tem_permissao = false;

    echo "Está logado? " . ($esta_logado ? "Sim" : "Não") . "<br>";
    echo "Tem permissão? " . ($tem_permissao ? "Sim" : "Não") . "<br>";

    echo "Tipo de esta_logado: " . gettype($esta_logado) . "<br>";
?>
```

**Explicação:**

-   `$esta_logado` e `$tem_permissao` armazenam valores booleanos.
-   Novamente, o operador ternário é usado para exibir "Sim" ou "Não" de forma mais legível, já que `true` é impresso como `1` e `false` como uma string vazia.

### 2.3.5. Arrays (`array`)

**Teoria:**

Arrays são tipos de dados compostos que podem armazenar múltiplos valores em uma única variável. Eles são extremamente versáteis e podem ser indexados numericamente (arrays indexados), por chaves nomeadas (arrays associativos) ou até mesmo conter outros arrays (arrays multidimensionais). Veremos arrays em detalhes em um módulo dedicado.

**Código (Exemplo Básico):**

```php
<?php
    $frutas = array("Maçã", "Banana", "Laranja"); // Array indexado
    $aluno = [
        "nome" => "Carlos",
        "idade" => 22,
        "curso" => "Informática"
    ]; // Array associativo (sintaxe curta PHP 5.4+)

    echo "Primeira fruta: " . $frutas[0] . "<br>";
    echo "Nome do aluno: " . $aluno["nome"] . "<br>";

    echo "Tipo de frutas: " . gettype($frutas) . "<br>";
?>
```

**Explicação:**

-   `$frutas` é um array indexado, onde os elementos são acessados por números (índices) a partir de 0.
-   `$aluno` é um array associativo, onde os elementos são acessados por chaves (strings).

### 2.3.6. Objetos (`object` - introdução)

**Teoria:**

Objetos são instâncias de classes. Eles permitem agrupar dados (propriedades) e funções (métodos) que operam sobre esses dados. A Programação Orientada a Objetos (POO) é um paradigma poderoso que será abordado em um módulo posterior. Por enquanto, basta saber que objetos são estruturas complexas que representam entidades do mundo real ou conceitos abstratos.

**Código (Exemplo Básico):**

```php
<?php
    class Pessoa {
        public $nome;
        public $idade;

        public function __construct($nome, $idade) {
            $this->nome = $nome;
            $this->idade = $idade;
        }

        public function apresentar() {
            return "Olá, meu nome é " . $this->nome . " e tenho " . $this->idade . " anos.";
        }
    }

    $pessoa1 = new Pessoa("Fernanda", 28);

    echo $pessoa1->apresentar() . "<br>";
    echo "Tipo de pessoa1: " . gettype($pessoa1) . "<br>";
?>
```

**Explicação:**

-   `class Pessoa { ... }` define uma classe `Pessoa`.
-   `$pessoa1 = new Pessoa("Fernanda", 28);` cria um objeto (instância) da classe `Pessoa`.
-   `$pessoa1->apresentar()` chama um método do objeto.

### 2.3.7. `NULL`

**Teoria:**

`NULL` é um tipo de dado especial que representa uma variável sem valor. Uma variável é considerada `NULL` se:

-   Foi atribuída explicitamente com `NULL`.
-   Não foi atribuída a nenhum valor desde sua declaração.
-   Foi "desdefinida" usando a função `unset()`.

**Código:**

```php
<?php
    $variavel_nula = NULL;
    $outra_variavel; // Não atribuída, é NULL por padrão

    echo "Variável nula é NULL? " . (is_null($variavel_nula) ? "Sim" : "Não") . "<br>";
    echo "Outra variável é NULL? " . (is_null($outra_variavel) ? "Sim" : "Não") . "<br>";

    unset($variavel_nula); // Desdefine a variável
    echo "Variável nula após unset é NULL? " . (isset($variavel_nula) ? "Não" : "Sim") . "<br>";

    echo "Tipo de variavel_nula (antes do unset): " . gettype($variavel_nula) . "<br>";
?>
```

**Explicação:**

-   `is_null()` é uma função para verificar se uma variável é `NULL`.
-   `unset()` remove uma variável, fazendo com que ela se torne `NULL` (e `isset()` retorne `false`).

### 2.3.8. Recursos (`resource`)

**Teoria:**

Recursos são variáveis especiais que contêm referências a recursos externos ao PHP, como conexões a bancos de dados, manipuladores de arquivos, imagens, etc. Eles são criados por funções especiais e liberados automaticamente pelo PHP quando não são mais necessários, ou manualmente com funções como `fclose()` para arquivos.

**Código (Exemplo Básico):**

```php
<?php
    // Exemplo de recurso: manipulador de arquivo
    $arquivo = fopen("exemplo.txt", "w"); // Abre um arquivo para escrita

    if (is_resource($arquivo)) {
        echo "Variável arquivo é um recurso.<br>";
        fwrite($arquivo, "Conteúdo de exemplo.");
        fclose($arquivo); // Fecha o recurso
    }

    echo "Tipo de arquivo: " . gettype($arquivo) . "<br>";
?>
```

**Explicação:**

-   `fopen()` retorna um recurso que representa o arquivo aberto.
-   `is_resource()` verifica se a variável é um recurso.
-   `fclose()` libera o recurso.

> **Tabela de Tipos de Dados em PHP**

| Tipo de Dado | Descrição                                        | Exemplo                 | Função de Verificação |
| :----------- | :----------------------------------------------- | :---------------------- | :-------------------- |
| `int`        | Números inteiros (positivos, negativos, zero)    | `10`, `-5`, `0`         | `is_int()`            |
| `float`      | Números com casas decimais                       | `3.14`, `-0.5`          | `is_float()`          |
| `string`     | Sequências de caracteres (texto)                 | `"Olá"`, `'PHP'`        | `is_string()`         |
| `bool`       | Valores lógicos (verdadeiro ou falso)            | `true`, `false`         | `is_bool()`           |
| `array`      | Coleção de valores                               | `[1, 2, 3]`, `['a' => 1]` | `is_array()`          |
| `object`     | Instância de uma classe                          | `new DateTime()`        | `is_object()`         |
| `null`       | Variável sem valor                               | `NULL`                  | `is_null()`           |
| `resource`   | Referência a um recurso externo                  | `fopen()`               | `is_resource()`       |

## 2.4. Conversão de Tipos (Type Casting)

Como o PHP é uma linguagem de tipagem dinâmica, ele frequentemente tenta converter automaticamente os tipos de dados quando necessário (conversão implícita). No entanto, você também pode forçar a conversão de um tipo para outro (conversão explícita), o que é conhecido como *type casting*.

### Por que a conversão de tipos existe?

A conversão de tipos é fundamental para a flexibilidade da linguagem. Muitas vezes, dados são recebidos como strings (por exemplo, de formulários HTML) mas precisam ser tratados como números para cálculos. A conversão permite que você trabalhe com os dados no formato correto para a operação desejada, evitando erros e comportamentos inesperados.

### 2.4.1. Conversão Implícita (Coerção)

**Teoria:**

O PHP realiza a conversão implícita de tipos automaticamente em muitos contextos, como em operações aritméticas ou comparações. Ele tenta "adivinhar" o tipo de dado que você deseja e converte os valores para que a operação possa ser realizada.

**Código:**

```php
<?php
    $numero_string = "10";
    $numero_int = 5;

    $soma = $numero_string + $numero_int; // PHP converte "10" para int
    echo "Soma (implícita): " . $soma . " (Tipo: " . gettype($soma) . ")<br>";

    $verdadeiro_string = "true";
    $falso_string = "false";

    if ($verdadeiro_string) { // PHP converte "true" para bool(true)
        echo "'true' string é avaliada como verdadeiro.<br>";
    }

    if ($falso_string) { // PHP converte "false" string para bool(true) - CUIDADO!
        echo "'false' string é avaliada como verdadeiro. (Cuidado!)<br>";
    }

    if ("0") { // PHP converte "0" string para bool(true) - CUIDADO!
        echo "'0' string é avaliada como verdadeiro. (Cuidado!)<br>";
    }

    if (0) { // PHP converte 0 int para bool(false)
        echo "0 int é avaliado como verdadeiro. (Isso não será exibido)<br>";
    } else {
        echo "0 int é avaliado como falso.<br>";
    }

    if ("") { // PHP converte string vazia para bool(false)
        echo "String vazia é avaliada como verdadeiro. (Isso não será exibido)<br>";
    } else {
        echo "String vazia é avaliada como falso.<br>";
    }
?>
```

**Explicação:**

-   Na soma, o PHP converte a string `"10"` para o inteiro `10` para realizar a operação.
-   Nos `if`s, o PHP converte os valores para booleanos. Note o comportamento peculiar de strings como `"false"` e `"0"`: elas são consideradas `true` em um contexto booleano porque não são strings vazias. Apenas a string vazia `""` e a string `"0"` (se usada em comparação numérica) são avaliadas como `false`.

> **Atenção:** A conversão implícita pode levar a comportamentos inesperados, especialmente com booleanos e strings. É sempre uma boa prática ser explícito sobre os tipos de dados quando a clareza é essencial.

### 2.4.2. Conversão Explícita (Type Casting)

**Teoria:**

Você pode forçar a conversão de um tipo de dado para outro usando operadores de *casting*. Basta colocar o tipo desejado entre parênteses antes da variável ou valor.

**Operadores de Casting:**

-   `(int)` ou `(integer)`: Converte para inteiro.
-   `(float)` ou `(double)` ou `(real)`: Converte para ponto flutuante.
-   `(string)`: Converte para string.
-   `(bool)` ou `(boolean)`: Converte para booleano.
-   `(array)`: Converte para array.
-   `(object)`: Converte para objeto.
-   `(unset)`: Converte para `NULL`.

**Código:**

```php
<?php
    $valor_string = "15.75";
    $valor_int = (int) $valor_string; // Converte string para int
    $valor_float = (float) $valor_string; // Converte string para float

    echo "String original: " . $valor_string . " (Tipo: " . gettype($valor_string) . ")<br>";
    echo "Convertido para int: " . $valor_int . " (Tipo: " . gettype($valor_int) . ")<br>";
    echo "Convertido para float: " . $valor_float . " (Tipo: " . gettype($valor_float) . ")<br>";

    $numero = 0;
    $booleano = (bool) $numero; // Converte int 0 para bool false
    echo "Número 0 convertido para bool: " . ($booleano ? "true" : "false") . " (Tipo: " . gettype($booleano) . ")<br>";

    $texto = "Olá";
    $booleano_texto = (bool) $texto; // Converte string "Olá" para bool true
    echo "Texto 'Olá' convertido para bool: " . ($booleano_texto ? "true" : "false") . " (Tipo: " . gettype($booleano_texto) . ")<br>";

    $array_simples = (array) "um valor"; // Converte para array com um elemento
    echo "Array simples: ";
    print_r($array_simples); // print_r é útil para ver o conteúdo de arrays
    echo " (Tipo: " . gettype($array_simples) . ")<br>";
?>
```

**Explicação Linha a Linha:**

-   `$valor_int = (int) $valor_string;`: A string `"15.75"` é convertida para o inteiro `15`. A parte decimal é truncada.
-   `$valor_float = (float) $valor_string;`: A string `"15.75"` é convertida corretamente para o float `15.75`.
-   `$booleano = (bool) $numero;`: O inteiro `0` é convertido para `false`. Qualquer número diferente de zero (positivo ou negativo) seria convertido para `true`.
-   `$booleano_texto = (bool) $texto;`: Qualquer string não vazia é convertida para `true`. Apenas a string vazia `""` seria convertida para `false`.
-   `$array_simples = (array) "um valor";`: Converte um valor escalar em um array onde o valor escalar se torna o primeiro (e único) elemento do array, com índice `0`.

> **Curiosidade:** A função `settype()` também pode ser usada para alterar o tipo de uma variável, mas ela modifica a variável original, enquanto o *casting* cria uma nova representação do valor sem alterar o tipo da variável original.

## 2.5. Operadores

Operadores são símbolos especiais que realizam operações em um ou mais valores (operandos) e retornam um resultado. Eles são a base para qualquer tipo de cálculo, comparação ou manipulação de dados em PHP.

### Por que os operadores existem?

Os operadores permitem que os programas realizem ações. Sem eles, as variáveis e os tipos de dados seriam apenas armazenamento passivo de informações. Operadores dão vida aos dados, permitindo que sejam combinados, comparados, modificados e utilizados para tomar decisões lógicas.

O PHP suporta uma ampla gama de operadores, que podem ser categorizados em:

-   Aritméticos
-   Atribuição
-   Comparação
-   Lógicos
-   Incremento/Decremento
-   Concatenação

### 2.5.1. Operadores Aritméticos

**Teoria:**

Usados para realizar operações matemáticas básicas.

| Operador | Nome         | Exemplo      | Resultado |
| :------- | :----------- | :----------- | :-------- |
| `+`      | Adição       | `$a + $b`    | Soma      |
| `-`      | Subtração    | `$a - $b`    | Diferença |
| `*`      | Multiplicação| `$a * $b`    | Produto   |
| `/`      | Divisão      | `$a / $b`    | Quociente |
| `%`      | Módulo       | `$a % $b`    | Resto da divisão |
| `**`     | Exponenciação| `$a ** $b`   | `$a` elevado a `$b` |

**Código:**

```php
<?php
    $num1 = 10;
    $num2 = 3;

    echo "Adição: " . ($num1 + $num2) . "<br>";      // 13
    echo "Subtração: " . ($num1 - $num2) . "<br>";     // 7
    echo "Multiplicação: " . ($num1 * $num2) . "<br>"; // 30
    echo "Divisão: " . ($num1 / $num2) . "<br>";      // 3.333...
    echo "Módulo: " . ($num1 % $num2) . "<br>";       // 1 (resto da divisão de 10 por 3)
    echo "Exponenciação: " . ($num1 ** $num2) . "<br>"; // 1000 (10 elevado a 3)
?>
```

**Explicação:**

-   Cada `echo` demonstra o uso de um operador aritmético e o resultado da operação.
-   Note que a divisão (`/`) pode resultar em um número de ponto flutuante.

### 2.5.2. Operadores de Atribuição

**Teoria:**

Usados para atribuir valores a variáveis. O operador de atribuição básico é `=`. Existem também operadores de atribuição combinados que realizam uma operação e atribuem o resultado em uma única etapa.

| Operador | Exemplo      | Equivalente a      | Descrição             |
| :------- | :----------- | :----------------- | :-------------------- |
| `=`      | `$a = $b`    | `$a = $b`          | Atribui `$b` a `$a`   |
| `+=`     | `$a += $b`   | `$a = $a + $b`     | Adiciona e atribui    |
| `-=`     | `$a -= $b`   | `$a = $a - $b`     | Subtrai e atribui     |
| `*=`     | `$a *= $b`   | `$a = $a * $b`     | Multiplica e atribui  |
| `/=`     | `$a /= $b`   | `$a = $a / $b`     | Divide e atribui      |
| `%=`     | `$a %= $b`   | `$a = $a % $b`     | Módulo e atribui      |
| `**=`    | `$a **= $b`  | `$a = $a ** $b`    | Exponencia e atribui  |
| `.`      | `$a .= $b`   | `$a = $a . $b`     | Concatena e atribui   |

**Código:**

```php
<?php
    $saldo = 100;
    echo "Saldo inicial: " . $saldo . "<br>";

    $saldo += 50; // $saldo = $saldo + 50; (100 + 50 = 150)
    echo "Saldo após depósito: " . $saldo . "<br>";

    $saldo -= 20; // $saldo = $saldo - 20; (150 - 20 = 130)
    echo "Saldo após saque: " . $saldo . "<br>";

    $nome = "Maria";
    $nome .= " Silva"; // $nome = $nome . " Silva"; ("Maria" . " Silva" = "Maria Silva")
    echo "Nome completo: " . $nome . "<br>";
?>
```

**Explicação:**

-   Os exemplos demonstram como os operadores de atribuição combinados simplificam o código, realizando uma operação e atualizando a variável em uma única linha.

### 2.5.3. Operadores de Comparação

**Teoria:**

Usados para comparar dois valores. O resultado de uma comparação é sempre um booleano (`true` ou `false`).

| Operador | Nome                   | Exemplo          | Resultado                               |
| :------- | :--------------------- | :--------------- | :-------------------------------------- |
| `==`     | Igual a                | `$a == $b`       | `true` se `$a` é igual a `$b` (valor)   |
| `===`    | Idêntico a             | `$a === $b`      | `true` se `$a` é igual a `$b` (valor e tipo) |
| `!=`     | Diferente de           | `$a != $b`       | `true` se `$a` é diferente de `$b` (valor) |
| `!==`    | Não idêntico a         | `$a !== $b`      | `true` se `$a` é diferente de `$b` (valor ou tipo) |
| `<`      | Menor que              | `$a < $b`        | `true` se `$a` é menor que `$b`         |
| `>`      | Maior que              | `$a > $b`        | `true` se `$a` é maior que `$b`         |
| `<=`     | Menor ou igual a       | `$a <= $b`       | `true` se `$a` é menor ou igual a `$b`  |
| `>=`     | Maior ou igual a       | `$a >= $b`       | `true` se `$a` é maior ou igual a `$b`  |
| `<=>`    | Spaceship (PHP 7+)     | `$a <=> $b`      | `-1` se `$a < $b`, `0` se `$a == $b`, `1` se `$a > $b` |

**Código:**

```php
<?php
    $num_str = "10";
    $num_int = 10;
    $num_float = 10.0;

    echo "'10' == 10 (valor): " . ($num_str == $num_int ? "true" : "false") . "<br>";   // true
    echo "'10' === 10 (valor e tipo): " . ($num_str === $num_int ? "true" : "false") . "<br>"; // false
    echo "10 == 10.0 (valor): " . ($num_int == $num_float ? "true" : "false") . "<br>"; // true
    echo "10 === 10.0 (valor e tipo): " . ($num_int === $num_float ? "true" : "false") . "<br>"; // false

    $idade_aluno = 17;
    $idade_minima = 18;

    echo "Idade aluno < idade mínima: " . ($idade_aluno < $idade_minima ? "true" : "false") . "<br>"; // true
    echo "Idade aluno >= idade mínima: " . ($idade_aluno >= $idade_minima ? "true" : "false") . "<br>"; // false

    $resultado_spaceship = 5 <=> 10; // -1
    echo "5 <=> 10: " . $resultado_spaceship . "<br>";
    $resultado_spaceship = 10 <=> 10; // 0
    echo "10 <=> 10: " . $resultado_spaceship . "<br>";
    $resultado_spaceship = 15 <=> 10; // 1
    echo "15 <=> 10: " . $resultado_spaceship . "<br>";
?>
```

**Explicação:**

-   A diferença entre `==` (igualdade de valor) e `===` (igualdade de valor e tipo) é crucial. `==` tenta converter os tipos para fazer a comparação, enquanto `===` exige que os tipos sejam idênticos.
-   O operador *spaceship* (`<=>`) é útil para ordenação, retornando `-1`, `0` ou `1` dependendo da comparação.

### 2.5.4. Operadores Lógicos

**Teoria:**

Usados para combinar ou negar expressões booleanas. São fundamentais para construir condições complexas.

| Operador | Nome         | Exemplo            | Descrição                               |
| :------- | :----------- | :----------------- | :-------------------------------------- |
| `&&`     | AND (E)      | `$a && $b`         | `true` se `$a` e `$b` são `true`        |
| `||`     | OR (OU)      | `$a || $b`         | `true` se `$a` ou `$b` (ou ambos) são `true` |
| `!`      | NOT (NÃO)    | `!$a`              | `true` se `$a` é `false`                |
| `xor`    | XOR (OU Exclusivo) | `$a xor $b`        | `true` se `$a` ou `$b` é `true`, mas não ambos |

**Código:**

```php
<?php
    $idade = 20;
    $tem_cnh = true;

    // AND (&&)
    if ($idade >= 18 && $tem_cnh) {
        echo "Pode dirigir.<br>"; // Será exibido
    }

    // OR (||)
    $tem_passaporte = false;
    $tem_visto = true;
    if ($tem_passaporte || $tem_visto) {
        echo "Pode viajar internacionalmente.<br>"; // Será exibido
    }

    // NOT (!)
    $esta_chovendo = false;
    if (!$esta_chovendo) {
        echo "Não está chovendo, pode sair.<br>"; // Será exibido
    }

    // XOR
    $opcao1 = true;
    $opcao2 = false;
    if ($opcao1 xor $opcao2) {
        echo "Apenas uma opção é verdadeira.<br>"; // Será exibido
    }

    $opcao3 = true;
    $opcao4 = true;
    if ($opcao3 xor $opcao4) {
        echo "Ambas opções são verdadeiras (isso não será exibido para XOR).<br>";
    }
?>
```

**Explicação:**

-   Os operadores lógicos são essenciais para criar condições complexas que controlam o fluxo do programa.
-   `&&` e `||` são os mais comuns. `xor` é menos usado, mas útil quando você precisa que *apenas uma* das condições seja verdadeira.

### 2.5.5. Operadores de Incremento/Decremento

**Teoria:**

Usados para aumentar ou diminuir o valor de uma variável numérica em uma unidade. Podem ser pré-incremento/decremento (a operação ocorre antes do valor ser usado) ou pós-incremento/decremento (a operação ocorre depois do valor ser usado).

| Operador | Nome              | Exemplo      | Descrição                               |
| :------- | :---------------- | :----------- | :-------------------------------------- |
| `++$a`   | Pré-incremento    | `$a` é incrementado, depois retornado   |
| `$a++`   | Pós-incremento    | `$a` é retornado, depois incrementado   |
| `--$a`   | Pré-decremento    | `$a` é decrementado, depois retornado   |
| `$a--`   | Pós-decremento    | `$a` é retornado, depois decrementado   |

**Código:**

```php
<?php
    $contador = 5;
    echo "Contador inicial: " . $contador . "<br>"; // 5

    echo "Pré-incremento (++$contador): " . (++$contador) . "<br>"; // 6 (incrementa, depois usa)
    echo "Contador agora: " . $contador . "<br>"; // 6

    echo "Pós-incremento ($contador++): " . ($contador++) . "<br>"; // 6 (usa, depois incrementa)
    echo "Contador agora: " . $contador . "<br>"; // 7

    $valor = 10;
    echo "Valor inicial: " . $valor . "<br>"; // 10

    echo "Pré-decremento (--$valor): " . (--$valor) . "<br>"; // 9 (decrementa, depois usa)
    echo "Valor agora: " . $valor . "<br>"; // 9

    echo "Pós-decremento ($valor--): " . ($valor--) . "<br>"; // 9 (usa, depois decrementa)
    echo "Valor agora: " . $valor . "<br>"; // 8
?>
```

**Explicação:**

-   A diferença entre pré e pós-incremento/decremento é sutil, mas importante, e afeta o valor da expressão em que o operador é usado.

### 2.5.6. Operador de Concatenação

**Teoria:**

O operador de concatenação (`.`) é usado para juntar duas ou mais strings, formando uma única string.

**Código:**

```php
<?php
    $saudacao = "Olá";
    $nome = "Mundo";
    $ponto = "!";

    $frase = $saudacao . " " . $nome . $ponto;
    echo $frase . "<br>"; // Olá Mundo!

    $texto_longo = "Este é o primeiro pedaço. ";
    $texto_longo .= "Este é o segundo pedaço."; // Usa o operador de atribuição de concatenação
    echo $texto_longo . "<br>";
?>
```

**Explicação:**

-   O operador `.` é usado para unir as strings `$saudacao`, um espaço, `$nome` e `$ponto`.
-   O operador `.=` é uma forma abreviada de concatenar uma string ao final de outra e atribuir o resultado à variável original.

## 2.6. Entrada e Saída de Dados

Para que nossos programas sejam interativos, eles precisam ser capazes de receber dados (entrada) e exibir resultados (saída). No contexto do desenvolvimento web com PHP, a saída de dados é geralmente o HTML que será enviado para o navegador do cliente. A entrada de dados, por sua vez, vem principalmente de formulários HTML, mas também pode vir de URLs (parâmetros GET).

### Por que a entrada e saída de dados existem?

Um programa que não interage com o mundo exterior é de pouca utilidade. A entrada e saída de dados são os mecanismos que permitem que os programas se comuniquem com os usuários, com outros sistemas e com o ambiente, tornando-os úteis e dinâmicos.

### 2.6.1. Saída de Dados: `echo` e `print`

**Teoria:**

`echo` e `print` são as construções mais comuns em PHP para exibir dados na tela (ou, no contexto web, enviar dados para o navegador). Embora sejam muito semelhantes, existem algumas diferenças sutis:

-   **`echo`:** É uma construção de linguagem (não uma função real), não retorna valor, e pode aceitar múltiplos argumentos (separados por vírgula, embora seja mais comum usar concatenação com `.`). É ligeiramente mais rápido que `print`.
-   **`print`:** É uma função (embora possa ser usada sem parênteses), sempre retorna `1` (o que pode ser útil em algumas expressões), e aceita apenas um argumento.

Na prática, a maioria dos desenvolvedores usa `echo` devido à sua ligeira vantagem de performance e capacidade de aceitar múltiplos argumentos (sem concatenação, para strings simples).

**Código:**

```php
<?php
    $nome = "Alice";
    $idade = 25;

    // Usando echo
    echo "Olá, ";
    echo $nome;
    echo "! Você tem ";
    echo $idade;
    echo " anos.<br>";

    // Usando echo com concatenação (mais comum)
    echo "Olá, " . $nome . "! Você tem " . $idade . " anos.<br>";

    // Usando print
    print "Este é um texto impresso com print.<br>";

    // print retornando valor
    $resultado_print = print "Print retorna 1.<br>";
    echo "O print retornou: " . $resultado_print . "<br>";

    // echo com múltiplos argumentos (sem concatenação)
    echo "Múltiplos", " argumentos", " com", " echo.", "<br>";
?>
```

**Explicação:**

-   Os exemplos demonstram a flexibilidade de `echo` e `print` para exibir strings e variáveis.
-   A linha com `$resultado_print` ilustra que `print` realmente retorna um valor (`1`), o que `echo` não faz.

### 2.6.2. Leitura de Dados (Introdução a Formulários)

**Teoria:**

No desenvolvimento web, a principal forma de um programa PHP receber entrada de dados do usuário é através de formulários HTML. Quando um formulário é submetido, os dados são enviados para o servidor e o PHP os disponibiliza em variáveis superglobais, como `$_GET` e `$_POST`.

-   **`$_GET`:** Um array associativo que contém todos os dados enviados via método GET (geralmente na URL, após um `?`).
-   **`$_POST`:** Um array associativo que contém todos os dados enviados via método POST (geralmente no corpo da requisição, de forma invisível na URL).

Veremos formulários em detalhes no Módulo 3, mas aqui está uma breve introdução.

**Código (Exemplo Básico com GET):**

Crie um arquivo `entrada_get.php` na pasta `modulo_02`:

```php
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Entrada de Dados com GET</title>
</head>
<body>

    <h1>Exemplo de Entrada de Dados (GET)</h1>

    <p>Para testar, adicione `?nome=SeuNome&cidade=SuaCidade` à URL.</p>
    <p>Exemplo: `http://localhost/apostila_php/modulo_02/entrada_get.php?nome=Fulano&cidade=SaoPaulo`</p>

    <?php
        // Verifica se o parâmetro 'nome' foi enviado via GET
        if (isset($_GET['nome'])) {
            $nome_usuario = $_GET['nome'];
            echo "<p>Olá, <strong>" . htmlspecialchars($nome_usuario) . "</strong>!</p>";
        } else {
            echo "<p>Nome não fornecido na URL.</p>";
        }

        // Verifica se o parâmetro 'cidade' foi enviado via GET
        if (isset($_GET['cidade'])) {
            $cidade_usuario = $_GET['cidade'];
            echo "<p>Você é de <strong>" . htmlspecialchars($cidade_usuario) . "</strong>.</p>";
        } else {
            echo "<p>Cidade não fornecida na URL.</p>";
        }
    ?>

</body>
</html>
```

**Explicação Linha a Linha:**

-   `if (isset($_GET['nome']))`: Verifica se a chave `nome` existe no array superglobal `$_GET`. Isso significa que o parâmetro `nome` foi passado na URL.
-   `$nome_usuario = $_GET['nome'];`: Se existir, o valor associado à chave `nome` é atribuído à variável `$nome_usuario`.
-   `htmlspecialchars($nome_usuario)`: Uma função importante para segurança. Ela converte caracteres especiais em entidades HTML, prevenindo ataques de Cross-Site Scripting (XSS). **Sempre use `htmlspecialchars()` ao exibir dados recebidos do usuário!**

### Para Executar:

1.  Acesse `http://localhost/apostila_php/modulo_02/entrada_get.php`.
2.  Você verá as mensagens indicando que nome e cidade não foram fornecidos.
3.  Agora, adicione parâmetros à URL, por exemplo: `http://localhost/apostila_php/modulo_02/entrada_get.php?nome=Fulano&cidade=SaoPaulo`.
4.  A página agora exibirá a saudação personalizada com o nome e a cidade que você forneceu.

## 2.7. Boas Práticas: PSR-12 (Introdução)

No Módulo 1, mencionamos a PSR-12. Agora que você conhece variáveis, constantes e operadores, é um bom momento para introduzir algumas regras básicas da PSR-12 que se aplicam a esses conceitos, visando a legibilidade e a manutenção do código.

### Por que seguir boas práticas?

Boas práticas de codificação não são apenas uma questão de estética; elas são cruciais para:

-   **Legibilidade:** Código padronizado é mais fácil de ler e entender por qualquer desenvolvedor.
-   **Manutenção:** Facilita a identificação e correção de erros, além de futuras modificações.
-   **Colaboração:** Em projetos de equipe, um padrão comum garante que todos escrevam código de forma consistente.
-   **Profissionalismo:** Demonstra cuidado e atenção aos detalhes, características de um bom desenvolvedor.

### Regras Básicas da PSR-12 para Variáveis e Constantes:

-   **Nomes de Variáveis:** Devem ser em `camelCase` (ex: `$nomeCompleto`, `$totalVendas`).
-   **Nomes de Constantes:** Devem ser em `UPPER_SNAKE_CASE` (ex: `MAX_ITENS`, `URL_BASE`).
-   **Espaços:** Use espaços ao redor de operadores (`=`, `+`, `==`, `&&`, etc.) para melhorar a legibilidade (ex: `$a = 10 + $b;`).
-   **Declaração:** Declare uma variável por linha para maior clareza, a menos que sejam variáveis relacionadas em uma inicialização simples.

**Código (Exemplo de Boas Práticas):**

```php
<?php
    // Boas Práticas de Nomenclatura e Espaçamento
    $nomeCompleto = "João da Silva";
    $idadeUsuario = 25;
    const TAXA_IVA = 0.21;
    const LIMITE_CREDITO = 1000;

    $precoUnitario = 50.00;
    $quantidadeComprada = 2;
    $totalBruto = $precoUnitario * $quantidadeComprada;
    $totalComImposto = $totalBruto * (1 + TAXA_IVA);

    echo "Nome: " . $nomeCompleto . "<br>";
    echo "Total com imposto: R$ " . number_format($totalComImposto, 2, ',', '.') . "<br>";

    if ($totalComImposto > LIMITE_CREDITO) {
        echo "<p style='color: red;'>Limite de crédito excedido!</p>";
    } else {
        echo "<p style='color: green;'>Transação aprovada.</p>";
    }
?>
```

**Explicação:**

-   Variáveis como `$nomeCompleto` e `$idadeUsuario` seguem `camelCase`.
-   Constantes como `TAXA_IVA` e `LIMITE_CREDITO` seguem `UPPER_SNAKE_CASE`.
-   Espaços são usados ao redor dos operadores de atribuição e aritméticos (`=`, `*`, `+`).
-   Cada declaração de variável está em sua própria linha, melhorando a legibilidade.

## 2.8. Exercícios

### Exercícios Guiados

1.  **Manipulação de Variáveis e Tipos:**
    - Crie um arquivo `exercicio_variaveis.php`.
    - Declare uma variável `$nome` com seu nome (string).
    - Declare uma variável `$idade` com sua idade (int).
    - Declare uma variável `$altura` com sua altura (float).
    - Declare uma variável `$programador` como `true` ou `false` (bool).
    - Exiba todos esses valores na tela, indicando o tipo de cada um usando `gettype()`.
    - **Gabarito Comentado:** (Disponível no Apêndice)

2.  **Cálculo Simples com Conversão:**
    - Crie um arquivo `exercicio_calculo.php`.
    - Declare uma variável `$valor1_str` com o valor `"25"` (string).
    - Declare uma variável `$valor2_str` com o valor `"7.5"` (string).
    - Converta `$valor1_str` para inteiro e `$valor2_str` para float usando *type casting* explícito.
    - Calcule a soma, subtração, multiplicação e divisão dos valores convertidos.
    - Exiba todos os resultados, indicando o tipo de cada resultado.
    - **Gabarito Comentado:** (Disponível no Apêndice)

### Exercícios Propostos

1.  **Conversor de Temperatura:**
    - Crie um arquivo `conversor_temperatura.php`.
    - Defina uma variável `$celsius` com um valor numérico (ex: `25`).
    - Converta essa temperatura para Fahrenheit usando a fórmula: `Fahrenheit = (Celsius * 9/5) + 32`.
    - Exiba ambas as temperaturas (Celsius e Fahrenheit) na tela, com uma mensagem clara.

2.  **Informações de Produto:**
    - Crie um arquivo `produto.php`.
    - Defina as seguintes variáveis e constantes:
        - `$nomeProduto` (string)
        - `$precoUnitario` (float)
        - `$quantidadeEstoque` (int)
        - `const DESCONTO_PROMOCIONAL` (float, ex: `0.10` para 10%)
    - Calcule o valor total em estoque (`precoUnitario * quantidadeEstoque`).
    - Calcule o preço final de uma unidade com desconto (`precoUnitario - (precoUnitario * DESCONTO_PROMOCIONAL)`).
    - Exiba todas as informações do produto, o valor total em estoque e o preço com desconto de forma formatada e legível.

### Desafio

1.  **Calculadora de IMC (Índice de Massa Corporal):**
    - Crie um arquivo `imc.php`.
    - Defina duas variáveis: `$peso` (em kg, float) e `$altura` (em metros, float).
    - Calcule o IMC usando a fórmula: `IMC = peso / (altura * altura)`.
    - Exiba o peso, a altura e o IMC calculado. Use `number_format()` para formatar o IMC com duas casas decimais.
    - **Dica:** Pesquise sobre a função `number_format()` para formatar números decimais.

## 2.9. Projeto Prático do Módulo: Gerenciador de Perfil Simples

**Objetivo:** Criar uma página PHP que exiba informações de um perfil de usuário, utilizando variáveis, constantes e operadores, e introduzindo a leitura de dados via URL.

**Requisitos:**

1.  A página deve ter um título e uma breve descrição.
2.  Defina as seguintes variáveis no PHP:
    -   `$nomeCompleto` (string)
    -   `$idade` (int)
    -   `$profissao` (string)
    -   `$email` (string)
    -   `$estaAtivo` (bool, indicando se o perfil está ativo)
3.  Defina uma constante `MAX_CARACTERES_BIO` (int, ex: `150`).
4.  Crie uma variável `$bio` (string) com uma pequena biografia do usuário. Se a biografia exceder `MAX_CARACTERES_BIO`, exiba apenas os primeiros `MAX_CARACTERES_BIO` caracteres seguidos de `...`.
5.  Use operadores de comparação e lógicos para exibir uma mensagem condicional:
    -   Se o perfil estiver ativo (`$estaAtivo` for `true`) E a idade for maior ou igual a 18, exiba "Perfil ativo e maior de idade."
    -   Caso contrário, exiba "Perfil inativo ou menor de idade."
6.  Permita que o nome do usuário seja alterado via parâmetro GET na URL (ex: `?nome=NovoNome`). Se o parâmetro `nome` for fornecido, use-o; caso contrário, use o `$nomeCompleto` padrão.
7.  Utilize CSS básico para estilizar a página e as informações do perfil.

**Passos Sugeridos:**

1.  Crie uma nova pasta `projeto_modulo_02` dentro de `apostila_php`.
2.  Crie o arquivo `perfil.php` dentro dessa pasta.
3.  Estruture o HTML básico da página e adicione um bloco `<style>` para o CSS.
4.  Declare as variáveis e constantes conforme os requisitos.
5.  Implemente a lógica para a biografia (truncamento).
6.  Implemente a lógica para a mensagem condicional.
7.  Implemente a leitura do parâmetro `nome` via `$_GET` e use `htmlspecialchars()`.
8.  Exiba todas as informações do perfil de forma organizada.

## 2.10. Resumo do Módulo

Neste módulo, você dominou os conceitos fundamentais de variáveis e tipos de dados em PHP, que são a espinha dorsal de qualquer programa. Aprendemos que variáveis são contêineres para armazenar informações, e que o PHP, sendo uma linguagem de tipagem dinâmica, infere o tipo automaticamente. Exploramos os diferentes tipos de dados escalares (`int`, `float`, `string`, `bool`), compostos (`array`, `object`) e especiais (`null`, `resource`), entendendo a finalidade de cada um.

Compreendemos a importância da conversão de tipos, tanto implícita quanto explícita (type casting), e como ela afeta o comportamento do nosso código. Mergulhamos nos operadores aritméticos, de atribuição, comparação, lógicos e de incremento/decremento, que nos permitem manipular e comparar dados de diversas formas. Vimos também como o PHP lida com a entrada e saída de dados, utilizando `echo` e `print` para exibir informações e `$_GET` (e uma breve menção a `$_POST`) para receber dados de formulários ou URLs, sempre com a preocupação de usar `htmlspecialchars()` para segurança.

Finalmente, introduzimos as boas práticas de codificação da PSR-12, focando na nomenclatura de variáveis e constantes e no uso de espaços, para garantir que seu código seja legível, manutenível e profissional. Com esses conhecimentos, você está pronto para construir lógicas mais complexas e interativas em seus programas PHP.

## 2.11. Checklist de Aprendizagem

Ao final deste módulo, você deve ser capaz de:

-   [ ] Declarar e atribuir valores a variáveis em PHP.
-   [ ] Explicar o propósito das variáveis e constantes.
-   [ ] Diferenciar `define()` de `const` para a criação de constantes.
-   [ ] Identificar e utilizar os tipos de dados `int`, `float`, `string`, `bool`, `array`, `object`, `null` e `resource`.
-   [ ] Realizar conversões de tipo implícitas e explícitas (type casting).
-   [ ] Utilizar operadores aritméticos (`+`, `-`, `*`, `/`, `%`, `**`).
-   [ ] Utilizar operadores de atribuição (`=`, `+=`, `-=`, `*=`, `/=`, `%=`, `**=`, `.=`).
-   [ ] Utilizar operadores de comparação (`==`, `===`, `!=`, `!==`, `<`, `>`, `<=`, `>=`, `<=>`).
-   [ ] Utilizar operadores lógicos (`&&`, `||`, `!`, `xor`).
-   [ ] Utilizar operadores de incremento/decremento (`++`, `--`).
-   [ ] Concatenar strings usando o operador `.`.
-   [ ] Exibir dados na tela usando `echo` e `print`.
-   [ ] Receber dados de entrada via `$_GET` (parâmetros de URL).
-   [ ] Aplicar `htmlspecialchars()` para sanitizar dados de entrada ao exibi-los.
-   [ ] Seguir as boas práticas da PSR-12 para nomenclatura de variáveis e constantes e espaçamento.

---

### Referências

[1] PHP.net. *Variables*. Disponível em: [https://www.php.net/manual/en/language.variables.php](https://www.php.net/manual/en/language.variables.php). Acesso em: 02 jul. 2026.
[2] PHP.net. *Constants*. Disponível em: [https://www.php.net/manual/en/language.constants.php](https://www.php.net/manual/en/language.constants.php). Acesso em: 02 jul. 2026.
[3] PHP.net. *Types*. Disponível em: [https://www.php.net/manual/en/language.types.php](https://www.php.net/manual/en/language.types.php). Acesso em: 02 jul. 2026.
[4] PHP-FIG. *PSR-12: Extended Coding Style*. Disponível em: [https://www.php-fig.org/psr/psr-12/](https://www.php-fig.org/psr/psr-12/). Acesso em: 02 jul. 2026.
# Módulo 03: Formulários HTML e PHP

No mundo do desenvolvimento web, a interação com o usuário é fundamental. Seja para um login, um cadastro, um formulário de contato ou uma pesquisa, os **formulários HTML** são a ponte que permite aos usuários enviar dados para o servidor. Neste módulo, você aprenderá como construir esses formulários e, mais importante, como o PHP recebe, processa e valida esses dados, tornando suas aplicações verdadeiramente interativas.

## 3.1. HTML Forms: A Base da Interação Web

Os formulários HTML são elementos que permitem coletar informações do usuário. Eles são compostos por diversos controles, como caixas de texto, botões de rádio, caixas de seleção, botões, entre outros. O elemento principal que define um formulário é a tag `<form>`.

### Por que os formulários HTML existem?

Os formulários são a maneira padrão e mais eficaz de permitir que os usuários insiram dados em uma página web. Sem eles, a interação seria limitada a cliques em links, e não haveria como coletar informações personalizadas, como nomes, e-mails, preferências ou qualquer outro tipo de entrada que torne as aplicações web dinâmicas e úteis. Eles são a interface entre o usuário e a lógica de processamento do lado do servidor.

> **Analogia:** Pense em um formulário de inscrição para um curso. Você preenche seus dados (nome, e-mail, telefone) e entrega para a secretaria. O formulário HTML é a ficha de inscrição, e o PHP na secretaria é quem recebe, lê e processa seus dados para efetivar sua matrícula.

### 3.1.1. Elementos de Formulário

Um formulário é construído com a tag `<form>` e contém diversos elementos de entrada (`<input>`), áreas de texto (`<textarea>`), listas de seleção (`<select>`), e botões (`<button>`).

**Teoria:**

Cada elemento de formulário possui atributos importantes que definem seu comportamento e como seus dados serão enviados:

-   **`<form>`:** O contêiner principal do formulário.
    -   `action`: Especifica a URL para onde os dados do formulário serão enviados quando ele for submetido. Se omitido, os dados são enviados para a própria página.
    -   `method`: Especifica o método HTTP a ser usado para enviar os dados. Os mais comuns são `GET` e `POST` (que veremos em detalhes nas próximas seções).
-   **`<input>`:** O elemento mais versátil, com diferentes tipos (`type`) para texto, senha, número, e-mail, checkbox, radio, submit, etc.
    -   `name`: **Crucial!** É o nome que será usado para identificar o dado no PHP (ex: `$_GET['nome']` ou `$_POST['nome']`).
    -   `id`: Usado para associar o input a um `<label>` e para manipulação via JavaScript.
    -   `value`: O valor inicial do campo ou o valor selecionado (para radio/checkbox).
    -   `placeholder`: Texto de dica que aparece no campo antes do usuário digitar.
    -   `required`: Atributo booleano que indica que o campo é obrigatório.
-   **`<textarea>`:** Para entrada de texto longo.
    -   `name`, `id`, `placeholder`, `required` (semelhante ao `<input>`).
-   **`<select>` e `<option>`:** Para listas de seleção (dropdowns).
    -   `<select>` tem `name` e `id`.
    -   `<option>` tem `value` (o valor enviado ao servidor) e o texto visível para o usuário.
-   **`<button>`:** Para botões, incluindo o botão de submissão (`type="submit"`).

**Código:**

Crie um arquivo `exemplo_form.php` na pasta `modulo_03`:

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Exemplo de Formulário HTML</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #f4f4f4;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            margin: 0;
        }
        .container {
            background-color: #fff;
            padding: 30px;
            border-radius: 8px;
            box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
            width: 100%;
            max-width: 500px;
        }
        h1 {
            color: #333;
            text-align: center;
            margin-bottom: 30px;
        }
        .form-group {
            margin-bottom: 15px;
        }
        label {
            display: block;
            margin-bottom: 5px;
            font-weight: bold;
            color: #555;
        }
        input[type="text"],
        input[type="email"],
        input[type="number"],
        textarea,
        select {
            width: calc(100% - 20px);
            padding: 10px;
            border: 1px solid #ddd;
            border-radius: 4px;
            box-sizing: border-box;
            font-size: 1em;
        }
        input[type="radio"],
        input[type="checkbox"] {
            margin-right: 5px;
        }
        .radio-group label,
        .checkbox-group label {
            display: inline-block;
            margin-right: 15px;
            font-weight: normal;
        }
        button {
            background-color: #007bff;
            color: white;
            padding: 10px 20px;
            border: none;
            border-radius: 4px;
            cursor: pointer;
            font-size: 1em;
            width: 100%;
            transition: background-color 0.3s ease;
        }
        button:hover {
            background-color: #0056b3;
        }
    </style>
</head>
<body>

    <div class="container">
        <h1>Formulário de Contato</h1>
        <form action="processa_form.php" method="post">
            <div class="form-group">
                <label for="nome">Nome Completo:</label>
                <input type="text" id="nome" name="nome" placeholder="Seu nome" required>
            </div>

            <div class="form-group">
                <label for="email">E-mail:</label>
                <input type="email" id="email" name="email" placeholder="seu.email@exemplo.com" required>
            </div>

            <div class="form-group">
                <label for="idade">Idade:</label>
                <input type="number" id="idade" name="idade" min="1" max="120">
            </div>

            <div class="form-group">
                <label for="assunto">Assunto:</label>
                <select id="assunto" name="assunto">
                    <option value="geral">Geral</option>
                    <option value="suporte">Suporte Técnico</option>
                    <option value="sugestao">Sugestão</option>
                </select>
            </div>

            <div class="form-group radio-group">
                <label>Preferência de Contato:</label>
                <input type="radio" id="pref_email" name="preferencia_contato" value="email" checked>
                <label for="pref_email">E-mail</label>
                <input type="radio" id="pref_telefone" name="preferencia_contato" value="telefone">
                <label for="pref_telefone">Telefone</label>
            </div>

            <div class="form-group checkbox-group">
                <input type="checkbox" id="newsletter" name="newsletter" value="sim">
                <label for="newsletter">Desejo receber newsletter</label>
            </div>

            <div class="form-group">
                <label for="mensagem">Mensagem:</label>
                <textarea id="mensagem" name="mensagem" rows="5" placeholder="Digite sua mensagem aqui..."></textarea>
            </div>

            <button type="submit">Enviar Mensagem</button>
        </form>
    </div>

</body>
</html>
```

**Explicação Linha a Linha:**

-   `<form action="processa_form.php" method="post">`: Define o formulário. Os dados serão enviados para `processa_form.php` usando o método `POST`.
-   `<label for="nome">Nome Completo:</label>`: O elemento `<label>` melhora a acessibilidade, associando um texto descritivo a um campo de entrada. O atributo `for` deve corresponder ao `id` do campo.
-   `<input type="text" id="nome" name="nome" placeholder="Seu nome" required>`: Um campo de texto para o nome. `name="nome"` é crucial para o PHP. `required` torna o campo obrigatório.
-   `<input type="email" id="email" name="email" placeholder="seu.email@exemplo.com" required>`: Um campo de e-mail. O navegador pode fazer uma validação básica de formato.
-   `<input type="number" id="idade" name="idade" min="1" max="120">`: Um campo numérico com limites mínimo e máximo.
-   `<select id="assunto" name="assunto">`: Uma lista de seleção. O `value` do `<option>` selecionado será enviado.
-   `<input type="radio" id="pref_email" name="preferencia_contato" value="email" checked>`: Botões de rádio. Apenas um pode ser selecionado por vez se tiverem o mesmo `name`. `checked` pré-seleciona uma opção.
-   `<input type="checkbox" id="newsletter" name="newsletter" value="sim">`: Caixa de seleção. Se marcada, o `name` e `value` são enviados. Se não marcada, nada é enviado para esse campo.
-   `<textarea id="mensagem" name="mensagem" rows="5" placeholder="Digite sua mensagem aqui..."></textarea>`: Área de texto para mensagens longas.
-   `<button type="submit">Enviar Mensagem</button>`: O botão que, quando clicado, submete o formulário.

## 3.2. Método GET

O método GET é um dos métodos HTTP mais básicos para enviar dados de um formulário. Quando um formulário é submetido via GET, os dados são anexados à URL como uma *query string*.

### Por que usar GET?

O método GET é adequado para situações em que os dados são não-sensíveis e podem ser compartilhados ou "bookmarkados". Por exemplo, uma pesquisa em um site, filtros de uma lista de produtos ou a navegação entre páginas. Como os dados ficam visíveis na URL, é fácil copiar e compartilhar o link com os parâmetros já preenchidos.

> **Analogia:** Imagine que você está pedindo uma pizza e diz ao atendente: "Quero uma pizza de calabresa com borda recheada". Essa informação é como o GET: está "na boca" de todos, visível e pode ser repetida facilmente.

### 3.2.1. Envio de Dados via URL

**Teoria:**

Quando um formulário com `method="get"` é submetido, os pares `nome=valor` dos campos do formulário são adicionados à URL após um ponto de interrogação (`?`), separados por `&`. Por exemplo: `pagina.php?nome=Joao&idade=30`.

No PHP, esses dados são acessíveis através do array superglobal `$_GET`.

**Código (Formulário HTML):**

Crie um arquivo `form_get.php` na pasta `modulo_03`:

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Formulário GET</title>
    <style>
        body { font-family: Arial, sans-serif; margin: 20px; }
        .container { max-width: 400px; margin: 0 auto; padding: 20px; border: 1px solid #ccc; border-radius: 5px; }
        label { display: block; margin-bottom: 5px; }
        input[type="text"], input[type="number"] { width: calc(100% - 22px); padding: 8px; margin-bottom: 10px; border: 1px solid #ddd; border-radius: 4px; }
        button { background-color: #28a745; color: white; padding: 10px 15px; border: none; border-radius: 4px; cursor: pointer; }
        button:hover { background-color: #218838; }
    </style>
</head>
<body>
    <div class="container">
        <h1>Pesquisa de Produtos (GET)</h1>
        <form action="processa_get.php" method="get">
            <label for="termo">Termo de Busca:</label>
            <input type="text" id="termo" name="termo" placeholder="Ex: camiseta">

            <label for="categoria">Categoria:</label>
            <input type="text" id="categoria" name="categoria" placeholder="Ex: roupas">

            <button type="submit">Buscar</button>
        </form>
    </div>
</body>
</html>
```

**Código (Processamento PHP):**

Crie um arquivo `processa_get.php` na pasta `modulo_03`:

```php
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Resultado da Busca</title>
    <style>
        body { font-family: Arial, sans-serif; margin: 20px; }
        .container { max-width: 600px; margin: 0 auto; padding: 20px; border: 1px solid #ccc; border-radius: 5px; background-color: #e9ecef; }
        h1 { color: #007bff; }
        p { font-size: 1.1em; }
        strong { color: #333; }
    </style>
</head>
<body>
    <div class="container">
        <h1>Resultados da Busca</h1>
        <?php
            // Verifica se o array $_GET não está vazio
            if (!empty($_GET)) {
                echo "<p>Você buscou por: <strong>" . htmlspecialchars($_GET["termo"]) . "</strong></p>";
                echo "<p>Na categoria: <strong>" . htmlspecialchars($_GET["categoria"]) . "</strong></p>";
            } else {
                echo "<p>Nenhum termo de busca ou categoria foi fornecido.</p>";
            }
        ?>
        <p><a href="form_get.php">Voltar para o formulário de busca</a></p>
    </div>
</body>
</html>
```

**Explicação Linha a Linha (`processa_get.php`):**

-   `if (!empty($_GET))`: Verifica se o array `$_GET` não está vazio, ou seja, se algum dado foi enviado via GET.
-   `htmlspecialchars($_GET["termo"])`: Acessa o valor do campo `termo` (definido no `name` do input HTML) do array `$_GET`. A função `htmlspecialchars()` é usada para sanitizar a saída, prevenindo XSS.
-   `htmlspecialchars($_GET["categoria"])`: Similarmente, acessa o valor do campo `categoria`.

> **Atenção:** Nunca envie informações sensíveis (senhas, dados bancários) via método GET, pois elas ficam visíveis na URL e são armazenadas no histórico do navegador.

## 3.3. Método POST

O método POST é o método HTTP mais comum para enviar dados de formulários, especialmente quando se trata de informações sensíveis ou grandes volumes de dados. Ao contrário do GET, os dados POST são enviados no corpo da requisição HTTP e não aparecem na URL.

### Por que usar POST?

O método POST é ideal para o envio de dados sensíveis (senhas, informações pessoais), upload de arquivos, ou quando os dados são muito extensos para caber na URL. Ele é mais seguro que o GET para esses casos, pois os dados não ficam visíveis no histórico do navegador ou nos logs do servidor web (embora ainda possam ser interceptados se a conexão não for HTTPS).

> **Analogia:** Voltando à pizza, o POST seria como você preencher um formulário de pedido detalhado e entregá-lo ao atendente. A informação está ali, mas não está sendo gritada para todos ouvirem. É um método mais discreto e adequado para dados mais complexos ou privados.

### 3.3.1. Envio de Dados via Corpo da Requisição

**Teoria:**

Quando um formulário com `method="post"` é submetido, os dados são empacotados e enviados no corpo da requisição HTTP. Eles não são visíveis na URL. No PHP, esses dados são acessíveis através do array superglobal `$_POST`.

**Código (Formulário HTML):**

Crie um arquivo `form_post.php` na pasta `modulo_03`:

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Formulário POST</title>
    <style>
        body { font-family: Arial, sans-serif; margin: 20px; }
        .container { max-width: 400px; margin: 0 auto; padding: 20px; border: 1px solid #ccc; border-radius: 5px; }
        label { display: block; margin-bottom: 5px; }
        input[type="text"], input[type="password"] { width: calc(100% - 22px); padding: 8px; margin-bottom: 10px; border: 1px solid #ddd; border-radius: 4px; }
        button { background-color: #007bff; color: white; padding: 10px 15px; border: none; border-radius: 4px; cursor: pointer; }
        button:hover { background-color: #0056b3; }
    </style>
</head>
<body>
    <div class="container">
        <h1>Login (POST)</h1>
        <form action="processa_post.php" method="post">
            <label for="usuario">Usuário:</label>
            <input type="text" id="usuario" name="usuario" required>

            <label for="senha">Senha:</label>
            <input type="password" id="senha" name="senha" required>

            <button type="submit">Entrar</button>
        </form>
    </div>
</body>
</html>
```

**Código (Processamento PHP):**

Crie um arquivo `processa_post.php` na pasta `modulo_03`:

```php
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Resultado do Login</title>
    <style>
        body { font-family: Arial, sans-serif; margin: 20px; }
        .container { max-width: 600px; margin: 0 auto; padding: 20px; border: 1px solid #ccc; border-radius: 5px; background-color: #e9ecef; }
        h1 { color: #007bff; }
        p { font-size: 1.1em; }
        .success { color: green; font-weight: bold; }
        .error { color: red; font-weight: bold; }
    </style>
</head>
<body>
    <div class="container">
        <h1>Status do Login</h1>
        <?php
            // Verifica se o array $_POST não está vazio
            if (!empty($_POST)) {
                $usuario = $_POST["usuario"];
                $senha = $_POST["senha"];

                // Exemplo de validação simples (NÃO USAR EM PRODUÇÃO!)
                if ($usuario === "admin" && $senha === "123mudar") {
                    echo "<p class=\"success\">Bem-vindo, " . htmlspecialchars($usuario) . "!</p>";
                } else {
                    echo "<p class=\"error\">Usuário ou senha incorretos.</p>";
                }
            } else {
                echo "<p>Nenhum dado de login foi fornecido.</p>";
            }
        ?>
        <p><a href="form_post.php">Voltar para o formulário de login</a></p>
    </div>
</body>
</html>
```

**Explicação Linha a Linha (`processa_post.php`):**

-   `if (!empty($_POST))`: Verifica se o array `$_POST` não está vazio, indicando que o formulário foi submetido via POST.
-   `$usuario = $_POST["usuario"];`: Acessa o valor do campo `usuario` do array `$_POST`.
-   `$senha = $_POST["senha"];`: Acessa o valor do campo `senha`.
-   `if ($usuario === "admin" && $senha === "123mudar")`: Uma validação de exemplo. **Importante:** Em um sistema real, senhas nunca devem ser comparadas diretamente. Elas devem ser armazenadas de forma segura (hash) e verificadas com funções como `password_verify()` (veremos isso em módulos futuros).

> **Dica:** Para depurar formulários, você pode usar `print_r($_GET);` ou `print_r($_POST);` para ver todo o conteúdo dos arrays superglobais e entender quais dados estão sendo recebidos.

## 3.4. Validação de Dados

Receber dados do usuário é apenas o primeiro passo. O próximo e crucial passo é **validar** esses dados. Validação é o processo de verificar se os dados recebidos estão no formato esperado, se são completos e se atendem a todas as regras de negócio da sua aplicação.

### Por que validar?

A validação de dados é essencial para a **segurança**, **integridade** e **confiabilidade** da sua aplicação. Dados inválidos podem levar a:

-   **Erros na aplicação:** Se você espera um número e recebe um texto, operações matemáticas podem falhar.
-   **Vulnerabilidades de segurança:** Dados maliciosos podem ser injetados (SQL Injection, XSS) se não forem validados e sanitizados.
-   **Experiência do usuário ruim:** Mensagens de erro claras ajudam o usuário a corrigir o que digitou.
-   **Integridade do banco de dados:** Dados incorretos podem corromper seu banco de dados.

> **Analogia:** Imagine que você está construindo uma casa. A validação é como verificar se os materiais que chegam (tijolos, cimento) são de boa qualidade e nas quantidades corretas antes de começar a construir. Se você usar materiais ruins ou insuficientes, a casa pode desabar.

### 3.4.1. Validação Básica no PHP

**Teoria:**

O PHP oferece diversas funções para realizar validações básicas. As mais comuns incluem:

-   **`isset($variavel)`:** Verifica se uma variável foi definida e não é `NULL`. Útil para verificar se um campo de formulário foi enviado.
-   **`empty($variavel)`:** Verifica se uma variável está vazia. Considera `0`, `""` (string vazia), `NULL`, `false` e um array vazio como "vazio".
-   **`is_numeric($variavel)`:** Verifica se o conteúdo de uma variável é um número ou uma string numérica.
-   **`strlen($string)`:** Retorna o comprimento de uma string. Útil para verificar tamanhos mínimos/máximos.
-   **`filter_var($valor, FILTER_VALIDATE_EMAIL)`:** Uma função poderosa para validar formatos específicos, como e-mails, URLs, IPs, etc.

**Código:**

Crie um arquivo `valida_dados.php` na pasta `modulo_03`:

```php
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Validação de Dados</title>
    <style>
        body { font-family: Arial, sans-serif; margin: 20px; }
        .container { max-width: 600px; margin: 0 auto; padding: 20px; border: 1px solid #ccc; border-radius: 5px; background-color: #f8f9fa; }
        h1 { color: #dc3545; }
        .error { color: red; font-weight: bold; }
        .success { color: green; font-weight: bold; }
        form div { margin-bottom: 10px; }
        label { display: block; margin-bottom: 5px; }
        input[type="text"], input[type="email"], input[type="number"] { width: calc(100% - 22px); padding: 8px; border: 1px solid #ddd; border-radius: 4px; }
        button { background-color: #17a2b8; color: white; padding: 10px 15px; border: none; border-radius: 4px; cursor: pointer; }
        button:hover { background-color: #138496; }
    </style>
</head>
<body>
    <div class="container">
        <h1>Formulário de Cadastro com Validação</h1>
        <form action="" method="post">
            <div>
                <label for="nome">Nome:</label>
                <input type="text" id="nome" name="nome" value="<?php echo isset($_POST["nome"]) ? htmlspecialchars($_POST["nome"]) : "; ?>">
                <?php if (isset($erros["nome"])) echo "<span class=\"error\">" . $erros["nome"] . "</span>"; ?>
            </div>
            <div>
                <label for="email">E-mail:</label>
                <input type="email" id="email" name="email" value="<?php echo isset($_POST["email"]) ? htmlspecialchars($_POST["email"]) : "; ?>">
                <?php if (isset($erros["email"])) echo "<span class=\"error\">" . $erros["email"] . "</span>"; ?>
            </div>
            <div>
                <label for="idade">Idade:</label>
                <input type="number" id="idade" name="idade" value="<?php echo isset($_POST["idade"]) ? htmlspecialchars($_POST["idade"]) : "; ?>">
                <?php if (isset($erros["idade"])) echo "<span class=\"error\">" . $erros["idade"] . "</span>"; ?>
            </div>
            <button type="submit">Cadastrar</button>
        </form>

        <?php
            $erros = []; // Array para armazenar mensagens de erro
            $dados_validos = false;

            if ($_SERVER["REQUEST_METHOD"] == "POST") {
                // Validação do Nome
                if (empty($_POST["nome"])) {
                    $erros["nome"] = "O nome é obrigatório.";
                } elseif (strlen($_POST["nome"]) < 3) {
                    $erros["nome"] = "O nome deve ter pelo menos 3 caracteres.";
                }

                // Validação do E-mail
                if (empty($_POST["email"])) {
                    $erros["email"] = "O e-mail é obrigatório.";
                } elseif (!filter_var($_POST["email"], FILTER_VALIDATE_EMAIL)) {
                    $erros["email"] = "Formato de e-mail inválido.";
                }

                // Validação da Idade
                if (empty($_POST["idade"])) {
                    $erros["idade"] = "A idade é obrigatória.";
                } elseif (!is_numeric($_POST["idade"]) || $_POST["idade"] < 1 || $_POST["idade"] > 120) {
                    $erros["idade"] = "A idade deve ser um número entre 1 e 120.";
                }

                // Se não houver erros, os dados são válidos
                if (empty($erros)) {
                    $dados_validos = true;
                    echo "<p class=\"success\">Dados cadastrados com sucesso!</p>";
                    echo "<p>Nome: " . htmlspecialchars($_POST["nome"]) . "</p>";
                    echo "<p>E-mail: " . htmlspecialchars($_POST["email"]) . "</p>";
                    echo "<p>Idade: " . htmlspecialchars($_POST["idade"]) . "</p>";
                    // Aqui você faria o processamento dos dados (salvar no banco, enviar e-mail, etc.)
                } else {
                    echo "<p class=\"error\">Por favor, corrija os erros no formulário.</p>";
                }
            }
        ?>
    </div>
</body>
</html>
```

**Explicação Linha a Linha:**

-   `$erros = [];`: Inicializa um array vazio para armazenar as mensagens de erro.
-   `if ($_SERVER["REQUEST_METHOD"] == "POST")`: Verifica se a requisição HTTP foi feita usando o método POST, indicando que o formulário foi submetido. `$_SERVER` é outra superglobal que contém informações sobre o servidor e o ambiente de execução.
-   **Validação do Nome:**
    -   `empty($_POST["nome"])`: Verifica se o campo `nome` está vazio.
    -   `strlen($_POST["nome"]) < 3`: Verifica se o nome tem menos de 3 caracteres.
-   **Validação do E-mail:**
    -   `filter_var($_POST["email"], FILTER_VALIDATE_EMAIL)`: Usa a função `filter_var` com o filtro `FILTER_VALIDATE_EMAIL` para verificar se o e-mail tem um formato válido.
-   **Validação da Idade:**
    -   `is_numeric($_POST["idade"])`: Verifica se a idade é um valor numérico.
    -   `$_POST["idade"] < 1 || $_POST["idade"] > 120`: Verifica se a idade está dentro de um intervalo razoável.
-   `if (empty($erros))`: Se o array `$erros` estiver vazio, significa que não houve erros de validação e os dados são válidos.
-   `value="<?php echo isset($_POST["nome"]) ? htmlspecialchars($_POST["nome"]) : "; ?>"`: Este trecho é importante. Ele pré-preenche o campo do formulário com o valor que o usuário digitou anteriormente (`$_POST["nome"]`), caso o formulário tenha sido submetido e haja erros. Isso evita que o usuário tenha que digitar tudo novamente. `htmlspecialchars()` é usado para segurança.
-   `<?php if (isset($erros["nome"])) echo "<span class=\"error\">" . $erros["nome"] . "</span>"; ?>`: Exibe a mensagem de erro específica para o campo `nome` se houver.

> **Dica:** É uma boa prática exibir as mensagens de erro perto do campo correspondente no formulário, para que o usuário possa identificar facilmente onde precisa corrigir.

## 3.5. Sanitização de Dados

Enquanto a validação verifica se os dados estão corretos, a **sanitização** é o processo de limpar os dados, removendo ou escapando caracteres indesejados ou potencialmente perigosos. É uma camada adicional de segurança, especialmente importante antes de exibir dados na tela ou armazená-los em um banco de dados.

### Por que sanitizar?

A sanitização é crucial para proteger sua aplicação contra ataques como **Cross-Site Scripting (XSS)** e **SQL Injection**. Um dado malicioso não sanitizado pode ser usado para:

-   Executar scripts no navegador de outros usuários (XSS).
-   Modificar ou excluir dados do seu banco de dados (SQL Injection).
-   Comprometer a segurança geral do seu sistema.

> **Analogia:** Se a validação é verificar a qualidade dos materiais, a sanitização é como limpar e preparar esses materiais. Você não usaria tijolos sujos ou cimento com impurezas na construção da sua casa, certo? Da mesma forma, você não deve usar dados "sujos" em sua aplicação.

### 3.5.1. Funções de Sanitização

**Teoria:**

O PHP oferece funções específicas para sanitização:

-   **`htmlspecialchars($string)`:** Converte caracteres especiais HTML (`<`, `>`, `&`, `"`, `'`) em entidades HTML. **Essencial para exibir qualquer dado de entrada do usuário em uma página HTML.**
-   **`strip_tags($string)`:** Remove todas as tags HTML e PHP de uma string. Útil quando você quer garantir que um texto seja puro, sem formatação HTML.
-   **`filter_var($valor, FILTER_SANITIZE_EMAIL)`:** Assim como para validação, `filter_var` também possui filtros de sanitização para e-mails, URLs, números, etc.

**Código:**

Crie um arquivo `sanitiza_dados.php` na pasta `modulo_03`:

```php
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sanitização de Dados</title>
    <style>
        body { font-family: Arial, sans-serif; margin: 20px; }
        .container { max-width: 600px; margin: 0 auto; padding: 20px; border: 1px solid #ccc; border-radius: 5px; background-color: #f8f9fa; }
        h1 { color: #20c997; }
        p { font-size: 1.1em; }
        .original { color: #6c757d; }
        .sanitized { color: #28a745; font-weight: bold; }
    </style>
</head>
<body>
    <div class="container">
        <h1>Exemplo de Sanitização de Dados</h1>
        <?php
            $entrada_usuario = "<script>alert(\'XSS Attack!\');</script><b>Olá</b> mundo! <a href=\"http://malicious.com\">Link</a>";
            $email_sujo = "  usuario@exemplo.com  ";
            $url_suja = "http://exemplo.com/path/to/file.php?param=<script>alert(1)</script>";

            echo "<p>Original: <span class=\"original\">" . htmlspecialchars($entrada_usuario) . "</span></p>";

            // 1. htmlspecialchars()
            $saida_html_segura = htmlspecialchars($entrada_usuario);
            echo "<p>Com htmlspecialchars(): <span class=\"sanitized\">" . $saida_html_segura . "</span></p>";

            // 2. strip_tags()
            $texto_puro = strip_tags($entrada_usuario);
            echo "<p>Com strip_tags(): <span class=\"sanitized\">" . $texto_puro . "</span></p>";

            // 3. filter_var() para e-mail
            $email_limpo = filter_var($email_sujo, FILTER_SANITIZE_EMAIL);
            echo "<p>E-mail original: <span class=\"original\">" . htmlspecialchars($email_sujo) . "</span></p>";
            echo "<p>E-mail sanitizado: <span class=\"sanitized\">" . htmlspecialchars($email_limpo) . "</span></p>";

            // 4. filter_var() para URL
            $url_limpa = filter_var($url_suja, FILTER_SANITIZE_URL);
            echo "<p>URL original: <span class=\"original\">" . htmlspecialchars($url_suja) . "</span></p>";
            echo "<p>URL sanitizada: <span class=\"sanitized\">" . htmlspecialchars($url_limpa) . "</span></p>";
        ?>
    </div>
</body>
</html>
```

**Explicação Linha a Linha:**

-   `$entrada_usuario`: Contém um texto com tags HTML e um script JavaScript malicioso (simulando um ataque XSS).
-   `htmlspecialchars($entrada_usuario)`: Converte `<script>` para `&lt;script&gt;`, `<b>` para `&lt;b&gt;`, etc., tornando-os inofensivos quando exibidos no navegador.
-   `strip_tags($entrada_usuario)`: Remove completamente as tags HTML, deixando apenas o texto puro.
-   `filter_var($email_sujo, FILTER_SANITIZE_EMAIL)`: Remove caracteres inválidos de um e-mail, como espaços em branco no início e fim.
-   `filter_var($url_suja, FILTER_SANITIZE_URL)`: Remove caracteres ilegais de uma URL.

> **Atenção:** A sanitização deve ser feita de acordo com o contexto. `htmlspecialchars()` é quase sempre necessário antes de exibir dados em HTML. Para dados que serão armazenados em um banco de dados, técnicas como Prepared Statements (que veremos no módulo de Banco de Dados) são a melhor forma de prevenir SQL Injection.

## 3.6. Construindo Formulários Completos

Agora que você entende os elementos básicos, os métodos GET/POST, e a importância da validação e sanitização, vamos construir um formulário de contato mais completo, aplicando todos esses conceitos.

### Teoria:

Um formulário completo geralmente envolve:

1.  **HTML:** A estrutura do formulário com seus campos.
2.  **PHP (Processamento):** Um script PHP que recebe os dados.
3.  **Validação:** Verifica se os dados estão corretos.
4.  **Sanitização:** Limpa os dados para segurança.
5.  **Feedback ao Usuário:** Exibe mensagens de sucesso ou erro, e pré-preenche o formulário em caso de erros.

É comum que o formulário e o script de processamento estejam no mesmo arquivo PHP. Isso simplifica o fluxo, pois a página pode exibir o formulário, processar a submissão e mostrar feedback, tudo em um só lugar.

**Código:**

Crie um arquivo `contato.php` na pasta `modulo_03`:

```php
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Formulário de Contato Completo</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #f8f9fa;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            margin: 0;
        }
        .container {
            background-color: #fff;
            padding: 30px;
            border-radius: 8px;
            box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
            width: 100%;
            max-width: 550px;
        }
        h1 {
            color: #343a40;
            text-align: center;
            margin-bottom: 30px;
        }
        .form-group {
            margin-bottom: 18px;
        }
        label {
            display: block;
            margin-bottom: 6px;
            font-weight: bold;
            color: #495057;
        }
        input[type="text"],
        input[type="email"],
        textarea {
            width: calc(100% - 24px);
            padding: 12px;
            border: 1px solid #ced4da;
            border-radius: 5px;
            box-sizing: border-box;
            font-size: 1em;
        }
        input[type="text"]:focus,
        input[type="email"]:focus,
        textarea:focus {
            border-color: #80bdff;
            outline: 0;
            box-shadow: 0 0 0 0.2rem rgba(0, 123, 255, 0.25);
        }
        .error-message {
            color: #dc3545;
            font-size: 0.9em;
            margin-top: 5px;
            display: block;
        }
        .success-message {
            color: #28a745;
            font-size: 1.1em;
            font-weight: bold;
            text-align: center;
            margin-bottom: 20px;
        }
        button {
            background-color: #007bff;
            color: white;
            padding: 12px 25px;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            font-size: 1.1em;
            width: 100%;
            transition: background-color 0.3s ease;
        }
        button:hover {
            background-color: #0056b3;
        }
    </style>
</head>
<body>

    <div class="container">
        <h1>Entre em Contato</h1>

        <?php
            $nome = $email = $mensagem = "";
            $erros = [];
            $sucesso = false;

            if ($_SERVER["REQUEST_METHOD"] == "POST") {
                // 1. Sanitização inicial (trim para remover espaços em branco)
                $nome = trim($_POST["nome"] ?? "");
                $email = trim($_POST["email"] ?? "");
                $mensagem = trim($_POST["mensagem"] ?? "");

                // 2. Validação
                if (empty($nome)) {
                    $erros["nome"] = "Por favor, digite seu nome.";
                } elseif (strlen($nome) < 3) {
                    $erros["nome"] = "O nome deve ter pelo menos 3 caracteres.";
                }

                if (empty($email)) {
                    $erros["email"] = "Por favor, digite seu e-mail.";
                } elseif (!filter_var($email, FILTER_VALIDATE_EMAIL)) {
                    $erros["email"] = "Formato de e-mail inválido.";
                }

                if (empty($mensagem)) {
                    $erros["mensagem"] = "Por favor, digite sua mensagem.";
                } elseif (strlen($mensagem) < 10) {
                    $erros["mensagem"] = "A mensagem deve ter pelo menos 10 caracteres.";
                }

                // 3. Processamento se não houver erros
                if (empty($erros)) {
                    // Aqui você faria algo com os dados, como enviar um e-mail ou salvar no banco de dados.
                    // Por exemplo:
                    // mail("seu_email@exemplo.com", "Nova Mensagem de Contato", "De: $nome\nEmail: $email\nMensagem: $mensagem");

                    $sucesso = true;
                    // Limpa os campos do formulário após o sucesso
                    $nome = $email = $mensagem = "";
                }
            }
        ?>

        <?php if ($sucesso): ?>
            <p class="success-message">Sua mensagem foi enviada com sucesso! Em breve entraremos em contato.</p>
        <?php endif; ?>

        <form action="contato.php" method="post">
            <div class="form-group">
                <label for="nome">Nome:</label>
                <input type="text" id="nome" name="nome" value="<?php echo htmlspecialchars($nome); ?>">
                <?php if (isset($erros["nome"])) echo "<span class=\"error-message\">" . $erros["nome"] . "</span>"; ?>
            </div>

            <div class="form-group">
                <label for="email">E-mail:</label>
                <input type="email" id="email" name="email" value="<?php echo htmlspecialchars($email); ?>">
                <?php if (isset($erros["email"])) echo "<span class=\"error-message\">" . $erros["email"] . "</span>"; ?>
            </div>

            <div class="form-group">
                <label for="mensagem">Mensagem:</label>
                <textarea id="mensagem" name="mensagem" rows="6"><?php echo htmlspecialchars($mensagem); ?></textarea>
                <?php if (isset($erros["mensagem"])) echo "<span class=\"error-message\">" . $erros["mensagem"] . "</span>"; ?>
            </div>

            <button type="submit">Enviar Mensagem</button>
        </form>
    </div>

</body>
</html>
```

**Explicação Linha a Linha:**

-   `$nome = $email = $mensagem = "";`: Inicializa as variáveis que serão usadas para pré-preencher os campos do formulário e para a sanitização.
-   `$erros = [];`: Array para coletar todas as mensagens de erro.
-   `$sucesso = false;`: Flag para indicar se o formulário foi enviado com sucesso.
-   `if ($_SERVER["REQUEST_METHOD"] == "POST")`: Garante que o código de processamento só seja executado quando o formulário for submetido via POST.
-   `$nome = trim($_POST["nome"] ?? "");`: O operador `??` (null coalescing operator, PHP 7+) verifica se `$_POST["nome"]` existe e não é `NULL`. Se não existir, usa uma string vazia. `trim()` remove espaços em branco do início e fim da string, uma forma básica de sanitização.
-   **Bloco de Validação:** Similar ao exemplo anterior, verifica se os campos são obrigatórios, o comprimento do nome e o formato do e-mail.
-   `if (empty($erros))`: Se não houver erros, define `$sucesso` como `true` e limpa as variáveis do formulário para que os campos apareçam vazios após o envio bem-sucedido.
-   `<?php if ($sucesso): ?> ... <?php endif; ?>`: Uma sintaxe alternativa para `if` em blocos HTML, que exibe a mensagem de sucesso se `$sucesso` for `true`.
-   `value="<?php echo htmlspecialchars($nome); ?>"`: Pré-preenche o campo `nome` com o valor sanitizado de `$nome`. Isso é crucial para a usabilidade.
-   `<textarea ...><?php echo htmlspecialchars($mensagem); ?></textarea>`: Para `textarea`, o valor é colocado entre as tags de abertura e fechamento.

## 3.7. Projeto Prático do Módulo: Sistema de Cadastro Simples

**Objetivo:** Desenvolver um sistema de cadastro de usuários simples que receba nome, e-mail e senha, valide os dados e exiba uma mensagem de sucesso ou erros.

**Requisitos:**

1.  Crie um formulário HTML com campos para `nome`, `email` e `senha`.
2.  O formulário deve ser submetido via método `POST` para a própria página.
3.  Implemente validação para os campos:
    -   `nome`: Obrigatório, mínimo de 3 caracteres.
    -   `email`: Obrigatório, formato de e-mail válido.
    -   `senha`: Obrigatória, mínimo de 6 caracteres.
4.  Sanitize todos os dados de entrada antes de usá-los ou exibi-los.
5.  Em caso de erros de validação, exiba mensagens claras ao lado de cada campo problemático e pré-preencha os campos válidos do formulário.
6.  Em caso de sucesso, exiba uma mensagem de sucesso e limpe o formulário.
7.  Utilize CSS para estilizar o formulário e as mensagens de feedback.

**Passos Sugeridos:**

1.  Crie uma nova pasta `projeto_modulo_03` dentro de `apostila_php`.
2.  Crie o arquivo `cadastro.php` dentro dessa pasta.
3.  Estruture o HTML do formulário e adicione o CSS necessário.
4.  No bloco PHP, inicialize as variáveis e o array de erros.
5.  Implemente a lógica de processamento do formulário (verificando `$_SERVER["REQUEST_METHOD"] == "POST"`).
6.  Realize a sanitização inicial com `trim()` e `htmlspecialchars()`.
7.  Implemente as regras de validação para cada campo.
8.  Exiba as mensagens de erro e sucesso condicionalmente.
9.  Pré-preencha os campos do formulário com os dados enviados (se houver).

## 3.8. Exercícios

### Exercícios Guiados

1.  **Formulário de Cálculo de Média:**
    - Crie um arquivo `calcula_media.php`.
    - Crie um formulário com 3 campos numéricos para notas (`nota1`, `nota2`, `nota3`).
    - O formulário deve ser submetido via POST para a própria página.
    - No PHP, valide se as 3 notas foram fornecidas e são números entre 0 e 10.
    - Se válidas, calcule a média e exiba o resultado. Se inválidas, mostre as mensagens de erro e pré-preencha os campos.
    - **Gabarito Comentado:** (Disponível no Apêndice)

2.  **Formulário de Pesquisa Simples (GET com Validação):**
    - Crie um arquivo `pesquisa.php`.
    - Crie um formulário com um campo de texto (`termo_pesquisa`) e um botão de submissão, usando o método GET.
    - No PHP, valide se o `termo_pesquisa` foi fornecido e tem no mínimo 2 caracteres.
    - Se válido, exiba o termo pesquisado. Se inválido, mostre uma mensagem de erro.
    - **Gabarito Comentado:** (Disponível no Apêndice)

### Exercícios Propostos

1.  **Formulário de Contato com Assunto:**
    - Crie um formulário de contato similar ao exemplo `contato.php`, mas adicione um campo `<select>` para o `assunto` (ex: "Geral", "Suporte", "Vendas").
    - Valide se o assunto foi selecionado (não é a opção padrão "Selecione...").
    - Exiba todos os dados enviados (nome, e-mail, assunto, mensagem) após a validação e sanitização, ou as mensagens de erro.

2.  **Calculadora de IMC com Feedback:**
    - Retome o desafio da calculadora de IMC do Módulo 2.
    - Crie um formulário com campos para `peso` e `altura`.
    - Valide se ambos são números e estão em um intervalo razoável (ex: peso entre 1 e 300 kg, altura entre 0.5 e 2.5 metros).
    - Calcule o IMC e, além de exibi-lo, forneça um feedback sobre a categoria do IMC (ex: "Abaixo do peso", "Peso normal", "Sobrepeso", "Obesidade").

### Desafio

1.  **Formulário de Pedido de Pizza:**
    - Crie um formulário para um pedido de pizza.
    - Inclua campos para:
        -   Nome do cliente (texto, obrigatório)
        -   Endereço (texto, obrigatório)
        -   Tamanho da pizza (radio: Pequena, Média, Grande)
        -   Sabores (checkbox: Calabresa, Mussarela, Frango com Catupiry, etc. - mínimo 1, máximo 3)
        -   Borda recheada (checkbox)
        -   Observações (textarea, opcional)
    - Valide todos os campos de acordo com as regras de negócio (ex: nome e endereço obrigatórios, pelo menos um sabor selecionado, etc.).
    - Exiba um resumo do pedido com todos os dados validados e sanitizados, ou as mensagens de erro.

## 3.9. Resumo do Módulo

Neste módulo, você dominou a arte de criar e processar formulários HTML com PHP, uma habilidade essencial para qualquer desenvolvedor web. Começamos entendendo a estrutura básica dos formulários HTML, seus elementos (`<input>`, `<textarea>`, `<select>`, `<button>`) e os atributos `action` e `method`.

Exploramos em detalhes os métodos de envio de dados `GET` e `POST`, compreendendo suas diferenças, casos de uso e como o PHP os acessa através dos arrays superglobais `$_GET` e `$_POST`. Aprendemos que `GET` é ideal para dados não sensíveis e compartilháveis (como buscas), enquanto `POST` é preferível para dados sensíveis e maiores volumes de informação (como logins e cadastros).

Um ponto crucial abordado foi a **validação de dados**, que garante a integridade e correção das informações recebidas, utilizando funções como `isset()`, `empty()`, `is_numeric()`, `strlen()` e `filter_var()`. Em seguida, aprofundamos na **sanitização de dados**, vital para a segurança da aplicação, protegendo-a contra ataques como XSS com `htmlspecialchars()` e `strip_tags()`, e limpando formatos específicos com `filter_var()`.

Finalmente, construímos um formulário de contato completo, aplicando todas as boas práticas de validação, sanitização e feedback ao usuário, incluindo o pré-preenchimento de campos em caso de erros. Com esses conhecimentos, você está apto(a) a criar formulários interativos e seguros, que são a base de qualquer aplicação web dinâmica.

## 3.10. Checklist de Aprendizagem

Ao final deste módulo, você deve ser capaz de:

-   [ ] Criar formulários HTML usando a tag `<form>` e seus atributos `action` e `method`.
-   [ ] Utilizar os principais elementos de formulário: `<input>` (com diferentes `type`s), `<textarea>`, `<select>`, `<option>` e `<button>`.
-   [ ] Entender a diferença entre os métodos HTTP `GET` e `POST` para submissão de formulários.
-   [ ] Acessar dados enviados via `GET` usando o array superglobal `$_GET`.
-   [ ] Acessar dados enviados via `POST` usando o array superglobal `$_POST`.
-   [ ] Implementar validação de dados em PHP para campos de formulário (obrigatório, tipo, comprimento, formato).
-   [ ] Utilizar funções como `isset()`, `empty()`, `is_numeric()`, `strlen()` e `filter_var()` para validação.
-   [ ] Implementar sanitização de dados para proteger contra ataques como XSS.
-   [ ] Utilizar `htmlspecialchars()` e `strip_tags()` para sanitizar strings.
-   [ ] Utilizar `filter_var()` com filtros de sanitização (ex: `FILTER_SANITIZE_EMAIL`, `FILTER_SANITIZE_URL`).
-   [ ] Exibir mensagens de erro específicas para cada campo do formulário.
-   [ ] Pré-preencher campos de formulário com os dados submetidos anteriormente em caso de erros.
-   [ ] Criar um formulário completo que integre HTML, PHP, validação e sanitização.

---

### Referências

[1] Mozilla. *HTML forms*. Disponível em: [https://developer.mozilla.org/en-US/docs/Web/HTML/Forms](https://developer.mozilla.org/en-US/docs/Web/HTML/Forms). Acesso em: 02 jul. 2026.
[2] PHP.net. *$_GET*. Disponível em: [https://www.php.net/manual/en/reserved.variables.get.php](https://www.php.net/manual/en/reserved.variables.get.php). Acesso em: 02 jul. 2026.
[3] PHP.net. *$_POST*. Disponível em: [https://www.php.net/manual/en/reserved.variables.post.php](https://www.php.net/manual/en/reserved.variables.post.php). Acesso em: 02 jul. 2026.
[4] PHP.net. *Validation and Sanitization*. Disponível em: [https://www.php.net/manual/en/filter.examples.validation.php](https://www.php.net/manual/en/filter.examples.validation.php). Acesso em: 02 jul. 2026.
# Módulo 04: Estruturas Condicionais

No dia a dia, tomamos decisões constantemente: "Se chover, levo o guarda-chuva; senão, vou sem ele." Em programação, a capacidade de tomar decisões é fundamental para criar programas dinâmicos e inteligentes. As **estruturas condicionais** permitem que seu código execute diferentes blocos de instruções com base em se uma condição é verdadeira ou falsa. Neste módulo, você aprenderá a usar as principais estruturas condicionais do PHP para controlar o fluxo de execução do seu programa.

## 4.1. `if`

A instrução `if` é a estrutura condicional mais básica e fundamental em qualquer linguagem de programação. Ela permite que um bloco de código seja executado *apenas se* uma condição específica for verdadeira.

### Por que o `if` existe?

O `if` existe para introduzir lógica de decisão em nossos programas. Sem ele, o código seria executado linearmente, passo a passo, sem a capacidade de reagir a diferentes situações ou entradas. Ele é a ferramenta que nos permite criar programas que se adaptam e respondem a condições variáveis, tornando-os muito mais úteis e interativos.

> **Analogia:** Pense no `if` como uma pergunta "sim ou não". Se a resposta for "sim" (verdadeira), você faz algo. Se for "não" (falsa), você não faz. Por exemplo: "**Se** o semáforo estiver verde, **então** avance."

### 4.1.1. Sintaxe Básica

**Teoria:**

A sintaxe básica do `if` envolve a palavra-chave `if`, seguida por uma condição entre parênteses. Se essa condição for avaliada como `true`, o bloco de código dentro das chaves `{}` será executado. Se a condição for `false`, o bloco de código será ignorado.

```php
if (condição) {
    // Código a ser executado se a condição for verdadeira
}
```

A `condição` é uma expressão que resulta em um valor booleano (`true` ou `false`). Pode ser uma comparação, uma verificação de variável, ou qualquer expressão que o PHP possa converter para um booleano.

**Código:**

Crie um arquivo `if_simples.php` na pasta `modulo_04`:

```php
<?php
    $idade = 20;

    echo "<h2>Verificando Idade</h2>";

    if ($idade >= 18) {
        echo "<p>Sua idade é " . $idade . " anos. Você é maior de idade.</p>";
    }

    $temperatura = 28;

    echo "<h2>Verificando Temperatura</h2>";

    if ($temperatura > 25) {
        echo "<p>A temperatura atual é de " . $temperatura . "°C. Está calor!</p>";
    }

    $tem_saldo = true;

    echo "<h2>Verificando Saldo</h2>";

    if ($tem_saldo) {
        echo "<p>Você possui saldo disponível.</p>";
    }

    $nome = "";

    echo "<h2>Verificando Nome</h2>";

    if ($nome) { // Uma string vazia é avaliada como false em contexto booleano
        echo "<p>O nome foi preenchido.</p>";
    } else {
        echo "<p>O nome não foi preenchido.</p>";
    }
?>
```

**Explicação Linha a Linha:**

-   `$idade = 20;`: Declara uma variável `$idade` com o valor 20.
-   `if ($idade >= 18) { ... }`: A condição `$idade >= 18` é avaliada. Como 20 é maior ou igual a 18, a condição é `true`, e a mensagem "Você é maior de idade." é exibida.
-   `$temperatura = 28;`: Declara uma variável `$temperatura` com o valor 28.
-   `if ($temperatura > 25) { ... }`: A condição `$temperatura > 25` é `true`, então a mensagem "Está calor!" é exibida.
-   `$tem_saldo = true;`: Declara uma variável booleana.
-   `if ($tem_saldo) { ... }`: Como `$tem_saldo` já é `true`, a condição é satisfeita e a mensagem é exibida.
-   `$nome = "";`: Declara uma variável `$nome` como uma string vazia.
-   `if ($nome) { ... }`: Em um contexto booleano, uma string vazia é avaliada como `false`. Portanto, o bloco `if` é ignorado e o bloco `else` (que veremos a seguir) seria executado, exibindo "O nome não foi preenchido."

### 4.1.2. Blocos de Código

**Teoria:**

O bloco de código associado a um `if` (ou qualquer outra estrutura de controle) é delimitado por chaves `{}`. Se houver apenas uma única instrução a ser executada, as chaves são opcionais, mas é uma **boa prática** sempre usá-las para evitar erros e melhorar a legibilidade, especialmente quando o código pode ser expandido no futuro.

**Código:**

```php
<?php
    $numero = 10;

    // Com chaves (boa prática)
    if ($numero > 5) {
        echo "<p>O número é maior que 5.</p>";
        echo "<p>Esta é a segunda linha dentro do bloco.</p>";
    }

    // Sem chaves (apenas para uma única instrução, mas não recomendado)
    if ($numero < 0)
        echo "<p>O número é negativo.</p>"; // Esta linha pertence ao if
        echo "<p>Esta linha SEMPRE será executada, pois está fora do if sem chaves.</p>";
?>
```

**Explicação:**

-   No primeiro `if`, ambas as linhas de `echo` são executadas porque estão dentro do bloco delimitado por chaves.
-   No segundo `if` (sem chaves), apenas a primeira linha de `echo` (`O número é negativo.`) está associada ao `if`. A segunda linha (`Esta linha SEMPRE será executada...`) será executada independentemente da condição, o que pode levar a erros lógicos difíceis de depurar.

> **Dica:** Sempre use chaves `{}` para delimitar os blocos de código das suas estruturas condicionais, mesmo que seja apenas uma linha. Isso torna seu código mais robusto e fácil de manter.

## 4.2. `else`

A instrução `else` é usada em conjunto com `if` para fornecer um caminho alternativo de execução. Se a condição do `if` for `false`, o bloco de código dentro do `else` será executado.

### Por que o `else` existe?

O `else` complementa o `if` ao permitir que o programa tome uma ação padrão quando a condição principal não é satisfeita. Ele garante que, independentemente do resultado da condição, alguma lógica será executada, cobrindo ambos os cenários possíveis (verdadeiro ou falso). Isso é essencial para criar programas que respondem de forma abrangente a todas as possibilidades.

> **Analogia:** Continuando a analogia do semáforo: "Se o semáforo estiver verde, avance; **senão** (se estiver vermelho ou amarelo), espere."

**Teoria:**

A sintaxe do `if...else` é:

```php
if (condição) {
    // Código a ser executado se a condição for verdadeira
} else {
    // Código a ser executado se a condição for falsa
}
```

**Código:**

Crie um arquivo `if_else.php` na pasta `modulo_04`:

```php
<?php
    $idade = 16;

    echo "<h2>Verificando Idade para Voto</h2>";

    if ($idade >= 16) {
        echo "<p>Sua idade é " . $idade . " anos. Você pode votar.</p>";
    } else {
        echo "<p>Sua idade é " . $idade . " anos. Você ainda não pode votar.</p>";
    }

    $saldo_conta = 500;
    $valor_saque = 600;

    echo "<h2>Realizando Saque</h2>";

    if ($saldo_conta >= $valor_saque) {
        $saldo_conta -= $valor_saque;
        echo "<p>Saque de R$ " . $valor_saque . " realizado com sucesso. Novo saldo: R$ " . $saldo_conta . ".</p>";
    } else {
        echo "<p>Saldo insuficiente! Você tentou sacar R$ " . $valor_saque . ", mas seu saldo é de R$ " . $saldo_conta . ".</p>";
    }
?>
```

**Explicação Linha a Linha:**

-   No primeiro exemplo, como `$idade` é 16, a condição `$idade >= 16` é `true`, e o bloco `if` é executado.
-   No segundo exemplo, `$saldo_conta` (500) não é maior ou igual a `$valor_saque` (600), então a condição `$saldo_conta >= $valor_saque` é `false`. O bloco `else` é executado, exibindo a mensagem de saldo insuficiente.

## 4.3. `elseif` (ou `else if`)

Quando você precisa testar múltiplas condições em sequência, o `elseif` (ou `else if`) é a estrutura ideal. Ele permite adicionar condições adicionais que serão verificadas somente se as condições anteriores forem `false`.

### Por que o `elseif` existe?

O `elseif` é fundamental para lidar com cenários onde há mais de duas possibilidades de fluxo de execução. Em vez de aninhar múltiplos `if`s (o que pode tornar o código difícil de ler e manter), o `elseif` oferece uma maneira mais limpa e eficiente de testar uma série de condições mutuamente exclusivas. Ele garante que apenas um bloco de código será executado, correspondendo à primeira condição verdadeira encontrada.

> **Analogia:** Pense em um sistema de classificação de notas. "**Se** a nota for maior ou igual a 90, é 'A'. **Senão, se** for maior ou igual a 80, é 'B'. **Senão, se** for maior ou igual a 70, é 'C'. **Senão**, é 'D'."

**Teoria:**

A sintaxe do `if...elseif...else` é:

```php
if (condição1) {
    // Código se condição1 for verdadeira
} elseif (condição2) {
    // Código se condição1 for falsa E condição2 for verdadeira
} elseif (condição3) {
    // Código se condição1 e condição2 forem falsas E condição3 for verdadeira
} else {
    // Código se todas as condições anteriores forem falsas
}
```

Você pode ter quantos `elseif`s forem necessários. O bloco `else` final é opcional.

**Código:**

Crie um arquivo `if_elseif_else.php` na pasta `modulo_04`:

```php
<?php
    $nota = 75;

    echo "<h2>Classificação de Nota</h2>";

    if ($nota >= 90) {
        echo "<p>Sua nota é " . $nota . ". Conceito: A (Excelente!)</p>";
    } elseif ($nota >= 80) {
        echo "<p>Sua nota é " . $nota . ". Conceito: B (Muito Bom!)</p>";
    } elseif ($nota >= 70) {
        echo "<p>Sua nota é " . $nota . ". Conceito: C (Bom!)</p>";
    } elseif ($nota >= 60) {
        echo "<p>Sua nota é " . $nota . ". Conceito: D (Regular)</p>";
    } else {
        echo "<p>Sua nota é " . $nota . ". Conceito: F (Reprovado)</p>";
    }

    $horario = 14;

    echo "<h2>Saudação por Horário</h2>";

    if ($horario >= 6 && $horario < 12) {
        echo "<p>Bom dia!</p>";
    } elseif ($horario >= 12 && $horario < 18) {
        echo "<p>Boa tarde!</p>";
    } else {
        echo "<p>Boa noite!</p>";
    }
?>
```

**Explicação Linha a Linha:**

-   No exemplo da nota, o PHP verifica as condições em ordem. Como `$nota` é 75, a primeira condição (`$nota >= 90`) é `false`. A segunda (`$nota >= 80`) também é `false`. A terceira (`$nota >= 70`) é `true`, então o bloco correspondente é executado e as demais condições são ignoradas.
-   No exemplo do horário, `$horario` é 14. A primeira condição (`$horario >= 6 && $horario < 12`) é `false`. A segunda (`$horario >= 12 && $horario < 18`) é `true`, então "Boa tarde!" é exibido.

## 4.4. `switch`

A instrução `switch` é uma alternativa ao `if...elseif...else` quando você precisa comparar uma única variável (ou expressão) com múltiplos valores possíveis. Ela é particularmente útil quando você tem muitas condições baseadas no mesmo valor.

### Por que o `switch` existe?

O `switch` existe para tornar o código mais legível e eficiente em situações onde você está testando uma variável contra uma série de valores discretos. Embora você possa conseguir o mesmo resultado com `if...elseif...else`, o `switch` é mais conciso e fácil de entender quando há muitas opções, especialmente quando o valor da variável é uma string ou um número inteiro. Ele também pode ser mais performático em alguns casos, pois o PHP pode otimizar a busca pelo `case` correspondente.

> **Analogia:** Imagine um painel de controle com vários botões, cada um para uma função diferente. Você pressiona um botão (o valor da variável) e o sistema executa a função correspondente. O `switch` é esse painel de controle, direcionando a ação com base na sua escolha.

### 4.4.1. Comparação de Valores Exatos

**Teoria:**

A sintaxe do `switch` envolve a palavra-chave `switch`, seguida pela variável ou expressão a ser avaliada entre parênteses. Dentro do bloco `switch`, você define vários `case`s, cada um com um valor. Se o valor da variável corresponder a um `case`, o código dentro desse `case` será executado.

-   **`case valor:`:** Define um valor a ser comparado. Se houver correspondência, o código abaixo será executado.
-   **`break;`:** **Crucial!** O `break` encerra a execução do `switch` e impede que o código dos `case`s seguintes seja executado (comportamento conhecido como *fall-through*). Se você esquecer o `break`, o PHP continuará executando os `case`s subsequentes até encontrar um `break` ou o final do `switch`.
-   **`default:`:** Opcional. O código dentro do `default` será executado se nenhum dos `case`s anteriores corresponder ao valor da variável.

```php
switch (variável_ou_expressão) {
    case valor1:
        // Código se variável_ou_expressão == valor1
        break;
    case valor2:
        // Código se variável_ou_expressão == valor2
        break;
    default:
        // Código se nenhum dos cases anteriores corresponder
        break;
}
```

**Código:**

Crie um arquivo `switch_case.php` na pasta `modulo_04`:

```php
<?php
    $dia_semana = 3; // 1 = Domingo, 2 = Segunda, ..., 7 = Sábado

    echo "<h2>Dia da Semana</h2>";

    switch ($dia_semana) {
        case 1:
            echo "<p>Hoje é Domingo.</p>";
            break;
        case 2:
            echo "<p>Hoje é Segunda-feira.</p>";
            break;
        case 3:
            echo "<p>Hoje é Terça-feira.</p>";
            break;
        case 4:
            echo "<p>Hoje é Quarta-feira.</p>";
            break;
        case 5:
            echo "<p>Hoje é Quinta-feira.</p>";
            break;
        case 6:
            echo "<p>Hoje é Sexta-feira.</p>";
            break;
        case 7:
            echo "<p>Hoje é Sábado.</p>";
            break;
        default:
            echo "<p>Número de dia inválido.</p>";
            break;
    }

    $status_pedido = "pendente";

    echo "<h2>Status do Pedido</h2>";

    switch ($status_pedido) {
        case "pendente":
            echo "<p>Seu pedido está aguardando processamento.</p>";
            break;
        case "processando":
            echo "<p>Seu pedido está sendo preparado.</p>";
            break;
        case "enviado":
            echo "<p>Seu pedido foi enviado e está a caminho.</p>";
            break;
        case "entregue":
            echo "<p>Seu pedido foi entregue com sucesso!</p>";
            break;
        case "cancelado":
            echo "<p>Seu pedido foi cancelado.</p>";
            break;
        default:
            echo "<p>Status de pedido desconhecido.</p>";
            break;
    }
?>
```

**Explicação Linha a Linha:**

-   No primeiro `switch`, `$dia_semana` é 3. O PHP compara 3 com cada `case`. Quando encontra `case 3:`, executa o `echo` e, em seguida, o `break;` encerra o `switch`.
-   No segundo `switch`, `$status_pedido` é "pendente". O PHP encontra `case "pendente":`, executa o código e o `break;` impede a execução dos outros `case`s.

> **Atenção:** O `switch` em PHP realiza uma comparação frouxa (`==`) por padrão. Isso significa que `0 == "abc"` seria `true` dentro de um `switch`. Se você precisa de uma comparação estrita (valor e tipo, como `===`), considere usar `if/elseif` ou a expressão `match` (PHP 8+).

## 4.5. `match` (PHP 8+)

Introduzida no PHP 8, a expressão `match` é uma alternativa mais moderna e segura ao `switch` para comparações de valores exatos. Ela é uma *expressão*, o que significa que ela retorna um valor, e não uma *instrução* como o `switch`.

### Por que o `match` existe?

O `match` foi criado para resolver algumas das "armadilhas" do `switch`, como o *fall-through* acidental (esquecer o `break;`) e a comparação frouxa. Ele oferece uma sintaxe mais concisa e segura para testar múltiplos valores, tornando o código mais limpo e menos propenso a erros. Além disso, como é uma expressão, o `match` pode ser usado diretamente para atribuir um valor a uma variável, o que não é possível com `switch`.

> **Analogia:** Se o `switch` é um painel de controle com botões que disparam ações, o `match` é uma máquina de venda automática. Você insere um item (o valor da variável) e a máquina te retorna *um* produto específico, sem a chance de "cair" em outros produtos por engano.

### 4.5.1. Expressão de Correspondência

**Teoria:**

A sintaxe do `match` é mais compacta. Ele recebe uma expressão e a compara estritamente (`===`) com os valores de cada braço. O primeiro braço que corresponder é executado, e seu valor é retornado. Não há necessidade de `break;`.

```php
$resultado = match (variável_ou_expressão) {
    valor1 => resultado1,
    valor2, valor3 => resultado2_ou_resultado3, // Múltiplos valores para o mesmo resultado
    default => resultado_padrao,
};
```

**Características importantes do `match`:**

-   **Comparação Estrita (`===`):** Sempre compara valor e tipo, evitando surpresas da comparação frouxa do `switch`.
-   **Não há *fall-through*:** Não é necessário `break;`. Apenas o primeiro braço correspondente é executado.
-   **É uma Expressão:** Retorna um valor, que pode ser atribuído a uma variável ou usado diretamente.
-   **Exaustividade:** Se não houver um `default` e nenhum `case` corresponder, um `UnhandledMatchError` é lançado (no PHP 8.0 e 8.1, a partir do PHP 8.2, um `ValueError` é lançado se o `default` for omitido e nenhum `case` corresponder).

**Código:**

Crie um arquivo `match_expression.php` na pasta `modulo_04`:

```php
<?php
    $status_code = 200;

    echo "<h2>Status HTTP</h2>";

    $mensagem_status = match ($status_code) {
        200 => "OK",
        301, 302 => "Redirecionamento", // Múltiplos valores para o mesmo resultado
        400 => "Requisição Inválida",
        401 => "Não Autorizado",
        403 => "Proibido",
        404 => "Não Encontrado",
        500 => "Erro Interno do Servidor",
        default => "Status Desconhecido",
    };

    echo "<p>Status: " . $status_code . " - " . $mensagem_status . "</p>";

    $tipo_usuario = "admin";

    echo "<h2>Nível de Acesso</h2>";

    $nivel_acesso = match ($tipo_usuario) {
        "admin" => "Acesso Total",
        "editor" => "Editar Conteúdo",
        "leitor" => "Apenas Leitura",
        default => "Acesso Restrito",
    };

    echo "<p>Usuário: " . $tipo_usuario . " - Nível: " . $nivel_acesso . "</p>";

    // Exemplo de UnhandledMatchError (descomente para testar)
    /*
    $valor_nao_mapeado = 999;
    $erro_match = match ($valor_nao_mapeado) {
        1 => "Um",
        2 => "Dois",
    };
    echo $erro_match;
    */
?>
```

**Explicação Linha a Linha:**

-   `$mensagem_status = match ($status_code) { ... };`: A expressão `match` é usada para atribuir um valor à variável `$mensagem_status` com base no `$status_code`.
-   `301, 302 => "Redirecionamento"`: Demonstra como múltiplos valores podem levar ao mesmo resultado, separados por vírgula.
-   `default => "Status Desconhecido"`: O braço `default` captura qualquer valor que não corresponda aos `case`s anteriores.
-   O exemplo comentado mostra o `UnhandledMatchError` que ocorreria se um valor não mapeado fosse passado sem um `default`.

### 4.5.2. Diferenças e Vantagens sobre `switch`

| Característica        | `switch`                                     | `match` (PHP 8+)                               |
| :-------------------- | :------------------------------------------- | :--------------------------------------------- |
| Tipo                  | Instrução                                    | Expressão (retorna um valor)                   |
| Comparação            | Frouxa (`==`) por padrão                     | Estrita (`===`) por padrão                     |
| *Fall-through*        | Ocorre se `break;` for omitido               | Não ocorre (comportamento padrão)              |
| Múltiplos valores     | Requer `case valor1: case valor2: ... break;` | `valor1, valor2 => resultado,`                 |
| `default`             | Opcional, mas recomendado                    | Opcional, mas se omitido e não houver match, lança `UnhandledMatchError` |
| Uso em atribuição     | Não pode ser usado diretamente              | Pode ser usado diretamente para atribuir valor |

> **Dica:** Para novas implementações no PHP 8+, prefira `match` quando você precisa comparar uma única expressão com múltiplos valores e deseja uma comparação estrita e sem *fall-through*. Use `if/elseif` para condições mais complexas ou baseadas em intervalos.

## 4.6. Operador Ternário

O operador ternário é uma forma concisa de escrever uma estrutura `if...else` simples, onde você precisa atribuir um valor a uma variável com base em uma condição.

### Por que o operador ternário existe?

O operador ternário existe para simplificar e encurtar o código em situações onde uma decisão simples de `if...else` resulta na atribuição de um valor. Ele torna o código mais compacto e, quando usado apropriadamente, mais legível para condições diretas. É uma ferramenta para expressar lógica condicional de forma mais elegante em uma única linha.

> **Analogia:** Imagine que você está escolhendo entre duas opções de lanche. "**Se** estou com muita fome, **então** peço um hambúrguer; **senão**, peço uma salada." O operador ternário é essa escolha rápida e direta.

**Teoria:**

A sintaxe é:

```php
(condição) ? valor_se_verdadeiro : valor_se_falso;
```

Se a `condição` for `true`, a expressão retorna `valor_se_verdadeiro`. Caso contrário, retorna `valor_se_falso`.

**Código:**

Crie um arquivo `operador_ternario.php` na pasta `modulo_04`:

```php
<?php
    $idade = 20;
    $status_idade = ($idade >= 18) ? "Maior de idade" : "Menor de idade";
    echo "<p>Status: " . $status_idade . "</p>";

    $tem_permissao = false;
    $mensagem_permissao = $tem_permissao ? "Acesso concedido" : "Acesso negado";
    echo "<p>Permissão: " . $mensagem_permissao . "</p>";

    // Operador Null Coalescing (??) - PHP 7+
    // Uma forma ainda mais curta para verificar se uma variável existe e não é NULL
    $nome_usuario = $_GET["usuario"] ?? "Convidado";
    echo "<p>Bem-vindo, " . htmlspecialchars($nome_usuario) . "!</p>";

    // Operador Null Coalescing de Atribuição (??=) - PHP 7.4+
    // Atribui um valor se a variável for NULL
    $configuracao["tema"] ??= "dark"; // Se $configuracao["tema"] for NULL, atribui "dark"
    echo "<p>Tema: " . $configuracao["tema"] . "</p>";
?>
```

**Explicação Linha a Linha:**

-   `$status_idade = ($idade >= 18) ? "Maior de idade" : "Menor de idade";`: Se `$idade` for maior ou igual a 18, `$status_idade` recebe "Maior de idade"; caso contrário, recebe "Menor de idade".
-   `$nome_usuario = $_GET["usuario"] ?? "Convidado";`: Este é o operador *null coalescing*. Se `$_GET["usuario"]` existir e não for `NULL`, `$nome_usuario` recebe seu valor. Caso contrário, recebe "Convidado". É equivalente a `isset($_GET["usuario"]) ? $_GET["usuario"] : "Convidado";`.
-   `$configuracao["tema"] ??= "dark";`: Este é o operador *null coalescing de atribuição*. Se `$configuracao["tema"]` for `NULL`, ele atribui "dark" a `$configuracao["tema"]`. Se já tiver um valor (não `NULL`), ele não faz nada.

> **Dica:** Use o operador ternário para condições simples e diretas. Para lógicas mais complexas, o `if...else` tradicional é mais legível.

## 4.7. Exercícios

### Exercícios Guiados

1.  **Verificador de Par ou Ímpar:**
    - Crie um arquivo `par_impar.php`.
    - Declare uma variável `$numero` com um valor inteiro.
    - Use uma estrutura `if...else` para verificar se o número é par ou ímpar e exiba a mensagem correspondente.
    - **Dica:** Use o operador de módulo (`%`). Se `$numero % 2 == 0`, é par.
    - **Gabarito Comentado:** (Disponível no Apêndice)

2.  **Sistema de Semáforo:**
    - Crie um arquivo `semaforo.php`.
    - Declare uma variável `$cor_semaforo` com um valor de string (ex: "verde", "amarelo", "vermelho").
    - Use uma estrutura `if...elseif...else` para exibir uma ação com base na cor do semáforo (ex: "Avance", "Atenção", "Pare").
    - **Gabarito Comentado:** (Disponível no Apêndice)

### Exercícios Propostos

1.  **Calculadora de Desconto:**
    - Crie um arquivo `desconto.php`.
    - Declare uma variável `$valor_compra` com um valor numérico.
    - Implemente a seguinte lógica de desconto usando `if...elseif...else`:
        - Compras acima de R$ 500: 15% de desconto.
        - Compras entre R$ 200 e R$ 500 (inclusive): 10% de desconto.
        - Compras abaixo de R$ 200: Sem desconto.
    - Exiba o valor original, o percentual de desconto e o valor final da compra.

2.  **Classificador de Estações do Ano:**
    - Crie um arquivo `estacoes.php`.
    - Declare uma variável `$mes` com um número de 1 a 12.
    - Use uma estrutura `switch` (ou `match` se preferir) para determinar a estação do ano com base no mês (simplificado para hemisfério sul):
        - Dezembro, Janeiro, Fevereiro: Verão
        - Março, Abril, Maio: Outono
        - Junho, Julho, Agosto: Inverno
        - Setembro, Outubro, Novembro: Primavera
    - Exiba o mês e a estação correspondente.

### Desafio

1.  **Sistema de Nível de Acesso:**
    - Crie um arquivo `acesso.php`.
    - Declare uma variável `$nivel_usuario` com um valor inteiro (ex: 1 para Administrador, 2 para Editor, 3 para Leitor, 4 para Convidado).
    - Declare uma variável `$status_assinatura` com um booleano (`true` para ativo, `false` para inativo).
    - Use uma combinação de `if/elseif/else` e operadores lógicos para determinar e exibir o tipo de acesso do usuário, considerando:
        - Administrador sempre tem "Acesso Total".
        - Editor tem "Acesso de Edição" se a assinatura estiver ativa.
        - Leitor tem "Acesso de Leitura" se a assinatura estiver ativa.
        - Convidado tem "Acesso Básico".
        - Qualquer outro nível ou assinatura inativa (para Editor/Leitor) resulta em "Acesso Restrito".
    - Use o operador ternário para uma mensagem simples de "Assinatura Ativa" ou "Assinatura Inativa".

## 4.8. Projeto Prático do Módulo: Sistema de Notas com Condicionais

**Objetivo:** Desenvolver um sistema simples para calcular a média de um aluno e determinar sua situação (aprovado, recuperação, reprovado) com base em condicionais.

**Requisitos:**

1.  Crie um formulário HTML com campos para o nome do aluno e três notas (N1, N2, N3).
2.  O formulário deve ser submetido via método `POST` para a própria página.
3.  No PHP, valide os campos:
    -   Nome do aluno: Obrigatório, mínimo 2 caracteres.
    -   Notas: Obrigatórias, numéricas, entre 0 e 10.
4.  Sanitize os dados de entrada.
5.  Se todos os dados forem válidos:
    -   Calcule a média aritmética das três notas.
    -   Use estruturas condicionais para determinar a situação do aluno:
        -   Média >= 7: Aprovado
        -   Média >= 5 e < 7: Recuperação
        -   Média < 5: Reprovado
    -   Exiba o nome do aluno, as notas, a média e a situação de forma clara.
6.  Em caso de erros de validação, exiba as mensagens de erro e pré-preencha os campos do formulário.
7.  Utilize CSS para estilizar a página e as mensagens de feedback.

**Passos Sugeridos:**

1.  Crie uma nova pasta `projeto_modulo_04` dentro de `apostila_php`.
2.  Crie o arquivo `notas.php` dentro dessa pasta.
3.  Estruture o HTML do formulário e adicione o CSS necessário.
4.  No bloco PHP, inicialize as variáveis para nome, notas, média, situação e o array de erros.
5.  Implemente a lógica de processamento do formulário (verificando `$_SERVER["REQUEST_METHOD"] == "POST"`).
6.  Realize a sanitização inicial com `trim()` e `htmlspecialchars()`.
7.  Implemente as regras de validação para nome e notas.
8.  Se não houver erros, calcule a média e use `if...elseif...else` para definir a situação.
9.  Exiba os resultados ou as mensagens de erro.
10. Pré-preencha os campos do formulário com os dados enviados.

## 4.9. Resumo do Módulo

Neste módulo, você aprendeu a controlar o fluxo de execução dos seus programas PHP utilizando as poderosas estruturas condicionais. Começamos com a instrução `if`, a base para qualquer tomada de decisão, que permite executar um bloco de código somente se uma condição for verdadeira. Em seguida, introduzimos o `else`, que oferece um caminho alternativo quando a condição do `if` é falsa, garantindo que o programa sempre execute alguma lógica.

Exploramos o `elseif` (ou `else if`), que nos permite testar múltiplas condições em sequência, de forma organizada e eficiente, evitando o aninhamento excessivo de `if`s. Vimos também a instrução `switch`, uma alternativa elegante para comparar uma única variável com vários valores exatos, e a importância do `break;` para evitar o *fall-through*.

Com a chegada do PHP 8, conhecemos a expressão `match`, uma evolução do `switch` que oferece comparação estrita (`===`), não possui *fall-through* e retorna um valor, tornando o código mais seguro e conciso para cenários de múltiplas correspondências. Por fim, aprendemos sobre o operador ternário, uma forma compacta de atribuir valores condicionalmente, e seus irmãos mais novos, o operador *null coalescing* (`??`) e o operador *null coalescing de atribuição* (`??=`).

Com essas ferramentas, você agora pode criar programas PHP que reagem de forma inteligente a diferentes entradas e situações, tornando suas aplicações muito mais dinâmicas e interativas. A prática com os exercícios e o projeto final consolidou esses conhecimentos essenciais para o desenvolvimento de qualquer lógica de programação.

## 4.10. Checklist de Aprendizagem

Ao final deste módulo, você deve ser capaz de:

-   [ ] Utilizar a instrução `if` para executar código condicionalmente.
-   [ ] Entender a importância dos blocos de código (`{}`) em estruturas condicionais.
-   [ ] Utilizar a instrução `else` para definir um caminho alternativo de execução.
-   [ ] Empregar a instrução `elseif` (ou `else if`) para testar múltiplas condições em sequência.
-   [ ] Utilizar a instrução `switch` para comparar uma variável com múltiplos valores exatos.
-   [ ] Compreender o papel do `break;` e do `default:` no `switch`.
-   [ ] Utilizar a expressão `match` (PHP 8+) para comparações estritas e sem *fall-through*.
-   [ ] Diferenciar `switch` de `match` e saber quando usar cada um.
-   [ ] Empregar o operador ternário para atribuições condicionais concisas.
-   [ ] Utilizar o operador *null coalescing* (`??`) para valores padrão.
-   [ ] Utilizar o operador *null coalescing de atribuição* (`??=`) para atribuir valores se a variável for `NULL`.
-   [ ] Construir lógicas de decisão complexas combinando diferentes estruturas condicionais e operadores lógicos.

---

### Referências

[1] PHP.net. *Control Structures*. Disponível em: [https://www.php.net/manual/en/language.control-structures.php](https://www.php.net/manual/en/language.control-structures.php). Acesso em: 02 jul. 2026.
[2] PHP.net. *match expression*. Disponível em: [https://www.php.net/manual/en/control-structures.match.php](https://www.php.net/manual/en/control-structures.match.php). Acesso em: 02 jul. 2026.
[3] PHP.net. *Comparison Operators*. Disponível em: [https://www.php.net/manual/en/language.operators.comparison.php](https://www.php.net/manual/en/language.operators.comparison.php). Acesso em: 02 jul. 2026.
# Módulo 05: Estruturas de Repetição

Imagine que você precisa exibir a mesma mensagem 100 vezes, ou processar uma lista de 1000 itens. Fazer isso manualmente, escrevendo o código repetidamente, seria tedioso, propenso a erros e ineficiente. É aqui que as **estruturas de repetição** (ou laços/loops) entram em cena. Elas permitem que um bloco de código seja executado várias vezes, de forma controlada, economizando tempo e tornando seu código mais conciso e poderoso. Neste módulo, você aprenderá a usar as principais estruturas de repetição do PHP para automatizar tarefas repetitivas.

## 5.1. `while`

A estrutura `while` é a forma mais simples de loop. Ela executa um bloco de código **enquanto** uma condição específica for verdadeira.

### Por que o `while` existe?

O `while` existe para automatizar a execução de um bloco de código repetidamente, sem saber de antemão quantas vezes essa repetição será necessária. Ele é ideal para situações onde a continuação do loop depende de uma condição que pode mudar a qualquer momento durante a execução. Por exemplo, "continue lendo dados do arquivo enquanto houver dados" ou "continue pedindo a senha enquanto ela estiver incorreta".

> **Analogia:** Pense em um atleta correndo em uma esteira. Ele continua correndo **enquanto** o cronômetro não atinge o tempo limite. A condição (tempo limite não atingido) é verificada a cada instante, e a ação (correr) continua até que a condição se torne falsa.

### 5.1.1. Sintaxe Básica

**Teoria:**

A sintaxe do `while` envolve a palavra-chave `while`, seguida por uma condição entre parênteses. O bloco de código dentro das chaves `{}` será executado repetidamente **enquanto** a condição for avaliada como `true`. É crucial que a condição eventualmente se torne `false` dentro do loop, caso contrário, você terá um **loop infinito**.

```php
while (condição) {
    // Código a ser executado repetidamente
    // É essencial que algo dentro do loop altere a condição para false
}
```

**Código:**

Crie um arquivo `while_loop.php` na pasta `modulo_05`:

```php
<?php
    $contador = 1;

    echo "<h2>Contagem Progressiva com while</h2>";

    while ($contador <= 5) {
        echo "<p>Contador: " . $contador . "</p>";
        $contador++; // Incrementa o contador para que a condição eventualmente se torne falsa
    }

    echo "<h2>Contagem Regressiva com while</h2>";

    $segundos = 10;
    while ($segundos > 0) {
        echo "<p>Faltam " . $segundos . " segundos para o lançamento!</p>";
        $segundos--; // Decrementa os segundos
    }
    echo "<p>Lançamento!</p>";
?>
```

**Explicação Linha a Linha:**

-   `$contador = 1;`: Inicializa a variável `$contador` com 1.
-   `while ($contador <= 5) { ... }`: O loop continuará enquanto `$contador` for menor ou igual a 5.
-   `echo "<p>Contador: " . $contador . "</p>";`: Exibe o valor atual do contador.
-   `$contador++;`: **Muito importante!** Incrementa o valor de `$contador` em 1 a cada iteração. Se esta linha fosse omitida, `$contador` nunca mudaria, e a condição `$contador <= 5` seria sempre `true`, resultando em um loop infinito.
-   O segundo exemplo demonstra uma contagem regressiva, onde `$segundos` é decrementado até chegar a 0.

> **Atenção:** Sempre garanta que a condição de um loop `while` eventualmente se tornará falsa. Um loop infinito consumirá todos os recursos do seu servidor e travará a execução do script.

## 5.2. `do-while`

A estrutura `do-while` é semelhante ao `while`, mas com uma diferença crucial: ela garante que o bloco de código seja executado **pelo menos uma vez**, antes que a condição seja verificada.

### Por que o `do-while` existe?

O `do-while` é útil em cenários onde você precisa que uma ação seja executada no mínimo uma vez, independentemente da condição inicial. Por exemplo, em um menu interativo onde você sempre exibe as opções antes de verificar a escolha do usuário, ou em um processo de validação onde você tenta uma operação e só depois verifica se ela foi bem-sucedida para decidir se tenta novamente.

> **Analogia:** Imagine que você está tentando abrir uma porta com uma chave. Você **tenta** girar a chave (executa o bloco de código) e **depois** verifica se a porta abriu (a condição). Se não abriu, você tenta novamente.

**Teoria:**

A sintaxe do `do-while` é:

```php
do {
    // Código a ser executado pelo menos uma vez
    // E repetidamente enquanto a condição for verdadeira
} while (condição);
```

Note que a condição é verificada *após* a execução do bloco `do`.

**Código:**

Crie um arquivo `do_while_loop.php` na pasta `modulo_05`:

```php
<?php
    $tentativas = 0;
    $senha_correta = "12345";
    $senha_digitada = ""; // Simula uma senha ainda não digitada

    echo "<h2>Simulação de Login com do-while</h2>";

    do {
        $tentativas++;
        // Em um cenário real, a senha seria lida de um formulário
        // Para este exemplo, vamos simular uma tentativa incorreta e depois uma correta
        if ($tentativas == 1) {
            $senha_digitada = "senhaerrada";
            echo "<p>Tentativa #" . $tentativas . ": Senha digitada: \"" . $senha_digitada . "\". Incorreta.</p>";
        } elseif ($tentativas == 2) {
            $senha_digitada = $senha_correta;
            echo "<p>Tentativa #" . $tentativas . ": Senha digitada: \"" . $senha_digitada . "\". Correta!</p>";
        }

    } while ($senha_digitada !== $senha_correta && $tentativas < 3);

    if ($senha_digitada === $senha_correta) {
        echo "<p>Login bem-sucedido após " . $tentativas . " tentativas.</p>";
    } else {
        echo "<p>Número máximo de tentativas excedido.</p>";
    }

    echo "<h2>Exemplo simples de do-while</h2>";
    $i = 6;
    do {
        echo "<p>O valor de i é: " . $i . "</p>";
        $i++;
    } while ($i <= 5);
    echo "<p>Loop do-while finalizado. O valor final de i é: " . $i . "</p>";
?>
```

**Explicação Linha a Linha:**

-   No exemplo de login, o bloco `do` é executado pela primeira vez, incrementando `$tentativas` e simulando a digitação de uma senha. A condição `($senha_digitada !== $senha_correta && $tentativas < 3)` é então verificada. Se for `true`, o loop continua.
-   No segundo exemplo, `$i` é inicializado com 6. O bloco `do` é executado uma vez, exibindo "O valor de i é: 6". Em seguida, `$i` é incrementado para 7. A condição `$i <= 5` (7 <= 5) é `false`, então o loop termina. Isso demonstra que o `do-while` executa pelo menos uma vez, mesmo que a condição inicial seja falsa.

## 5.3. `for`

A estrutura `for` é ideal para loops onde você sabe de antemão quantas vezes o bloco de código precisa ser executado. Ela é frequentemente usada para iterar sobre sequências numéricas ou para repetir uma ação um número fixo de vezes.

### Por que o `for` existe?

O `for` existe para fornecer uma maneira compacta e organizada de controlar loops baseados em um contador. Ele agrupa a inicialização do contador, a condição de continuação e a atualização do contador em uma única linha, tornando o código mais legível e menos propenso a erros de loop infinito quando o número de iterações é conhecido ou facilmente determinável. É a escolha natural para tarefas como percorrer uma lista de itens de 0 a N, ou realizar uma operação um número específico de vezes.

> **Analogia:** Pense em um chef que precisa cortar 10 fatias de pão. Ele sabe exatamente quantas fatias precisa cortar. Ele **começa** a cortar (inicialização), **continua** enquanto não atingir 10 fatias (condição) e, a cada corte, **conta** uma fatia a mais (incremento).

### 5.3.1. Repetição com Contador

**Teoria:**

A sintaxe do `for` possui três partes, separadas por ponto e vírgula, dentro dos parênteses:

1.  **Inicialização:** Executada apenas uma vez no início do loop. Geralmente, é onde você inicializa a variável de controle (contador).
2.  **Condição:** Avaliada antes de cada iteração. Se for `true`, o loop continua; se for `false`, o loop termina.
3.  **Incremento/Decremento:** Executado no final de cada iteração. Geralmente, é onde você atualiza a variável de controle.

```php
for (inicialização; condição; incremento/decremento) {
    // Código a ser executado repetidamente
}
```

**Código:**

Crie um arquivo `for_loop.php` na pasta `modulo_05`:

```php
<?php
    echo "<h2>Contagem de 1 a 5 com for</h2>";

    for ($i = 1; $i <= 5; $i++) {
        echo "<p>Número: " . $i . "</p>";
    }

    echo "<h2>Tabuada do 7 com for</h2>";

    $numero_tabuada = 7;
    for ($j = 1; $j <= 10; $j++) {
        echo "<p>" . $numero_tabuada . " x " . $j . " = " . ($numero_tabuada * $j) . "</p>";
    }

    echo "<h2>Contagem Regressiva com for</h2>";

    for ($k = 5; $k >= 1; $k--) {
        echo "<p>Contagem: " . $k . "</p>";
    }
?>
```

**Explicação Linha a Linha:**

-   `for ($i = 1; $i <= 5; $i++) { ... }`:
    -   `$i = 1`: Inicializa `$i` com 1.
    -   `$i <= 5`: A condição é verificada. Se `true`, o loop continua.
    -   `$i++`: Incrementa `$i` após cada iteração.
-   O loop da tabuada demonstra como o `for` é útil para cálculos repetitivos.
-   O exemplo de contagem regressiva mostra que o incremento/decremento pode ser ajustado conforme a necessidade.

## 5.4. `foreach`

A estrutura `foreach` é um tipo especial de loop, projetado especificamente para iterar sobre elementos de **arrays** e **objetos**. É a maneira mais conveniente e legível de percorrer coleções de dados.

### Por que o `foreach` existe?

O `foreach` existe para simplificar a iteração sobre coleções de dados, como arrays. Enquanto o `for` tradicional pode ser usado para arrays indexados (usando um contador para acessar os índices), o `foreach` abstrai essa complexidade, permitindo que você trabalhe diretamente com os valores (e opcionalmente as chaves) de cada elemento. Isso torna o código mais limpo, menos propenso a erros de índice e mais fácil de entender, especialmente com arrays associativos ou objetos.

> **Analogia:** Imagine que você tem uma cesta de frutas e quer pegar cada fruta uma por uma. O `foreach` é como estender a mão e pegar **cada fruta na cesta**, sem precisar contar quantas frutas há ou qual a posição de cada uma.

### 5.4.1. Iteração sobre Arrays

**Teoria:**

O `foreach` pode ser usado de duas formas principais:

1.  **Acessando apenas os valores:**
    ```php
    foreach (array_ou_objeto as $valor) {
        // Código a ser executado para cada $valor
    }
    ```
2.  **Acessando chaves e valores:**
    ```php
    foreach (array_ou_objeto as $chave => $valor) {
        // Código a ser executado para cada $chave e $valor
    }
    ```

**Código:**

Crie um arquivo `foreach_loop.php` na pasta `modulo_05`:

```php
<?php
    $frutas = ["Maçã", "Banana", "Laranja", "Uva"];

    echo "<h2>Lista de Frutas (apenas valores)</h2>";

    foreach ($frutas as $fruta) {
        echo "<p>" . $fruta . "</p>";
    }

    $aluno = [
        "nome" => "Carlos",
        "idade" => 22,
        "curso" => "Informática",
        "cidade" => "São Paulo"
    ];

    echo "<h2>Dados do Aluno (chaves e valores)</h2>";

    foreach ($aluno as $chave => $valor) {
        echo "<p>" . ucfirst($chave) . ": " . $valor . "</p>"; // ucfirst() para capitalizar a primeira letra da chave
    }

    echo "<h2>Array Multidimensional com foreach</h2>";

    $alunos_turma = [
        ["nome" => "Ana", "nota" => 8.5],
        ["nome" => "Bruno", "nota" => 7.0],
        ["nome" => "Carla", "nota" => 9.2]
    ];

    foreach ($alunos_turma as $aluno_individual) {
        echo "<p>Nome: " . $aluno_individual["nome"] . ", Nota: " . $aluno_individual["nota"] . "</p>";
    }
?>
```

**Explicação Linha a Linha:**

-   No primeiro `foreach`, a variável `$fruta` recebe o valor de cada elemento do array `$frutas` em cada iteração.
-   No segundo `foreach`, `$chave` recebe a chave (ex: "nome", "idade") e `$valor` recebe o valor correspondente (ex: "Carlos", 22) de cada elemento do array associativo `$aluno`.
-   O terceiro exemplo mostra como iterar sobre um array multidimensional, onde cada elemento é, por sua vez, outro array.

## 5.5. `break`

A instrução `break` é usada para **encerrar imediatamente** a execução de um loop (`for`, `while`, `do-while`, `foreach`) ou de uma estrutura `switch`. Quando o `break` é encontrado, o controle do programa salta para a primeira instrução após o loop ou `switch`.

### Por que o `break` existe?

O `break` existe para permitir que você saia de um loop ou `switch` prematuramente, com base em uma condição específica que ocorre *dentro* do loop. Isso é útil quando você encontrou o que estava procurando, ou quando uma condição de erro exige que o processamento seja interrompido. Ele evita que o loop continue executando iterações desnecessárias, otimizando o desempenho e a lógica do programa.

> **Analogia:** Imagine que você está procurando um livro específico em uma estante. Você vai pegando livro por livro. **Quando** você encontra o livro que procura, você **para** de procurar e sai da estante. O `break` é esse "parar e sair".

**Teoria:**

O `break` pode aceitar um argumento numérico opcional para especificar quantos níveis de estruturas aninhadas ele deve "quebrar". Por padrão, `break` (ou `break 1`) quebra apenas o loop ou `switch` mais interno.

**Código:**

Crie um arquivo `break_statement.php` na pasta `modulo_05`:

```php
<?php
    echo "<h2>Exemplo de break em for</h2>";

    for ($i = 1; $i <= 10; $i++) {
        if ($i == 5) {
            echo "<p>Encontrei o número 5! Saindo do loop.</p>";
            break; // Sai do loop for
        }
        echo "<p>Contador: " . $i . "</p>";
    }

    echo "<p>Fim do primeiro loop.</p>";

    echo "<h2>Exemplo de break em while</h2>";

    $j = 0;
    while (true) { // Loop infinito intencional, que será quebrado
        $j++;
        if ($j > 3) {
            echo "<p>J ultrapassou 3! Saindo do loop.</p>";
            break; // Sai do loop while
        }
        echo "<p>J: " . $j . "</p>";
    }

    echo "<p>Fim do segundo loop.</p>";

    echo "<h2>Exemplo de break em loops aninhados</h2>";

    for ($linha = 1; $linha <= 3; $linha++) {
        for ($coluna = 1; $coluna <= 3; $coluna++) {
            if ($linha == 2 && $coluna == 2) {
                echo "<p>Quebrando o loop interno na linha " . $linha . ", coluna " . $coluna . ".</p>";
                break; // Quebra apenas o loop 'for ($coluna...)'
            }
            echo "<p>Linha: " . $linha . ", Coluna: " . $coluna . "</p>";
        }
    }

    echo "<p>Fim dos loops aninhados.</p>";

    echo "<h2>Exemplo de break com argumento (quebrando múltiplos loops)</h2>";

    for ($i = 1; $i <= 3; $i++) {
        for ($j = 1; $j <= 3; $j++) {
            if ($i == 2 && $j == 2) {
                echo "<p>Quebrando 2 níveis de loops na linha " . $i . ", coluna " . $j . ".</p>";
                break 2; // Quebra o loop interno E o loop externo
            }
            echo "<p>i: " . $i . ", j: " . $j . "</p>";
        }
    }

    echo "<p>Fim dos loops aninhados com break 2.</p>";
?>
```

**Explicação Linha a Linha:**

-   No primeiro `for`, quando `$i` atinge 5, a condição `if ($i == 5)` é `true`, a mensagem é exibida e `break;` encerra o loop, impedindo que `$i` chegue a 10.
-   No `while (true)`, o loop seria infinito se não fosse pelo `if ($j > 3)` e o `break;` que o encerra.
-   No exemplo de loops aninhados, o `break;` sem argumento quebra apenas o loop `for ($coluna...)`, permitindo que o loop `for ($linha...)` continue para a próxima linha.
-   No exemplo com `break 2;`, quando a condição é satisfeita, ambos os loops aninhados são encerrados.

## 5.6. `continue`

A instrução `continue` é usada para **pular a iteração atual** de um loop (`for`, `while`, `do-while`, `foreach`) e prosseguir para a próxima iteração. O código restante dentro do bloco do loop para a iteração atual é ignorado.

### Por que o `continue` existe?

O `continue` existe para permitir que você pule certas iterações de um loop com base em uma condição, sem interromper completamente o loop. Isso é útil quando você encontra uma situação dentro do loop que não requer o processamento completo daquela iteração, mas você ainda quer que o loop continue para os próximos elementos. Por exemplo, "processe todos os itens, exceto os que estão marcados como inativos".

> **Analogia:** Imagine que você está revisando uma lista de tarefas. Você vai tarefa por tarefa. **Se** uma tarefa já estiver concluída, você **pula** para a próxima tarefa sem fazer nada com a atual. O `continue` é esse "pular para a próxima".

**Teoria:**

Assim como o `break`, o `continue` também pode aceitar um argumento numérico opcional para especificar quantos níveis de loops aninhados ele deve pular. Por padrão, `continue` (ou `continue 1`) pula apenas a iteração do loop mais interno.

**Código:**

Crie um arquivo `continue_statement.php` na pasta `modulo_05`:

```php
<?php
    echo "<h2>Exemplo de continue em for (pulando números pares)</h2>";

    for ($i = 1; $i <= 10; $i++) {
        if ($i % 2 == 0) { // Se o número for par
            continue; // Pula para a próxima iteração
        }
        echo "<p>Número ímpar: " . $i . "</p>";
    }

    echo "<p>Fim do primeiro loop.</p>";

    echo "<h2>Exemplo de continue em foreach (pulando itens específicos)</h2>";

    $produtos = ["Maçã", "Banana", "Laranja", "Pera", "Uva"];
    $item_a_pular = "Laranja";

    foreach ($produtos as $produto) {
        if ($produto == $item_a_pular) {
            echo "<p>Pulando: " . $produto . "</p>";
            continue; // Pula esta iteração
        }
        echo "<p>Processando produto: " . $produto . "</p>";
    }

    echo "<p>Fim do segundo loop.</p>";

    echo "<h2>Exemplo de continue em loops aninhados</h2>";

    for ($i = 1; $i <= 3; $i++) {
        for ($j = 1; $j <= 3; $j++) {
            if ($j == 2) {
                echo "<p>Pulando coluna 2 na linha " . $i . ".</p>";
                continue; // Pula apenas a iteração do loop interno
            }
            echo "<p>i: " . $i . ", j: " . $j . "</p>";
        }
    }

    echo "<p>Fim dos loops aninhados.</p>";
?>
```

**Explicação Linha a Linha:**

-   No primeiro `for`, quando `$i` é um número par (`$i % 2 == 0`), o `continue;` é executado, e o `echo` dentro do loop é ignorado para aquela iteração. O loop prossegue para o próximo valor de `$i`.
-   No `foreach`, quando `$produto` é "Laranja", o `continue;` é executado, e a mensagem "Processando produto: Laranja" não é exibida.
-   No exemplo de loops aninhados, o `continue;` sem argumento pula apenas a iteração do loop `for ($j...)`, mas o loop `for ($i...)` continua normalmente.

## 5.7. Exercícios

### Exercícios Guiados

1.  **Contagem Regressiva com `while`:**
    - Crie um arquivo `contagem_regressiva.php`.
    - Use um loop `while` para exibir uma contagem regressiva de 10 até 1.
    - Após a contagem, exiba a mensagem "Fogo!".
    - **Gabarito Comentado:** (Disponível no Apêndice)

2.  **Soma de Números Pares com `for`:**
    - Crie um arquivo `soma_pares.php`.
    - Use um loop `for` para iterar de 1 a 20.
    - Dentro do loop, use uma condição `if` e `continue` para pular os números ímpares.
    - Some apenas os números pares e exiba o resultado final da soma.
    - **Gabarito Comentado:** (Disponível no Apêndice)

### Exercícios Propostos

1.  **Gerador de Tabuada Dinâmico:**
    - Crie um arquivo `tabuada_dinamica.php`.
    - Use um formulário HTML (método POST) para que o usuário digite um número.
    - No PHP, valide se o número foi fornecido e é um inteiro.
    - Se válido, use um loop `for` para gerar e exibir a tabuada desse número de 1 a 10.
    - Se inválido, exiba uma mensagem de erro.

2.  **Lista de Compras com `foreach`:**
    - Crie um arquivo `lista_compras.php`.
    - Crie um array associativo chamado `$lista_compras` onde as chaves são os nomes dos produtos e os valores são as quantidades (ex: `["Arroz" => 2, "Feijão" => 1, "Leite" => 3]`).
    - Use um loop `foreach` para exibir cada item da lista no formato: "Produto: [Nome do Produto] - Quantidade: [Quantidade]".

### Desafio

1.  **Jogo de Adivinhação de Número:**
    - Crie um arquivo `adivinha_numero.php`.
    - O PHP deve gerar um número aleatório entre 1 e 10 (pesquise sobre `rand()`).
    - Use um loop `do-while` para permitir que o usuário tente adivinhar o número.
    - Crie um formulário (método POST) para o usuário digitar sua tentativa.
    - A cada tentativa:
        - Se o número for muito alto, exiba "Muito alto! Tente novamente."
        - Se o número for muito baixo, exiba "Muito baixo! Tente novamente."
        - Se o número for correto, exiba "Parabéns! Você acertou em [X] tentativas!" e encerre o loop.
    - Limite o número de tentativas a 5. Se o usuário não acertar em 5 tentativas, revele o número e exiba "Você perdeu! O número era [Número]."

## 5.8. Projeto Prático do Módulo: Gerador de Tabuada Dinâmico

**Objetivo:** Criar uma página web que permita ao usuário gerar a tabuada de um número escolhido, exibindo-a de forma organizada.

**Requisitos:**

1.  A página deve ter um título e uma breve descrição.
2.  Crie um formulário HTML com um campo de entrada (`<input type="number">`) para o usuário digitar um número.
3.  O formulário deve ser submetido via método `POST` para a própria página (`tabuada.php`).
4.  No PHP, valide o número recebido:
    -   Deve ser obrigatório.
    -   Deve ser um número inteiro.
    -   Deve estar entre 1 e 100 (para evitar tabuadas muito grandes).
5.  Sanitize o dado de entrada.
6.  Se o número for válido, use um loop `for` para gerar e exibir a tabuada desse número de 1 a 10.
    -   Exemplo de saída: `5 x 1 = 5`, `5 x 2 = 10`, etc.
7.  Se houver erros de validação, exiba mensagens claras ao lado do campo e pré-preencha o campo com o valor digitado.
8.  Utilize CSS para estilizar a página e a tabuada gerada.

**Passos Sugeridos:**

1.  Crie uma nova pasta `projeto_modulo_05` dentro de `apostila_php`.
2.  Crie o arquivo `tabuada.php` dentro dessa pasta.
3.  Estruture o HTML do formulário e adicione o CSS necessário.
4.  No bloco PHP, inicialize as variáveis para o número, o array de erros e a flag de sucesso.
5.  Implemente a lógica de processamento do formulário (verificando `$_SERVER["REQUEST_METHOD"] == "POST"`).
6.  Realize a sanitização e validação do número.
7.  Se válido, use o loop `for` para gerar a tabuada.
8.  Exiba a tabuada ou as mensagens de erro.
9.  Pré-preencha o campo do formulário com o número digitado.

## 5.9. Resumo do Módulo

Neste módulo, você dominou as poderosas estruturas de repetição do PHP, ferramentas essenciais para automatizar tarefas e processar coleções de dados de forma eficiente. Começamos com o loop `while`, ideal para situações onde o número de iterações não é conhecido previamente, executando um bloco de código enquanto uma condição permanece verdadeira. Aprendemos a importância de garantir que a condição eventualmente se torne falsa para evitar loops infinitos.

Em seguida, exploramos o `do-while`, que garante a execução do bloco de código pelo menos uma vez antes de verificar a condição, útil para cenários como menus interativos ou validações iniciais. Aprofundamos no loop `for`, a escolha perfeita quando o número de iterações é conhecido, agrupando inicialização, condição e incremento em uma sintaxe concisa.

Introduzimos o `foreach`, o loop mais elegante e eficiente para iterar sobre arrays e objetos, permitindo acesso direto aos valores (e opcionalmente às chaves) de cada elemento. Por fim, aprendemos a controlar o fluxo dentro dos loops com as instruções `break`, para sair de um loop prematuramente, e `continue`, para pular a iteração atual e prosseguir para a próxima. Com essas ferramentas, você está apto(a) a criar programas PHP que realizam operações repetitivas de forma controlada e inteligente, tornando suas aplicações mais robustas e dinâmicas.

## 5.10. Checklist de Aprendizagem

Ao final deste módulo, você deve ser capaz de:

-   [ ] Utilizar o loop `while` para executar um bloco de código repetidamente enquanto uma condição for verdadeira.
-   [ ] Entender a importância de garantir que a condição de um loop `while` se torne falsa para evitar loops infinitos.
-   [ ] Utilizar o loop `do-while` para garantir que um bloco de código seja executado pelo menos uma vez.
-   [ ] Empregar o loop `for` para iterações com um número conhecido de repetições, controlando inicialização, condição e incremento.
-   [ ] Utilizar o loop `foreach` para iterar sobre arrays, acessando apenas os valores ou chaves e valores.
-   [ ] Empregar a instrução `break` para sair de um loop ou `switch` prematuramente.
-   [ ] Utilizar a instrução `continue` para pular a iteração atual de um loop e prosseguir para a próxima.
-   [ ] Combinar loops com estruturas condicionais para criar lógicas de repetição mais complexas.
-   [ ] Resolver problemas que envolvem a repetição de tarefas em PHP.

---

### Referências

[1] PHP.net. *Control Structures*. Disponível em: [https://www.php.net/manual/en/language.control-structures.php](https://www.php.net/manual/en/language.control-structures.php). Acesso em: 02 jul. 2026.
[2] PHP.net. *foreach*. Disponível em: [https://www.php.net/manual/en/control-structures.foreach.php](https://www.php.net/manual/en/control-structures.foreach.php). Acesso em: 02 jul. 2026.
# Módulo 06: Arrays e Manipulação de Dados

Até agora, aprendemos a armazenar um único valor em uma variável. Mas e se precisarmos armazenar uma lista de itens, como uma lista de compras, os nomes de todos os alunos de uma turma, ou as notas de um estudante? É impraticável criar uma variável para cada item. É aqui que os **arrays** se tornam indispensáveis. Um array é uma estrutura de dados que permite armazenar múltiplos valores em uma única variável, organizando-os de forma eficiente. Neste módulo, você explorará os diferentes tipos de arrays em PHP e as diversas funções para manipulá-los.

## 6.1. Arrays Indexados

Arrays indexados são o tipo mais básico de array, onde cada elemento é acessado por um índice numérico. Por padrão, o PHP atribui índices numéricos sequenciais, começando do zero.

### Por que os arrays indexados existem?

Arrays indexados existem para armazenar coleções ordenadas de itens onde a posição do item na coleção é importante. Eles são como uma lista numerada, onde você pode facilmente acessar um item específico sabendo sua posição. Isso é fundamental para gerenciar listas de dados homogêneos, como uma sequência de nomes, uma série de temperaturas ou uma lista de resultados de uma pesquisa.

> **Analogia:** Pense em uma fila de pessoas. Cada pessoa na fila tem uma posição (0, 1, 2, etc.). Para se referir à terceira pessoa da fila, você usaria a posição 2. Um array indexado funciona da mesma forma, onde cada "pessoa" é um valor e sua "posição" é o índice.

### 6.1.1. Criação e Acesso

**Teoria:**

Você pode criar um array indexado de duas maneiras principais:

1.  **Usando a função `array()`:** `array("valor1", "valor2", ...)`
2.  **Usando a sintaxe de colchetes `[]` (sintaxe curta, PHP 5.4+):** `["valor1", "valor2", ...]`

Para acessar um elemento do array, você usa o nome da variável do array seguido do índice do elemento entre colchetes (ex: `$meuArray[0]`).

**Código:**

Crie um arquivo `arrays_indexados.php` na pasta `modulo_06`:

```php
<?php
    // Criação de um array indexado
    $frutas = array("Maçã", "Banana", "Laranja", "Uva");

    // Sintaxe curta (preferencial)
    $cores = ["Vermelho", "Verde", "Azul"];

    echo "<h2>Acessando elementos de arrays indexados</h2>";

    echo "<p>Primeira fruta: " . $frutas[0] . "</p>"; // Maçã
    echo "<p>Terceira cor: " . $cores[2] . "</p>";   // Azul

    // Tentando acessar um índice que não existe (causará um aviso)
    // echo $frutas[10];

    echo "<h2>Exibindo todo o array (para depuração)</h2>";
    echo "<pre>"; // <pre> para formatar a saída do print_r
    print_r($frutas);
    echo "</pre>";

    echo "<pre>";
    var_dump($cores); // var_dump mostra mais detalhes, incluindo tipos
    echo "</pre>";
?>
```

**Explicação Linha a Linha:**

-   `$frutas = array("Maçã", "Banana", "Laranja", "Uva");`: Cria um array com quatro elementos. Os índices serão automaticamente 0, 1, 2 e 3.
-   `$cores = ["Vermelho", "Verde", "Azul"];`: Outra forma de criar um array, usando a sintaxe curta.
-   `$frutas[0]`: Acessa o primeiro elemento do array `$frutas` (índice 0).
-   `$cores[2]`: Acessa o terceiro elemento do array `$cores` (índice 2).
-   `print_r($frutas);` e `var_dump($cores);`: Funções muito úteis para depuração, que exibem a estrutura e o conteúdo completos de um array ou variável. `print_r` é mais legível, `var_dump` é mais detalhado.

### 6.1.2. Adição e Remoção de Elementos

**Teoria:**

Você pode adicionar novos elementos a um array indexado ou remover elementos existentes.

-   **Adicionar:** Para adicionar um elemento ao final do array, use a sintaxe `[]` sem especificar um índice, ou a função `array_push()`.
-   **Remover:** Para remover um elemento, você pode usar `unset()` (que remove o elemento e seu índice, mas não reindexa o array) ou funções como `array_pop()` (remove o último) e `array_shift()` (remove o primeiro).

**Código:**

```php
<?php
    $tarefas = ["Estudar PHP", "Fazer exercícios", "Comprar pão"];
    echo "<h2>Tarefas Iniciais</h2>";
    echo "<pre>"; print_r($tarefas); echo "</pre>";

    // Adicionar elemento ao final
    $tarefas[] = "Lavar louça"; // Adiciona no próximo índice disponível
    echo "<h2>Após adicionar 'Lavar louça'</h2>";
    echo "<pre>"; print_r($tarefas); echo "</pre>";

    // Adicionar outro elemento com array_push()
    array_push($tarefas, "Passear com o cachorro", "Regar plantas");
    echo "<h2>Após adicionar mais tarefas com array_push()</h2>";
    echo "<pre>"; print_r($tarefas); echo "</pre>";

    // Remover o último elemento com array_pop()
    $ultima_tarefa = array_pop($tarefas);
    echo "<h2>Após remover a última tarefa ('" . $ultima_tarefa . "')</h2>";
    echo "<pre>"; print_r($tarefas); echo "</pre>";

    // Remover o primeiro elemento com array_shift()
    $primeira_tarefa = array_shift($tarefas);
    echo "<h2>Após remover a primeira tarefa ('" . $primeira_tarefa . "')</h2>";
    echo "<pre>"; print_r($tarefas); echo "</pre>";

    // Remover um elemento específico com unset()
    unset($tarefas[1]); // Remove o elemento no índice 1 (era 'Fazer exercícios')
    echo "<h2>Após remover o elemento no índice 1 com unset()</h2>";
    echo "<pre>"; print_r($tarefas); echo "</pre>";

    // Reindexar o array após unset (se necessário)
    $tarefas = array_values($tarefas);
    echo "<h2>Após reindexar com array_values()</h2>";
    echo "<pre>"; print_r($tarefas); echo "</pre>";
?>
```

**Explicação Linha a Linha:**

-   `$tarefas[] = "Lavar louça";`: Adiciona "Lavar louça" ao final do array, atribuindo-lhe o próximo índice numérico disponível.
-   `array_push($tarefas, "Passear com o cachorro", "Regar plantas");`: Adiciona múltiplos elementos ao final do array.
-   `array_pop($tarefas);`: Remove e retorna o último elemento do array. O array é reindexado.
-   `array_shift($tarefas);`: Remove e retorna o primeiro elemento do array. O array é reindexado, e todos os outros elementos têm seus índices ajustados.
-   `unset($tarefas[1]);`: Remove o elemento no índice 1. Note que o índice 1 "desaparece", e os índices restantes não são reajustados automaticamente. Isso cria um "buraco" no array.
-   `$tarefas = array_values($tarefas);`: Esta função cria um novo array contendo todos os valores do array original, mas com índices numéricos redefinidos, começando do zero. É útil para "limpar" os índices após o uso de `unset()`.

## 6.2. Arrays Associativos

Arrays associativos são arrays onde cada elemento é acessado por uma chave nomeada (string) em vez de um índice numérico. Eles são ideais para armazenar dados que têm um significado descritivo, como as propriedades de um objeto ou um registro de banco de dados.

### Por que os arrays associativos existem?

Arrays associativos existem para representar dados estruturados onde cada pedaço de informação tem um nome ou rótulo significativo. Em vez de se referir a um item pela sua posição numérica (que pode ser arbitrária e difícil de lembrar), você se refere a ele pelo seu nome. Isso torna o código muito mais legível e autoexplicativo, especialmente quando se lida com registros de usuários, configurações ou qualquer conjunto de pares chave-valor.

> **Analogia:** Pense em um dicionário. Você não procura uma palavra pelo seu número na página, mas sim pela própria palavra. A palavra é a chave, e sua definição é o valor. Um array associativo funciona da mesma forma, onde a "palavra" é a chave (string) e a "definição" é o valor.

### 6.2.1. Criação e Acesso

**Teoria:**

Você pode criar um array associativo usando a função `array()` ou a sintaxe de colchetes `[]`, especificando a chave e o valor para cada elemento usando o operador `=>`.

```php
$arrayAssociativo = [
    "chave1" => "valor1",
    "chave2" => "valor2",
    // ...
];
```

Para acessar um elemento, você usa o nome da variável do array seguido da chave entre colchetes (ex: `$meuArray["chave"]`).

**Código:**

Crie um arquivo `arrays_associativos.php` na pasta `modulo_06`:

```php
<?php
    // Criação de um array associativo
    $usuario = [
        "nome" => "Ana Paula",
        "idade" => 28,
        "email" => "ana.paula@example.com",
        "cidade" => "Rio de Janeiro"
    ];

    echo "<h2>Acessando elementos de arrays associativos</h2>";

    echo "<p>Nome do usuário: " . $usuario["nome"] . "</p>";
    echo "<p>E-mail do usuário: " . $usuario["email"] . "</p>";

    // Adicionar um novo elemento
    $usuario["profissao"] = "Desenvolvedora";
    echo "<p>Profissão: " . $usuario["profissao"] . "</p>";

    // Modificar um elemento existente
    $usuario["idade"] = 29;
    echo "<p>Nova idade: " . $usuario["idade"] . "</p>";

    echo "<h2>Exibindo todo o array associativo</h2>";
    echo "<pre>";
    print_r($usuario);
    echo "</pre>";
?>
```

**Explicação Linha a Linha:**

-   `$usuario = [...]`: Cria um array associativo onde as chaves são strings (`"nome"`, `"idade"`, etc.) e os valores são os dados correspondentes.
-   `$usuario["nome"]`: Acessa o valor associado à chave `"nome"`.
-   `$usuario["profissao"] = "Desenvolvedora";`: Adiciona um novo par chave-valor ao array.
-   `$usuario["idade"] = 29;`: Modifica o valor associado à chave `"idade"`.

## 6.3. Arrays Multidimensionais

Arrays multidimensionais são arrays que contêm outros arrays. Eles são usados para representar estruturas de dados mais complexas, como tabelas, matrizes ou coleções de objetos.

### Por que os arrays multidimensionais existem?

Arrays multidimensionais existem para modelar dados que naturalmente têm mais de uma dimensão ou que são coleções de coleções. Por exemplo, uma lista de alunos, onde cada aluno tem um nome, idade e notas (que por si só podem ser um array). Eles permitem organizar informações hierarquicamente, tornando possível representar dados complexos de forma estruturada e acessível. Sem eles, teríamos que usar múltiplas variáveis separadas, perdendo a relação entre os dados.

> **Analogia:** Pense em uma planilha eletrônica. Ela tem linhas e colunas. Cada célula pode conter um dado. Um array multidimensional é como essa planilha, onde o primeiro nível do array representa as linhas, e o segundo nível (os arrays internos) representa as colunas de cada linha.

**Teoria:**

Um array multidimensional é simplesmente um array onde um ou mais de seus elementos são, por sua vez, outros arrays. Você pode aninhar arrays a quantos níveis precisar.

**Código:**

Crie um arquivo `arrays_multidimensionais.php` na pasta `modulo_06`:

```php
<?php
    // Array multidimensional: lista de alunos com suas notas
    $turma = [
        [
            "nome" => "João",
            "notas" => [7.5, 8.0, 6.5]
        ],
        [
            "nome" => "Maria",
            "notas" => [9.0, 8.5, 9.5]
        ],
        [
            "nome" => "Pedro",
            "notas" => [5.0, 6.0, 7.0]
        ]
    ];

    echo "<h2>Acessando elementos de arrays multidimensionais</h2>";

    // Acessando o nome do primeiro aluno
    echo "<p>Nome do primeiro aluno: " . $turma[0]["nome"] . "</p>"; // João

    // Acessando a segunda nota da Maria
    echo "<p>Segunda nota da Maria: " . $turma[1]["notas"][1] . "</p>"; // 8.5

    echo "<h2>Iterando sobre arrays multidimensionais com foreach</h2>";

    foreach ($turma as $aluno) {
        echo "<h3>Aluno: " . $aluno["nome"] . "</h3>";
        echo "<p>Notas: ";
        foreach ($aluno["notas"] as $nota) {
            echo $nota . " ";
        }
        echo "</p>";
    }

    echo "<h2>Exibindo todo o array multidimensional</h2>";
    echo "<pre>";
    print_r($turma);
    echo "</pre>";
?>
```

**Explicação Linha a Linha:**

-   `$turma`: É um array indexado, onde cada elemento é um array associativo que representa um aluno.
-   `$turma[0]["nome"]`: Acessa o primeiro aluno (índice 0) e, dentro dele, a chave `"nome"`.
-   `$turma[1]["notas"][1]`: Acessa o segundo aluno (índice 1), depois o array `"notas"` e, dentro dele, o elemento no índice 1 (a segunda nota).
-   Os loops `foreach` aninhados são a forma mais comum de percorrer arrays multidimensionais, acessando cada nível da estrutura.

## 6.4. Funções de Arrays

O PHP possui uma vasta biblioteca de funções embutidas para manipular arrays, tornando o trabalho com coleções de dados muito mais fácil e eficiente. Vamos explorar algumas das mais úteis.

### Por que as funções de arrays existem?

As funções de arrays existem para fornecer ferramentas prontas e otimizadas para realizar operações comuns em coleções de dados. Em vez de você ter que escrever seu próprio código para, por exemplo, ordenar um array, contar seus elementos ou verificar se um valor existe, o PHP oferece funções que fazem isso de forma eficiente e confiável. Isso economiza tempo, reduz a chance de erros e torna o código mais padronizado e legível.

> **Analogia:** Imagine que você tem uma caixa de ferramentas. Em vez de construir uma chave de fenda toda vez que precisa apertar um parafuso, você simplesmente pega a chave de fenda pronta da caixa. As funções de arrays são essas ferramentas prontas, otimizadas para tarefas específicas.

### 6.4.1. Funções Básicas de Informação

-   **`count($array)` / `sizeof($array)`:** Retorna o número de elementos em um array. `sizeof()` é um alias de `count()`.

    ```php
    $frutas = ["Maçã", "Banana", "Laranja"];
    echo "<p>Número de frutas: " . count($frutas) . "</p>"; // Saída: 3
    ```

### 6.4.2. Funções de Adição e Remoção (Revisão e Novas)

-   **`array_push($array, $valor1, $valor2, ...)`:** Adiciona um ou mais elementos ao final de um array.
-   **`array_pop($array)`:** Remove e retorna o último elemento de um array.
-   **`array_shift($array)`:** Remove e retorna o primeiro elemento de um array. Reindexa o array.
-   **`array_unshift($array, $valor1, $valor2, ...)`:** Adiciona um ou mais elementos ao início de um array. Reindexa o array.

    ```php
    $numeros = [1, 2, 3];
    array_unshift($numeros, 0); // $numeros agora é [0, 1, 2, 3]
    echo "<pre>"; print_r($numeros); echo "</pre>";
    ```

### 6.4.3. Funções de Ordenação

-   **`sort($array)`:** Ordena um array indexado em ordem crescente (alfabética ou numérica). Reindexa o array.
-   **`rsort($array)`:** Ordena um array indexado em ordem decrescente. Reindexa o array.
-   **`asort($array)`:** Ordena um array associativo pelos **valores** em ordem crescente, mantendo a associação chave-valor.
-   **`arsort($array)`:** Ordena um array associativo pelos **valores** em ordem decrescente, mantendo a associação chave-valor.
-   **`ksort($array)`:** Ordena um array associativo pelas **chaves** em ordem crescente, mantendo a associação chave-valor.
-   **`krsort($array)`:** Ordena um array associativo pelas **chaves** em ordem decrescente, mantendo a associação chave-valor.

    ```php
    $frutas = ["Banana", "Maçã", "Laranja"];
    sort($frutas); // $frutas agora é ["Banana", "Laranja", "Maçã"]
    echo "<pre>"; print_r($frutas); echo "</pre>
";

    $idades = ["João" => 30, "Maria" => 25, "Pedro" => 35];
    asort($idades); // Ordena por idade crescente: Maria, João, Pedro
    echo "<pre>"; print_r($idades); echo "</pre>";

    ksort($idades); // Ordena por nome crescente: João, Maria, Pedro
    echo "<pre>"; print_r($idades); echo "</pre>";
    ```

### 6.4.4. Funções de Busca

-   **`in_array($valor, $array)`:** Verifica se um valor existe em um array. Retorna `true` ou `false`.
-   **`array_search($valor, $array)`:** Retorna a chave do primeiro elemento que corresponde ao valor, ou `false` se não encontrado.

    ```php
    $nomes = ["Alice", "Bob", "Charlie"];
    if (in_array("Bob", $nomes)) {
        echo "<p>Bob está na lista.</p>";
    }
    $chave_bob = array_search("Bob", $nomes);
    echo "<p>Bob está na chave: " . $chave_bob . "</p>"; // Saída: 1
    ```

### 6.4.5. Funções de Chaves e Valores

-   **`array_keys($array)`:** Retorna todas as chaves de um array.
-   **`array_values($array)`:** Retorna todos os valores de um array (reindexando-o numericamente).

    ```php
    $aluno = ["nome" => "Lucas", "idade" => 20];
    $chaves = array_keys($aluno);   // ["nome", "idade"]
    $valores = array_values($aluno); // ["Lucas", 20]
    echo "<pre>"; print_r($chaves); print_r($valores); echo "</pre>";
    ```

### 6.4.6. Funções de Combinação e Diferença

-   **`array_merge($array1, $array2, ...)`:** Combina um ou mais arrays. Se houver chaves string duplicadas, o último array sobrescreve o anterior. Se houver chaves numéricas duplicadas, os valores são adicionados.
-   **`array_diff($array1, $array2, ...)`:** Retorna os valores do `array1` que não estão presentes em nenhum dos outros arrays.
-   **`array_intersect($array1, $array2, ...)`:** Retorna os valores do `array1` que estão presentes em todos os outros arrays.

    ```php
    $array1 = ["a" => 1, "b" => 2, "c" => 3];
    $array2 = ["c" => 4, "d" => 5];
    $merged = array_merge($array1, $array2); // ["a" => 1, "b" => 2, "c" => 4, "d" => 5]
    echo "<pre>"; print_r($merged); echo "</pre>";

    $frutas1 = ["Maçã", "Banana", "Laranja"];
    $frutas2 = ["Banana", "Pera", "Uva"];
    $diferenca = array_diff($frutas1, $frutas2); // [0 => "Maçã", 2 => "Laranja"]
    $intersecao = array_intersect($frutas1, $frutas2); // [1 => "Banana"]
    echo "<pre>"; print_r($diferenca); print_r($intersecao); echo "</pre>";
    ```

**Código (Exemplo Completo de Funções de Array):**

Crie um arquivo `funcoes_arrays.php` na pasta `modulo_06`:

```php
<?php
    echo "<h1>Exemplos de Funções de Arrays</h1>";

    // Array inicial
    $numeros = [5, 2, 8, 1, 9, 4];
    $nomes = ["Maria", "João", "Ana", "Pedro"];
    $config = ["host" => "localhost", "user" => "root", "pass" => ""];

    echo "<h2>Array Original:</h2>";
    echo "<pre>"; print_r($numeros); echo "</pre>";
    echo "<pre>"; print_r($nomes); echo "</pre>";
    echo "<pre>"; print_r($config); echo "</pre>";

    // count() - Número de elementos
    echo "<p>Número de elementos em numeros: " . count($numeros) . "</p>";

    // array_push() - Adicionar ao final
    array_push($numeros, 7, 3);
    echo "<h2>Após array_push(7, 3):</h2>";
    echo "<pre>"; print_r($numeros); echo "</pre>";

    // array_unshift() - Adicionar ao início
    array_unshift($nomes, "Carlos");
    echo "<h2>Após array_unshift('Carlos'):</h2>";
    echo "<pre>"; print_r($nomes); echo "</pre>";

    // array_pop() - Remover do final
    $removido_pop = array_pop($numeros);
    echo "<h2>Após array_pop() (removido: " . $removido_pop . "):</h2>";
    echo "<pre>"; print_r($numeros); echo "</pre>";

    // array_shift() - Remover do início
    $removido_shift = array_shift($nomes);
    echo "<h2>Após array_shift() (removido: " . $removido_shift . "):</h2>";
    echo "<pre>"; print_r($nomes); echo "</pre>";

    // sort() - Ordenar indexado (crescente)
    sort($numeros);
    echo "<h2>Numeros ordenados com sort():</h2>";
    echo "<pre>"; print_r($numeros); echo "</pre>";

    // rsort() - Ordenar indexado (decrescente)
    rsort($nomes);
    echo "<h2>Nomes ordenados com rsort():</h2>";
    echo "<pre>"; print_r($nomes); echo "</pre>";

    // asort() - Ordenar associativo por valor (crescente)
    $notas = ["João" => 7.5, "Maria" => 9.0, "Pedro" => 6.0];
    asort($notas);
    echo "<h2>Notas ordenadas por valor com asort():</h2>";
    echo "<pre>"; print_r($notas); echo "</pre>";

    // ksort() - Ordenar associativo por chave (crescente)
    ksort($notas);
    echo "<h2>Notas ordenadas por chave com ksort():</h2>";
    echo "<pre>"; print_r($notas); echo "</pre>";

    // in_array() - Verificar existência de valor
    echo "<p>Existe '8' em numeros? " . (in_array(8, $numeros) ? "Sim" : "Não") . "</p>";
    echo "<p>Existe 'Zeca' em nomes? " . (in_array("Zeca", $nomes) ? "Sim" : "Não") . "</p>";

    // array_search() - Buscar chave por valor
    $chave_oito = array_search(8, $numeros);
    echo "<p>Chave de '8' em numeros: " . ($chave_oito !== false ? $chave_oito : "Não encontrado") . "</p>";

    // array_keys() - Obter chaves
    $chaves_config = array_keys($config);
    echo "<h2>Chaves de config:</h2>";
    echo "<pre>"; print_r($chaves_config); echo "</pre>";

    // array_values() - Obter valores (reindexado)
    $valores_config = array_values($config);
    echo "<h2>Valores de config:</h2>";
    echo "<pre>"; print_r($valores_config); echo "</pre>";

    // array_merge() - Combinar arrays
    $array_a = [1, 2, "cor" => "vermelho"];
    $array_b = [3, "cor" => "azul", "tamanho" => "grande"];
    $array_combinado = array_merge($array_a, $array_b);
    echo "<h2>Arrays combinados com array_merge():</h2>";
    echo "<pre>"; print_r($array_combinado); echo "</pre>";

    // array_diff() - Diferença entre arrays
    $frutas_estoque = ["Maçã", "Banana", "Laranja", "Pera"];
    $frutas_vendidas = ["Banana", "Pera"];
    $frutas_restantes = array_diff($frutas_estoque, $frutas_vendidas);
    echo "<h2>Frutas restantes (array_diff):</h2>";
    echo "<pre>"; print_r($frutas_restantes); echo "</pre>";

    // array_intersect() - Interseção entre arrays
    $frutas_comuns = array_intersect($frutas_estoque, $frutas_vendidas);
    echo "<h2>Frutas comuns (array_intersect):</h2>";
    echo "<pre>"; print_r($frutas_comuns); echo "</pre>";
?>
```

## 6.5. Exercícios

### Exercícios Guiados

1.  **Gerenciador de Tarefas Simples:**
    - Crie um arquivo `gerenciador_tarefas.php`.
    - Crie um array indexado `$tarefas` com algumas tarefas (strings).
    - Adicione uma nova tarefa ao final.
    - Remova a primeira tarefa.
    - Modifique a segunda tarefa existente.
    - Exiba o array `$tarefas` completo após cada operação usando `print_r()`.
    - **Gabarito Comentado:** (Disponível no Apêndice)

2.  **Informações de Livro:**
    - Crie um arquivo `info_livro.php`.
    - Crie um array associativo `$livro` com as chaves `titulo`, `autor`, `ano_publicacao` e `genero`.
    - Exiba cada informação do livro usando as chaves do array.
    - Adicione uma nova chave `editora` e seu respectivo valor.
    - Exiba o array completo novamente.
    - **Gabarito Comentado:** (Disponível no Apêndice)

### Exercícios Propostos

1.  **Calculadora de Média de Notas (com Array):**
    - Crie um arquivo `media_notas_array.php`.
    - Crie um array `$notas` com 5 notas de um aluno (valores float).
    - Use um loop `foreach` para somar todas as notas.
    - Calcule a média das notas.
    - Exiba todas as notas e a média final formatada com duas casas decimais.

2.  **Inventário de Produtos:**
    - Crie um arquivo `inventario.php`.
    - Crie um array multidimensional `$produtos` onde cada elemento é um array associativo representando um produto com chaves `nome`, `preco` e `quantidade`.
    - Use loops `foreach` aninhados para listar todos os produtos, seus preços e quantidades.
    - Calcule e exiba o valor total do inventário (soma de `preco * quantidade` para cada produto).

### Desafio

1.  **Sistema de Pedidos Online Simplificado:**
    - Crie um arquivo `pedido_online.php`.
    - Crie um array multidimensional `$cardapio` com itens (ex: `["nome" => "Pizza", "preco" => 45.00]`).
    - Crie um array `$pedido` que represente o carrinho de compras do usuário, contendo chaves como `id_produto` e `quantidade`.
    - Use loops e funções de array para:
        - Listar os itens do `$cardapio`.
        - Adicionar itens ao `$pedido` (simule a adição de 2 pizzas e 1 refrigerante).
        - Calcular o valor total do `$pedido`.
        - Exibir o resumo do `$pedido` (nome do item, quantidade, preço unitário, subtotal e total geral).

## 6.6. Projeto Prático do Módulo: Lista de Alunos com Operações CRUD (em memória)

**Objetivo:** Desenvolver uma aplicação PHP que gerencie uma lista de alunos, permitindo as operações básicas de CRUD (Create, Read, Update, Delete) usando arrays em memória.

**Requisitos:**

1.  A aplicação deve ser um único arquivo PHP (`alunos.php`).
2.  Utilize um array associativo `$alunos` para armazenar os dados dos alunos. Cada aluno deve ser um array associativo com chaves como `id`, `nome`, `idade` e `curso`.
3.  Implemente as seguintes funcionalidades:
    -   **Listar Alunos (Read):** Exibir todos os alunos em uma tabela HTML.
    -   **Adicionar Aluno (Create):** Um formulário para adicionar um novo aluno ao array.
    -   **Editar Aluno (Update):** Um formulário para editar os dados de um aluno existente (identificado por `id`).
    -   **Excluir Aluno (Delete):** Um link ou botão para remover um aluno (identificado por `id`).
4.  Utilize `$_GET` e `$_POST` para gerenciar as ações (adicionar, editar, excluir) e os dados.
5.  Implemente validação básica para os campos do formulário (nome, idade, curso).
6.  Sanitize todos os dados de entrada e saída.
7.  Utilize CSS para estilizar a página e a tabela.

**Passos Sugeridos:**

1.  Crie uma nova pasta `projeto_modulo_06` dentro de `apostila_php`.
2.  Crie o arquivo `alunos.php` dentro dessa pasta.
3.  Inicialize o array `$alunos` com alguns dados de exemplo.
4.  Crie a estrutura HTML básica, incluindo o CSS.
5.  Implemente a lógica para exibir a lista de alunos em uma tabela.
6.  Crie o formulário para adicionar/editar alunos. Use um campo oculto (`<input type="hidden" name="id" value="...">`) para identificar o aluno a ser editado.
7.  Implemente a lógica de processamento do formulário (POST) para adicionar ou atualizar alunos.
8.  Implemente a lógica para exclusão (GET com `id`).
9.  Garanta que os dados sejam validados e sanitizados.
10. Exiba mensagens de sucesso ou erro.

## 6.7. Resumo do Módulo

Neste módulo, você dominou o conceito e a manipulação de arrays em PHP, uma das estruturas de dados mais versáteis e fundamentais. Começamos explorando os **arrays indexados**, onde os elementos são acessados por índices numéricos, ideais para listas ordenadas. Em seguida, mergulhamos nos **arrays associativos**, que permitem acessar elementos por chaves nomeadas (strings), tornando o código mais legível e adequado para dados estruturados.

Compreendemos a utilidade dos **arrays multidimensionais** para representar dados complexos e hierárquicos, como tabelas ou coleções de registros. Além disso, exploramos uma vasta gama de **funções de arrays** embutidas no PHP, que facilitam operações como adicionar/remover elementos (`array_push()`, `array_pop()`, `array_shift()`, `array_unshift()`), ordenar arrays (`sort()`, `asort()`, `ksort()`), buscar elementos (`in_array()`, `array_search()`), e combinar ou comparar arrays (`array_merge()`, `array_diff()`, `array_intersect()`).

Através de exemplos práticos e exercícios, você aprendeu a escolher o tipo de array adequado para cada situação e a utilizar as funções corretas para manipular seus dados de forma eficiente. Com esses conhecimentos, você está preparado(a) para gerenciar coleções de informações de maneira robusta e organizada em suas aplicações PHP.

## 6.8. Checklist de Aprendizagem

Ao final deste módulo, você deve ser capaz de:

-   [ ] Criar e acessar arrays indexados.
-   [ ] Adicionar e remover elementos de arrays indexados, e reindexá-los quando necessário.
-   [ ] Criar e acessar arrays associativos por chaves nomeadas.
-   [ ] Adicionar e modificar elementos em arrays associativos.
-   [ ] Criar e iterar sobre arrays multidimensionais.
-   [ ] Utilizar `count()` e `sizeof()` para obter o número de elementos de um array.
-   [ ] Utilizar `array_push()`, `array_pop()`, `array_shift()`, `array_unshift()` para manipular elementos nas extremidades de arrays.
-   [ ] Ordenar arrays indexados com `sort()` e `rsort()`.
-   [ ] Ordenar arrays associativos por valor (`asort()`, `arsort()`) e por chave (`ksort()`, `krsort()`).
-   [ ] Verificar a existência de um valor em um array com `in_array()`.
-   [ ] Encontrar a chave de um valor em um array com `array_search()`.
-   [ ] Obter todas as chaves de um array com `array_keys()`.
-   [ ] Obter todos os valores de um array (reindexado) com `array_values()`.
-   [ ] Combinar arrays com `array_merge()`.
-   [ ] Encontrar a diferença e interseção entre arrays com `array_diff()` e `array_intersect()`.
-   [ ] Aplicar arrays em um projeto prático de gerenciamento de dados.

---

### Referências

[1] PHP.net. *Arrays*. Disponível em: [https://www.php.net/manual/en/language.types.array.php](https://www.php.net/manual/en/language.types.array.php). Acesso em: 02 jul. 2026.
[2] PHP.net. *Array Functions*. Disponível em: [https://www.php.net/manual/en/ref.array.php](https://www.php.net/manual/en/ref.array.php). Acesso em: 02 jul. 2026.
# Módulo 07: Funções

À medida que seus programas crescem em complexidade, você notará que certas tarefas ou blocos de código são repetidos várias vezes. Copiar e colar esse código não é uma boa prática, pois torna o programa difícil de manter e propenso a erros. É aqui que as **funções** entram em cena. Uma função é um bloco de código reutilizável que executa uma tarefa específica. Ela permite que você organize seu código, o torne mais modular, legível e fácil de depurar.

## 7.1. Declaração de Funções

Declarar uma função significa criar um bloco de código nomeado que pode ser chamado (executado) a qualquer momento no seu programa.

### Por que as funções existem?

As funções existem para promover a **reutilização de código** e a **modularidade**. Em vez de escrever a mesma lógica várias vezes, você a encapsula em uma função e a chama sempre que precisar. Isso torna o código mais limpo, mais fácil de entender, testar e manter. Se uma alteração for necessária, você a faz em um único lugar (na função), e essa mudança se reflete em todos os locais onde a função é utilizada. Além disso, funções ajudam a dividir um problema complexo em partes menores e mais gerenciáveis.

> **Analogia:** Pense em uma receita de bolo. Em vez de escrever todos os passos para fazer a massa, o recheio e a cobertura toda vez que você faz um bolo, você pode ter "sub-receitas" para cada parte. A função é como essa "sub-receita": um conjunto de instruções que você pode seguir (chamar) sempre que precisar daquele resultado específico.

### 7.1.1. Sintaxe Básica

**Teoria:**

A sintaxe básica para declarar uma função em PHP é:

```php
function nomeDaFuncao(parametro1, parametro2, ...) {
    // Bloco de código da função
    // Realiza uma tarefa específica
    // Opcionalmente, retorna um valor
}
```

-   **`function`**: Palavra-chave que indica o início da declaração de uma função.
-   **`nomeDaFuncao`**: O nome que você dará à sua função. Deve seguir as mesmas regras de nomenclatura de variáveis (começar com letra ou `_`, sem espaços, case-insensitive para chamadas, mas case-sensitive para declaração).
-   **`parametro1, parametro2, ...`**: Uma lista opcional de parâmetros (variáveis) que a função pode receber. Eles atuam como entradas para a função.
-   **`{ ... }`**: O bloco de código que contém as instruções que a função irá executar.

**Código:**

Crie um arquivo `declaracao_funcoes.php` na pasta `modulo_07`:

```php
<?php
    // Declaração de uma função simples sem parâmetros e sem retorno
    function exibirMensagemBoasVindas() {
        echo "<p>Bem-vindo(a) ao nosso sistema!</p>";
    }

    // Chamada da função
    echo "<h2>Chamando a função exibirMensagemBoasVindas()</h2>";
    exibirMensagemBoasVindas();
    exibirMensagemBoasVindas(); // Pode ser chamada múltiplas vezes

    // Declaração de uma função com um parâmetro
    function saudarUsuario($nome) {
        echo "<p>Olá, " . htmlspecialchars($nome) . "!</p>";
    }

    // Chamada da função com parâmetro
    echo "<h2>Chamando a função saudarUsuario()</h2>";
    saudarUsuario("Alice");
    saudarUsuario("Bob");

    // Declaração de uma função com múltiplos parâmetros e retorno
    function somar($num1, $num2) {
        $resultado = $num1 + $num2;
        return $resultado;
    }

    // Chamada da função com múltiplos parâmetros e uso do retorno
    echo "<h2>Chamando a função somar()</h2>";
    $soma_total = somar(10, 5);
    echo "<p>A soma de 10 e 5 é: " . $soma_total . "</p>";

    echo "<p>A soma de 20 e 7 é: " . somar(20, 7) . "</p>"; // Usando o retorno diretamente
?>
```

**Explicação Linha a Linha:**

-   `function exibirMensagemBoasVindas() { ... }`: Define uma função que simplesmente imprime uma mensagem. Ela não recebe entradas (parâmetros) nem produz uma saída específica (retorno).
-   `exibirMensagemBoasVindas();`: Executa o código dentro da função. Pode ser chamada quantas vezes for necessário.
-   `function saudarUsuario($nome) { ... }`: Define uma função que recebe um parâmetro `$nome`. Dentro da função, `$nome` é uma variável local que contém o valor passado durante a chamada.
-   `saudarUsuario("Alice");`: Chama a função `saudarUsuario`, passando a string "Alice" como argumento para o parâmetro `$nome`.
-   `function somar($num1, $num2) { ... return $resultado; }`: Define uma função que recebe dois parâmetros (`$num1`, `$num2`), realiza uma soma e **retorna** o resultado usando a palavra-chave `return`.
-   `$soma_total = somar(10, 5);`: Chama a função `somar`, e o valor retornado (15) é armazenado na variável `$soma_total`.

### 7.1.2. Boas Práticas de Nomenclatura

**Teoria:**

Assim como variáveis, funções também devem ter nomes descritivos e seguir convenções para melhorar a legibilidade do código. A PSR-12 (PHP Standard Recommendation) recomenda:

-   **`camelCase`:** Nomes de funções devem começar com uma letra minúscula, e cada palavra subsequente deve começar com uma letra maiúscula (ex: `calcularMedia`, `obterDadosUsuario`).
-   **Verbos:** Geralmente, nomes de funções devem ser verbos ou frases verbais, pois elas representam ações.

| Regra           | Exemplo Correto      | Exemplo Incorreto    | Motivo do Erro/Má Prática |
| :-------------- | :------------------- | :------------------- | :------------------------ |
| `camelCase`     | `calcularTotal`      | `calcular_total`     | Não segue `camelCase`     |
| Descritivo      | `validarEmail`       | `valida`             | Pouco descritivo          |
| Verbo           | `salvarRegistro`     | `registroSalvo`      | Não é um verbo            |

> **Dica:** Um bom nome de função deve descrever claramente o que a função faz, sem precisar ler o código interno dela.

## 7.2. Parâmetros de Funções

Parâmetros são variáveis listadas na declaração da função. Eles atuam como "espaços reservados" para os valores que a função espera receber quando for chamada. Os valores reais passados para a função são chamados de **argumentos**.

### Por que os parâmetros existem?

Parâmetros existem para tornar as funções flexíveis e reutilizáveis. Eles permitem que uma função opere com diferentes conjuntos de dados a cada vez que é chamada, sem que você precise reescrever a lógica interna. Isso é fundamental para criar funções genéricas que podem ser aplicadas a diversas situações, aumentando a eficiência e a modularidade do código.

> **Analogia:** Se a função é uma máquina de café, os parâmetros são os ingredientes que você coloca nela (água, pó de café, açúcar). A máquina faz o café (executa a lógica) com base nos ingredientes que você forneceu.

### 7.2.1. Passagem por Valor e por Referência

**Teoria:**

Em PHP, por padrão, os argumentos são passados para as funções **por valor**. Isso significa que uma cópia do valor do argumento é feita e passada para a função. Qualquer alteração feita no parâmetro dentro da função não afetará a variável original fora da função.

No entanto, você pode passar argumentos **por referência** prefixando o parâmetro com `&` na declaração da função. Quando um argumento é passado por referência, a função trabalha diretamente com a variável original, e qualquer alteração feita no parâmetro dentro da função *afetará* a variável original fora da função.

**Código:**

Crie um arquivo `passagem_parametros.php` na pasta `modulo_07`:

```php
<?php
    echo "<h2>Passagem por Valor</h2>";

    function aumentarPorValor($numero) {
        $numero += 10; // Altera a cópia local da variável
        echo "<p>Dentro da função (por valor): " . $numero . "</p>";
    }

    $valor_original = 5;
    echo "<p>Antes da função: " . $valor_original . "</p>"; // 5
    aumentarPorValor($valor_original);
    echo "<p>Depois da função: " . $valor_original . "</p>"; // Continua sendo 5

    echo "<h2>Passagem por Referência</h2>";

    function aumentarPorReferencia(&$numero) {
        $numero += 10; // Altera a variável original
        echo "<p>Dentro da função (por referência): " . $numero . "</p>";
    }

    $referencia_original = 5;
    echo "<p>Antes da função: " . $referencia_original . "</p>"; // 5
    aumentarPorReferencia($referencia_original);
    echo "<p>Depois da função: " . $referencia_original . "</p>"; // Agora é 15
?>
```

**Explicação Linha a Linha:**

-   `aumentarPorValor($numero)`: `$numero` é uma cópia de `$valor_original`. A alteração dentro da função não afeta `$valor_original`.
-   `aumentarPorReferencia(&$numero)`: O `&` indica passagem por referência. `$numero` agora é um alias para `$referencia_original`. A alteração dentro da função afeta `$referencia_original`.

> **Atenção:** Use a passagem por referência com cautela. Ela pode tornar o código mais difícil de entender e depurar, pois uma função pode ter "efeitos colaterais" inesperados na variável original. Prefira retornar valores sempre que possível.

### 7.2.2. Parâmetros Opcionais e Valores Padrão

**Teoria:**

Você pode definir parâmetros opcionais em uma função, atribuindo-lhes um **valor padrão** na declaração. Se o argumento para esse parâmetro não for fornecido na chamada da função, o valor padrão será usado. Parâmetros opcionais devem ser declarados *após* todos os parâmetros obrigatórios.

**Código:**

```php
<?php
    function cumprimentar($nome, $saudacao = "Olá") {
        echo "<p>" . htmlspecialchars($saudacao) . ", " . htmlspecialchars($nome) . "!</p>";
    }

    echo "<h2>Parâmetros Opcionais</h2>";

    cumprimentar("Mundo"); // Usa o valor padrão "Olá"
    cumprimentar("João", "Bom dia"); // Sobrescreve o valor padrão
    cumprimentar("Maria", "Boa noite");

    function calcularPotencia($base, $expoente = 2) {
        return $base ** $expoente;
    }

    echo "<h2>Cálculo de Potência</h2>";

    echo "<p>2 elevado a 2 (padrão): " . calcularPotencia(2) . "</p>"; // 4
    echo "<p>2 elevado a 3: " . calcularPotencia(2, 3) . "</p>";   // 8
?>
```

**Explicação Linha a Linha:**

-   `function cumprimentar($nome, $saudacao = "Olá")`: `$saudacao` é um parâmetro opcional com valor padrão "Olá".
-   `cumprimentar("Mundo")`: Chama a função, fornecendo apenas o `$nome`. `$saudacao` assume o valor padrão.
-   `cumprimentar("João", "Bom dia")`: Chama a função, fornecendo ambos os argumentos. "Bom dia" sobrescreve o valor padrão de `$saudacao`.

### 7.2.3. Parâmetros Variádicos (`...`)

**Teoria:**

Introduzido no PHP 5.6, os parâmetros variádicos permitem que uma função aceite um número ilimitado de argumentos. Esses argumentos são então tratados como um array dentro da função. Você usa o operador `...` (spread operator) antes do nome do parâmetro.

**Código:**

```php
<?php
    function somarTodosNumeros(...$numeros) {
        $total = 0;
        foreach ($numeros as $num) {
            $total += $num;
        }
        return $total;
    }

    echo "<h2>Parâmetros Variádicos</h2>";

    echo "<p>Soma de 1, 2, 3: " . somarTodosNumeros(1, 2, 3) . "</p>"; // 6
    echo "<p>Soma de 10, 20, 30, 40: " . somarTodosNumeros(10, 20, 30, 40) . "</p>"; // 100

    function concatenarStrings($separador, ...$partes) {
        return implode($separador, $partes);
    }

    echo "<p>Concatenando: " . concatenarStrings("-", "PHP", "é", "incrível") . "</p>"; // PHP-é-incrível
?>
```

**Explicação Linha a Linha:**

-   `function somarTodosNumeros(...$numeros)`: A função aceita qualquer número de argumentos, que serão agrupados no array `$numeros`.
-   `foreach ($numeros as $num)`: O loop `foreach` percorre o array `$numeros` para somar todos os seus elementos.
-   `function concatenarStrings($separador, ...$partes)`: Demonstra que parâmetros variádicos podem ser combinados com parâmetros normais. O parâmetro variádico deve ser o último.

## 7.3. Retorno de Funções

O `return` é a palavra-chave usada para fazer com que uma função envie um valor de volta para o local onde ela foi chamada. Uma função pode retornar qualquer tipo de dado (string, int, array, objeto, etc.).

### Por que o `return` existe?

O `return` existe para permitir que as funções produzam um resultado que pode ser usado por outras partes do programa. Sem o `return`, uma função só poderia ter "efeitos colaterais" (como imprimir algo na tela ou modificar uma variável global), mas não poderia fornecer um valor diretamente para ser processado. Ele é fundamental para a modularidade, pois permite que as funções sejam como "caixas pretas" que recebem entradas, processam e entregam uma saída, sem que o restante do código precise saber os detalhes internos de como essa saída foi produzida.

> **Analogia:** Se a função é uma máquina de café, o `return` é a xícara de café pronta que a máquina entrega. Você não precisa saber como a máquina fez o café, apenas que ela entregou o produto final.

### 7.3.1. `return`

**Teoria:**

Quando o PHP encontra a instrução `return` dentro de uma função, a execução da função é imediatamente encerrada, e o valor especificado após `return` é enviado de volta para o chamador. Se `return` for usado sem um valor, ou se não houver um `return` explícito, a função retornará `NULL` por padrão.

**Código:**

Crie um arquivo `retorno_funcoes.php` na pasta `modulo_07`:

```php
<?php
    function calcularAreaRetangulo($largura, $altura) {
        $area = $largura * $altura;
        return $area; // Retorna o valor da área
    }

    echo "<h2>Retorno de Valor Único</h2>";

    $area_sala = calcularAreaRetangulo(5, 8);
    echo "<p>A área da sala é: " . $area_sala . " m²</p>";

    echo "<p>A área de um terreno 10x15 é: " . calcularAreaRetangulo(10, 15) . " m²</p>";

    function verificarPar($numero) {
        if ($numero % 2 == 0) {
            return true; // Retorna um booleano
        } else {
            return false;
        }
    }

    echo "<h2>Retorno Booleano</h2>";

    if (verificarPar(4)) {
        echo "<p>4 é um número par.</p>";
    } else {
        echo "<p>4 é um número ímpar.</p>";
    }

    if (verificarPar(7)) {
        echo "<p>7 é um número par.</p>";
    } else {
        echo "<p>7 é um número ímpar.</p>";
    }

    function saudacaoSemRetorno() {
        echo "<p>Esta função não retorna nada explicitamente.</p>";
        // Não há return aqui
    }

    echo "<h2>Função sem Retorno Explícito</h2>";
    $resultado_nulo = saudacaoSemRetorno();
    echo "<p>O resultado da função sem retorno é: " . var_export($resultado_nulo, true) . "</p>"; // var_export mostra NULL
?>
```

**Explicação Linha a Linha:**

-   `calcularAreaRetangulo()`: Retorna um valor numérico (`$area`), que é então usado ou armazenado.
-   `verificarPar()`: Retorna um valor booleano (`true` ou `false`), que é usado em uma estrutura `if`.
-   `saudacaoSemRetorno()`: Não possui uma instrução `return`. Quando chamada, ela executa seu `echo` e implicitamente retorna `NULL`.

### 7.3.2. Retornando Múltiplos Valores (Arrays)

**Teoria:**

Embora uma função PHP possa ter apenas uma instrução `return`, você pode retornar múltiplos valores empacotando-os em um array. O chamador da função pode então desempacotar esse array para acessar os valores individuais.

**Código:**

```php
<?php
    function obterDadosUsuario($id) {
        // Simula a busca de dados de um usuário
        if ($id == 1) {
            return [
                "nome" => "Carlos",
                "email" => "carlos@example.com",
                "idade" => 30
            ];
        } elseif ($id == 2) {
            return [
                "nome" => "Mariana",
                "email" => "mariana@example.com",
                "idade" => 25
            ];
        } else {
            return null; // Retorna null se o usuário não for encontrado
        }
    }

    echo "<h2>Retornando Múltiplos Valores (Array)</h2>";

    $usuario1 = obterDadosUsuario(1);
    if ($usuario1 !== null) {
        echo "<p>Usuário 1: Nome: " . $usuario1["nome"] . ", Email: " . $usuario1["email"] . ", Idade: " . $usuario1["idade"] . "</p>";
    }

    $usuario_inexistente = obterDadosUsuario(99);
    if ($usuario_inexistente === null) {
        echo "<p>Usuário com ID 99 não encontrado.</p>";
    }

    // Desestruturação de array (PHP 7.1+)
    // Permite atribuir elementos do array retornado diretamente a variáveis
    [$nome_u2, $email_u2, $idade_u2] = obterDadosUsuario(2);
    echo "<p>Usuário 2 (desestruturado): Nome: " . $nome_u2 . ", Email: " . $email_u2 . ", Idade: " . $idade_u2 . "</p>";

    // Desestruturação com chaves (PHP 7.1+)
    ["nome" => $nome_u3, "email" => $email_u3] = obterDadosUsuario(1);
    echo "<p>Usuário 3 (desestruturado por chave): Nome: " . $nome_u3 . ", Email: " . $email_u3 . "</p>";
?>
```

**Explicação Linha a Linha:**

-   `obterDadosUsuario($id)`: Retorna um array associativo contendo o nome, e-mail e idade do usuário, ou `null` se o ID não for encontrado.
-   `$usuario1 = obterDadosUsuario(1);`: O array retornado é armazenado na variável `$usuario1`.
-   `[$nome_u2, $email_u2, $idade_u2] = obterDadosUsuario(2);`: A desestruturação de array (também conhecida como *list assignment*) permite atribuir os elementos do array retornado diretamente a variáveis separadas, com base na ordem dos elementos.
-   `["nome" => $nome_u3, "email" => $email_u3] = obterDadosUsuario(1);`: A desestruturação por chave permite atribuir elementos do array associativo a variáveis com base nas chaves, ignorando a ordem.

## 7.4. Escopo de Variáveis

O **escopo** de uma variável define a parte do programa onde essa variável pode ser acessada. Entender o escopo é crucial para evitar erros e garantir que suas variáveis estejam disponíveis onde você precisa delas, sem causar conflitos indesejados.

### Por que o escopo existe?

O escopo existe para organizar e isolar as variáveis, prevenindo que diferentes partes do código interfiram umas nas outras de forma não intencional. Ele promove a modularidade e a segurança do código, garantindo que uma função só tenha acesso aos dados que realmente precisa, reduzindo a complexidade e facilitando a depuração. Sem escopo, todas as variáveis seriam globais, e seria muito fácil sobrescrever valores importantes acidentalmente.

> **Analogia:** Pense em um escritório com diferentes departamentos. Cada departamento (função) tem seus próprios arquivos e informações (variáveis locais) que são relevantes apenas para aquele departamento. Há também informações gerais da empresa (variáveis globais) que todos podem ver, mas que não devem ser alteradas por um único departamento sem permissão.

### 7.4.1. Local e Global

**Teoria:**

-   **Escopo Local:** Variáveis declaradas dentro de uma função são locais a essa função. Elas só existem e podem ser acessadas dentro do bloco de código da função. Quando a função termina, essas variáveis são destruídas.
-   **Escopo Global:** Variáveis declaradas fora de qualquer função (no script principal) têm escopo global. Elas podem ser acessadas de qualquer lugar no script, *exceto* diretamente dentro de funções. Para acessar uma variável global dentro de uma função, você precisa usar a palavra-chave `global` ou o array superglobal `$GLOBALS`.

**Código:**

Crie um arquivo `escopo_variaveis.php` na pasta `modulo_07`:

```php
<?php
    $variavel_global = "Eu sou global!"; // Variável no escopo global

    function minhaFuncao() {
        $variavel_local = "Eu sou local!"; // Variável no escopo local da função
        echo "<p>Dentro da função: " . $variavel_local . "</p>";
        // echo $variavel_global; // Isso causaria um erro ou não exibiria nada (Undefined variable)
    }

    minhaFuncao();
    echo "<p>Fora da função: " . $variavel_global . "</p>";
    // echo $variavel_local; // Isso causaria um erro (Undefined variable)

    echo "<h2>Acessando Global dentro da Função com global</h2>";

    $contador_global = 0;

    function incrementarContador() {
        global $contador_global; // Declara que estamos usando a variável global
        $contador_global++;
        echo "<p>Contador dentro da função: " . $contador_global . "</p>";
    }

    incrementarContador(); // 1
    incrementarContador(); // 2
    echo "<p>Contador fora da função: " . $contador_global . "</p>"; // 2

    echo "<h2>Acessando Global dentro da Função com $GLOBALS</h2>";

    $total_global = 100;

    function subtrairTotal($valor) {
        $GLOBALS["total_global"] -= $valor; // Acessa e modifica a variável global
        echo "<p>Total dentro da função: " . $GLOBALS["total_global"] . "</p>";
    }

    subtrairTotal(20);
    echo "<p>Total fora da função: " . $total_global . "</p>"; // 80
?>
```

**Explicação Linha a Linha:**

-   **Escopo Local vs. Global:** Demonstra que variáveis globais não são acessíveis diretamente dentro de funções, e variáveis locais não são acessíveis fora delas.
-   **`global $contador_global;`**: Dentro de `incrementarContador()`, esta linha informa ao PHP que `$contador_global` se refere à variável global de mesmo nome, permitindo que a função a acesse e modifique.
-   **`$GLOBALS["total_global"]`**: O array superglobal `$GLOBALS` contém todas as variáveis globais. Acessar `$GLOBALS["total_global"]` é outra forma de acessar e modificar a variável global `$total_global` de dentro de uma função.

> **Atenção:** O uso excessivo de variáveis globais (`global` ou `$GLOBALS`) é geralmente considerado uma má prática. Torna o código mais difícil de testar, manter e entender, pois as funções podem ter dependências ocultas e efeitos colaterais. Prefira passar dados para as funções via parâmetros e recebê-los via `return`.

### 7.4.2. Funções Anônimas (Closures) e `use`

**Teoria:**

Funções anônimas (também chamadas de *closures*) são funções que não têm um nome definido. Elas podem ser atribuídas a variáveis e passadas como argumentos para outras funções. Elas são particularmente úteis para callbacks ou para definir funções que serão usadas apenas uma vez.

Para que uma função anônima acesse variáveis do escopo pai (o escopo onde ela foi definida), você precisa usar a palavra-chave `use`.

**Código:**

```php
<?php
    echo "<h2>Funções Anônimas (Closures)</h2>";

    $saudacao = function($nome) {
        echo "<p>Olá, " . htmlspecialchars($nome) . " (de uma função anônima)!</p>";
    };

    $saudacao("Visitante");

    echo "<h2>Funções Anônimas com use</h2>";

    $prefixo = "Mensagem: ";

    $exibirComPrefixo = function($texto) use ($prefixo) {
        echo "<p>" . htmlspecialchars($prefixo) . htmlspecialchars($texto) . "</p>";
    };

    $exibirComPrefixo("Este é um texto importante.");

    // O valor de $prefixo é capturado no momento da definição da closure
    $prefixo = "NOVO Prefixo: "; // Alterar $prefixo aqui não afeta a closure já definida
    $exibirComPrefixo("Outro texto.");

    echo "<h2>Funções Anônimas com use por referência</h2>";

    $contador = 0;

    $incrementarContador = function() use (&$contador) {
        $contador++;
        echo "<p>Contador dentro da closure: " . $contador . "</p>";
    };

    $incrementarContador(); // 1
    $incrementarContador(); // 2
    echo "<p>Contador fora da closure: " . $contador . "</p>"; // 2
?>
```

**Explicação Linha a Linha:**

-   `$saudacao = function($nome) { ... };`: Define uma função anônima e a atribui à variável `$saudacao`. Ela pode ser chamada como uma função normal.
-   `$exibirComPrefixo = function($texto) use ($prefixo) { ... };`: A palavra-chave `use ($prefixo)` permite que a função anônima acesse a variável `$prefixo` do escopo pai. O valor de `$prefixo` é **capturado** no momento da definição da closure.
-   `function() use (&$contador)`: Usar `&` com `use` permite que a closure modifique a variável do escopo pai por referência.

## 7.5. Tipagem de Funções (PHP 7+)

Introduzida no PHP 7, a tipagem de funções permite declarar os tipos esperados para os parâmetros de uma função e o tipo de valor que ela deve retornar. Isso melhora a clareza do código, facilita a depuração e permite que o PHP capture erros de tipo em tempo de desenvolvimento.

### Por que a tipagem de funções existe?

A tipagem de funções existe para tornar o código PHP mais robusto, previsível e fácil de manter, especialmente em projetos maiores e em equipe. Ao declarar explicitamente os tipos, você:

-   **Melhora a legibilidade:** Fica claro qual tipo de dado uma função espera e qual tipo ela retorna.
-   **Reduz erros:** O PHP pode verificar os tipos em tempo de execução, alertando sobre incompatibilidades e evitando bugs sutis.
-   **Facilita a refatoração:** Alterações de tipo são detectadas mais facilmente.
-   **Melhora o IntelliSense:** Editores de código podem oferecer sugestões mais precisas.

> **Analogia:** Pense em uma máquina que só aceita moedas de 1 real e só entrega refrigerantes. A tipagem é como os rótulos nessa máquina que dizem: "Entrada: Moeda de 1 Real", "Saída: Refrigerante". Se você tentar colocar uma nota de 50 reais, a máquina rejeita (erro de tipo).

### 7.5.1. Declaração de Tipos para Parâmetros e Retorno

**Teoria:**

Você pode declarar os tipos para:

-   **Parâmetros:** Colocando o tipo antes do nome do parâmetro (ex: `function minhaFuncao(int $numero, string $texto)`).
-   **Retorno:** Colocando `:` seguido do tipo após os parênteses da função (ex: `function minhaFuncao(): bool`).

**Tipos Suportados:**

-   **Tipos escalares:** `bool`, `int`, `float`, `string`
-   **Tipos compostos:** `array`, `object`, `callable`, `iterable`
-   **Tipos especiais:** `null` (apenas como parte de um tipo anulável, ex: `?string`), `void` (para funções que não retornam nada), `mixed` (PHP 8+), `static`, `self`, `parent`.

Para habilitar a verificação de tipo estrita (onde o PHP não tenta converter tipos automaticamente), você deve adicionar `declare(strict_types=1);` como a primeira linha do seu arquivo PHP.

**Código:**

Crie um arquivo `tipagem_funcoes.php` na pasta `modulo_07`:

```php
<?php
declare(strict_types=1); // Habilita a tipagem estrita para este arquivo

    function somarNumeros(int $a, int $b): int {
        return $a + $b;
    }

    echo "<h2>Tipagem de Parâmetros e Retorno</h2>";

    echo "<p>Soma de 5 e 3: " . somarNumeros(5, 3) . "</p>"; // 8

    // Isso causaria um Fatal error: Uncaught TypeError se strict_types=1 estiver habilitado
    // echo "<p>Soma de 5 e \"3\": " . somarNumeros(5, "3") . "</p>";

    function verificarMaiorIdade(int $idade): bool {
        return $idade >= 18;
    }

    echo "<p>É maior de idade (20)? " . (verificarMaiorIdade(20) ? "Sim" : "Não") . "</p>";
    echo "<p>É maior de idade (15)? " . (verificarMaiorIdade(15) ? "Sim" : "Não") . "</p>";

    function exibirMensagem(string $msg): void {
        echo "<p>Mensagem: " . htmlspecialchars($msg) . "</p>";
    }

    echo "<h2>Função com Retorno void</h2>";
    exibirMensagem("Olá, mundo tipado!");

    function obterNomeCompleto(?string $primeiroNome, string $sobrenome): ?string {
        if ($primeiroNome === null) {
            return null;
        }
        return $primeiroNome . " " . $sobrenome;
    }

    echo "<h2>Tipos Anuláveis (?string)</h2>";
    echo "<p>Nome completo: " . htmlspecialchars(obterNomeCompleto("João", "Silva") ?? "Nome não disponível") . "</p>";
    echo "<p>Nome completo (sem primeiro nome): " . htmlspecialchars(obterNomeCompleto(null, "Silva") ?? "Nome não disponível") . "</p>";
?>
```

**Explicação Linha a Linha:**

-   `declare(strict_types=1);`: Esta linha, se presente, força o PHP a ser rigoroso com a tipagem. Sem ela, o PHP tentaria converter `"3"` para `3` em `somarNumeros(5, "3")`.
-   `function somarNumeros(int $a, int $b): int`: Declara que `$a` e `$b` devem ser inteiros, e a função deve retornar um inteiro.
-   `function verificarMaiorIdade(int $idade): bool`: Declara que `$idade` deve ser um inteiro e a função retorna um booleano.
-   `function exibirMensagem(string $msg): void`: `void` indica que a função não retorna nenhum valor. Se você tentar `return` algo, o PHP gerará um erro.
-   `function obterNomeCompleto(?string $primeiroNome, string $sobrenome): ?string`: O `?` antes do tipo (`?string`) indica que o parâmetro ou o retorno pode ser `NULL` ou do tipo especificado. Isso é chamado de **tipo anulável**.

## 7.6. Funções de Seta (Arrow Functions - PHP 7.4+)

Introduzidas no PHP 7.4, as funções de seta (ou *arrow functions*) oferecem uma sintaxe mais concisa para funções anônimas simples, especialmente aquelas que consistem em uma única expressão.

### Por que as funções de seta existem?

As funções de seta existem para simplificar a escrita de *closures* curtas e de uma única linha. Elas reduzem a verbosidade do código, tornando-o mais limpo e fácil de ler em cenários onde uma função anônima é usada para uma operação simples, como um callback para `array_map()` ou `array_filter()`. Elas também capturam automaticamente as variáveis do escopo pai por valor, eliminando a necessidade da palavra-chave `use`.

> **Analogia:** Se uma função anônima é um bilhete escrito à mão com instruções, uma função de seta é um post-it: muito mais curto e direto ao ponto para uma mensagem simples.

**Teoria:**

A sintaxe é:

```php
fn(parâmetros) => expressão;
```

-   **`fn`**: Palavra-chave para declarar uma função de seta.
-   **`parâmetros`**: A lista de parâmetros, como em funções normais.
-   **`=> expressão`**: O corpo da função, que deve ser uma única expressão. O resultado dessa expressão é automaticamente retornado.

As funções de seta capturam automaticamente as variáveis do escopo pai por valor. Se você precisar modificar uma variável do escopo pai, ainda precisará usar uma função anônima tradicional com `use (&$variavel)`.

**Código:**

Crie um arquivo `arrow_functions.php` na pasta `modulo_07`:

```php
<?php
    echo "<h2>Funções de Seta (Arrow Functions)</h2>";

    $multiplicador = 2;

    // Função de seta para multiplicar um número
    $dobrar = fn($numero) => $numero * $multiplicador;

    echo "<p>Dobro de 5: " . $dobrar(5) . "</p>"; // 10
    echo "<p>Dobro de 10: " . $dobrar(10) . "</p>"; // 20

    // Exemplo com array_map
    $numeros = [1, 2, 3, 4, 5];
    $quadrados = array_map(fn($n) => $n * $n, $numeros);
    echo "<p>Quadrados dos números: " . implode(", ", $quadrados) . "</p>"; // 1, 4, 9, 16, 25

    // Exemplo com array_filter
    $numeros_pares = array_filter($numeros, fn($n) => $n % 2 == 0);
    echo "<p>Números pares: " . implode(", ", $numeros_pares) . "</p>"; // 2, 4

    // Funções de seta capturam variáveis do escopo pai por valor
    $prefixo = "Item: ";
    $formatarItem = fn($item) => $prefixo . $item;
    echo "<p>" . $formatarItem("Maçã") . "</p>"; // Item: Maçã

    $prefixo = "Produto: "; // Alterar $prefixo aqui não afeta $formatarItem já definida
    echo "<p>" . $formatarItem("Banana") . "</p>"; // Item: Banana (ainda usa o valor original de $prefixo)
?>
```

**Explicação Linha a Linha:**

-   `$dobrar = fn($numero) => $numero * $multiplicador;`: Define uma função de seta que recebe `$numero` e retorna `$numero` multiplicado por `$multiplicador`. Note que `$multiplicador` é automaticamente capturado do escopo pai.
-   `array_map(fn($n) => $n * $n, $numeros)`: Usa uma função de seta como callback para `array_map` para calcular o quadrado de cada número.
-   `array_filter($numeros, fn($n) => $n % 2 == 0)`: Usa uma função de seta como callback para `array_filter` para selecionar apenas os números pares.
-   O último exemplo demonstra que as variáveis do escopo pai são capturadas por valor. Se você precisar de passagem por referência, use uma função anônima tradicional com `use (&$variavel)`.

## 7.7. Exercícios

### Exercícios Guiados

1.  **Função de Saudação Personalizada:**
    - Crie um arquivo `saudacao_funcao.php`.
    - Crie uma função chamada `gerarSaudacao` que aceite dois parâmetros: `$nome` (string) e `$hora` (int).
    - A função deve retornar uma string de saudação personalizada baseada na hora:
        - Se `$hora` for entre 0 e 11, retorne "Bom dia, [Nome]!".
        - Se `$hora` for entre 12 e 17, retorne "Boa tarde, [Nome]!".
        - Se `$hora` for entre 18 e 23, retorne "Boa noite, [Nome]!".
    - Chame a função com diferentes nomes e horas e exiba os resultados.
    - **Gabarito Comentado:** (Disponível no Apêndice)

2.  **Calculadora de Fatorial:**
    - Crie um arquivo `fatorial.php`.
    - Crie uma função chamada `calcularFatorial` que aceite um parâmetro `$numero` (int).
    - A função deve calcular o fatorial do número (ex: 5! = 5 * 4 * 3 * 2 * 1 = 120).
    - Retorne o resultado. Se o número for 0, o fatorial é 1. Se for negativo, retorne uma mensagem de erro (string).
    - Teste a função com diferentes números e exiba os resultados.
    - **Gabarito Comentado:** (Disponível no Apêndice)

### Exercícios Propostos

1.  **Função para Validar E-mail:**
    - Crie um arquivo `validar_email_funcao.php`.
    - Crie uma função chamada `isValidEmail` que aceite um parâmetro `$email` (string) e retorne `true` se o e-mail for válido, `false` caso contrário.
    - Use `filter_var()` dentro da função para a validação.
    - Teste a função com e-mails válidos e inválidos e exiba o resultado.

2.  **Gerador de Senhas Aleatórias:**
    - Crie um arquivo `gerar_senha.php`.
    - Crie uma função chamada `gerarSenhaAleatoria` que aceite um parâmetro `$tamanho` (int) para o comprimento da senha (com valor padrão de 8).
    - A função deve gerar uma senha aleatória contendo letras maiúsculas, minúsculas e números.
    - Retorne a senha gerada.
    - **Dica:** Crie uma string com todos os caracteres possíveis e use `str_shuffle()` e `substr()` para pegar um pedaço aleatório.

### Desafio

1.  **Função para Calcular IMC com Classificação:**
    - Crie um arquivo `imc_funcao.php`.
    - Crie uma função chamada `calcularIMC` que aceite `$peso` (float) e `$altura` (float) como parâmetros e retorne o valor do IMC.
    - Crie uma segunda função chamada `classificarIMC` que aceite o `$imc` (float) como parâmetro e retorne uma string com a classificação (ex: "Abaixo do peso", "Peso normal", "Sobrepeso", "Obesidade").
    - Use a função `calcularIMC` dentro da `classificarIMC` ou chame-as separadamente.
    - Exiba o peso, altura, IMC e a classificação para diferentes valores.
    - Adicione tipagem estrita (`declare(strict_types=1);`) ao arquivo e use as declarações de tipo para parâmetros e retorno nas funções.

## 7.8. Projeto Prático do Módulo: Calculadora Completa com Funções

**Objetivo:** Desenvolver uma calculadora web completa que utilize funções para realizar operações aritméticas básicas (soma, subtração, multiplicação, divisão).

**Requisitos:**

1.  A aplicação deve ser um único arquivo PHP (`calculadora.php`).
2.  Crie um formulário HTML com dois campos numéricos (`num1`, `num2`) e botões de rádio para selecionar a operação (`soma`, `subtracao`, `multiplicacao`, `divisao`).
3.  O formulário deve ser submetido via método `POST` para a própria página.
4.  No PHP, crie funções separadas para cada operação:
    -   `somar(float $a, float $b): float`
    -   `subtrair(float $a, float $b): float`
    -   `multiplicar(float $a, float $b): float`
    -   `dividir(float $a, float $b): ?float` (retorna `null` ou lança exceção se divisão por zero)
5.  Implemente validação para os campos numéricos (obrigatórios, são números).
6.  Sanitize os dados de entrada.
7.  Se os dados forem válidos e a operação for selecionada:
    -   Chame a função apropriada e exiba o resultado.
    -   Trate o caso de divisão por zero, exibindo uma mensagem de erro.
8.  Em caso de erros de validação, exiba as mensagens de erro e pré-preencha os campos do formulário.
9.  Utilize CSS para estilizar a calculadora.

**Passos Sugeridos:**

1.  Crie uma nova pasta `projeto_modulo_07` dentro de `apostila_php`.
2.  Crie o arquivo `calculadora.php` dentro dessa pasta.
3.  Estruture o HTML do formulário e adicione o CSS necessário.
4.  Declare as funções de operação com tipagem.
5.  No bloco PHP, inicialize as variáveis para os números, operação, resultado e o array de erros.
6.  Implemente a lógica de processamento do formulário (verificando `$_SERVER["REQUEST_METHOD"] == "POST"`).
7.  Realize a sanitização e validação dos números e da operação.
8.  Use uma estrutura `switch` ou `match` para chamar a função de operação correta.
9.  Exiba o resultado ou as mensagens de erro.
10. Pré-preencha os campos do formulário com os dados enviados.

## 7.9. Resumo do Módulo

Neste módulo, você dominou o conceito e a aplicação das **funções** em PHP, uma ferramenta essencial para organizar, reutilizar e modularizar seu código. Aprendemos a declarar funções, entendendo a importância de nomes descritivos e a sintaxe básica com e sem parâmetros.

Exploramos os **parâmetros de funções**, diferenciando a passagem por valor (cópia) da passagem por referência (modifica a original), e como utilizar parâmetros opcionais com valores padrão para tornar as funções mais flexíveis. Vimos também os **parâmetros variádicos** (`...`), que permitem que uma função aceite um número ilimitado de argumentos, tratados como um array.

Compreendemos o papel crucial da instrução `return` para que as funções possam enviar valores de volta ao chamador, e como retornar múltiplos valores empacotando-os em arrays. Aprofundamos no **escopo de variáveis**, distinguindo o escopo local do global, e as formas de acessar variáveis globais dentro de funções (`global` e `$GLOBALS`), embora tenhamos enfatizado a preferência por parâmetros e retornos para um código mais limpo.

Introduzimos as **funções anônimas (closures)** e a palavra-chave `use` para capturar variáveis do escopo pai, e as **funções de seta (arrow functions)** do PHP 7.4+, que oferecem uma sintaxe concisa para closures de uma única expressão. Por fim, abordamos a **tipagem de funções** (PHP 7+), que permite declarar os tipos esperados para parâmetros e retorno, aumentando a robustez e a legibilidade do código com `declare(strict_types=1);` e tipos anuláveis (`?`).

Com esses conhecimentos, você está apto(a) a criar funções eficientes e bem estruturadas, que são a base para construir aplicações PHP complexas e de fácil manutenção.

## 7.10. Checklist de Aprendizagem

Ao final deste módulo, você deve ser capaz de:

-   [ ] Declarar funções em PHP com e sem parâmetros.
-   [ ] Chamar funções e entender o fluxo de execução.
-   [ ] Aplicar boas práticas de nomenclatura para funções (`camelCase`).
-   [ ] Diferenciar passagem de parâmetros por valor e por referência.
-   [ ] Utilizar parâmetros opcionais com valores padrão.
-   [ ] Empregar parâmetros variádicos (`...`) para funções com número variável de argumentos.
-   [ ] Utilizar a instrução `return` para que funções retornem valores.
-   [ ] Retornar múltiplos valores de uma função usando arrays.
-   [ ] Compreender o conceito de escopo de variáveis (local e global).
-   [ ] Acessar variáveis globais dentro de funções usando `global` ou `$GLOBALS` (com cautela).
-   [ ] Utilizar funções anônimas (closures) e a palavra-chave `use`.
-   [ ] Empregar funções de seta (arrow functions) para closures simples (PHP 7.4+).
-   [ ] Declarar tipos para parâmetros e retorno de funções (PHP 7+).
-   [ ] Habilitar a tipagem estrita com `declare(strict_types=1);`.
-   [ ] Utilizar tipos anuláveis (`?tipo`) para parâmetros e retornos.
-   [ ] Organizar o código em funções para promover a reutilização e modularidade.

---

### Referências

[1] PHP.net. *Functions*. Disponível em: [https://www.php.net/manual/en/language.functions.php](https://www.php.net/manual/en/language.functions.php). Acesso em: 02 jul. 2026.
[2] PHP.net. *Passing by Reference*. Disponível em: [https://www.php.net/manual/en/language.references.pass.php](https://www.php.net/manual/en/language.references.pass.php). Acesso em: 02 jul. 2026.
[3] PHP.net. *Variadic Functions*. Disponível em: [https://www.php.net/manual/en/functions.arguments.php#functions.variable-arg-list](https://www.php.net/manual/en/functions.arguments.php#functions.variable-arg-list). Acesso em: 02 jul. 2026.
[4] PHP.net. *Returning Values*. Disponível em: [https://www.php.net/manual/en/functions.returning-values.php](https://www.php.net/manual/en/functions.returning-values.php). Acesso em: 02 jul. 2026.
[5] PHP.net. *Variable Scope*. Disponível em: [https://www.php.net/manual/en/language.variables.scope.php](https://www.php.net/manual/en/language.variables.scope.php). Acesso em: 02 jul. 2026.
[6] PHP.net. *Anonymous functions*. Disponível em: [https://www.php.net/manual/en/functions.anonymous.php](https://www.php.net/manual/en/functions.anonymous.php). Acesso em: 02 jul. 2026.
[7] PHP.net. *Arrow Functions*. Disponível em: [https://www.php.net/manual/en/functions.arrow.php](https://www.php.net/manual/en/functions.arrow.php). Acesso em: 02 jul. 2026.
[8] PHP.net. *Type Declarations*. Disponível em: [https://www.php.net/manual/en/language.types.declarations.php](https://www.php.net/manual/en/language.types.declarations.php). Acesso em: 02 jul. 2026.
# Módulo 08: Strings e Datas

No desenvolvimento web, é muito comum trabalhar com texto (strings) e informações de tempo (datas). Seja para exibir mensagens, processar entradas de formulário, formatar informações ou registrar eventos, dominar a manipulação desses tipos de dados é essencial. Neste módulo, você aprenderá as principais funções e técnicas para trabalhar com strings e datas em PHP, incluindo expressões regulares e o poderoso objeto `DateTime`.

## 8.1. Manipulação de Strings

Strings são sequências de caracteres e representam textos em PHP. A linguagem oferece uma vasta gama de funções para criar, modificar, pesquisar e formatar strings.

### Por que a manipulação de strings existe?

A manipulação de strings é fundamental porque a maioria das informações que interagimos na web é textual. Precisamos extrair dados de textos, formatar saídas para o usuário, validar entradas, buscar padrões e muito mais. As funções de manipulação de strings nos permitem realizar essas tarefas de forma eficiente, transformando dados brutos em informações úteis e apresentáveis.

> **Analogia:** Pense em um editor de texto ou um processador de palavras. Você digita, recorta, cola, pesquisa, substitui, formata. As funções de manipulação de strings são as ferramentas que o PHP oferece para fazer o mesmo, mas de forma programática, com textos dentro do seu código.

### 8.1.1. Concatenação

**Teoria:**

A concatenação é o processo de unir duas ou mais strings para formar uma única string. Em PHP, o operador de concatenação é o ponto (`.`). Você também pode usar o operador de atribuição de concatenação (`.=`) para adicionar uma string ao final de uma variável existente.

**Código:**

Crie um arquivo `manipulacao_strings.php` na pasta `modulo_08`:

```php
<?php
    $nome = "João";
    $sobrenome = "Silva";
    $idade = 30;

    // Concatenação básica
    $nome_completo = $nome . " " . $sobrenome;
    echo "<p>Nome completo: " . $nome_completo . "</p>";

    // Concatenação com variáveis de outros tipos (PHP converte para string)
    $frase_idade = "O " . $nome . " tem " . $idade . " anos.";
    echo "<p>" . $frase_idade . "</p>";

    // Operador de atribuição de concatenação
    $saudacao = "Olá";
    $saudacao .= ", mundo!"; // Equivalente a $saudacao = $saudacao . ", mundo!";
    echo "<p>" . $saudacao . "</p>";
?>
```

**Explicação Linha a Linha:**

-   `$nome . " " . $sobrenome;`: Une o valor de `$nome`, um espaço em branco e o valor de `$sobrenome`.
-   `$saudacao .= ", mundo!";`: Adiciona a string ", mundo!" ao final da string já existente em `$saudacao`.

### 8.1.2. Funções de String Comuns

O PHP possui centenas de funções para strings. Vamos focar nas mais utilizadas:

-   **`strlen($string)`:** Retorna o comprimento de uma string em bytes. Para strings com caracteres multibyte (acentos, cedilha), use `mb_strlen()`.

    ```php
    $texto = "Olá Mundo!";
    echo "<p>Comprimento de '" . $texto . "': " . strlen($texto) . " caracteres.</p>"; // 10
    $texto_acentuado = "Coração";
    echo "<p>Comprimento de '" . $texto_acentuado . "' (strlen): " . strlen($texto_acentuado) . " bytes.</p>"; // 8 (UTF-8)
    echo "<p>Comprimento de '" . $texto_acentuado . "' (mb_strlen): " . mb_strlen($texto_acentuado, 'UTF-8') . " caracteres.</p>"; // 6
    ```

-   **`strpos($string, $substring, $offset = 0)`:** Encontra a posição da primeira ocorrência de uma substring dentro de uma string. Retorna a posição (um inteiro) ou `false` se não encontrar. O `$offset` opcional define onde começar a busca.

    ```php
    $frase = "PHP é uma linguagem de programação.";
    $pos = strpos($frase, "linguagem");
    echo "<p>A palavra 'linguagem' está na posição: " . $pos . "</p>"; // 10
    $pos_nao_encontrado = strpos($frase, "Java");
    echo "<p>A palavra 'Java' está na posição: " . var_export($pos_nao_encontrado, true) . "</p>"; // false
    ```

-   **`substr($string, $start, $length = null)`:** Retorna uma parte de uma string. `$start` é a posição inicial (0-indexado), `$length` é o comprimento da parte a ser extraída.

    ```php
    $texto = "Desenvolvimento Web";
    echo "<p>Substring (0, 5): " . substr($texto, 0, 5) . "</p>"; // Desem
    echo "<p>Substring (14): " . substr($texto, 14) . "</p>"; // Web (do índice 14 até o final)
    echo "<p>Substring (-3): " . substr($texto, -3) . "</p>"; // Web (os últimos 3 caracteres)
    ```

-   **`str_replace($search, $replace, $subject, &$count = null)`:** Substitui todas as ocorrências de uma substring por outra. Pode aceitar arrays para `$search` e `$replace`.

    ```php
    $texto = "Olá mundo, este é o mundo PHP.";
    $novo_texto = str_replace("mundo", "planeta", $texto);
    echo "<p>Texto substituído: " . $novo_texto . "</p>"; // Olá planeta, este é o planeta PHP.
    ```

-   **`trim($string, $characters = " \t\n\r\0\x0B")`:** Remove espaços em branco (ou outros caracteres especificados) do início e do final de uma string. `ltrim()` remove do início, `rtrim()` remove do final.

    ```php
    $texto_sujo = "   Olá, PHP!   \n";
    $texto_limpo = trim($texto_sujo);
    echo "<p>Texto limpo: '" . $texto_limpo . "'</p>"; // 'Olá, PHP!'
    ```

-   **`strtoupper($string)` / `strtolower($string)`:** Converte uma string para maiúsculas ou minúsculas. Para caracteres multibyte, use `mb_strtoupper()` e `mb_strtolower()`.

    ```php
    $nome = "Ana Maria";
    echo "<p>Maiúsculas: " . strtoupper($nome) . "</p>"; // ANA MARIA
    echo "<p>Minúsculas: " . strtolower($nome) . "</p>"; // ana maria
    ```

-   **`ucfirst($string)` / `ucwords($string)`:** `ucfirst()` converte o primeiro caractere de uma string para maiúscula. `ucwords()` converte o primeiro caractere de cada palavra para maiúscula.

    ```php
    $frase = "olá mundo php";
    echo "<p>ucfirst: " . ucfirst($frase) . "</p>"; // Olá mundo php
    echo "<p>ucwords: " . ucwords($frase) . "</p>"; // Olá Mundo Php
    ```

### 8.1.3. Heredoc e Nowdoc

**Teoria:**

**Heredoc** e **Nowdoc** são sintaxes especiais para definir strings longas e multilinhas em PHP, sem a necessidade de escapar aspas ou quebras de linha. Eles são particularmente úteis para blocos de HTML ou SQL.

-   **Heredoc (`<<<IDENTIFICADOR`):** Comporta-se como strings com aspas duplas. Variáveis são interpoladas e caracteres de escape são processados.
-   **Nowdoc (`<<<'IDENTIFICADOR'`):** Comporta-se como strings com aspas simples. Variáveis **não** são interpoladas e caracteres de escape **não** são processados.

**Código:**

```php
<?php
    $nome = "Visitante";
    $ano = date("Y");

    echo "<h2>Exemplo de Heredoc</h2>";

    $html_heredoc = <<<HTML
        <div style="border: 1px solid #ccc; padding: 10px;">
            <h3>Bem-vindo, $nome!</h3>
            <p>Esta é uma mensagem gerada com Heredoc.</p>
            <p>Ano atual: $ano.</p>
            <p>Você pode escrever HTML aqui sem escapar aspas.</p>
        </div>
    HTML;

    echo $html_heredoc;

    echo "<h2>Exemplo de Nowdoc</h2>";

    $sql_nowdoc = <<<'SQL'
        SELECT * FROM usuarios WHERE nome = '$nome' AND ano_cadastro = $ano;
        -- Note que $nome e $ano não são interpretados aqui.
        -- Isso é útil para SQL ou templates que não devem ter variáveis PHP interpoladas.
    SQL;

    echo "<pre>" . htmlspecialchars($sql_nowdoc) . "</pre>";
?>
```

**Explicação Linha a Linha:**

-   **Heredoc:** Começa com `<<<` seguido de um identificador (ex: `HTML`). Termina com o mesmo identificador na primeira coluna, seguido de ponto e vírgula. Variáveis como `$nome` e `$ano` são substituídas por seus valores.
-   **Nowdoc:** É similar ao Heredoc, mas o identificador inicial é colocado entre aspas simples (`<<<'SQL'`). Isso faz com que o conteúdo seja tratado literalmente, sem interpolação de variáveis ou processamento de caracteres de escape.

## 8.2. Expressões Regulares Básicas

Expressões regulares (regex) são sequências de caracteres que formam um padrão de busca. Elas são ferramentas incrivelmente poderosas para encontrar, substituir e validar padrões complexos em strings.

### Por que as expressões regulares existem?

Expressões regulares existem para lidar com a complexidade e a variabilidade dos padrões textuais. Enquanto funções de string como `strpos()` ou `str_replace()` são ótimas para buscas e substituições simples, elas falham quando o padrão que você procura é dinâmico ou complexo (ex: "encontre todos os e-mails", "valide um CPF", "extraia números de telefone"). Regex fornece uma linguagem compacta e flexível para descrever esses padrões, permitindo que você execute operações sofisticadas de manipulação de texto que seriam impossíveis ou extremamente difíceis com funções de string comuns.

> **Analogia:** Se as funções de string são como um canivete suíço (ferramentas úteis para tarefas gerais), as expressões regulares são como um scanner de impressões digitais: uma ferramenta altamente especializada para identificar padrões únicos e complexos em um vasto conjunto de dados.

### 8.2.1. Padrões Simples

**Teoria:**

Em PHP, as funções de expressão regular usam a sintaxe PCRE (Perl Compatible Regular Expressions). Um padrão regex é delimitado por caracteres (geralmente `/`), e pode incluir modificadores. Os caracteres especiais têm significados específicos:

-   `.`: Qualquer caractere (exceto quebra de linha).
-   `*`: Zero ou mais ocorrências do caractere anterior.
-   `+`: Uma ou mais ocorrências do caractere anterior.
-   `?`: Zero ou uma ocorrência do caractere anterior.
-   `[abc]`: Um dos caracteres listados (a, b ou c).
-   `[^abc]`: Qualquer caractere, exceto os listados.
-   `[a-z]`: Qualquer caractere de 'a' a 'z'.
-   `\d`: Qualquer dígito (0-9).
-   `\w`: Qualquer caractere de palavra (a-z, A-Z, 0-9, _).
-   `\s`: Qualquer caractere de espaço em branco.
-   `^`: Início da string.
-   `$`: Fim da string.

**Código:**

Crie um arquivo `expressoes_regulares.php` na pasta `modulo_08`:

```php
<?php
    echo "<h2>Expressões Regulares Básicas</h2>";

    $texto = "O PHP é uma linguagem poderosa e flexível.";

    // preg_match() - Verifica se um padrão existe
    if (preg_match("/PHP/", $texto)) {
        echo "<p>O texto contém 'PHP'.</p>";
    }

    // Padrão com metacaracteres
    // /linguagem/i -> busca por 
# Módulo 09: Organização do Código

Escrever código que funciona é apenas parte do desafio. Escrever código que seja fácil de ler, entender, manter e escalar é o verdadeiro objetivo de um bom desenvolvedor. A organização do código é crucial para projetos de qualquer tamanho, especialmente em equipes. Neste módulo, você aprenderá sobre as boas práticas, padrões de código e a importância de organizar seus arquivos e diretórios para construir aplicações PHP robustas e profissionais.

## 9.1. Boas Práticas e Padrões de Código (PSR)

Boas práticas de codificação são um conjunto de diretrizes e convenções que visam melhorar a qualidade, legibilidade e manutenibilidade do código. No ecossistema PHP, as PSRs (PHP Standard Recommendations) são um conjunto de padrões aceitos pela comunidade que ajudam a padronizar o código entre diferentes projetos e desenvolvedores.

### Por que Boas Práticas e PSRs existem?

Boas práticas e PSRs existem para criar uma linguagem comum entre desenvolvedores. Imagine que cada programador escrevesse código de uma maneira completamente diferente: um usaria `camelCase`, outro `snake_case`, um colocaria chaves em uma linha, outro na próxima. Isso tornaria a colaboração um pesadelo e a leitura de código alheio extremamente difícil. As PSRs fornecem um guia para consistência, o que:

-   **Melhora a legibilidade:** Código consistente é mais fácil de ler e entender, independentemente de quem o escreveu.
-   **Facilita a colaboração:** Equipes podem trabalhar juntas de forma mais eficiente, pois todos seguem as mesmas regras.
-   **Reduz erros:** Padrões claros ajudam a evitar erros comuns e a identificar problemas mais rapidamente.
-   **Aumenta a manutenibilidade:** Código bem organizado e padronizado é mais fácil de manter e atualizar no futuro.

> **Analogia:** Pense nas regras de trânsito. Se cada motorista dirigisse como quisesse, o caos seria inevitável. As regras (boas práticas/PSRs) garantem que todos se comportem de forma previsível, tornando o trânsito (o código) mais seguro e eficiente.

### 9.1.1. PSR-12: Extended Coding Style

A PSR-12 é uma extensão da PSR-1 (Basic Coding Standard) e fornece um conjunto abrangente de regras de estilo de código. Ela cobre aspectos como indentação, quebras de linha, declaração de classes, métodos, funções, variáveis, entre outros. Adotar a PSR-12 é um passo fundamental para escrever código PHP profissional.

**Principais pontos da PSR-12:**

-   **Indentação:** Use 4 espaços para indentação, nunca tabs.
-   **Linhas:** Limite de 120 caracteres por linha (com 80 como recomendação suave). Uma linha em branco após a declaração de `namespace` e `use`.
-   **Estruturas de Controle:** `if`, `else`, `for`, `while`, `do-while`, `switch` devem ter um espaço após a palavra-chave e as chaves de abertura devem estar na mesma linha que a declaração, com um espaço antes. A chave de fechamento deve estar em sua própria linha.
-   **Operadores:** Operadores binários (como `+`, `-`, `==`, `&&`) devem ter um espaço antes e depois.
-   **Declaração de Classes, Métodos e Funções:**
    -   Chaves de abertura na mesma linha.
    -   Visibilidade (`public`, `protected`, `private`) deve ser declarada.
    -   Um espaço após a visibilidade.
-   **`use` statements:** Um `use` por linha.

**Código (Exemplo de código formatado com PSR-12):**

Crie um arquivo `psr12_exemplo.php` na pasta `modulo_09`:

```php
<?php

namespace App\Controllers;

use App\Models\User;
use App\Services\AuthService;

class UserController
{
    private AuthService $authService;

    public function __construct(AuthService $authService)
    {
        $this->authService = $authService;
    }

    public function register(array $userData): bool
    {
        if (!isset($userData['email']) || !isset($userData['password'])) {
            return false;
        }

        $user = new User();
        $user->setEmail($userData['email']);
        $user->setPassword($this->authService->hashPassword($userData['password']));

        if ($user->save()) {
            return true;
        } else {
            return false;
        }
    }

    public function login(string $email, string $password): ?User
    {
        $user = User::findByEmail($email);

        if ($user && $this->authService->verifyPassword($password, $user->getPassword())) {
            return $user;
        }

        return null;
    }
}
```

**Explicação Linha a Linha:**

-   `namespace App\Controllers;`: Declaração de namespace, seguida por uma linha em branco.
-   `use App\Models\User;`: Cada `use` statement em sua própria linha, seguido por uma linha em branco.
-   `class UserController`: Chave de abertura da classe na mesma linha.
-   `private AuthService $authService;`: Declaração de propriedade com visibilidade e tipagem.
-   `public function __construct(AuthService $authService)`: Declaração de método com visibilidade, tipagem de parâmetro e chave de abertura na mesma linha.
-   `if (!isset($userData['email']) || !isset($userData['password']))`: Espaço após `if`, `!` e operadores `||`.
-   `return false;`: Chave de fechamento do `if` em sua própria linha.
-   `else { return false; }`: `else` na mesma linha da chave de fechamento do `if`, com espaço antes e depois.

> **Dica:** Ferramentas como o `PHP_CodeSniffer` e `PHP-CS-Fixer` podem ser integradas ao VS Code para verificar e corrigir automaticamente o código de acordo com as PSRs.

## 9.2. Organização de Projetos

A forma como você estrutura os arquivos e diretórios do seu projeto tem um impacto significativo na sua escalabilidade e manutenibilidade. Uma estrutura lógica e consistente facilita a localização de arquivos, a adição de novas funcionalidades e a colaboração em equipe.

### Por que a organização de projetos existe?

A organização de projetos existe para gerenciar a complexidade inerente ao desenvolvimento de software. Sem uma estrutura clara, um projeto rapidamente se torna um "emaranhado" de arquivos, onde é difícil encontrar o que se precisa, entender as dependências e adicionar novas funcionalidades sem quebrar algo existente. Uma boa organização:

-   **Melhora a navegabilidade:** Você sabe onde encontrar cada tipo de arquivo (modelos, controladores, views, configurações).
-   **Facilita a modularidade:** Permite que diferentes partes do sistema sejam desenvolvidas e mantidas de forma independente.
-   **Promove a reutilização:** Componentes bem definidos e isolados são mais fáceis de reutilizar em outras partes do projeto ou em outros projetos.
-   **Suporta o crescimento:** Um projeto bem estruturado pode crescer e evoluir sem se tornar incontrolável.

> **Analogia:** Pense em uma biblioteca. Se todos os livros estivessem jogados em um único cômodo, seria impossível encontrar algo. A organização por seções, gêneros e autores (estrutura de diretórios) permite que você encontre o livro que precisa rapidamente (o arquivo de código).

### 9.2.1. Estrutura de Diretórios Comum

Não existe uma única estrutura "certa" para todos os projetos, mas algumas convenções são amplamente adotadas. Uma estrutura comum para aplicações web PHP pode ser:

```
/projeto_php
├── public/             # Ponto de entrada da aplicação (document root do servidor web)
│   ├── index.php       # O único arquivo PHP acessível diretamente via navegador
│   ├── .htaccess       # Regras de reescrita de URL (para servidores Apache)
│   ├── css/            # Arquivos CSS
│   ├── js/             # Arquivos JavaScript
│   └── img/            # Imagens
├── app/                # Lógica da aplicação (código PHP)
│   ├── Controllers/    # Lógica de controle (processa requisições, interage com modelos e views)
│   ├── Models/         # Lógica de negócio (interage com o banco de dados, representa entidades)
│   ├── Views/          # Templates HTML (o que o usuário vê)
│   ├── Services/       # Classes para serviços específicos (autenticação, e-mail, etc.)
│   ├── Config/         # Arquivos de configuração
│   └── bootstrap.php   # Arquivo de inicialização da aplicação
├── vendor/             # Dependências do Composer (bibliotecas de terceiros)
├── tests/              # Testes automatizados
├── .env                # Variáveis de ambiente (ex: credenciais de banco de dados)
├── composer.json       # Definição de dependências do Composer
├── composer.lock       # Versões exatas das dependências
└── README.md           # Documentação do projeto
```

**Explicação da Estrutura:**

-   **`public/`**: Este é o diretório **raiz do documento** do seu servidor web (Apache, Nginx). Isso significa que apenas os arquivos dentro de `public/` são acessíveis diretamente pelo navegador. Isso é uma prática de segurança crucial, pois impede que arquivos sensíveis (como configurações de banco de dados em `app/Config/`) sejam acessados diretamente.
    -   `index.php`: Geralmente, todas as requisições são direcionadas para este arquivo, que então "roteia" a requisição para o controlador apropriado (padrão Front Controller).
-   **`app/`**: Contém a maior parte da lógica PHP da sua aplicação.
    -   **`Controllers/`**: Responsáveis por receber as requisições do usuário, interagir com os modelos e passar os dados para as views. Eles agem como intermediários.
    -   **`Models/`**: Representam as entidades de negócio e a lógica de interação com o banco de dados. Por exemplo, uma classe `User` seria um modelo.
    -   **`Views/`**: Contêm os templates HTML que são renderizados e enviados ao navegador do usuário. Eles devem ter o mínimo de lógica PHP possível.
    -   **`Services/`**: Classes que encapsulam lógicas de negócio específicas que não se encaixam diretamente em um modelo ou controlador (ex: `EmailService`, `PaymentService`).
    -   **`Config/`**: Armazena arquivos de configuração da aplicação (ex: configurações de banco de dados, chaves de API).
    -   `bootstrap.php`: Arquivo que inicializa a aplicação, carrega configurações, registra o autoloader do Composer, etc.
-   **`vendor/`**: Este diretório é gerenciado pelo Composer e contém todas as bibliotecas de terceiros que seu projeto utiliza. Você nunca deve editar arquivos aqui.
-   **`tests/`**: Contém os testes automatizados para sua aplicação (testes unitários, de integração, etc.).
-   **`.env`**: Arquivo para armazenar variáveis de ambiente sensíveis (como senhas de banco de dados, chaves de API). Este arquivo **nunca** deve ser versionado em sistemas de controle de versão (como Git).
-   **`composer.json` / `composer.lock`**: Arquivos de configuração do Composer, o gerenciador de dependências do PHP.
-   **`README.md`**: Documentação básica do projeto, como instruções de instalação e uso.

> **Curiosidade:** Essa estrutura de diretórios é inspirada no padrão de arquitetura **MVC (Model-View-Controller)**, que é muito comum em frameworks PHP como Laravel e Symfony. O MVC ajuda a separar as responsabilidades do código, tornando-o mais organizado e fácil de manter.

## 9.3. Autoloading com Composer

À medida que seu projeto cresce, você terá muitas classes PHP espalhadas por diferentes arquivos e diretórios. Incluir cada arquivo manualmente com `require` ou `include` se torna tedioso e propenso a erros. O **autoloading** resolve esse problema, carregando automaticamente as classes apenas quando elas são necessárias. O Composer, o gerenciador de dependências do PHP, oferece uma solução robusta para autoloading.

### Por que o Autoloading existe?

O autoloading existe para automatizar o processo de carregar arquivos de classe. Sem ele, para usar uma classe `MinhaClasse` definida em `MinhaClasse.php`, você teria que escrever `require 'MinhaClasse.php';` no topo de cada arquivo que a utilizasse. Isso é ineficiente, pois carrega arquivos desnecessariamente e se torna um pesadelo de manutenção. O autoloading permite que você simplesmente use a classe, e o PHP (com a ajuda do autoloader do Composer) descobre onde o arquivo da classe está e o carrega automaticamente, sob demanda.

> **Analogia:** Pense em um bibliotecário muito eficiente. Em vez de você ter que ir até a estante e pegar cada livro que precisa, você apenas pede o livro pelo nome, e o bibliotecário (o autoloader) o encontra e o entrega a você. Você não precisa saber onde o livro está fisicamente guardado.

### 9.3.1. Configurando o Autoloading com Composer

**Teoria:**

O Composer usa o padrão **PSR-4** para autoloading, que mapeia namespaces para diretórios. Para configurar o autoloading, você precisa editar o arquivo `composer.json` do seu projeto.

**Passos:**

1.  **Crie um arquivo `composer.json`** na raiz do seu projeto (se ainda não tiver um).
2.  **Adicione a seção `autoload`** ao seu `composer.json`.
3.  **Defina o mapeamento PSR-4:** Especifique que um determinado namespace (ex: `App\`) corresponde a um diretório (ex: `app/`).
4.  **Execute `composer dump-autoload`** para gerar o arquivo `vendor/autoload.php`.
5.  **Inclua `vendor/autoload.php`** no seu script principal (`public/index.php`).

**Código (composer.json):**

```json
{
    "name": "seu-usuario/seu-projeto",
    "description": "Um projeto PHP de exemplo.",
    "type": "project",
    "license": "MIT",
    "authors": [
        {
            "name": "Seu Nome",
            "email": "seu.email@example.com"
        }
    ],
    "require": {},
    "autoload": {
        "psr-4": {
            "App\\": "app/"
        }
    }
}
```

**Código (public/index.php):**

```php
<?php

require __DIR__ . '/../vendor/autoload.php';

// Agora você pode usar classes com o namespace App\ sem precisar de 'require'

use App\Controllers\HomeController;

$controller = new HomeController();
$controller->index();
```

**Explicação:**

-   No `composer.json`, a linha `
# Módulo 10: Sessões e Cookies

Até agora, nossas aplicações PHP processam requisições de forma independente. Cada vez que um usuário acessa uma página, o PHP inicia do zero, sem "lembrar" o que aconteceu nas requisições anteriores. No entanto, a maioria das aplicações web precisa manter informações sobre o usuário entre diferentes páginas e visitas. É aí que entram as **sessões** e os **cookies**. Eles são mecanismos essenciais para gerenciar o estado de um usuário em uma aplicação web, permitindo funcionalidades como login, carrinhos de compra e personalização de conteúdo.

## 10.1. Cookies

Cookies são pequenos arquivos de texto que um servidor web envia para o navegador do usuário. O navegador armazena esses cookies e os envia de volta ao servidor em cada requisição subsequente para o mesmo domínio. Eles são usados para armazenar informações de estado de forma persistente no lado do cliente.

### Por que os Cookies existem?

Os cookies existem porque o protocolo HTTP, que é a base da comunicação web, é **stateless** (sem estado). Isso significa que cada requisição HTTP é independente das anteriores; o servidor não "lembra" quem você é ou o que você fez antes. Para superar essa limitação e permitir que as aplicações web mantenham um certo "estado" do usuário (como se ele está logado, quais itens estão no carrinho, suas preferências de idioma), os cookies foram criados. Eles fornecem um mecanismo para o servidor armazenar pequenas quantidades de dados no navegador do cliente e recuperá-los em visitas futuras.

> **Analogia:** Pense em um crachá de identificação que você recebe ao entrar em um evento. Você o usa e, a cada vez que precisa acessar uma área restrita, mostra o crachá. O crachá (cookie) não é o evento em si, mas contém informações que o evento (servidor) pode usar para reconhecer você e suas permissões em diferentes momentos.

### 10.1.1. Criando e Lendo Cookies

**Teoria:**

Para criar um cookie em PHP, você usa a função `setcookie()`. Esta função deve ser chamada **antes de qualquer saída HTML** para o navegador, pois ela envia um cabeçalho HTTP. Para ler um cookie, você acessa o array superglobal `$_COOKIE`.

```php
setcookie(name, value, expire, path, domain, secure, httponly);
```

-   `name`: O nome do cookie (obrigatório).
-   `value`: O valor do cookie (obrigatório).
-   `expire`: O tempo de expiração do cookie (timestamp Unix). Se omitido ou 0, o cookie expira quando o navegador é fechado (cookie de sessão).
-   `path`: O caminho no servidor onde o cookie estará disponível. `/` significa que estará disponível em todo o domínio.
-   `domain`: O domínio para o qual o cookie é válido.
-   `secure`: Se `true`, o cookie só será enviado por conexões HTTPS.
-   `httponly`: Se `true`, o cookie não será acessível via JavaScript, aumentando a segurança contra ataques XSS.

**Código:**

Crie um arquivo `cookies.php` na pasta `modulo_10`:

```php
<?php
    // 1. Criando um cookie
    // O cookie 'nome_usuario' com valor 'Visitante' expira em 1 hora
    setcookie("nome_usuario", "Visitante", time() + 3600, "/");

    // 2. Criando um cookie com mais opções (expira em 1 dia, apenas HTTPS, não acessível por JS)
    setcookie("preferencia_tema", "dark", time() + (86400 * 1), "/", "", true, true);

    echo "<h1>Gerenciamento de Cookies</h1>";

    // 3. Lendo cookies
    if (isset($_COOKIE["nome_usuario"])) {
        echo "<p>Bem-vindo(a) de volta, " . htmlspecialchars($_COOKIE["nome_usuario"]) . "!</p>";
    } else {
        echo "<p>Olá, parece que você é um novo visitante ou seu cookie expirou.</p>";
    }

    if (isset($_COOKIE["preferencia_tema"])) {
        echo "<p>Sua preferência de tema é: " . htmlspecialchars($_COOKIE["preferencia_tema"]) . "</p>";
    } else {
        echo "<p>Nenhuma preferência de tema definida.</p>";
    }

    echo "<h2>Todos os Cookies Atuais:</h2>";
    echo "<pre>";
    print_r($_COOKIE);
    echo "</pre>";
?>
```

**Explicação Linha a Linha:**

-   `setcookie("nome_usuario", "Visitante", time() + 3600, "/");`: Cria um cookie chamado `nome_usuario` com o valor `Visitante`. `time() + 3600` define a expiração para 1 hora a partir do momento atual. `/` indica que o cookie é válido para todo o site.
-   `setcookie("preferencia_tema", "dark", time() + (86400 * 1), "", true, true);`: Cria um cookie `preferencia_tema` que expira em 1 dia (86400 segundos = 1 dia). Os parâmetros `true, true` indicam que ele só será enviado via HTTPS e não será acessível por JavaScript.
-   `if (isset($_COOKIE["nome_usuario"]))`: Verifica se o cookie `nome_usuario` existe no array `$_COOKIE`.
-   `htmlspecialchars($_COOKIE["nome_usuario"])`: É crucial usar `htmlspecialchars()` ao exibir dados de cookies (ou qualquer entrada do usuário) para prevenir ataques de Cross-Site Scripting (XSS).

> **Atenção:** A função `setcookie()` deve ser chamada antes de qualquer saída para o navegador (HTML, espaços em branco, etc.). Se você tentar chamar `setcookie()` após enviar qualquer conteúdo, receberá um erro de "Headers already sent".

### 10.1.2. Modificando e Excluindo Cookies

**Teoria:**

Para modificar um cookie, você simplesmente chama `setcookie()` novamente com o mesmo nome e um novo valor. Para excluir um cookie, você chama `setcookie()` com o mesmo nome e define o tempo de expiração para um valor no passado.

**Código:**

Crie um arquivo `modificar_excluir_cookies.php` na pasta `modulo_10`:

```php
<?php
    // Criar um cookie para demonstração (se ainda não existir)
    if (!isset($_COOKIE["contador_visitas"])) {
        setcookie("contador_visitas", 1, time() + 3600, "/");
        $visitas = 1;
    } else {
        // Modificar um cookie: incrementa o contador de visitas
        $visitas = $_COOKIE["contador_visitas"] + 1;
        setcookie("contador_visitas", $visitas, time() + 3600, "/");
    }

    echo "<h1>Modificando e Excluindo Cookies</h1>";
    echo "<p>Você visitou esta página " . htmlspecialchars($visitas) . " vezes.</p>";

    // Excluir um cookie
    // Para excluir, defina o tempo de expiração para um valor no passado
    if (isset($_GET["excluir_cookie"]) && $_GET["excluir_cookie"] == "true") {
        setcookie("nome_usuario", "", time() - 3600, "/"); // Expira no passado
        echo "<p style=\"color: green;\">Cookie 'nome_usuario' excluído com sucesso!</p>";
        // Para ver o efeito, você precisará recarregar a página ou navegar para outra.
    }

    echo "<p><a href=\"modificar_excluir_cookies.php?excluir_cookie=true\">Excluir Cookie 'nome_usuario'</a></p>";
    echo "<p><a href=\"modificar_excluir_cookies.php\">Recarregar Página</a></p>";

    echo "<h2>Cookies Atuais:</h2>";
    echo "<pre>";
    print_r($_COOKIE);
    echo "</pre>";
?>
```

**Explicação Linha a Linha:**

-   O primeiro bloco `if/else` verifica se o cookie `contador_visitas` existe. Se não, ele é criado com valor 1. Se existe, seu valor é incrementado e o cookie é redefinido com o novo valor e o mesmo tempo de expiração.
-   Para excluir, `setcookie("nome_usuario", "", time() - 3600, "/");` define o valor como vazio e a expiração para uma hora no passado. Isso instrui o navegador a remover o cookie.

> **Dica:** Cookies são armazenados no navegador do cliente e podem ser inspecionados e até modificados pelo usuário. Nunca armazene informações sensíveis (como senhas) diretamente em cookies. Para dados sensíveis, use sessões.

## 10.2. Sessões

Sessões são um mecanismo para armazenar informações de usuário no servidor, tornando-as disponíveis em várias páginas de um site. Ao contrário dos cookies, que armazenam dados no cliente, as sessões armazenam dados no servidor e usam um cookie de sessão (geralmente com um ID de sessão único) para identificar o usuário.

### Por que as Sessões existem?

As sessões existem para fornecer um método seguro e confiável de manter o estado do usuário entre múltiplas requisições, sem depender da integridade dos dados no lado do cliente (como nos cookies). Como os dados da sessão são armazenados no servidor, eles são menos suscetíveis a manipulações maliciosas pelo usuário. Isso é crucial para funcionalidades como:

-   **Autenticação de Usuário:** Manter o usuário logado enquanto ele navega pelo site.
-   **Carrinhos de Compra:** Armazenar os itens que o usuário adicionou ao carrinho.
-   **Personalização:** Lembrar as preferências do usuário para a sessão atual.

> **Analogia:** Pense em um armário com chave em um clube. Quando você entra, recebe uma chave (ID de sessão) para um armário (espaço de sessão no servidor). Você guarda seus pertences (dados da sessão) no armário. A chave (cookie de sessão) é pequena e não contém seus pertences, mas permite que você acesse o armário a qualquer momento. Ao sair do clube (sessão expira), seus pertences são removidos do armário.

### 10.2.1. Iniciando e Usando Sessões

**Teoria:**

Para usar sessões em PHP, você deve iniciar a sessão em cada página onde deseja acessar ou armazenar dados de sessão. Isso é feito com a função `session_start()`. Esta função também deve ser chamada **antes de qualquer saída HTML**.

Os dados da sessão são armazenados no array superglobal `$_SESSION`.

**Código:**

Crie um arquivo `sessoes.php` na pasta `modulo_10`:

```php
<?php
    session_start(); // Inicia a sessão

    echo "<h1>Gerenciamento de Sessões</h1>";

    // 1. Armazenando dados na sessão
    if (!isset($_SESSION["contador_pagina"])) {
        $_SESSION["contador_pagina"] = 1;
    } else {
        $_SESSION["contador_pagina"]++;
    }

    echo "<p>Você visitou esta página " . htmlspecialchars($_SESSION["contador_pagina"]) . " vezes nesta sessão.</p>";

    // 2. Armazenando mais dados
    $_SESSION["usuario_logado"] = "admin";
    $_SESSION["carrinho"] = [
        "produto_id" => 101,
        "quantidade" => 2,
        "preco" => 49.99
    ];

    echo "<p>Usuário logado: " . htmlspecialchars($_SESSION["usuario_logado"]) . "</p>";
    echo "<p>Itens no carrinho: " . htmlspecialchars($_SESSION["carrinho"]["quantidade"]) . "</p>";

    echo "<h2>Dados da Sessão Atuais:</h2>";
    echo "<pre>";
    print_r($_SESSION);
    echo "</pre>";

    echo "<p><a href=\"sessoes_outra_pagina.php\">Ir para outra página</a></p>";
?>
```

Crie um arquivo `sessoes_outra_pagina.php` na mesma pasta `modulo_10`:

```php
<?php
    session_start(); // Inicia a sessão para acessar os dados

    echo "<h1>Outra Página</h1>";

    if (isset($_SESSION["usuario_logado"])) {
        echo "<p>Bem-vindo(a) de volta, " . htmlspecialchars($_SESSION["usuario_logado"]) . "!</p>";
        echo "<p>Você visitou a página anterior " . htmlspecialchars($_SESSION["contador_pagina"]) . " vezes.</p>
";
        echo "<p>Item no carrinho: Produto ID " . htmlspecialchars($_SESSION["carrinho"]["produto_id"]) . ", Quantidade: " . htmlspecialchars($_SESSION["carrinho"]["quantidade"]) . "</p>";
    } else {
        echo "<p>Você não está logado(a) ou a sessão expirou.</p>";
    }

    echo "<h2>Dados da Sessão Atuais:</h2>";
    echo "<pre>";
    print_r($_SESSION);
    echo "</pre>";

    echo "<p><a href=\"sessoes.php\">Voltar para a página principal</a></p>";
    echo "<p><a href=\"sessoes_destruir.php\">Destruir Sessão</a></p>";
?>
```

**Explicação Linha a Linha:**

-   `session_start();`: Essencial em ambas as páginas para iniciar ou retomar a sessão.
-   `$_SESSION["contador_pagina"] = 1;`: Armazena um valor na sessão. Se a chave não existe, ela é criada.
-   `$_SESSION["contador_pagina"]++;`: Incrementa o valor armazenado na sessão.
-   Os dados armazenados em `$_SESSION` na primeira página (`sessoes.php`) estão disponíveis na segunda página (`sessoes_outra_pagina.php`) porque ambas iniciaram a mesma sessão.

### 10.2.2. Destruindo Sessões

**Teoria:**

Quando um usuário faz logout ou a sessão não é mais necessária, é importante destruí-la para liberar recursos do servidor e por segurança. Você pode remover variáveis individuais da sessão ou destruir a sessão completamente.

-   **`unset($_SESSION['chave'])`:** Remove uma variável específica da sessão.
-   **`session_unset()`:** Remove todas as variáveis registradas em uma sessão.
-   **`session_destroy()`:** Destrói todos os dados registrados em uma sessão. Isso também remove o cookie de sessão do navegador.

**Código:**

Crie um arquivo `sessoes_destruir.php` na pasta `modulo_10`:

```php
<?php
    session_start(); // Inicia a sessão para poder destruí-la

    echo "<h1>Destruindo Sessão</h1>";

    if (isset($_SESSION["usuario_logado"])) {
        echo "<p>Usuário logado antes da destruição: " . htmlspecialchars($_SESSION["usuario_logado"]) . "</p>";
    }

    // 1. Remover uma variável específica
    unset($_SESSION["carrinho"]);
    echo "<p>Variável 'carrinho' removida da sessão.</p>";

    // 2. Remover todas as variáveis da sessão
    session_unset();
    echo "<p>Todas as variáveis da sessão foram removidas.</p>";

    // 3. Destruir a sessão completamente
    session_destroy();
    echo "<p>Sessão completamente destruída.</p>";

    echo "<h2>Dados da Sessão Após Destruição:</h2>";
    echo "<pre>";
    print_r($_SESSION); // Deve estar vazio
    echo "</pre>";

    echo "<p><a href=\"sessoes.php\">Voltar para a página principal (nova sessão)</a></p>";
?>
```

**Explicação Linha a Linha:**

-   `unset($_SESSION["carrinho"]);`: Remove apenas a variável `carrinho` da sessão.
-   `session_unset();`: Esvazia o array `$_SESSION`, removendo todas as variáveis de sessão, mas a sessão em si ainda existe.
-   `session_destroy();`: Destrói o arquivo de sessão no servidor e envia um cabeçalho para o navegador para remover o cookie de sessão. Após isso, `$_SESSION` estará vazio e uma nova sessão será iniciada na próxima requisição.

> **Dica:** Para uma segurança extra, especialmente em sistemas de login, é uma boa prática regenerar o ID da sessão (`session_regenerate_id(true);`) após um login bem-sucedido. Isso ajuda a prevenir ataques de fixação de sessão.

## 10.3. Configurações de Sessão e Segurança

As sessões e cookies são poderosas, mas também representam pontos de vulnerabilidade se não forem configurados e usados corretamente. O PHP oferece diversas configurações para aumentar a segurança.

### Por que as configurações de sessão e segurança existem?

As configurações de sessão e segurança existem para proteger as aplicações web contra ataques comuns que exploram vulnerabilidades nesses mecanismos. Sem as devidas precauções, um atacante pode sequestrar a sessão de um usuário (session hijacking), forçar um usuário a usar um ID de sessão específico (session fixation), ou acessar informações sensíveis. Essas configurações permitem que os desenvolvedores ajustem o comportamento das sessões e cookies para minimizar esses riscos, garantindo a integridade e a confidencialidade dos dados do usuário.

> **Analogia:** Se a sessão é o armário com chave, as configurações de segurança são como as medidas de segurança do clube: câmeras, seguranças, chaves que mudam frequentemente, para garantir que apenas você possa acessar seu armário e que ninguém possa roubar sua chave ou forçar você a usar uma chave falsa.

**Teoria:**

Você pode configurar o comportamento das sessões e cookies no arquivo `php.ini` ou usando a função `ini_set()` no seu script (antes de `session_start()`).

**Configurações Importantes:**

-   **`session.cookie_lifetime`**: Tempo de vida do cookie de sessão em segundos. `0` significa que expira ao fechar o navegador.
-   **`session.gc_maxlifetime`**: Tempo em segundos após o qual os dados de sessão armazenados no servidor serão considerados "lixo" e potencialmente limpos. Deve ser maior ou igual a `session.cookie_lifetime`.
-   **`session.cookie_secure`**: Se `true`, o cookie de sessão só será enviado via HTTPS.
-   **`session.cookie_httponly`**: Se `true`, o cookie de sessão não será acessível via JavaScript.
-   **`session.use_strict_mode`**: Se `true`, o PHP não aceitará IDs de sessão não inicializados, prevenindo ataques de fixação de sessão.
-   **`session.name`**: O nome do cookie de sessão (padrão é `PHPSESSID`). Mudar isso pode dificultar a identificação do cookie por atacantes.

**Código:**

Crie um arquivo `sessoes_seguranca.php` na pasta `modulo_10`:

```php
<?php
    // Configurações de segurança (devem ser feitas antes de session_start())
    ini_set('session.cookie_lifetime', 0); // Cookie expira ao fechar o navegador
    ini_set('session.gc_maxlifetime', 1440); // Dados da sessão no servidor expiram em 24 minutos (1440 segundos)
    ini_set('session.cookie_secure', 1); // Apenas HTTPS
    ini_set('session.cookie_httponly', 1); // Não acessível por JavaScript
    ini_set('session.use_strict_mode', 1); // Previne fixação de sessão
    // ini_set('session.name', 'MEUSESSID'); // Opcional: mudar o nome do cookie de sessão

    session_start();

    echo "<h1>Configurações de Segurança de Sessão</h1>";

    if (!isset($_SESSION["login_time"])) {
        $_SESSION["login_time"] = time();
        $_SESSION["user_agent"] = $_SERVER["HTTP_USER_AGENT"];
        echo "<p>Sessão iniciada com sucesso!</p>";
    } else {
        // Verificações de segurança adicionais
        if ($_SESSION["user_agent"] !== $_SERVER["HTTP_USER_AGENT"]) {
            // Possível sequestro de sessão: User-Agent mudou
            session_unset();
            session_destroy();
            echo "<p style=\"color: red;\">Atenção: Atividade suspeita detectada! Sessão destruída.</p>";
            exit();
        }

        // Regenerar ID da sessão periodicamente para prevenir fixação de sessão
        if (time() - $_SESSION["login_time"] > 300) { // Regenerar a cada 5 minutos
            session_regenerate_id(true);
            $_SESSION["login_time"] = time(); // Atualiza o tempo da última regeneração
            echo "<p style=\"color: blue;\">ID da sessão regenerado por segurança.</p>";
        }

        echo "<p>Sessão ativa. Último login: " . date('H:i:s', $_SESSION["login_time"]) . "</p>";
    }

    echo "<h2>Dados da Sessão:</h2>";
    echo "<pre>";
    print_r($_SESSION);
    echo "</pre>";

    echo "<p><a href=\"sessoes_seguranca.php\">Recarregar para testar regeneração/segurança</a></p>";
?>
```

**Explicação Linha a Linha:**

-   `ini_set(...)`: Define as configurações de sessão. É crucial que isso seja feito antes de `session_start()`.
-   `session.cookie_secure = 1`: Garante que o cookie de sessão só seja enviado por HTTPS. Essencial em produção.
-   `session.cookie_httponly = 1`: Impede que JavaScript acesse o cookie de sessão, mitigando XSS.
-   `session.use_strict_mode = 1`: Força o PHP a usar apenas IDs de sessão gerados pelo servidor, prevenindo que um atacante force um ID de sessão conhecido.
-   `$_SESSION["user_agent"] = $_SERVER["HTTP_USER_AGENT"];`: Armazena o User-Agent do navegador na sessão. Se ele mudar durante a sessão, pode indicar um sequestro.
-   `session_regenerate_id(true);`: Gera um novo ID de sessão e exclui o antigo. O `true` garante que o cookie antigo seja removido do cliente. Isso deve ser feito periodicamente e após o login para prevenir fixação de sessão.

## 10.4. Exercícios

### Exercícios Guiados

1.  **Contador de Visitas com Cookie:**
    - Crie um arquivo `contador_cookie.php`.
    - Implemente um contador de visitas que use um cookie para armazenar o número de vezes que o usuário acessou a página.
    - O cookie deve expirar em 24 horas.
    - Exiba a mensagem: "Você visitou esta página [X] vezes."
    - Adicione um link para "Resetar Contador" que exclua o cookie.
    - **Gabarito Comentado:** (Disponível no Apêndice)

2.  **Preferência de Idioma com Sessão:**
    - Crie dois arquivos: `index.php` e `pagina_idioma.php`.
    - Em `index.php`, permita que o usuário escolha um idioma (Português ou Inglês) através de um formulário ou links.
    - Armazene a escolha do idioma em uma variável de sessão (`$_SESSION['idioma']`).
    - Em `pagina_idioma.php`, exiba uma mensagem de boas-vindas no idioma escolhido (ex: "Bem-vindo!" ou "Welcome!").
    - **Gabarito Comentado:** (Disponível no Apêndice)

### Exercícios Propostos

1.  **Sistema de Login Simples (sem banco de dados):**
    - Crie três arquivos: `login.php`, `dashboard.php` e `logout.php`.
    - Em `login.php`, crie um formulário com campos `usuario` e `senha`.
    - Se o usuário e senha forem "admin" e "123" (hardcoded para este exercício), armazene o nome de usuário na sessão e redirecione para `dashboard.php`.
    - Em `dashboard.php`, verifique se o usuário está logado (se `$_SESSION['usuario']` existe). Se sim, exiba "Bem-vindo, [usuário]!" e um link para `logout.php`. Se não, redirecione para `login.php`.
    - Em `logout.php`, destrua a sessão e redirecione para `login.php`.
    - Implemente as configurações de segurança de sessão aprendidas.

2.  **Carrinho de Compras Básico (em sessão):**
    - Crie dois arquivos: `produtos.php` e `carrinho.php`.
    - Em `produtos.php`, liste alguns produtos (nome, preço) e botões "Adicionar ao Carrinho".
    - Ao clicar em "Adicionar", adicione o produto (ou apenas seu ID e quantidade) a um array na sessão (`$_SESSION['carrinho']`).
    - Em `carrinho.php`, exiba os itens atualmente no carrinho, o total e um botão "Esvaziar Carrinho" (que limpa a variável de sessão `carrinho`).

### Desafio

1.  **Personalização de Tema com Cookie e Sessão:**
    - Crie um arquivo `index.php`.
    - Permita que o usuário escolha um tema (claro/escuro) através de um formulário ou links.
    - A preferência de tema deve ser armazenada em um **cookie** com longa duração (ex: 30 dias).
    - Além disso, para a sessão atual, o tema escolhido deve ser armazenado também na **sessão**.
    - Se o usuário já tiver um cookie de tema, use-o como padrão. Se ele mudar o tema na sessão, essa mudança deve ser prioritária para a sessão atual, mas também deve atualizar o cookie.
    - Aplique uma classe CSS ao `<body>` com base no tema escolhido (ex: `<body class="dark-theme">`).

## 10.5. Projeto Prático do Módulo: Sistema de Autenticação Simplificado

**Objetivo:** Desenvolver um sistema de autenticação básico com funcionalidades de login e logout, utilizando sessões para manter o estado do usuário.

**Requisitos:**

1.  Crie os seguintes arquivos:
    -   `index.php`: Página inicial, exibe links para login/dashboard/logout.
    -   `login.php`: Formulário de login.
    -   `dashboard.php`: Página restrita, acessível apenas após o login.
    -   `logout.php`: Processa o logout e destrói a sessão.
    -   `functions.php`: Arquivo para funções auxiliares (ex: `isLoggedIn()`, `redirect()`).
2.  Utilize sessões para gerenciar o estado de login do usuário.
3.  As credenciais de login (usuário: `admin`, senha: `12345`) podem ser hardcoded por enquanto.
4.  Implemente as seguintes funcionalidades:
    -   **Login:** Formulário para usuário e senha. Se as credenciais estiverem corretas, armazene o nome de usuário na sessão e redirecione para `dashboard.php`. Caso contrário, exiba uma mensagem de erro.
    -   **Dashboard:** Exiba uma mensagem de boas-vindas com o nome de usuário. Se o usuário não estiver logado, redirecione-o para `login.php`.
    -   **Logout:** Destrua a sessão e redirecione para `index.php`.
    -   **Proteção de Páginas:** Garanta que `dashboard.php` só seja acessível por usuários logados.
5.  Aplique as configurações de segurança de sessão aprendidas (httponly, secure, strict_mode, regeneração de ID).
6.  Utilize CSS básico para estilizar as páginas.

**Passos Sugeridos:**

1.  Crie uma nova pasta `projeto_modulo_10`.
2.  Crie os arquivos `index.php`, `login.php`, `dashboard.php`, `logout.php` e `functions.php`.
3.  Em `functions.php`, crie funções como `isLoggedIn()` (verifica se `$_SESSION['username']` existe) e `redirect($url)`.
4.  Em cada arquivo, inicie a sessão com `session_start()` e as configurações de segurança.
5.  Implemente o formulário de login em `login.php` e a lógica de verificação de credenciais.
6.  Em `dashboard.php`, use `isLoggedIn()` para proteger a página.
7.  Em `logout.php`, chame `session_destroy()` e redirecione.
8.  Adicione links de navegação entre as páginas.

## 10.6. Resumo do Módulo

Neste módulo, você dominou os conceitos e a aplicação de **cookies** e **sessões**, ferramentas indispensáveis para gerenciar o estado do usuário em aplicações web PHP. Aprendemos que os cookies são pequenos arquivos armazenados no navegador do cliente, ideais para informações não sensíveis e persistência de longo prazo, e como criá-los, lê-los, modificá-los e excluí-los usando `setcookie()` e o array `$_COOKIE`.

Em contraste, as sessões armazenam dados no servidor, oferecendo uma solução mais segura para informações sensíveis e mantendo o estado do usuário entre múltiplas requisições. Vimos como iniciar sessões com `session_start()`, armazenar e acessar dados através do array `$_SESSION`, e como destruir sessões com `session_unset()` e `session_destroy()`.

Finalmente, exploramos as **configurações de segurança** para sessões e cookies, entendendo a importância de `httponly`, `secure`, `use_strict_mode` e a regeneração de IDs de sessão para proteger contra ataques como sequestro e fixação de sessão. Com este conhecimento, você está apto(a) a construir aplicações PHP que oferecem uma experiência de usuário personalizada e segura, mantendo o estado de forma eficiente e protegida.

## 10.7. Checklist de Aprendizagem

Ao final deste módulo, você deve ser capaz de:

-   [ ] Explicar a diferença entre cookies e sessões e quando usar cada um.
-   [ ] Criar cookies usando `setcookie()` com diferentes opções (expiração, path, domain, secure, httponly).
-   [ ] Ler dados de cookies usando o array superglobal `$_COOKIE`.
-   [ ] Modificar e excluir cookies.
-   [ ] Iniciar sessões usando `session_start()`.
-   [ ] Armazenar e acessar dados na sessão usando o array superglobal `$_SESSION`.
-   [ ] Remover variáveis de sessão com `unset()` e `session_unset()`.
-   [ ] Destruir sessões completamente com `session_destroy()`.
-   [ ] Aplicar configurações de segurança de sessão (ex: `session.cookie_httponly`, `session.cookie_secure`, `session.use_strict_mode`).
-   [ ] Regenerar IDs de sessão para prevenir ataques de fixação de sessão.
-   [ ] Implementar um sistema de autenticação básico usando sessões.

---

### Referências

[1] PHP.net. *Cookies*. Disponível em: [https://www.php.net/manual/en/features.cookies.php](https://www.php.net/manual/en/features.cookies.php). Acesso em: 02 jul. 2026.
[2] PHP.net. *Sessions*. Disponível em: [https://www.php.net/manual/en/features.sessions.php](https://www.php.net/manual/en/features.sessions.php). Acesso em: 02 jul. 2026.
[3] OWASP. *Session Management Cheat Sheet*. Disponível em: [https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html). Acesso em: 02 jul. 2026.
# Módulo 11: Introdução a Banco de Dados com MySQL e PDO

Até agora, nossas aplicações PHP têm trabalhado com dados que são perdidos assim que o script termina de executar ou a sessão expira. Para construir aplicações web dinâmicas e persistentes, como sistemas de cadastro, blogs ou lojas virtuais, precisamos de um lugar para armazenar dados de forma duradoura. É aqui que os **bancos de dados** entram em cena. Neste módulo, você aprenderá os conceitos fundamentais de bancos de dados, como interagir com o MySQL usando PHP através da extensão PDO (PHP Data Objects), e como realizar as operações básicas de CRUD (Create, Read, Update, Delete).

## 11.1. O que são Bancos de Dados?

Um banco de dados é um sistema organizado para armazenar, gerenciar e recuperar grandes volumes de dados de forma eficiente e segura. Ele permite que as aplicações armazenem informações de forma persistente, ou seja, os dados não são perdidos quando o programa é encerrado.

### Por que os Bancos de Dados existem?

Os bancos de dados existem para resolver o problema da persistência e organização de dados. Sem eles, teríamos que armazenar todas as informações em arquivos de texto simples ou arrays em memória, o que seria inviável para grandes volumes de dados, propenso a erros, lento para buscar informações e difícil de manter a integridade. Bancos de dados fornecem:

-   **Persistência:** Os dados são armazenados de forma duradoura.
-   **Organização:** Os dados são estruturados em tabelas, facilitando a recuperação e o relacionamento.
-   **Integridade:** Regras garantem que os dados sejam consistentes e válidos.
-   **Segurança:** Controle de acesso e permissões para proteger informações sensíveis.
-   **Eficiência:** Mecanismos otimizados para buscar e manipular grandes volumes de dados rapidamente.

> **Analogia:** Pense em um arquivo de uma grande empresa. Em vez de ter pilhas de papéis desorganizados em caixas (arquivos de texto simples), o banco de dados é como um sistema de arquivamento moderno, com pastas, etiquetas, índices e um bibliotecário (o Sistema Gerenciador de Banco de Dados - SGBD) que sabe exatamente onde cada documento está e como recuperá-lo rapidamente.

### 11.1.1. SGBD e MySQL

Um **Sistema Gerenciador de Banco de Dados (SGBD)** é um software que permite aos usuários e aplicações interagir com um banco de dados. Ele é responsável por criar, manter e manipular os dados. Existem diversos SGBDs, como MySQL, PostgreSQL, SQL Server, Oracle, SQLite, entre outros.

**MySQL** é um dos SGBDs relacionais mais populares do mundo. É de código aberto, robusto, rápido e amplamente utilizado em aplicações web, incluindo muitas das maiores empresas da internet. Ele organiza os dados em tabelas, que são compostas por linhas (registros) e colunas (campos).

**Tabela de Exemplo: `usuarios`**

| id (INT) | nome (VARCHAR) | email (VARCHAR)        | data_cadastro (DATETIME) |
| :------- | :------------- | :--------------------- | :----------------------- |
| 1        | Ana Silva      | ana@example.com        | 2023-01-15 10:30:00      |
| 2        | Bruno Costa    | bruno@example.com      | 2023-02-20 14:00:00      |
| 3        | Carla Souza    | carla@example.com      | 2023-03-10 09:15:00      |

-   **Tabela:** Uma coleção de dados relacionados, organizada em linhas e colunas.
-   **Coluna (Campo):** Representa um atributo específico dos dados (ex: `nome`, `email`). Cada coluna tem um tipo de dado (ex: `INT`, `VARCHAR`, `DATETIME`).
-   **Linha (Registro):** Representa uma única entrada de dados na tabela (ex: os dados completos de um usuário).
-   **Chave Primária (`id`):** Uma coluna (ou conjunto de colunas) que identifica unicamente cada linha na tabela. É essencial para referenciar registros de forma consistente.

## 11.2. Introdução ao SQL

**SQL (Structured Query Language)** é a linguagem padrão para interagir com bancos de dados relacionais. Com SQL, você pode criar tabelas, inserir dados, consultar informações, atualizar registros e excluir dados.

### Por que o SQL existe?

O SQL existe como uma linguagem universal para comunicação com SGBDs. Em vez de cada SGBD ter sua própria linguagem proprietária, o SQL oferece uma interface padronizada. Isso permite que desenvolvedores aprendam uma única linguagem para interagir com diferentes sistemas de banco de dados (com pequenas variações). Ele é declarativo, o que significa que você descreve *o que* você quer, e o SGBD descobre *como* obter ou manipular esses dados de forma eficiente.

> **Analogia:** O SQL é como o inglês no mundo dos negócios internacionais. É a língua franca que permite que pessoas de diferentes países (SGBDs) se comuniquem e entendam umas às outras, mesmo que falem outras línguas nativas.

### 11.2.1. Comandos Básicos (DML)

Vamos focar nos comandos DML (Data Manipulation Language), que são usados para manipular os dados dentro das tabelas.

-   **`SELECT`**: Usado para recuperar dados de uma ou mais tabelas.

    ```sql
    SELECT nome, email FROM usuarios WHERE id = 1;
    SELECT * FROM produtos WHERE preco > 50 ORDER BY nome ASC;
    ```

-   **`INSERT INTO`**: Usado para adicionar novas linhas (registros) a uma tabela.

    ```sql
    INSERT INTO usuarios (nome, email, data_cadastro) VALUES (
        'Daniel Lima', 'daniel@example.com', NOW()
    );
    ```

-   **`UPDATE`**: Usado para modificar dados existentes em uma tabela.

    ```sql
    UPDATE usuarios SET email = 'ana.silva@example.com' WHERE id = 1;
    ```

-   **`DELETE FROM`**: Usado para remover linhas (registros) de uma tabela.

    ```sql
    DELETE FROM usuarios WHERE id = 3;
    ```

## 11.3. Conectando ao MySQL com PDO

**PDO (PHP Data Objects)** é uma extensão do PHP que fornece uma interface leve e consistente para acessar bancos de dados. Ele oferece uma camada de abstração, o que significa que você pode usar o mesmo código PHP para se conectar a diferentes tipos de bancos de dados (MySQL, PostgreSQL, SQL Server, etc.), bastando mudar a string de conexão.

### Por que o PDO existe?

O PDO existe para padronizar a forma como o PHP interage com bancos de dados e para melhorar a segurança. Antes do PDO, existiam extensões específicas para cada banco (ex: `mysql_` para MySQL, `pg_` para PostgreSQL). Isso tornava o código menos portátil e mais propenso a vulnerabilidades de segurança, como injeção de SQL. O PDO oferece:

-   **Abstração:** Uma API unificada para diferentes SGBDs.
-   **Segurança:** Suporte nativo a *prepared statements*, que são a principal defesa contra injeção de SQL.
-   **Orientação a Objetos:** Uma interface orientada a objetos para trabalhar com o banco de dados.
-   **Tratamento de Erros:** Mecanismos robustos para lidar com erros de banco de dados.

> **Analogia:** O PDO é como um adaptador universal de tomadas. Em vez de ter um adaptador diferente para cada tipo de tomada (banco de dados), você tem um único adaptador (PDO) que funciona com a maioria delas, e você só precisa mudar a ponta que se conecta à parede (a string de conexão).

### 11.3.1. Configuração do XAMPP e Criação do Banco de Dados

Antes de começar a codificar, precisamos garantir que o MySQL esteja funcionando no XAMPP e criar um banco de dados e uma tabela para nossos exemplos.

1.  **Inicie o Apache e o MySQL no XAMPP Control Panel.**
2.  **Acesse o phpMyAdmin:** Abra seu navegador e digite `http://localhost/phpmyadmin/`. Esta é uma interface web para gerenciar seus bancos de dados MySQL.
3.  **Crie um novo banco de dados:**
    -   No phpMyAdmin, clique em "Novo" no menu lateral esquerdo.
    -   Dê um nome ao banco de dados, por exemplo, `apostila_php`.
    -   Escolha a codificação `utf8mb4_unicode_ci` (para suporte a caracteres especiais e emojis).
    -   Clique em "Criar".
4.  **Crie uma tabela `usuarios`:**
    -   Com o banco de dados `apostila_php` selecionado, clique na aba "SQL".
    -   Execute o seguinte comando SQL para criar a tabela `usuarios`:

    ```sql
    CREATE TABLE usuarios (
        id INT AUTO_INCREMENT PRIMARY KEY,
        nome VARCHAR(100) NOT NULL,
        email VARCHAR(100) NOT NULL UNIQUE,
        senha VARCHAR(255) NOT NULL,
        data_cadastro DATETIME DEFAULT CURRENT_TIMESTAMP
    );
    ```

    -   **Explicação do SQL:**
        -   `id INT AUTO_INCREMENT PRIMARY KEY`: Coluna para o ID do usuário, inteiro, auto-incrementável (gera um número único automaticamente) e chave primária (identificador único para cada registro).
        -   `nome VARCHAR(100) NOT NULL`: Nome do usuário, string de até 100 caracteres, não pode ser nulo.
        -   `email VARCHAR(100) NOT NULL UNIQUE`: E-mail do usuário, string de até 100 caracteres, não pode ser nulo e deve ser único (não pode haver dois usuários com o mesmo e-mail).
        -   `senha VARCHAR(255) NOT NULL`: Senha do usuário, string de até 255 caracteres (para armazenar senhas hash, que são mais longas), não pode ser nulo.
        -   `data_cadastro DATETIME DEFAULT CURRENT_TIMESTAMP`: Data e hora do cadastro, com valor padrão sendo a data e hora atuais.

### 11.3.2. Estabelecendo a Conexão

**Teoria:**

Para conectar ao banco de dados com PDO, você cria uma nova instância da classe `PDO`. O construtor `PDO` recebe a DSN (Data Source Name), nome de usuário e senha do banco de dados. É fundamental envolver a conexão em um bloco `try-catch` para lidar com possíveis erros de conexão.

**Código:**

Crie um arquivo `conexao_pdo.php` na pasta `modulo_11`:

```php
<?php
    $host = 'localhost';
    $db   = 'apostila_php';
    $user = 'root'; // Usuário padrão do MySQL no XAMPP
    $pass = '';     // Senha padrão do MySQL no XAMPP (vazia)
    $charset = 'utf8mb4';

    $dsn = "mysql:host=$host;dbname=$db;charset=$charset";
    $options = [
        PDO::ATTR_ERRMODE            => PDO::ERRMODE_EXCEPTION, // Lança exceções em caso de erro
        PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,       // Retorna resultados como array associativo
        PDO::ATTR_EMULATE_PREPARES   => false,                  // Desabilita emulação de prepared statements (melhor segurança)
    ];

    try {
        $pdo = new PDO($dsn, $user, $pass, $options);
        echo "<p style=\"color: green;\">Conexão com o banco de dados estabelecida com sucesso!</p>";
    } catch (PDOException $e) {
        // Exibe o erro de conexão
        echo "<p style=\"color: red;\">Erro de conexão: " . $e->getMessage() . "</p>";
        // Em um ambiente de produção, você registraria o erro e exibiria uma mensagem genérica ao usuário.
        exit(); // Interrompe a execução do script
    }

    // A partir daqui, a variável $pdo contém o objeto de conexão com o banco de dados.
    // Você pode usá-lo para executar queries.
?>
```

**Explicação Linha a Linha:**

-   `$host`, `$db`, `$user`, `$pass`, `$charset`: Variáveis que armazenam as credenciais e configurações do banco de dados.
-   `$dsn = "mysql:host=$host;dbname=$db;charset=$charset";`: A DSN (Data Source Name) é uma string que especifica o tipo de banco de dados, o host, o nome do banco e o charset.
-   `$options`: Um array de opções para o PDO. `PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION` é crucial, pois faz com que o PDO lance exceções em caso de erro, permitindo que o bloco `catch` as capture. `PDO::FETCH_ASSOC` define o modo de busca padrão para retornar arrays associativos. `PDO::ATTR_EMULATE_PREPARES => false` é uma configuração de segurança importante.
-   `try { ... } catch (PDOException $e) { ... }`: Bloco `try-catch` para lidar com exceções. Se a conexão falhar, uma `PDOException` será lançada e capturada, exibindo uma mensagem de erro.
-   `$pdo = new PDO($dsn, $user, $pass, $options);`: Cria a instância do objeto PDO, estabelecendo a conexão.

## 11.4. Operações CRUD com PDO

CRUD é um acrônimo para as quatro operações básicas que podem ser realizadas em dados armazenados em um banco de dados: Create (Criar), Read (Ler), Update (Atualizar) e Delete (Excluir).

### Por que as operações CRUD existem?

As operações CRUD existem porque representam o ciclo de vida fundamental de qualquer dado em uma aplicação. Quase toda interação com um sistema de informação pode ser mapeada para uma dessas quatro operações. Elas fornecem um modelo conceitual simples e poderoso para projetar e implementar a lógica de persistência de dados, garantindo que as aplicações possam gerenciar informações de forma completa e consistente.

> **Analogia:** Pense em um sistema de gerenciamento de contatos. Você pode **criar** um novo contato, **ler** a lista de contatos, **atualizar** as informações de um contato existente e **excluir** um contato. Cada uma dessas ações corresponde a uma operação CRUD.

### 11.4.1. Create (Inserir Dados)

**Teoria:**

Para inserir dados, usamos o comando SQL `INSERT INTO`. Com PDO, é altamente recomendável usar **prepared statements** para inserir dados, pois eles protegem contra ataques de injeção de SQL. Prepared statements funcionam em duas etapas:

1.  **Preparar:** O comando SQL é enviado ao banco de dados com marcadores de posição (`?` ou `:nome`).
2.  **Executar:** Os valores são enviados separadamente para os marcadores de posição.

**Código:**

Crie um arquivo `crud_create.php` na pasta `modulo_11`:

```php
<?php
    require_once 'conexao_pdo.php'; // Inclui o arquivo de conexão

    echo "<h1>Inserindo Dados (CREATE)</h1>";

    // Dados do novo usuário
    $nome = "Novo Usuário";
    $email = "novo.usuario@example.com";
    $senha_pura = "senha123";
    $senha_hash = password_hash($senha_pura, PASSWORD_DEFAULT); // Sempre armazene senhas hash!

    try {
        // 1. Preparar a query SQL com marcadores de posição
        $stmt = $pdo->prepare("INSERT INTO usuarios (nome, email, senha) VALUES (:nome, :email, :senha)");

        // 2. Vincular os valores aos marcadores de posição
        $stmt->bindParam(':nome', $nome);
        $stmt->bindParam(':email', $email);
        $stmt->bindParam(':senha', $senha_hash);

        // 3. Executar a query
        $stmt->execute();

        echo "<p style=\"color: green;\">Usuário '" . htmlspecialchars($nome) . "' inserido com sucesso! ID: " . $pdo->lastInsertId() . "</p>";

        // Inserir outro usuário para ter mais dados
        $nome2 = "Outro Usuário";
        $email2 = "outro.usuario@example.com";
        $senha_hash2 = password_hash("outrasenha", PASSWORD_DEFAULT);

        $stmt->bindParam(':nome', $nome2);
        $stmt->bindParam(':email', $email2);
        $stmt->bindParam(':senha', $senha_hash2);
        $stmt->execute();
        echo "<p style=\"color: green;\">Usuário '" . htmlspecialchars($nome2) . "' inserido com sucesso! ID: " . $pdo->lastInsertId() . "</p>";

    } catch (PDOException $e) {
        echo "<p style=\"color: red;\">Erro ao inserir usuário: " . $e->getMessage() . "</p>";
    }
?>
```

**Explicação Linha a Linha:**

-   `require_once 'conexao_pdo.php';`: Inclui o arquivo que estabelece a conexão `$pdo`.
-   `password_hash($senha_pura, PASSWORD_DEFAULT);`: **Importante!** Nunca armazene senhas em texto puro. Use `password_hash()` para criar um hash seguro da senha.
-   `$stmt = $pdo->prepare("INSERT INTO ... VALUES (:nome, :email, :senha)");`: Prepara a query SQL. `:nome`, `:email`, `:senha` são marcadores de posição nomeados.
-   `$stmt->bindParam(':nome', $nome);`: Vincula a variável `$nome` ao marcador `:nome`. O PDO garante que o valor seja tratado corretamente, prevenindo injeção de SQL.
-   `$stmt->execute();`: Executa a query preparada com os valores vinculados.
-   `$pdo->lastInsertId();`: Retorna o ID do último registro inserido (útil para chaves primárias auto-incrementáveis).

### 11.4.2. Read (Ler Dados)

**Teoria:**

Para ler dados, usamos o comando SQL `SELECT`. Com PDO, você prepara a query, executa e então busca os resultados.

-   **`query()`:** Para queries simples que não envolvem entrada de usuário (e, portanto, não precisam de prepared statements).
-   **`prepare()` e `execute()`:** Para queries com parâmetros, usando prepared statements.
-   **`fetch()`:** Retorna a próxima linha de um conjunto de resultados como um array.
-   **`fetchAll()`:** Retorna todas as linhas de um conjunto de resultados como um array de arrays.

**Código:**

Crie um arquivo `crud_read.php` na pasta `modulo_11`:

```php
<?php
    require_once 'conexao_pdo.php';

    echo "<h1>Lendo Dados (READ)</h1>";

    try {
        // 1. Lendo todos os usuários (sem WHERE, sem parâmetros)
        echo "<h2>Todos os Usuários:</h2>";
        $stmt = $pdo->query("SELECT id, nome, email, data_cadastro FROM usuarios");
        $usuarios = $stmt->fetchAll();

        if ($usuarios) {
            echo "<table border=\"1\">";
            echo "<tr><th>ID</th><th>Nome</th><th>Email</th><th>Data Cadastro</th></tr>";
            foreach ($usuarios as $usuario) {
                echo "<tr>";
                echo "<td>" . htmlspecialchars($usuario["id"]) . "</td>";
                echo "<td>" . htmlspecialchars($usuario["nome"]) . "</td>";
                echo "<td>" . htmlspecialchars($usuario["email"]) . "</td>";
                echo "<td>" . htmlspecialchars($usuario["data_cadastro"]) . "</td>";
                echo "</tr>";
            }
            echo "</table>";
        } else {
            echo "<p>Nenhum usuário encontrado.</p>";
        }

        // 2. Lendo um usuário específico por ID (com prepared statement)
        echo "<h2>Usuário com ID = 1:</h2>";
        $id_busca = 1;
        $stmt = $pdo->prepare("SELECT id, nome, email FROM usuarios WHERE id = :id");
        $stmt->bindParam(':id', $id_busca, PDO::PARAM_INT); // PDO::PARAM_INT para inteiros
        $stmt->execute();
        $usuario_id1 = $stmt->fetch(); // fetch() para uma única linha

        if ($usuario_id1) {
            echo "<p>ID: " . htmlspecialchars($usuario_id1["id"]) . "</p>";
            echo "<p>Nome: " . htmlspecialchars($usuario_id1["nome"]) . "</p>";
            echo "<p>Email: " . htmlspecialchars($usuario_id1["email"]) . "</p>";
        } else {
            echo "<p>Usuário com ID " . htmlspecialchars($id_busca) . " não encontrado.</p>";
        }

    } catch (PDOException $e) {
        echo "<p style=\"color: red;\">Erro ao ler usuários: " . $e->getMessage() . "</p>";
    }
?>
```

**Explicação Linha a Linha:**

-   `$stmt = $pdo->query("SELECT ...");`: Para queries sem parâmetros, `query()` é suficiente. Retorna um objeto `PDOStatement`.
-   `$usuarios = $stmt->fetchAll();`: Busca todas as linhas do resultado e as retorna como um array de arrays associativos.
-   `$stmt = $pdo->prepare("SELECT ... WHERE id = :id");`: Para buscar um usuário específico, usamos `prepare()` com um marcador de posição.
-   `$stmt->bindParam(':id', $id_busca, PDO::PARAM_INT);`: Vincula o valor `$id_busca` ao marcador `:id`, especificando que é um inteiro (`PDO::PARAM_INT`).
-   `$usuario_id1 = $stmt->fetch();`: Busca apenas a próxima linha do resultado. Como esperamos apenas um usuário, `fetch()` é mais eficiente que `fetchAll()`.
-   `htmlspecialchars()`: Sempre use ao exibir dados do banco de dados no HTML para prevenir XSS.

### 11.4.3. Update (Atualizar Dados)

**Teoria:**

Para atualizar dados, usamos o comando SQL `UPDATE`. Assim como no `INSERT`, é fundamental usar prepared statements para garantir a segurança.

**Código:**

Crie um arquivo `crud_update.php` na pasta `modulo_11`:

```php
<?php
    require_once 'conexao_pdo.php';

    echo "<h1>Atualizando Dados (UPDATE)</h1>";

    // Dados para atualização
    $novo_email = "novo.email@example.com";
    $id_usuario_para_atualizar = 1;

    try {
        // 1. Preparar a query SQL
        $stmt = $pdo->prepare("UPDATE usuarios SET email = :email WHERE id = :id");

        // 2. Vincular os valores
        $stmt->bindParam(':email', $novo_email);
        $stmt->bindParam(':id', $id_usuario_para_atualizar, PDO::PARAM_INT);

        // 3. Executar a query
        $stmt->execute();

        $linhas_afetadas = $stmt->rowCount();

        if ($linhas_afetadas > 0) {
            echo "<p style=\"color: green;\">Usuário com ID " . htmlspecialchars($id_usuario_para_atualizar) . " atualizado com sucesso! Linhas afetadas: " . $linhas_afetadas . "</p>";
        } else {
            echo "<p style=\"color: orange;\">Nenhum usuário encontrado com ID " . htmlspecialchars($id_usuario_para_atualizar) . " ou nenhum dado foi alterado.</p>";
        }

    } catch (PDOException $e) {
        echo "<p style=\"color: red;\">Erro ao atualizar usuário: " . $e->getMessage() . "</p>";
    }

    // Opcional: Verificar o usuário atualizado
    echo "<h2>Usuário após atualização:</h2>";
    $stmt = $pdo->prepare("SELECT id, nome, email FROM usuarios WHERE id = :id");
    $stmt->bindParam(':id', $id_usuario_para_atualizar, PDO::PARAM_INT);
    $stmt->execute();
    $usuario_atualizado = $stmt->fetch();

    if ($usuario_atualizado) {
        echo "<p>ID: " . htmlspecialchars($usuario_atualizado["id"]) . "</p>";
        echo "<p>Nome: " . htmlspecialchars($usuario_atualizado["nome"]) . "</p>";
        echo "<p>Email: " . htmlspecialchars($usuario_atualizado["email"]) . "</p>";
    }
?>
```

**Explicação Linha a Linha:**

-   `$stmt = $pdo->prepare("UPDATE ... SET ... WHERE ...");`: Prepara a query `UPDATE` com marcadores de posição.
-   `$stmt->bindParam(':email', $novo_email);`: Vincula o novo e-mail.
-   `$stmt->bindParam(':id', $id_usuario_para_atualizar, PDO::PARAM_INT);`: Vincula o ID do usuário a ser atualizado.
-   `$stmt->rowCount();`: Retorna o número de linhas afetadas pela última operação SQL. Útil para verificar se a atualização realmente ocorreu.

### 11.4.4. Delete (Excluir Dados)

**Teoria:**

Para excluir dados, usamos o comando SQL `DELETE FROM`. Novamente, prepared statements são essenciais para a segurança.

**Código:**

Crie um arquivo `crud_delete.php` na pasta `modulo_11`:

```php
<?php
    require_once 'conexao_pdo.php';

    echo "<h1>Excluindo Dados (DELETE)</h1>";

    // ID do usuário para excluir
    $id_usuario_para_excluir = 2;

    try {
        // 1. Preparar a query SQL
        $stmt = $pdo->prepare("DELETE FROM usuarios WHERE id = :id");

        // 2. Vincular o valor
        $stmt->bindParam(':id', $id_usuario_para_excluir, PDO::PARAM_INT);

        // 3. Executar a query
        $stmt->execute();

        $linhas_afetadas = $stmt->rowCount();

        if ($linhas_afetadas > 0) {
            echo "<p style=\"color: green;\">Usuário com ID " . htmlspecialchars($id_usuario_para_excluir) . " excluído com sucesso! Linhas afetadas: " . $linhas_afetadas . "</p>";
        } else {
            echo "<p style=\"color: orange;\">Nenhum usuário encontrado com ID " . htmlspecialchars($id_usuario_para_excluir) . ".</p>";
        }

    } catch (PDOException $e) {
        echo "<p style=\"color: red;\">Erro ao excluir usuário: " . $e->getMessage() . "</p>";
    }

    // Opcional: Listar todos os usuários para confirmar a exclusão
    echo "<h2>Usuários restantes:</h2>";
    $stmt = $pdo->query("SELECT id, nome, email FROM usuarios");
    $usuarios_restantes = $stmt->fetchAll();

    if ($usuarios_restantes) {
        echo "<table border=\"1\">";
        echo "<tr><th>ID</th><th>Nome</th><th>Email</th></tr>";
        foreach ($usuarios_restantes as $usuario) {
            echo "<tr>";
            echo "<td>" . htmlspecialchars($usuario["id"]) . "</td>";
            echo "<td>" . htmlspecialchars($usuario["nome"]) . "</td>";
            echo "<td>" . htmlspecialchars($usuario["email"]) . "</td>";
            echo "</tr>";
        }
        echo "</table>";
    } else {
        echo "<p>Nenhum usuário restante.</p>";
    }
?>
```

**Explicação Linha a Linha:**

-   `$stmt = $pdo->prepare("DELETE FROM ... WHERE ...");`: Prepara a query `DELETE`.
-   `$stmt->bindParam(':id', $id_usuario_para_excluir, PDO::PARAM_INT);`: Vincula o ID do usuário a ser excluído.
-   `$stmt->execute();`: Executa a query.
-   `$stmt->rowCount();`: Retorna o número de linhas afetadas pela exclusão.

## 11.5. Prepared Statements e Segurança

**Prepared Statements** são a técnica mais importante para proteger suas aplicações contra **injeção de SQL**. A injeção de SQL ocorre quando um atacante insere código SQL malicioso em uma entrada de usuário, fazendo com que o banco de dados execute comandos não intencionais.

### Por que os Prepared Statements existem?

Prepared statements existem para separar o código SQL da entrada de dados. Em vez de construir uma query SQL concatenando strings (o que é perigoso), você envia a estrutura da query ao banco de dados primeiro, com marcadores de posição para os dados. Em seguida, você envia os dados separadamente. O banco de dados sabe que os dados são apenas dados, e não parte do código SQL, e os trata como tal, neutralizando qualquer tentativa de injeção. Isso é uma camada de segurança fundamental para qualquer aplicação que interaja com um banco de dados.

> **Analogia:** Pense em um formulário de pedido. Se você escreve o pedido diretamente em um pedaço de papel e o entrega ao cozinheiro, ele pode interpretar qualquer coisa que você escreveu como parte da receita. Mas se você preenche um formulário padronizado com campos específicos (prepared statement), o cozinheiro sabe que o que está no campo "ingrediente" é um ingrediente, e não uma instrução para mudar a receita inteira.

**Teoria:**

O PDO, quando configurado com `PDO::ATTR_EMULATE_PREPARES => false`, usa prepared statements reais do banco de dados. Isso significa que a query é compilada uma vez e pode ser executada várias vezes com diferentes parâmetros, o que também pode melhorar o desempenho.

**Exemplo de Código Vulnerável (NÃO FAÇA ISSO!):**

```php
// ESTE CÓDIGO É VULNERÁVEL À INJEÇÃO DE SQL - APENAS PARA DEMONSTRAÇÃO
$email_digitado = "' OR '1'='1"; // Entrada maliciosa
$sql_vulneravel = "SELECT * FROM usuarios WHERE email = '" . $email_digitado . "'";
// A query final seria: SELECT * FROM usuarios WHERE email = '' OR '1'='1'
// Isso retornaria TODOS os usuários, ignorando a senha!
```

**Exemplo de Código Seguro (com Prepared Statement - JÁ VISTO):**

```php
$email_digitado = "' OR '1'='1"; // Entrada maliciosa
$stmt = $pdo->prepare("SELECT * FROM usuarios WHERE email = :email");
$stmt->bindParam(':email', $email_digitado);
$stmt->execute();
// O banco de dados trata "' OR '1'='1" como um valor de string, não como código SQL.
```

## 11.6. Exercícios

### Exercícios Guiados

1.  **Listar Produtos:**
    - Crie um banco de dados `loja` e uma tabela `produtos` com colunas `id`, `nome`, `preco`, `estoque`.
    - Insira alguns produtos de exemplo.
    - Crie um arquivo `listar_produtos.php`.
    - Conecte ao banco de dados `loja` usando PDO.
    - Selecione e exiba todos os produtos em uma tabela HTML.
    - **Gabarito Comentado:** (Disponível no Apêndice)

2.  **Buscar Produto por Nome:**
    - No mesmo arquivo `listar_produtos.php` ou em um novo `buscar_produto.php`.
    - Adicione um formulário HTML com um campo de texto para o usuário digitar um nome de produto.
    - Use um prepared statement para buscar produtos cujo nome contenha a string digitada (use `LIKE` no SQL).
    - Exiba os resultados em uma tabela.
    - **Gabarito Comentado:** (Disponível no Apêndice)

### Exercícios Propostos

1.  **Cadastro de Alunos:**
    - Crie um banco de dados `escola` e uma tabela `alunos` com colunas `id`, `nome`, `idade`, `curso`.
    - Crie um arquivo `cadastro_aluno.php`.
    - Crie um formulário HTML para inserir nome, idade e curso do aluno.
    - Use PDO e prepared statements para inserir os dados no banco de dados.
    - Após a inserção, exiba uma mensagem de sucesso e liste todos os alunos cadastrados.

2.  **Atualizar Estoque de Produto:**
    - No banco de dados `loja` e tabela `produtos` do exercício guiado.
    - Crie um arquivo `atualizar_estoque.php`.
    - Crie um formulário que permita ao usuário selecionar um produto (ex: via um `<select>` preenchido dinamicamente do banco) e digitar a nova quantidade em estoque.
    - Use PDO e prepared statements para atualizar o campo `estoque` do produto selecionado.
    - Exiba a lista de produtos atualizada após a operação.

### Desafio

1.  **Sistema de Blog Simples:**
    - Crie um banco de dados `blog` e uma tabela `posts` com colunas `id`, `titulo`, `conteudo`, `autor`, `data_publicacao`.
    - Crie os seguintes arquivos:
        -   `index.php`: Lista todos os posts em ordem cronológica inversa.
        -   `criar_post.php`: Formulário para criar um novo post (título, conteúdo, autor).
        -   `ver_post.php`: Exibe um post específico (recebe o `id` via GET).
        -   `editar_post.php`: Formulário para editar um post existente.
        -   `excluir_post.php`: Confirmação e exclusão de um post.
    - Use PDO e prepared statements em todas as operações de banco de dados.
    - Implemente validação básica para os formulários.

## 11.7. Projeto Prático do Módulo: Gerenciador de Tarefas com Banco de Dados

**Objetivo:** Desenvolver um gerenciador de tarefas web completo, utilizando um banco de dados MySQL para persistir as informações das tarefas e PDO para a interação.

**Requisitos:**

1.  Crie um banco de dados `gerenciador_tarefas` e uma tabela `tarefas` com as seguintes colunas:
    -   `id` (INT, AUTO_INCREMENT, PRIMARY KEY)
    -   `descricao` (VARCHAR(255), NOT NULL)
    -   `status` (ENUM('pendente', 'concluida'), DEFAULT 'pendente')
    -   `data_criacao` (DATETIME, DEFAULT CURRENT_TIMESTAMP)
2.  A aplicação deve ser um único arquivo PHP (`index.php`) que gerencia todas as operações.
3.  Implemente as seguintes funcionalidades:
    -   **Listar Tarefas:** Exibir todas as tarefas em uma tabela HTML, mostrando descrição, status e data de criação. Tarefas concluídas podem ter um estilo diferente (ex: texto riscado).
    -   **Adicionar Tarefa:** Um formulário para adicionar uma nova tarefa (apenas a descrição).
    -   **Marcar como Concluída/Pendente:** Botões ou links ao lado de cada tarefa para alternar seu status.
    -   **Excluir Tarefa:** Botão ou link para remover uma tarefa.
4.  Utilize PDO e prepared statements para todas as interações com o banco de dados.
5.  Implemente validação básica para a descrição da tarefa (não pode ser vazia).
6.  Sanitize todos os dados de entrada e saída.
7.  Utilize CSS para estilizar a página, tornando-a funcional e agradável.

**Passos Sugeridos:**

1.  Crie uma nova pasta `projeto_modulo_11`.
2.  Crie o arquivo `index.php`.
3.  No início de `index.php`, estabeleça a conexão PDO com o banco de dados `gerenciador_tarefas`.
4.  Estruture o HTML da página, incluindo o formulário de adição de tarefas e a tabela para listar.
5.  Implemente a lógica para processar o formulário de adição (INSERT).
6.  Implemente a lógica para listar as tarefas (SELECT).
7.  Adicione a lógica para marcar como concluída/pendente (UPDATE) e excluir (DELETE), usando parâmetros via GET ou POST para identificar a tarefa.
8.  Garanta que todas as operações de banco de dados usem prepared statements.
9.  Adicione CSS para melhorar a apresentação.

## 11.8. Resumo do Módulo

Neste módulo, você deu um passo gigantesco no desenvolvimento web, aprendendo a interagir com bancos de dados, um componente essencial para qualquer aplicação dinâmica. Começamos entendendo o que são bancos de dados e a importância de um SGBD como o MySQL para persistir e organizar informações. Introduzimos o SQL como a linguagem padrão para manipular esses dados, focando nos comandos `SELECT`, `INSERT`, `UPDATE` e `DELETE`.

Em seguida, mergulhamos na conexão PHP-MySQL usando a extensão **PDO (PHP Data Objects)**, que oferece uma interface segura e consistente. Aprendemos a configurar o XAMPP, criar um banco de dados e uma tabela no phpMyAdmin, e a estabelecer a conexão PDO com tratamento de erros. O ponto alto do módulo foi a implementação das operações **CRUD (Create, Read, Update, Delete)**, onde você aprendeu a inserir, ler, atualizar e excluir dados de forma segura, utilizando **prepared statements** com marcadores de posição nomeados e vinculação de parâmetros (`bindParam()`).

Compreendemos a importância crucial dos prepared statements como a principal defesa contra ataques de injeção de SQL, garantindo que a entrada do usuário seja tratada como dados e não como código executável. Este conhecimento é a base para construir aplicações web robustas, seguras e capazes de gerenciar grandes volumes de informações de forma eficiente.

## 11.9. Checklist de Aprendizagem

Ao final deste módulo, você deve ser capaz de:

-   [ ] Explicar o que é um banco de dados e a função de um SGBD.
-   [ ] Entender a estrutura básica de tabelas, colunas e linhas em um banco de dados relacional.
-   [ ] Conhecer os comandos SQL básicos de DML (`SELECT`, `INSERT`, `UPDATE`, `DELETE`).
-   [ ] Configurar o MySQL no XAMPP e criar um banco de dados e tabelas via phpMyAdmin.
-   [ ] Conectar ao MySQL usando a extensão PDO em PHP.
-   [ ] Configurar as opções do PDO para tratamento de erros e modo de busca.
-   [ ] Realizar operações de inserção (CREATE) de dados usando PDO e prepared statements.
-   [ ] Realizar operações de leitura (READ) de dados usando PDO, `query()`, `prepare()`, `execute()`, `fetch()` e `fetchAll()`.
-   [ ] Realizar operações de atualização (UPDATE) de dados usando PDO e prepared statements.
-   [ ] Realizar operações de exclusão (DELETE) de dados usando PDO e prepared statements.
-   [ ] Explicar a importância dos prepared statements para prevenir injeção de SQL.
-   [ ] Aplicar as operações CRUD em um projeto prático de gerenciamento de dados com persistência em banco de dados.

---

### Referências

[1] PHP.net. *PDO - PHP Data Objects*. Disponível em: [https://www.php.net/manual/en/book.pdo.php](https://www.php.net/manual/en/book.pdo.php). Acesso em: 02 jul. 2026.
[2] MySQL. *MySQL 8.0 Reference Manual*. Disponível em: [https://dev.mysql.com/doc/refman/8.0/en/](https://dev.mysql.com/doc/refman/8.0/en/). Acesso em: 02 jul. 2026.
[3] OWASP. *SQL Injection Prevention Cheat Sheet*. Disponível em: [https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html). Acesso em: 02 jul. 2026.
# Módulo 12: Projeto Integrador Final

Parabéns! Você chegou ao último módulo desta apostila. Ao longo dos capítulos anteriores, você aprendeu os fundamentos do PHP, desde a sintaxe básica, variáveis, estruturas de controle, funções, manipulação de arrays e strings, até a interação com formulários, gerenciamento de sessões e cookies, e a persistência de dados com MySQL e PDO. Agora é a hora de consolidar todo esse conhecimento em um projeto prático e completo: um **Sistema de Gerenciamento de Tarefas**.

Este projeto integrador permitirá que você aplique os conceitos aprendidos de forma coesa, construindo uma aplicação web funcional e interativa. Você passará por todas as etapas, desde a configuração do ambiente até a implementação das funcionalidades de CRUD (Create, Read, Update, Delete) com persistência em banco de dados, utilizando boas práticas de organização de código e segurança.

## 12.1. Visão Geral do Projeto: Sistema de Gerenciamento de Tarefas

O objetivo é construir um sistema web simples para gerenciar tarefas. Os usuários poderão adicionar novas tarefas, visualizar todas as tarefas, marcar tarefas como concluídas e excluir tarefas. A aplicação será desenvolvida com PHP, MySQL (via PDO) e um pouco de HTML/CSS para a interface.

### Funcionalidades Principais:

1.  **Adicionar Tarefa:** Um formulário para inserir a descrição de uma nova tarefa.
2.  **Listar Tarefas:** Exibir todas as tarefas cadastradas em uma tabela, com indicação de status (pendente/concluída).
3.  **Marcar/Desmarcar Tarefa:** Botões para alternar o status de uma tarefa entre "pendente" e "concluída".
4.  **Excluir Tarefa:** Botão para remover uma tarefa do sistema.
5.  **Persistência de Dados:** Todas as tarefas serão armazenadas em um banco de dados MySQL.
6.  **Validação e Segurança:** Validação de entrada de dados e uso de prepared statements para prevenir injeção de SQL.

### Tecnologias Utilizadas:

-   **PHP 8+:** Lógica de backend.
-   **MySQL:** Banco de dados para persistência.
-   **PDO:** Extensão PHP para interação segura com o banco de dados.
-   **HTML5 e CSS3:** Estrutura e estilização da interface.
-   **XAMPP:** Ambiente de desenvolvimento local (Apache, MySQL, PHP).
-   **VS Code:** Editor de código.

## 12.2. Configuração do Ambiente e Banco de Dados

### 12.2.1. Estrutura de Diretórios

Crie uma pasta para o projeto, por exemplo, `gerenciador_tarefas_final`, dentro do diretório `htdocs` do seu XAMPP. A estrutura de arquivos será simples para este projeto:

```
/htdocs/gerenciador_tarefas_final
├── index.php           # Página principal com todas as funcionalidades
├── config.php          # Configurações de banco de dados e conexão
├── style.css           # Estilos CSS
└── db.sql              # Script SQL para criar o banco de dados e tabela
```

### 12.2.2. Criação do Banco de Dados e Tabela

1.  **Inicie o Apache e o MySQL no XAMPP Control Panel.**
2.  **Acesse o phpMyAdmin:** `http://localhost/phpmyadmin/`.
3.  **Crie um novo banco de dados:** Nomeie-o como `gerenciador_tarefas_db`.
4.  **Crie o arquivo `db.sql`** na raiz do seu projeto (`gerenciador_tarefas_final`) com o seguinte conteúdo:

    ```sql
    -- Criação da tabela tarefas
    CREATE TABLE IF NOT EXISTS tarefas (
        id INT AUTO_INCREMENT PRIMARY KEY,
        descricao VARCHAR(255) NOT NULL,
        status ENUM("pendente", "concluida") DEFAULT "pendente",
        data_criacao DATETIME DEFAULT CURRENT_TIMESTAMP
    );

    -- Inserção de algumas tarefas de exemplo (opcional)
    INSERT INTO tarefas (descricao, status) VALUES
    ("Estudar PHP e MySQL", "pendente"),
    ("Fazer exercícios do Módulo 11", "concluida"),
    ("Planejar o projeto final", "pendente");
    ```

5.  **Execute o script SQL:** No phpMyAdmin, selecione o banco de dados `gerenciador_tarefas_db`, clique na aba "SQL", copie e cole o conteúdo de `db.sql` e clique em "Executar".

### 12.2.3. Arquivo de Configuração (`config.php`)

Crie o arquivo `config.php` na raiz do seu projeto. Este arquivo conterá as configurações de conexão com o banco de dados e a lógica para estabelecer a conexão PDO.

```php
<?php
// config.php

// Configurações do banco de dados
define("DB_HOST", "localhost");
define("DB_NAME", "gerenciador_tarefas_db");
define("DB_USER", "root"); // Usuário padrão do XAMPP
define("DB_PASS", "");     // Senha padrão do XAMPP (vazia)
define("DB_CHARSET", "utf8mb4");

// DSN (Data Source Name)
$dsn = "mysql:host=" . DB_HOST . ";dbname=" . DB_NAME . ";charset=" . DB_CHARSET;

// Opções do PDO
$options = [
    PDO::ATTR_ERRMODE            => PDO::ERRMODE_EXCEPTION, // Lança exceções em caso de erro
    PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,       // Retorna resultados como array associativo
    PDO::ATTR_EMULATE_PREPARES   => false,                  // Desabilita emulação de prepared statements
];

// Conexão com o banco de dados
try {
    $pdo = new PDO($dsn, DB_USER, DB_PASS, $options);
} catch (PDOException $e) {
    // Em um ambiente de produção, você registraria o erro e exibiria uma mensagem genérica.
    die("Erro de conexão com o banco de dados: " . $e->getMessage());
}

// Função auxiliar para redirecionamento
function redirect($url) {
    header("Location: " . $url);
    exit();
}

// Função auxiliar para sanitizar entrada
function sanitize_input($data) {
    return htmlspecialchars(stripslashes(trim($data)));
}

// Função auxiliar para exibir mensagens (opcional, para feedback ao usuário)
function set_message($message, $type = "info") {
    // Em um projeto real, usaria sessões para armazenar mensagens flash
    // Por simplicidade, vamos apenas retornar a mensagem aqui.
    return "<div class=\"message " . $type . "\">" . $message . "</div>";
}

?>
```

## 12.3. Implementação da Interface e Lógica (`index.php`)

O arquivo `index.php` será o coração da nossa aplicação, contendo tanto a lógica PHP quanto a estrutura HTML e CSS. Ele processará as requisições, interagirá com o banco de dados e exibirá a interface para o usuário.

Crie o arquivo `index.php` na raiz do seu projeto (`gerenciador_tarefas_final`) com o seguinte conteúdo:

```php
<?php
// index.php

require_once 'config.php'; // Inclui as configurações e a conexão PDO

$mensagem = '';
$erros = [];

// --- Processamento de Requisições --- //

// 1. Adicionar Tarefa (CREATE)
if ($_SERVER['REQUEST_METHOD'] === 'POST' && isset($_POST['action']) && $_POST['action'] === 'add_task') {
    $descricao = sanitize_input($_POST['descricao'] ?? '');

    if (empty($descricao)) {
        $erros[] = 'A descrição da tarefa não pode ser vazia.';
    } else {
        try {
            $stmt = $pdo->prepare("INSERT INTO tarefas (descricao) VALUES (:descricao)");
            $stmt->bindParam(':descricao', $descricao);
            $stmt->execute();
            $mensagem = set_message('Tarefa adicionada com sucesso!', 'success');
            redirect('index.php'); // Redireciona para evitar reenvio do formulário
        } catch (PDOException $e) {
            $erros[] = 'Erro ao adicionar tarefa: ' . $e->getMessage();
        }
    }
}

// 2. Marcar/Desmarcar Tarefa (UPDATE)
if (isset($_GET['action']) && $_GET['action'] === 'toggle_status' && isset($_GET['id'])) {
    $id = (int) $_GET['id'];

    try {
        // Primeiro, obter o status atual da tarefa
        $stmt = $pdo->prepare("SELECT status FROM tarefas WHERE id = :id");
        $stmt->bindParam(':id', $id, PDO::PARAM_INT);
        $stmt->execute();
        $tarefa = $stmt->fetch();

        if ($tarefa) {
            $novo_status = ($tarefa['status'] === 'pendente') ? 'concluida' : 'pendente';
            $stmt = $pdo->prepare("UPDATE tarefas SET status = :status WHERE id = :id");
            $stmt->bindParam(':status', $novo_status);
            $stmt->bindParam(':id', $id, PDO::PARAM_INT);
            $stmt->execute();
            $mensagem = set_message('Status da tarefa atualizado com sucesso!', 'info');
        } else {
            $erros[] = 'Tarefa não encontrada para atualizar status.';
        }
        redirect('index.php');
    } catch (PDOException $e) {
        $erros[] = 'Erro ao atualizar status da tarefa: ' . $e->getMessage();
    }
}

// 3. Excluir Tarefa (DELETE)
if (isset($_GET['action']) && $_GET['action'] === 'delete_task' && isset($_GET['id'])) {
    $id = (int) $_GET['id'];

    try {
        $stmt = $pdo->prepare("DELETE FROM tarefas WHERE id = :id");
        $stmt->bindParam(':id', $id, PDO::PARAM_INT);
        $stmt->execute();
        $linhas_afetadas = $stmt->rowCount();

        if ($linhas_afetadas > 0) {
            $mensagem = set_message('Tarefa excluída com sucesso!', 'warning');
        } else {
            $erros[] = 'Tarefa não encontrada para exclusão.';
        }
        redirect('index.php');
    } catch (PDOException $e) {
        $erros[] = 'Erro ao excluir tarefa: ' . $e->getMessage();
    }
}

// 4. Listar Tarefas (READ)
$tarefas = [];
try {
    $stmt = $pdo->query("SELECT id, descricao, status, data_criacao FROM tarefas ORDER BY data_criacao DESC");
    $tarefas = $stmt->fetchAll();
} catch (PDOException $e) {
    $erros[] = 'Erro ao carregar tarefas: ' . $e->getMessage();
}

?>
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Gerenciador de Tarefas</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <div class="container">
        <h1>Gerenciador de Tarefas</h1>

        <?php
        // Exibir mensagens de erro
        if (!empty($erros)) {
            echo '<div class="message error">';
            foreach ($erros as $erro) {
                echo '<p>' . htmlspecialchars($erro) . '</p>';
            }
            echo '</div>';
        }
        // Exibir mensagem de sucesso/info/warning
        echo $mensagem;
        ?>

        <div class="add-task-section">
            <h2>Adicionar Nova Tarefa</h2>
            <form action="index.php" method="POST">
                <input type="hidden" name="action" value="add_task">
                <input type="text" name="descricao" placeholder="Descreva a nova tarefa" required>
                <button type="submit">Adicionar</button>
            </form>
        </div>

        <div class="task-list-section">
            <h2>Minhas Tarefas</h2>
            <?php if (empty($tarefas)): ?>
                <p>Nenhuma tarefa cadastrada ainda. Adicione uma!</p>
            <?php else: ?>
                <table>
                    <thead>
                        <tr>
                            <th>Descrição</th>
                            <th>Status</th>
                            <th>Data Criação</th>
                            <th>Ações</th>
                        </tr>
                    </thead>
                    <tbody>
                        <?php foreach ($tarefas as $tarefa): ?>
                            <tr class="<?= $tarefa['status'] === 'concluida' ? 'completed' : ''; ?>">
                                <td><?= htmlspecialchars($tarefa['descricao']); ?></td>
                                <td><?= htmlspecialchars(ucfirst($tarefa['status'])); ?></td>
                                <td><?= date('d/m/Y H:i', strtotime($tarefa['data_criacao'])); ?></td>
                                <td class="actions">
                                    <a href="index.php?action=toggle_status&id=<?= $tarefa['id']; ?>" class="button toggle-status">
                                        <?= $tarefa['status'] === 'pendente' ? 'Concluir' : 'Reabrir'; ?>
                                    </a>
                                    <a href="index.php?action=delete_task&id=<?= $tarefa['id']; ?>" class="button delete" onclick="return confirm('Tem certeza que deseja excluir esta tarefa?');">Excluir</a>
                                </td>
                            </tr>
                        <?php endforeach; ?>
                    </tbody>
                </table>
            <?php endif; ?>
        </div>
    </div>
</body>
</html>
```

**Explicação Linha a Linha (`index.php`):**

-   `require_once 'config.php';`: Inclui o arquivo de configuração e conexão com o banco de dados.
-   `$mensagem = ''; $erros = [];`: Inicializa variáveis para armazenar mensagens de feedback e erros.
-   **Processamento de Requisições:**
    -   **Adicionar Tarefa:** Verifica se a requisição é POST e se a ação é `add_task`. Sanitiza a descrição, valida se não está vazia e, se tudo ok, insere no banco de dados usando prepared statements. Após a inserção, redireciona para `index.php` para limpar o POST e evitar reenvio.
    -   **Marcar/Desmarcar Tarefa:** Verifica se a requisição é GET e se a ação é `toggle_status` com um `id`. Busca o status atual da tarefa, inverte-o e atualiza no banco de dados. Redireciona após a operação.
    -   **Excluir Tarefa:** Verifica se a requisição é GET e se a ação é `delete_task` com um `id`. Exclui a tarefa do banco de dados usando prepared statements. Redireciona após a operação.
-   **Listar Tarefas:** Após processar todas as ações, busca todas as tarefas do banco de dados para exibi-las. Isso garante que a lista esteja sempre atualizada.
-   **Estrutura HTML:**
    -   Inclui o arquivo `style.css`.
    -   Exibe mensagens de erro e sucesso/info/warning.
    -   **Formulário de Adição:** Um formulário simples para adicionar tarefas.
    -   **Lista de Tarefas:** Uma tabela HTML que itera sobre o array `$tarefas` e exibe cada uma. A classe `completed` é adicionada à linha se a tarefa estiver concluída, permitindo estilização diferenciada.
    -   **Ações:** Links para `toggle_status` e `delete_task` que passam o `id` da tarefa via GET. O `onclick="return confirm(...)"` adiciona uma confirmação antes de excluir.

## 12.4. Estilização (`style.css`)

Crie o arquivo `style.css` na raiz do seu projeto (`gerenciador_tarefas_final`) para dar uma aparência mais agradável à sua aplicação.

```css
/* style.css */

body {
    font-family: Arial, sans-serif;
    background-color: #f4f4f4;
    margin: 0;
    padding: 20px;
    display: flex;
    justify-content: center;
    align-items: flex-start;
    min-height: 100vh;
}

.container {
    background-color: #fff;
    padding: 30px;
    border-radius: 8px;
    box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
    width: 100%;
    max-width: 800px;
}

h1, h2 {
    color: #333;
    text-align: center;
    margin-bottom: 20px;
}

.message {
    padding: 10px 15px;
    margin-bottom: 20px;
    border-radius: 5px;
    font-weight: bold;
}

.message.success {
    background-color: #d4edda;
    color: #155724;
    border: 1px solid #c3e6cb;
}

.message.info {
    background-color: #d1ecf1;
    color: #0c5460;
    border: 1px solid #bee5eb;
}

.message.warning {
    background-color: #fff3cd;
    color: #856404;
    border: 1px solid #ffeeba;
}

.message.error {
    background-color: #f8d7da;
    color: #721c24;
    border: 1px solid #f5c6cb;
}

.add-task-section, .task-list-section {
    margin-bottom: 30px;
    border-top: 1px solid #eee;
    padding-top: 20px;
}

.add-task-section form {
    display: flex;
    gap: 10px;
}

.add-task-section input[type="text"] {
    flex-grow: 1;
    padding: 10px;
    border: 1px solid #ddd;
    border-radius: 4px;
    font-size: 1em;
}

.add-task-section button {
    padding: 10px 20px;
    background-color: #007bff;
    color: white;
    border: none;
    border-radius: 4px;
    cursor: pointer;
    font-size: 1em;
    transition: background-color 0.3s ease;
}

.add-task-section button:hover {
    background-color: #0056b3;
}

table {
    width: 100%;
    border-collapse: collapse;
    margin-top: 20px;
}

table th, table td {
    padding: 12px 15px;
    border: 1px solid #eee;
    text-align: left;
}

table th {
    background-color: #f8f8f8;
    color: #666;
    font-weight: bold;
}

table tr:nth-child(even) {
    background-color: #f9f9f9;
}

table tr:hover {
    background-color: #f1f1f1;
}

tr.completed td {
    text-decoration: line-through;
    color: #888;
    background-color: #e9ffe9;
}

.actions a {
    margin-right: 5px;
    text-decoration: none;
    padding: 6px 10px;
    border-radius: 4px;
    font-size: 0.9em;
    white-space: nowrap;
}

.button.toggle-status {
    background-color: #28a745;
    color: white;
}

.button.toggle-status:hover {
    background-color: #218838;
}

.button.delete {
    background-color: #dc3545;
    color: white;
}

.button.delete:hover {
    background-color: #c82333;
}
```

## 12.5. Testando a Aplicação

1.  Certifique-se de que o Apache e o MySQL estão rodando no XAMPP.
2.  Abra seu navegador e acesse `http://localhost/gerenciador_tarefas_final/`.
3.  Você deverá ver a interface do gerenciador de tarefas.
4.  Teste as funcionalidades:
    -   Adicione novas tarefas.
    -   Marque tarefas como concluídas e reabra-as.
    -   Exclua tarefas.
    -   Recarregue a página para ver se os dados persistem (eles devem, pois estão no banco de dados).

## 12.6. Próximos Passos e Melhorias

Este projeto é um ponto de partida. Aqui estão algumas ideias para você continuar aprimorando suas habilidades e expandir o gerenciador de tarefas:

-   **Autenticação de Usuários:** Adicione um sistema de login/registro para que cada usuário tenha suas próprias tarefas (revisite o Módulo 10).
-   **Categorias de Tarefas:** Permita que as tarefas sejam categorizadas (ex: Trabalho, Pessoal, Estudo). Isso exigiria uma nova tabela no banco de dados e um relacionamento entre `tarefas` e `categorias`.
-   **Datas de Vencimento:** Adicione um campo para data de vencimento e permita ordenar as tarefas por essa data.
-   **Filtragem e Busca:** Implemente filtros para exibir apenas tarefas pendentes, concluídas, ou uma barra de busca para encontrar tarefas por descrição.
-   **Interface Mais Rica:** Use JavaScript para tornar a interface mais dinâmica (ex: adicionar tarefas sem recarregar a página, arrastar e soltar tarefas).
-   **Framework PHP:** Migre o projeto para um framework PHP como Laravel ou Symfony para aproveitar suas funcionalidades avançadas (roteamento, ORM, templates, etc.).
-   **Testes Automatizados:** Escreva testes unitários e de integração para garantir que suas funcionalidades funcionem como esperado.

## 12.7. Resumo do Módulo

Neste módulo final, você aplicou todo o conhecimento adquirido ao longo da apostila para construir um **Sistema de Gerenciamento de Tarefas** funcional. Você configurou o ambiente, criou o banco de dados e a tabela, e implementou as operações CRUD (Create, Read, Update, Delete) utilizando PHP e PDO de forma segura e eficiente. Este projeto serviu como uma ponte entre os conceitos teóricos e a prática do desenvolvimento web, demonstrando como diferentes partes de uma aplicação PHP se integram para formar um sistema completo.

Ao concluir este projeto, você não apenas solidificou sua compreensão dos fundamentos do PHP e MySQL, mas também ganhou experiência valiosa na construção de aplicações web dinâmicas e persistentes. Este é um marco importante em sua jornada de aprendizado, e as habilidades que você desenvolveu aqui serão a base para projetos futuros mais complexos e desafiadores.

## 12.8. Checklist de Aprendizagem

Ao final deste módulo, você deve ser capaz de:

-   [ ] Configurar um ambiente de desenvolvimento PHP/MySQL para um projeto completo.
-   [ ] Criar um banco de dados e tabelas com SQL para um projeto.
-   [ ] Estabelecer uma conexão PDO segura em um projeto real.
-   [ ] Implementar a funcionalidade de adicionar dados (CREATE) em um projeto web.
-   [ ] Implementar a funcionalidade de listar dados (READ) em um projeto web.
-   [ ] Implementar a funcionalidade de atualizar dados (UPDATE) em um projeto web.
-   [ ] Implementar a funcionalidade de excluir dados (DELETE) em um projeto web.
-   [ ] Aplicar validação de entrada e sanitização de dados em um projeto.
-   [ ] Utilizar CSS para estilizar a interface de uma aplicação PHP.
-   [ ] Integrar HTML, CSS, PHP e MySQL para construir uma aplicação web funcional.
-   [ ] Identificar e planejar próximos passos para aprimorar um projeto web.

---

### Referências

[1] PHP.net. *PDO - PHP Data Objects*. Disponível em: [https://www.php.net/manual/en/book.pdo.php](https://www.php.net/manual/en/book.pdo.php). Acesso em: 02 jul. 2026.
[2] MySQL. *MySQL 8.0 Reference Manual*. Disponível em: [https://dev.mysql.com/doc/refman/8.0/en/](https://www.mysql.com/doc/refman/8.0/en/). Acesso em: 02 jul. 2026.
[3] W3C. *HTML5*. Disponível em: [https://www.w3.org/TR/html5/](https://www.w3.org/TR/html5/). Acesso em: 02 jul. 2026.
[4] W3C. *CSS current work & new development*. Disponível em: [https://www.w3.org/Style/CSS/current-work](https://www.w3.org/Style/CSS/current-work). Acesso em: 02 jul. 2026.
# Apêndices

## Apêndice A: Referências Bibliográficas

As seguintes fontes foram consultadas e são recomendadas para aprofundamento nos temas abordados nesta apostila:

1.  **PHP.net.** *PHP Manual*. Disponível em: [https://www.php.net/manual/en/](https://www.php.net/manual/en/). Acesso em: 02 jul. 2026. (A documentação oficial e mais completa da linguagem PHP).
2.  **MySQL.** *MySQL 8.0 Reference Manual*. Disponível em: [https://dev.mysql.com/doc/refman/8.0/en/](https://dev.mysql.com/doc/refman/8.0/en/). Acesso em: 02 jul. 2026. (Documentação oficial do banco de dados MySQL).
3.  **PHP-FIG.** *PSR-12: Extended Coding Style*. Disponível em: [https://www.php-fig.org/psr/psr-12/](https://www.php-fig.org/psr/psr-12/). Acesso em: 02 jul. 2026. (Padrões de codificação recomendados para PHP).
4.  **OWASP.** *Open Web Application Security Project*. Disponível em: [https://owasp.org/](https://owasp.org/). Acesso em: 02 jul. 2026. (Referência mundial em segurança de aplicações web).
5.  **W3C.** *HTML5 Specification*. Disponível em: [https://www.w3.org/TR/html5/](https://www.w3.org/TR/html5/). Acesso em: 02 jul. 2026.
6.  **W3C.** *CSS Specifications*. Disponível em: [https://www.w3.org/Style/CSS/](https://www.w3.org/Style/CSS/). Acesso em: 02 jul. 2026.
7.  **Composer.** *Dependency Manager for PHP*. Disponível em: [https://getcomposer.org/](https://getcomposer.org/). Acesso em: 02 jul. 2026.

## Apêndice B: Gabaritos Comentados dos Exercícios Guiados

### Módulo 2: Variáveis e Tipos de Dados

**1. Ficha de Cadastro:**
```php
<?php
    $nome = "Carlos Silva";
    $idade = 25;
    $altura = 1.75;
    $estudante = true;

    echo "<h1>Ficha de Cadastro</h1>";
    echo "<p>Nome: " . $nome . "</p>";
    echo "<p>Idade: " . $idade . " anos</p>";
    echo "<p>Altura: " . $altura . "m</p>";
    echo "<p>Estudante: " . ($estudante ? "Sim" : "Não") . "</p>";
?>
```
*Comentário:* Este exercício demonstra a declaração de variáveis de diferentes tipos (string, int, float, bool) e a concatenação para exibição. O uso do operador ternário `($estudante ? "Sim" : "Não")` é uma forma elegante de exibir booleanos.

**2. Calculadora de Área:**
```php
<?php
    define("PI", 3.14159);
    $raio = 5;
    $area = PI * ($raio ** 2);

    echo "<h1>Calculadora de Área de Círculo</h1>";
    echo "<p>Raio: " . $raio . "</p>";
    echo "<p>Área: " . $area . "</p>";
?>
```
*Comentário:* Demonstra o uso de constantes (`define()`) e operadores aritméticos, especificamente a exponenciação (`**`).

### Módulo 3: Formulários HTML e PHP

**1. Formulário de Contato Simples:**
```php
<!-- contato.html -->
<form action="processa_contato.php" method="POST">
    Nome: <input type="text" name="nome"><br>
    Mensagem: <textarea name="mensagem"></textarea><br>
    <button type="submit">Enviar</button>
</form>

<!-- processa_contato.php -->
<?php
    if ($_SERVER["REQUEST_METHOD"] == "POST") {
        $nome = htmlspecialchars($_POST["nome"]);
        $mensagem = htmlspecialchars($_POST["mensagem"]);
        echo "<p>Obrigado, $nome! Sua mensagem foi recebida: $mensagem</p>";
    }
?>
```
*Comentário:* Ilustra a criação de um formulário HTML básico e o processamento seguro dos dados via `POST` em PHP, utilizando `htmlspecialchars()` para prevenir XSS.

### Módulo 4: Estruturas Condicionais

**1. Verificador de Idade:**
```php
<?php
    $idade = 20;
    if ($idade >= 18) {
        echo "<p>Você é maior de idade.</p>";
    } else {
        echo "<p>Você é menor de idade.</p>";
    }
?>
```
*Comentário:* Uso básico da estrutura `if-else` para tomada de decisão baseada em uma condição simples.

**2. Classificador de Notas:**
```php
<?php
    $nota = 8.5;
    if ($nota >= 9) {
        echo "<p>Aprovado com Distinção</p>";
    } elseif ($nota >= 7) {
        echo "<p>Aprovado</p>";
    } elseif ($nota >= 5) {
        echo "<p>Recuperação</p>";
    } else {
        echo "<p>Reprovado</p>";
    }
?>
```
*Comentário:* Demonstra o uso de `elseif` para avaliar múltiplas condições sequenciais.

### Módulo 5: Estruturas de Repetição

**1. Contagem Regressiva com `while`:**
```php
<?php
    $contador = 10;
    while ($contador >= 1) {
        echo "<p>" . $contador . "</p>";
        $contador--;
    }
    echo "<p>Fogo!</p>";
?>
```
*Comentário:* Uso do loop `while` com decremento para criar uma contagem regressiva.

**2. Soma de Números Pares com `for`:**
```php
<?php
    $soma = 0;
    for ($i = 1; $i <= 20; $i++) {
        if ($i % 2 != 0) {
            continue; // Pula os ímpares
        }
        $soma += $i;
    }
    echo "<p>A soma dos números pares de 1 a 20 é: " . $soma . "</p>";
?>
```
*Comentário:* Combina o loop `for` com a instrução `continue` para filtrar e processar apenas números pares.

### Módulo 6: Arrays e Manipulação de Dados

**1. Gerenciador de Tarefas Simples:**
```php
<?php
    $tarefas = ["Estudar", "Trabalhar"];
    $tarefas[] = "Ler"; // Adiciona ao final
    array_shift($tarefas); // Remove o primeiro
    $tarefas[0] = "Trabalhar muito"; // Modifica o segundo (que agora é o primeiro)
    print_r($tarefas);
?>
```
*Comentário:* Demonstra operações básicas em arrays indexados: adição, remoção e modificação.

**2. Informações de Livro:**
```php
<?php
    $livro = [
        "titulo" => "1984",
        "autor" => "George Orwell",
        "ano_publicacao" => 1949,
        "genero" => "Ficção Distópica"
    ];
    echo "<p>Título: " . $livro["titulo"] . "</p>";
    $livro["editora"] = "Companhia das Letras"; // Adiciona nova chave
    print_r($livro);
?>
```
*Comentário:* Uso de arrays associativos para armazenar dados estruturados e adição de novos pares chave-valor.

### Módulo 7: Funções

**1. Função de Saudação Personalizada:**
```php
<?php
    function gerarSaudacao(string $nome, int $hora): string {
        if ($hora >= 0 && $hora < 12) {
            return "Bom dia, $nome!";
        } elseif ($hora >= 12 && $hora < 18) {
            return "Boa tarde, $nome!";
        } else {
            return "Boa noite, $nome!";
        }
    }
    echo "<p>" . gerarSaudacao("Ana", 14) . "</p>";
?>
```
*Comentário:* Criação de uma função com parâmetros tipados, lógica condicional interna e retorno de string.

**2. Calculadora de Fatorial:**
```php
<?php
    function calcularFatorial(int $numero) {
        if ($numero < 0) return "Erro: Número negativo.";
        if ($numero == 0) return 1;
        $fatorial = 1;
        for ($i = 1; $i <= $numero; $i++) {
            $fatorial *= $i;
        }
        return $fatorial;
    }
    echo "<p>Fatorial de 5: " . calcularFatorial(5) . "</p>";
?>
```
*Comentário:* Função que utiliza um loop `for` para realizar um cálculo matemático e retorna o resultado ou uma mensagem de erro.

### Módulo 8: Strings e Datas

**1. Formatador de Nomes:**
```php
<?php
    $nome_sujo = "   jOãO sIlVa   ";
    $nome_limpo = trim($nome_sujo);
    $nome_formatado = ucwords(strtolower($nome_limpo));
    echo "<p>Nome formatado: '" . $nome_formatado . "'</p>";
?>
```
*Comentário:* Encadeamento de funções de string (`trim`, `strtolower`, `ucwords`) para limpar e formatar um texto.

**2. Calculadora de Idade:**
```php
<?php
    $data_nascimento = new DateTime('1990-05-15');
    $hoje = new DateTime();
    $idade = $hoje->diff($data_nascimento);
    echo "<p>Idade: " . $idade->y . " anos.</p>";
?>
```
*Comentário:* Uso da classe `DateTime` e do método `diff()` para calcular a diferença entre duas datas.

### Módulo 10: Sessões e Cookies

**1. Contador de Visitas com Cookie:**
```php
<?php
    if (!isset($_COOKIE['visitas'])) {
        setcookie('visitas', 1, time() + 86400);
        $visitas = 1;
    } else {
        $visitas = $_COOKIE['visitas'] + 1;
        setcookie('visitas', $visitas, time() + 86400);
    }
    echo "<p>Visitas: $visitas</p>";
?>
```
*Comentário:* Lógica básica para criar, ler e atualizar um cookie persistente.

**2. Preferência de Idioma com Sessão:**
```php
<?php
    session_start();
    // Supondo que o idioma foi definido via GET: ?lang=en
    if (isset($_GET['lang'])) {
        $_SESSION['idioma'] = $_GET['lang'];
    }
    $idioma = $_SESSION['idioma'] ?? 'pt';
    echo $idioma == 'en' ? "<p>Welcome!</p>" : "<p>Bem-vindo!</p>";
?>
```
*Comentário:* Uso de sessões para armazenar uma preferência do usuário que persiste durante a navegação.

### Módulo 11: Introdução a Banco de Dados com MySQL e PDO

**1. Listar Produtos:**
```php
<?php
    // Assumindo conexão $pdo estabelecida
    $stmt = $pdo->query("SELECT nome, preco FROM produtos");
    $produtos = $stmt->fetchAll();
    foreach ($produtos as $p) {
        echo "<p>{$p['nome']} - R$ {$p['preco']}</p>";
    }
?>
```
*Comentário:* Execução de uma query `SELECT` simples e iteração sobre os resultados.

**2. Buscar Produto por Nome:**
```php
<?php
    // Assumindo conexão $pdo e $busca = "Camiseta"
    $busca = "%Camiseta%";
    $stmt = $pdo->prepare("SELECT nome FROM produtos WHERE nome LIKE :busca");
    $stmt->bindParam(':busca', $busca);
    $stmt->execute();
    $resultados = $stmt->fetchAll();
    // ... exibir resultados ...
?>
```
*Comentário:* Uso de prepared statements com o operador `LIKE` para buscas seguras e flexíveis.

## Apêndice C: Glossário

-   **Apache:** Um servidor web de código aberto amplamente utilizado.
-   **Array:** Uma estrutura de dados que armazena uma coleção de valores em uma única variável.
-   **Backend:** A parte de uma aplicação web que roda no servidor (lógica, banco de dados).
-   **Boolean:** Um tipo de dado que pode ter apenas dois valores: verdadeiro (`true`) ou falso (`false`).
-   **Bug:** Um erro ou falha em um programa de computador.
-   **Client-side:** Operações que ocorrem no navegador do usuário (ex: HTML, CSS, JavaScript).
-   **Composer:** Um gerenciador de dependências para PHP.
-   **Cookie:** Um pequeno arquivo de texto armazenado no navegador do usuário pelo servidor web.
-   **CRUD:** Acrônimo para Create, Read, Update, Delete (Criar, Ler, Atualizar, Excluir) - as quatro operações básicas de banco de dados.
-   **Depuração (Debugging):** O processo de encontrar e corrigir erros no código.
-   **Float:** Um tipo de dado numérico com casas decimais.
-   **Frontend:** A parte de uma aplicação web que o usuário vê e interage (interface).
-   **Função:** Um bloco de código reutilizável que executa uma tarefa específica.
-   **HTML:** HyperText Markup Language, a linguagem de marcação usada para estruturar páginas web.
-   **HTTP:** Hypertext Transfer Protocol, o protocolo base para a comunicação na World Wide Web.
-   **Integer (Int):** Um tipo de dado numérico inteiro (sem casas decimais).
-   **Loop:** Uma estrutura de controle que repete um bloco de código várias vezes.
-   **MySQL:** Um popular Sistema Gerenciador de Banco de Dados Relacional (SGBD).
-   **PDO:** PHP Data Objects, uma extensão PHP que fornece uma interface consistente para acessar bancos de dados.
-   **PHP:** PHP: Hypertext Preprocessor, uma linguagem de script server-side amplamente usada para desenvolvimento web.
-   **Prepared Statement:** Um recurso de banco de dados usado para executar a mesma instrução SQL repetidamente com alta eficiência e segurança contra injeção de SQL.
-   **PSR:** PHP Standard Recommendation, um conjunto de padrões de codificação para PHP.
-   **Server-side:** Operações que ocorrem no servidor web (ex: PHP, consultas a banco de dados).
-   **Sessão:** Um mecanismo para armazenar dados do usuário no servidor, mantendo o estado entre requisições.
-   **SGBD:** Sistema Gerenciador de Banco de Dados.
-   **SQL:** Structured Query Language, a linguagem padrão para interagir com bancos de dados relacionais.
-   **String:** Um tipo de dado que representa uma sequência de caracteres (texto).
-   **Variável:** Um contêiner nomeado para armazenar dados na memória durante a execução do script.
-   **XAMPP:** Um pacote de software que inclui Apache, MySQL, PHP e Perl, facilitando a criação de um ambiente de desenvolvimento local.
-   **XSS:** Cross-Site Scripting, uma vulnerabilidade de segurança web onde scripts maliciosos são injetados em páginas visualizadas por outros usuários.
