# Documentacao das Modificacoes

Este arquivo registra as correcoes realizadas no Sistema Academico.

## Arquivos modificados

- `app.py`
- `db.py`
- `Aluno.py`
- `Disciplina.py`
- `Sistema_academico.py`
- `templates/erro.html`
- `static/styles.css`
- `README.md`

As mesmas alteracoes tambem foram aplicadas na copia interna do projeto em
`Auladeprogramacao-main/`.

## Correcoes realizadas

### Banco de dados

O arquivo `db.py` foi ajustado para permitir que o sistema continue usando o
SQLite local quando o pacote `mysql-connector-python` nao estiver instalado.
Antes, a importacao obrigatoria do MySQL podia impedir a aplicacao de iniciar.

### Aplicacao Flask

O arquivo `app.py` recebeu validacoes adicionais para evitar falhas ao salvar
dados invalidos no banco.

Foram melhorados os seguintes pontos:

- Validacao de IDs de aluno, disciplina e professor.
- Verificacao se o aluno selecionado existe antes de matricular.
- Verificacao se a disciplina selecionada existe antes de matricular.
- Verificacao se o professor selecionado existe antes de cadastrar ou editar
  disciplina.
- Tratamento melhor para edicao de matriculas duplicadas.
- Reativacao correta de matriculas que haviam sido removidas da interface.
- Uso do erro de MySQL importado pelo proprio `db.py`, permitindo fallback para
  SQLite.

### Classes de orientacao a objetos

O arquivo `Disciplina.py` foi corrigido para manter os relacionamentos entre
professores, disciplinas e alunos mais consistentes.

Agora, ao trocar o professor de uma disciplina, a disciplina e removida da lista
do professor antigo e adicionada ao novo professor.

Tambem foi criado o metodo `remover_aluno`, que remove o vinculo nos dois lados:

- Remove o aluno da disciplina.
- Remove a disciplina da lista do aluno.

O arquivo `Aluno.py` foi ajustado no metodo `remover_dados`, evitando problemas
ao alterar a lista de disciplinas enquanto ela esta sendo percorrida.

O arquivo `Sistema_academico.py` recebeu protecoes contra duplicidade em:

- Cadastro de aluno por matricula.
- Cadastro de professor por registro.
- Cadastro de disciplina por codigo.
- Edicao de aluno para uma matricula ja existente.
- Edicao de professor para um registro ja existente.
- Edicao de disciplina para um codigo ja existente.

### Interface

O arquivo `static/styles.css` foi ajustado para melhorar contraste e leitura.
A paleta anterior deixava partes importantes da interface com baixo contraste.

### Mensagem de erro

O arquivo `templates/erro.html` foi atualizado para nao assumir apenas
`localhost:3306`. A mensagem agora considera que o banco pode estar configurado
por variaveis de ambiente ou que o sistema pode usar SQLite local.

### README

O `README.md` recebeu instrucoes para Windows usando o comando `py`, alem de
ajuste na descricao do `db.py`, que agora informa corretamente o suporte a
MySQL e SQLite.

## Validacoes executadas

Foram executadas validacoes de sintaxe com:

```bash
py -m py_compile app.py db.py relatorios.py Pessoa.py Aluno.py Professor.py Disciplina.py Sistema_academico.py
```

Tambem foram testadas as principais rotas da aplicacao Flask:

- `/`
- `/alunos`
- `/professores`
- `/disciplinas`
- `/matriculas`
- `/relatorios/json`
- `/relatorios/pdf`

Todas responderam com status `200`.

## Observacao sobre execucao no Windows

Nesta maquina, o comando `python` apontava para o atalho da Microsoft Store.
Por isso, os testes foram executados com:

```bash
py
```

Para iniciar a aplicacao no Windows, use:

```bash
py app.py
```

