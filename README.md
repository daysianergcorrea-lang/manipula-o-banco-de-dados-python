# Criação de Banco de Dados em Python

Projeto acadêmico desenvolvido em Python para criação e manipulação de banco de dados.

## Tecnologias utilizadas

- Python
- SQLite

## Objetivo

Desenvolver um sistema simples para criação de banco de dados como atividade da faculdade.

## Como executar

1. Repositório:

```bash
git clone https://github.com/daysianergcorrea-lang/manipula-o-banco-de-dados-python.git
```

2. Execute:

```bash
import sqlite3
import csv


# nome do arquivo CSV e o nome do banco SQLite
arquivo_csv = "empresa0.csv"

#  banco de dados criado pelo Python
banco_sqlite = "banco_empresas.db"

# criação do dicionario da natureza jurídica
natureza_juridica = {
    "2062": "Sociedade Empresária Limitada",
    "2135": "Empresário Individual",
    "2305": "Empresa Individual de Responsabilidade Limitada",
    "2313": "Empresa Individual de Responsabilidade Limitada de Natureza Simples",
    "2143": "Cooperativa",
    "3999": "Associação Privada"
}

# criação do dicionário do porte da empresa
porte_empresa = {
    "00": "Não informado",
    "01": "Micro Empresa",
    "03": "Empresa de Pequeno Porte",
    "05": "Demais"
}


# criação do banco
conexao = sqlite3.connect(banco_sqlite)
cursor = conexao.cursor()


# criação da tabela empresas no banco

cursor.execute("""
CREATE TABLE IF NOT EXISTS empresas (
    cnpj_basico TEXT,
    razao_social TEXT,
    natureza_juridica TEXT,
    descricao_natureza_juridica TEXT,
    qualificacao_responsavel TEXT,
    capital_social TEXT,
    porte_empresa TEXT,
    descricao_porte_empresa TEXT,
    ente_federativo TEXT
)
""")


with open(arquivo_csv, "r", encoding="latin1") as arquivo:
    leitor = csv.reader(arquivo, delimiter=";")

    # para cada linha encontrada no CSV
    for linha in leitor:

        cnpj_basico = linha[0]
        razao_social = linha[1]
        codigo_natureza = linha[2]
        qualificacao_responsavel = linha[3]
        capital_social = linha[4]
        codigo_porte = linha[5]
        ente_federativo = linha[6]
        descricao_natureza = natureza_juridica.get(
            codigo_natureza,
            "Descrição não encontrada"
        )
        descricao_porte = porte_empresa.get(
            codigo_porte,
            "Descrição não encontrada"
        )

        cursor.execute("""
        INSERT INTO empresas (
            cnpj_basico,
            razao_social,
            natureza_juridica,
            descricao_natureza_juridica,
            qualificacao_responsavel,
            capital_social,
            porte_empresa,
            descricao_porte_empresa,
            ente_federativo
        )
        VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?)
        """, (
            cnpj_basico,
            razao_social,
            codigo_natureza,
            descricao_natureza,
            qualificacao_responsavel,
            capital_social,
            codigo_porte,
            descricao_porte,
            ente_federativo
        ))

conexao.commit()

# teste de apenas algumas linhas
cursor.execute("""
SELECT 
    cnpj_basico,
    razao_social,
    natureza_juridica,
    descricao_natureza_juridica,
    porte_empresa,
    descricao_porte_empresa
FROM empresas
LIMIT 20
""")

registros = cursor.fetchall()

print("Primeiros registros cadastrados no banco:")
for registro in registros:
    print(registro)


conexao.close()

print("Importação finalizada!")
```

## Autora

Daysiane Gomes
