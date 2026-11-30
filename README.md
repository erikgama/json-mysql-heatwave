# JSON no MySQL HeatWave

**Do documento ao índice, do CRUD à análise.**

Apresentação em português de **Erik Gama — MySQL Solution Engineer**, sobre armazenamento de documentos JSON no MySQL, acesso com SQL e X DevAPI, indexação no InnoDB e análise com HeatWave.

## Apresentação

[Baixar o PowerPoint — JSON-MySQL-HeatWave.pptx](./JSON-MySQL-HeatWave.pptx?raw=true)

O material contém **8 slides**, com exemplos fictícios e referências técnicas nas notas do apresentador. A versão original foi preservada.

| Slide | Assunto |
| --- | --- |
| 1 | JSON no MySQL HeatWave: visão geral |
| 2 | SQL e X DevAPI no MySQL/InnoDB |
| 3 | Exemplo de documento JSON de negócio |
| 4 | Tabela híbrida com colunas SQL e JSON |
| 5 | Índices sobre valores extraídos de caminhos JSON |
| 6 | CRUD de documentos com X DevAPI |
| 7 | Análise de consultas elegíveis com HeatWave |
| 8 | Leituras sobre JSON e JSON Duality Views |

## Como consultar

1. Baixe o arquivo pelo link acima.
2. Abra no Microsoft PowerPoint ou em um visualizador compatível com `.pptx`.
3. No PowerPoint, abra o painel **Notas** para consultar explicações, condições de uso dos recursos e fontes de cada slide.

A leitura do material não exige banco de dados ou conta na OCI. Para reproduzir os exemplos, será necessário um ambiente MySQL compatível com o recurso apresentado; o repositório não provisiona infraestrutura.

## Escopo técnico

Conforme as notas da apresentação:

- Os exemplos SQL de tabela híbrida e índices usam **MySQL 8.4** como referência.
- Coleções X DevAPI possuem estrutura própria. Uma tabela SQL com coluna JSON não se torna automaticamente uma coleção.
- SQL clássico e X Protocol são apresentados com as portas padrão **3306** e **33060**, respectivamente. A configuração real pode ser diferente.
- O slide de análise descreve suporte a JSON no cluster HeatWave a partir de **MySQL 9.0**, condicionado às funções suportadas, à carga das tabelas e à elegibilidade da consulta.
- Os índices B-tree apresentados atendem ao acesso pelo InnoDB. O material distingue esse acesso da execução analítica no HeatWave.
- Os artigos sobre JSON Duality Views tratam de versões diferentes das usadas nos exemplos SQL. Consulte os requisitos do recurso na versão do seu ambiente.

O material é conceitual e não apresenta um benchmark executado por este repositório. Os exemplos de documentos são fictícios. Consulte a documentação oficial para confirmar suporte e disponibilidade na versão utilizada.

## Arquivos

```text
.
├── JSON-MySQL-HeatWave.pptx  # Apresentação original
├── README.md                # Visão geral e orientação de leitura
└── REFERENCES.md            # Fontes citadas no material
```

## Referências

Veja [REFERENCES.md](./REFERENCES.md) para acessar os manuais e artigos citados na apresentação.

## Autoria e contribuições

**Erik Gama — MySQL Solution Engineer**

Sugestões de correção e dúvidas sobre o material podem ser registradas nas Issues deste repositório. Ao relatar uma questão técnica, informe o slide, a versão do MySQL e a fonte relevante. Não inclua credenciais nem dados de clientes.

## Licença e marcas

Este repositório ainda não define uma licença de reutilização. A disponibilização pública não concede, por si só, uma licença para modificar ou redistribuir o material. Oracle, MySQL e demais marcas pertencem aos respectivos titulares.
