# Guia para o usuário

# Busca

O campo de busca aceita a notação ```FIELD:VALUE```. Onde ```FIELD```é o nome do campo dos documentos onde ```VALUE``` será buscado. Por exemplo, podemos buscar por ```word_pt:casa``` quando queremos os synsets onde a string casa ocorre no campo ```word_pt```. Os campos existentes são: ```word_pt```, ```word_en```, ```gloss_pt```, ```gloss_en```, ```nomlex_verb```, ```nomlex_noun``` e ```id```. 

Para listar todos os synsets, buscamos por ```*:*```. Dizendo assim que desejamos buscar por qualquer valor em qualquer campo. Também podemos omitir o campo simplesmente informando a string que desejamos buscar.

```limit``` é um novo parâmetro de url. No momento, não temos nenhum controle ou link na interface para colocar este parâmetro na url, vc precisa editar a url na mão e adicionar este parâmetro.

http://wnpt.brlcloud.com/wn/search?term=sea&limit=200

Ver http://www.openjems.com/solr-regex-tutorial/

Podemos também usar expressões regulares colocando no campo de busca 

```
word_pt:/.*_.*/
```

Vide http://wnpt.brlcloud.com/wn/search?term=word_pt%3A%2F.*_.*%2F




o que é a wordnet

synset, word, sense, glosa, exemplo

como navegar

como sugerir


## Como Votar

A votacao funciona similar ao reddit: usuarios podem votar pra "cima" ou para "baixo", ou remover o voto. tambem similar ao reddit, para remover o voto, basta clicar novamente na seta previamente utilizada. por exemplo, para remover um voto para "cima", voce deve clicar na seta para cima novamente. ela mudara' de cor para cinza. 

http://www.reddit.com/wiki/voting

## links para outros recursos