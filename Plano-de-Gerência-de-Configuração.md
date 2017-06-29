# Plano de Gerência de Configuração do Tainacan

## 1. Introdução e Finalidade

O Plano de Gerência de Configuração do **Tainacan** apresenta todas as tarefas do Gerenciamento de Configuração e mudanças no projeto, para garantir a sua integridade e o mantendo o domínio das mudanças ocorridas durante o desenvolvimento. Nesse documento detalha-se toda a infra-estrutura utilizada nesse projeto.

### 1.1 Definições, Acrônimos e Abreviações

|Termo   |Significado                                                                             |
|--------|----------------------------------------------------------------------------------------|
|IDE     |Ambiente de Desenvolvimento Integrado                                                   |
|GC      |Gerência de Configuração                                                                |
|CCM     |Comitê para o Controle de Mudanças                                                      |
|SM      |Solicitação de mudança                                                                  |
|Baseline|Conjunto de itens de configuração que conseguiram um estado comprovado de estabilidade. |

## 2. Gerenciamento de Configuração de Software

### 2.1 Organização, Responsabilidades e Interfaces

Gerente de Configuração (GC): <Não definido>

A gerência de configuração faz um papel fundamental para que o desenvolvimento não seja prejudicado por informações inconsistentes, assim o gerente de configuração é responsável por controlar todas as mudanças e disponibilizar a todos os envolvidos as versões e os itens de configuração corretos e íntegros (artefatos de software) para que falhas do tipo não atrapalhem a evolução do desenvolvimento (auditoria das configurações).

### 2.2 Ferramentas, Ambiente e Infra-estrutura

##### Ferramentas

|Tipo                                 |Ferramenta                                         |Versão     |
|-------------------------------------|---------------------------------------------------|-----------|
|Sistema Operacional                  |[Linux Ubuntu](https://www.ubuntu.com/)             |      |
|Controle de Versão                   |[GIT](http://git-scm.com)                          |2.4.2      |
|Ambiente de Desenvolvimento (IDE)    |[NetBeans IDE](https://netbeans.org/features/php/index_pt_BR.html)||
|Gerenciamento de Projetos            | | |
|Editor de Texto                      |[Sublime Text](https://www.sublimetext.com/3)                   |           |
|Editor de Diagramas                  |[draw.io](http://draw.io)                          |           |
|Editor de Imagens                    |[GIMP](http://www.gimp.org/)                       |2.8        |
|Editor de Desenho Vetorial           |[Inkscape](https://inkscape.org)                   |0.48.4     |
|Controle de mudanças                 |[Mantis](mantis.gi.fic.ufg.br)                 |           |
|Comunicação                          |[Hangouts](http://plus.google.com/hangouts)        |           ||

##### Requisitos mínimos de Hardware do Ambiente de Desenvolvimento

* Processador Intel Core 2
* Memória RAM 2GB
* Espaço livre em disco 20GB
* Conexão com a Internet.

##### Requisitos mínimos de Hardware do Ambiente de Execução

* Processador Intel Core 2
* Memória RAM 2GB
* Espaço livre em disco 20GB
* Conexão com a Internet.


## 3. O Programa de Gerenciamento de Configuração

### 3.1 Identificação da Configuração

#### 3.1.1 Métodos de Identificação

Todos os artefatos gerados, com exceção de código fonte, neste projeto terão a seguinte nomenclatura:

`Tainacan-<TEXTO_LIVRE>.<EXT>`

|Identificador | Descrição
|--------------|------------|
|`**<TEXTO_LIVRE>**` (Não obrigatório) | Texto livre que identifique unicamente o arquivo. Ex.: Diagrama de Casos de Uso.
|`**<EXT>**`        |A extensão do arquivo. Ex.: doc, xls, php, etc.  

#### 3.1.2 Baselines do Projeto

Para que se dê a criação de uma baseline, é necessário que o gerente de configuração faça uma auditoria de configuração primeiro e autorize a criação dessa *baseline*, haja vista que o mesmo estará envolvido em todas as etapas do projeto, sendo este responsável por preparar o ambiente em que os artefatos serão versionados.

##### Notas de release

Ao criar uma nova baseline no [GitHub](http://github.com), há opção de colocar notas de release e anexar um arquivo executável do projeto em questão. No caso do **Tainacan**, um arquivo ***.zip*** construído a partir do código fonte do dado baseline pode ser o anexo.

#### 3.1.3 Estrutura do Repositório de Versões

O [GitHub](http://github.com) é uma plataforma de hospedagem de projetos de software que oferece, além de armazenamento de repositórios ***GIT*** e/ou ***SVN***, uma área do repositório específica para documentação online (Portal Wiki) e outra para controlar tarefas e mudanças no projeto (issues). A fim de se ter melhor aproveitamento da plataforma e agilidade no desenvolvimento do **Tainacan**, todos os artefatos de software e o gerenciamento do projeto será feito no GitHub e/ou em ferramentas integradas ao GitHub.

##### Repositório principal

O [repositório do **Tainacan**](https://github.com/medialab-ufg/tainacan) é estruturado de acordo com as necessidades da equipe do projeto.

##### Repositório de documentação (Wiki)

O [Wiki do **Taianacan**](https://github.com/medialab-ufg/tainacan/wiki), controlado apenas por [**GIT**](http://git-scm.com) e pelo GitHub de forma online, **não tem** divisão por diretórios, pelo fato de que este repositório tem apenas arquivos de texto na linguagem de marcação *Markdown* (.md) convertidos automaticamente para páginas HTML pelo GitHub para exibição online no navegador de Internet. Como o GitHub cria uma abstração de que é um *website* a documentação do repositório, não é exibido o formato de hierarquia de arquivos e pastas como no repositório principal.

Para estruturação do Wiki, a página principal ([Home](https://github.com/medialab-ufg/tainacan/wiki)) e a [barra lateral do Wiki](https://github.com/medialab-ufg/tainacan/wiki/_Sidebar) terão a divisão feita por "**Portais**", para áreas de conhecimento da Engenharia de Software aplicadas no projeto.

### 3.2 Controle de Configuração e Mudança

#### 3.2.1 Processamento e Aprovação de Solicitações de Mudança

#### 3.2.2 Comitê de Controle de Mudança (CCB)

## 4. Marcos

O Plano de Gerência de Configuração é alterado nos seguintes casos:
* O repositório de versões não está atendendo as necessidades dos integrantes da equipe;
* O Plano não foi aprovado pela ***V&V*** e precisa ser refatorado.

## 5. Treinamento e Recursos