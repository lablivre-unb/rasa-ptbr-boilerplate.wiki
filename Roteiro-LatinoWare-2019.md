# Mini Curso LatinaWare 2019

Siga este passo a passo para ter construir seu **chatbot** :robot:

### Criando seu ChatBot

1. Faça um `Fork` do projeto em sua organização ou conta no `GitHub`

![fork](images/fork.png)
![fork2](images/fork2.png)
![fork3](images/fork3.png)
![fork4](images/fork4.png)

1. Renomeeie o projeto com o nome desejado:


![rename](images/rename.png)

1. Clone o projeto em uma pasta desejada:

```sh
git clone https://github.com/<seu_usuario>/<seu_projeto>
```

![clone](images/clone.png)


1. Acesse a pasta do projeto:

```sh
cd <pasta_do_projeto>
```

1. Execute o comando abaixo para construir todos os `containers`, `treinar` e  `executar` seu navegador com o bot no ar.

```sh
sudo make first-run
```

![first-run](images/first-run.png)
![webchat](images/webchat.png)
![webchat2](images/webchat2.png)

Ótimo! agora você tem **seu** chatbot configurado e pronto para ser editado!

### Customizando seu ChatBot

1. Defina um tema que queira que seu chatbot seja capaz de falar.

1. Defina o nome, persona e o que mais quiser sobre o seu chatbot.

1. Na pasta `bot/` está todos os dados referentes ao chatbot Rasa.

![bot](images/bot.png)

1. Para atualizar o conteúdo bot seu `chatbot` crie intenções no arquivo `bot/data/nlu.md`

1. Atualize as `intents` criadas no arquivo `bot/domain.yml`

1. Adicione exemplos de conversa com as intenções novas no arquivo `bot/data/stories.md`

1. Atualize as `utters` criadas no arquivo `bot/domain.yml`

1. Treine novamente seu chatbot

```sh
make train
```

1. Converse com ele no shell

```sh
make run-shell
```

### Evoluindo seu ChatBot

1. Caso você tenha algum problema durante a atualização do conteúdo do seu chatbot, verifique se todos os arquivos estão corretos:

```sh
make validate
```

1. Use o seguinte comando para construir o container de `jupyter-notebooks`

```sh
make run-notebooks
```

![jupyter](images/jupyter.png)
![jupyter2](images/jupyter2.png)
![jupyter3](images/jupyter3.png)

1. Execute os `jupyter-notebooks` para validar suas `intents`

1. Execute os `jupyter-notebooks` para validar suas `stories`


Nos notebooks você encontrará toda a documentação para gerar e interpretar dados referentes a evolução do seu chatbot.

### Colocando seu ChatBot em Produção

### Analisando seu ChatBot

1. Construa todos os containers de `analytics`

```
make build-analytics
```

![waitkibana1](images/waitkibana1.png)
![waitkibana2](images/waitkibana2.png)

1. Analise os dados mostrados no `Kibana`

### Contribuindo para o Boilerplate
