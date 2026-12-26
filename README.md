# Active Directory: Padronização de Logins, UPN e sAMAccountName

Laboratório 1 da minha trilha prática de estudos em **Analista de TI: Identidade, AD, GPO e M365**.

## Objetivo

Desenvolver um script em **PowerShell** para automatizar o planejamento de contas de usuários no Active Directory, utilizando uma lista de colaboradores fictícios como entrada.

O laboratório tem como objetivo estabelecer um padrão de nomenclatura para as contas, gerando login, `sAMAccountName`, UPN e Unidade Organizacional (OU), considerando situações como nomes com acentos, colaboradores homônimos e o limite de 20 caracteres do `sAMAccountName`.

## Arquitetura

![Arquitetura](prints/arquitetura.png)

## O que foi realizado

1. Verifiquei a instalação e o funcionamento do PowerShell no ambiente Windows.
2. Criei a estrutura de pastas do laboratório e abri o projeto no Visual Studio Code.
3. Elaborei uma lista de colaboradores fictícios para utilizar como base de testes.
4. Desenvolvi um script em PowerShell para processar os nomes e gerar os identificadores de acesso.
5. Configurei a política de execução de scripts para permitir a execução do arquivo na sessão atual do PowerShell.
6. Executei o script e analisei os resultados gerados.
7. Validei o tamanho dos logins e do `sAMAccountName`, verificando também a existência de duplicidades.
8. Testei situações específicas envolvendo acentos, nomes repetidos e limitações de caracteres.

## Padrão de identificação dos usuários

O laboratório utiliza uma padronização para organizar os identificadores de cada colaborador.

| Identificador | Finalidade |
|---|---|
| Login | Identificação padronizada do colaborador |
| sAMAccountName | Nome de logon compatível com o padrão tradicional do Active Directory, limitado a 20 caracteres |
| UPN | Nome principal do usuário, geralmente no formato `nome.sobrenome@dominio.com` |
| OU | Unidade Organizacional onde a conta será planejada para organização e administração |

### Tratamento de nomes

O script considera situações que podem gerar problemas durante a criação das contas:

- **Acentuação:** remoção de acentos para manter um padrão consistente nos identificadores.
- **Nomes compostos:** tratamento dos espaços e composição dos nomes.
- **Homônimos:** identificação de nomes duplicados para evitar a geração de logins iguais.
- **Limite de caracteres:** adequação do `sAMAccountName` ao limite de 20 caracteres.
- **Padronização:** utilização de letras minúsculas e separação por ponto entre nome e sobrenome.

## Evidências do laboratório

Os prints abaixo demonstram o desenvolvimento do script, sua execução e a validação dos identificadores gerados.

<!-- Salve os prints na pasta /img e adicione as referências abaixo. -->

### 1. Estrutura do projeto no VS Code

![Estrutura do projeto](prints/estrutura-projeto.png)

### 2. Lista de colaboradores fictícios

![Lista de colaboradores](prints/lista-colaboradores.png)

### 3. Script PowerShell

![Script PowerShell](prints/script-powershell.png)

### 4. Validação de caracteres e duplicidades

![Validação dos logins](prints/validacao-logins.png)

## O que aprendi

- Como utilizar PowerShell para automatizar tarefas relacionadas à administração de identidades.
- Como estruturar scripts para processar listas de colaboradores.
- A diferença entre `sAMAccountName` e UPN no Active Directory.
- Como estabelecer um padrão de nomenclatura para contas corporativas.
- Como tratar acentos, espaços e caracteres especiais durante a geração de logins.
- Como identificar e tratar situações de homônimos para evitar duplicidade de contas.
- Como validar limites de caracteres e consistência dos identificadores gerados.
- Como utilizar o VS Code para desenvolver e organizar scripts administrativos.

## Área de conhecimento

**Active Directory —** fundamentos de identidade, padronização de contas, PowerShell, `sAMAccountName`, UPN, Unidades Organizacionais (OU) e automação administrativa.

## Limpeza e gerenciamento de recursos

O laboratório foi executado localmente, sem utilização de serviços em nuvem ou recursos pagos.

Como limpeza opcional, a pasta do projeto pode ser removida após a publicação do repositório:

`C:\Labs\lab-padrao-logins-ad`

Os arquivos podem ser mantidos caso sejam utilizados como referência em laboratórios futuros.
