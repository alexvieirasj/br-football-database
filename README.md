# 🇧🇷 Brazilian Football Database ⚽

<p align="center">
  <img alt="Project Status" src="https://img.shields.io/badge/status-development-informational">
  <img alt="Data Format" src="https://img.shields.io/badge/data-JSON-brightgreen">
  <img alt="Version" src="https://img.shields.io/badge/version-1.0-yellow">
  <img alt="GitHub Last Commit" src="https://img.shields.io/github/last-commit/alexvieirasj/br-football-database">
  <img alt="License" src="https://img.shields.io/badge/license-to%20be%20defined-green">
</p>

## 💻 Sobre o projeto

O **Brazilian Football Database** é um projeto de código aberto que tem como objetivo reunir e disponibilizar informações sobre os clubes de futebol masculino do Brasil, incluindo clubes que existem atualmente e aqueles que fizeram parte da história do futebol brasileiro.

A proposta é construir uma base de dados organizada, padronizada e gratuita, permitindo que desenvolvedores, pesquisadores, jornalistas, criadores de jogos e entusiastas do futebol possam utilizar essas informações em seus próprios projetos.

A base contempla clubes de diferentes estados, cidades e períodos históricos, incluindo clubes profissionais ativos, licenciados, inativos e extintos.

Os dados serão disponibilizados no formato JSON, com uma base nacional contendo todos os clubes cadastrados e arquivos separados por estado, permitindo consultas e utilização em diferentes aplicações, sistemas, pesquisas, plataformas esportivas e futuras APIs.

## 🎯 Objetivos do projeto

- Reunir clubes de futebol masculino de todos os estados brasileiros.
- Incluir clubes existentes e históricos.
- Identificar a situação atual de cada clube.
- Padronizar as informações em arquivos JSON.
- Disponibilizar os dados gratuitamente para a comunidade.
- Permitir contribuições e correções por meio do GitHub.
- Construir uma base que possa ser utilizada em diferentes aplicações.

## 📁 Estrutura do projeto

Os dados serão organizados em uma base nacional, contendo todos os clubes cadastrados, e arquivos individuais para cada estado brasileiro.

```text
br-football-database/
├── data/
│   ├── brasil.json
│   └── estados/
│       ├── AC.json
│       ├── AL.json
│       ├── AP.json
│       ├── AM.json
│       ├── BA.json
│       ├── CE.json
│       ├── DF.json
│       ├── ES.json
│       ├── GO.json
│       ├── MA.json
│       ├── MT.json
│       ├── MS.json
│       ├── MG.json
│       ├── PA.json
│       ├── PB.json
│       ├── PR.json
│       ├── PE.json
│       ├── PI.json
│       ├── RJ.json
│       ├── RN.json
│       ├── RS.json
│       ├── RO.json
│       ├── RR.json
│       ├── SC.json
│       ├── SP.json
│       ├── SE.json
│       └── TO.json
├── schemas/
│   └── clubes.schema.json
├── README.md
├── CONTRIBUTING.md
└── LICENSE
```

O arquivo `brasil.json` reunirá todos os clubes cadastrados no projeto. Os arquivos dentro de `estados/` conterão apenas os clubes correspondentes a cada estado.

Todos os arquivos seguirão o mesmo padrão de dados e utilizarão os mesmos identificadores únicos e permanentes para cada clube.

## 📋 Estrutura dos dados

Os registros seguem um padrão JSON definido pelo projeto.

Exemplo:

```json
{
  "versao_schema": "1.0",
  "data_ultima_alteracao": "2026-12-26",
  "total_clubes": 1,
  "clubes": [
    {
      "id": "CLB-000001",
      "nome": "Sport Club Internacional",
      "nome_abreviado": "Internacional",
      "sigla": "SCI",
      "fundacao": "1909-04-04",
      "pais": "BR",
      "estado": "RS",
      "cidade": "Porto Alegre",
      "cores": [
        "#E5050F",
        "#FFFFFF"
      ],
      "escudo": null,
      "situacao": "ativo",
      "categorias": [
        "profissional",
        "base"
      ],
      "site": "https://www.internacional.com.br",
      "data_ultima_alteracao": "2026-12-26",
      "versao_schema": "1.0"
    }
  ]
}
```

### Situação dos clubes

Os clubes serão classificados de acordo com sua situação no futebol:

| Situação | Descrição |
|---|---|
| `ativo` | Clube com atividade no futebol profissional masculino. |
| `licenciado` | Clube com licença formal para interromper temporariamente suas atividades. |
| `inativo` | Clube sem atividade profissional masculina e sem licença formal vigente. |
| `extinto` | Clube que encerrou definitivamente sua existência. |
| `desconhecido` | Situação ainda não identificada. |

