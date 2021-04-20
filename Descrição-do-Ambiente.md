## :gear: Versões dos projetos
Certifique-se que tenha essas versões ou superior instaladas em sua máquina para o uso das funcionalidades.

[**Python:** 3.9.0](https://www.python.org/downloads/release/python-390/)

[**PostgreSQL:**](https://www.postgresql.org/download/)

**Django:** 3.1.7

## Instalando o Django 

```
pip install Django==3.1.0
```
## Baixando o projeto

---
Esse passo a passo, ira te ensinar a clonar esse projeto em sua maquina através do Git bash.
Para iniciar copie a URL do projeto como é mostrado na foto a baixo.

![copy url repositorio](https://github.com/kanatius/Integrador_6_periodo/blob/c0bacc6423d02c9ad5143f9febff63356b1c5c59/documenta%C3%A7%C3%A3o/Imagens/Wiki/copy-cod.png)

Em seguida abra o Git bash e entre na página que você deseja clonar o projeto, como mostra na imagem a seguir.
```
**Comando para clonar:** git clone _seguido do link do projeto_

```

![git bash](https://github.com/kanatius/Integrador_6_periodo/blob/c0bacc6423d02c9ad5143f9febff63356b1c5c59/documenta%C3%A7%C3%A3o/Imagens/Wiki/clone-gitbash.png)

Pronto, o projeto já esta em sua máquina!

---
Abra-o no editor de código desejado, e antes de qualquer coisa crie uma maquina virtual, instale as dependências do projeto e gere as tabela no banco de dados, conforme as instruções abaixo.

## Criar maquina virtual no projeto
**Windows**
```
Comando para criar > python -m venv venv
```
```
Para ativar a maquina virtual > venv/Scripts/activate
```

## Instale as Dependência(Bibliotecas do projeto)
```
Comando: pip install -r requirements.txt
```

## Criar migrate(Tabelas no Banco de Dados)
_Obs: Crie um banco de dados antes de criar as migrates_

**Comandos**
```
Para criar as migrations > python manage.py makemigrations
```
```
Para aplicar as migrations > python manage.py migrate
```