### Categorias

Um clube poderá possuir uma ou mais categorias:

| Categoria | Descrição |
|---|---|
| `profissional` | Futebol profissional masculino. |
| `amador` | Futebol masculino amador, desde que o clube tenha participado de pelo menos uma competição profissional organizada no âmbito do futebol gaúcho. |
| `base` | Categorias de formação. |

**Critério para inclusão de clubes amadores:** serão considerados clubes que, mesmo sem manter ou nunca tendo mantido uma equipe profissional, tenham participado de alguma competição profissional do futebol estadual, em qualquer edição realizada.

No Rio Grande do Sul, são exemplos de competições consideradas:

- Copa FGF.
- Copa Governador do Estado.
- Divisões estaduais profissionais, incluindo suas diferentes divisões e edições históricas.

A participação em competições exclusivamente amadoras, municipais ou regionais não será suficiente para inclusão nessa categoria.

O cadastro contempla clubes que tiveram participação no futebol profissional masculino ou que atendam ao critério histórico de participação em competições profissionais estaduais. As categorias representam as atividades identificadas para cada clube.

## 🗺️ Abrangência

O projeto pretende reunir clubes dos 26 estados brasileiros e do Distrito Federal.

A construção da base será realizada gradualmente, estado por estado, utilizando informações de federações estaduais, registros esportivos, arquivos históricos e outras fontes de pesquisa.

## 🔎 Fontes de informação

As informações serão levantadas a partir de fontes públicas e referências relacionadas ao futebol brasileiro, incluindo:

- Federações estaduais de futebol.
- Confederação Brasileira de Futebol (CBF).
- Registros e arquivos históricos.
- Sites especializados em futebol.
- Sites oficiais dos clubes.
- Contribuições da comunidade.

Sempre que possível, as informações serão verificadas antes de serem incorporadas à base.

## 🚀 Tecnologias e formatos utilizados

O projeto utiliza ferramentas e formatos simples para facilitar o acesso e a contribuição da comunidade:

- [JSON](https://www.json.org/json-en.html) — Formato utilizado para armazenar os dados.
- [JSON Schema](https://json-schema.org/) — Padronização e validação dos registros.
- [Git](https://git-scm.com/) — Controle de versão.
- [GitHub](https://github.com/) — Hospedagem e colaboração.

## 📌 Lista de ajustes e melhorias

O projeto está em desenvolvimento. As próximas etapas incluem:

- [ ] Definir e validar o padrão JSON versão 1.0.
- [ ] Cadastrar os clubes do Rio Grande do Sul.
- [ ] Identificar clubes históricos, inativos e extintos.
- [ ] Expandir a base para os demais estados brasileiros.
- [ ] Criar um sistema de validação dos arquivos JSON.
- [ ] Documentar as fontes de informação.
- [ ] Desenvolver uma API REST para consulta dos clubes.
- [ ] Criar mecanismos para facilitar contribuições da comunidade.

## 📦 Como utilizar o projeto

A base poderá ser utilizada diretamente em qualquer aplicação que tenha suporte à leitura de arquivos JSON.

O repositório pode ser baixado em formato ZIP pela opção **Code → Download ZIP**, ou clonado utilizando o Git.

```bash
# Clonar o repositório
git clone https://github.com/alexvieirasj/br-football-database.git

# Entrar no diretório
cd br-football-database

# Acessar os dados dos clubes
cd data
```

Não é necessário instalar bibliotecas ou frameworks para consultar os arquivos JSON.

## 🤝 Como contribuir

Toda contribuição é bem-vinda!

Você pode ajudar o projeto de diferentes maneiras:

- Sugerindo novos clubes.
- Corrigindo informações incorretas.
- Encontrando clubes históricos.
- Compartilhando fontes e referências.
- Identificando possíveis duplicações.
- Melhorando a documentação.

Para contribuir, abra uma **Issue** ou envie um **Pull Request** com as alterações propostas.

Consulte o arquivo [CONTRIBUTING.md](CONTRIBUTING.md) para conhecer as orientações de contribuição.

## 👨🏻‍💻 Criador e colaboradores

Lista de pessoas que contribuíram para este projeto:

<table>
  <tr>
    <td align="center">
      <a href="https://github.com/alexvieirasj">
        <img src="https://avatars.githubusercontent.com/u/23263907" width="100px;" alt="Foto de Alex Vieira no GitHub"/><br>
        <sub>
          <b>Alex Vieira</b>
        </sub>
      </a>
    </td>
  </tr>
</table>

## 📝 Licença

Esse projeto está sob licença. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

[⬆ Voltar ao topo](#-brazilian-football-database-)
