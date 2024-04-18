<div align="center">
      <h1>Como criar uma Lista Simplesmente Encadeada em C?</h1>
</div>

<br/>

<div align="center">
      <h2>Conceito:</h2>
</div>

<p>
    A lista pode ser comparada com uma lista de compras, não há regras de inserção e nem de remoção.
</p>

<br/>

<div align="center">
      <h2>Passo a passo:</h2>
</div>

<br/>

<h3>Para criarmos uma lista, devemos seguir alguns passos:</h3>
<ul>
     <li>Criar uma struct Nó com a seguinte estrutura:</li>
</ul>

```C
typedef struct no{
	int valor;
	struct no *proximo;
} No;
```

<br/>

> [!IMPORTANT]
> <ul>
>      <li>Para inserir na lista, podemos fazer 3 tipos de inserções diferentes:</li>
>      <ul>
>           <li>Inserção no Início</li>
>           <li>Inserção no Meio</li>
>           <li>Inserção no Fim</li>
>      </ul>
> </ul>

<h3>Inserção no Início</h3>

```C
void inserirNoInicio(No **lista, int num)
{
  No* novoItem = malloc(sizeof(No));

  if(novoItem != NULL){
    novoItem->valor = num;
    novoItem->proximo = *lista;
    *lista = novoItem;
  }
  else printf("\nErro ao alocar memoria\n");
}

```

<br/>

<h3>Inserção no Meio</h3>

```C
void inserirNoMeio(No **lista, int num, int anterior)
{
  No *novoItem = malloc(sizeof(No));

  if(novoItem != NULL)
  {
    novoItem->valor = num;

    if(*lista == NULL
      ){
      novoItem->proximo = NULL;
      *lista = novoItem;
    }
    else
    {
      No *aux = *lista;
      
      while(aux->valor != anterior && aux->proximo != NULL)
        aux = aux->proximo;

      novoItem->proximo = aux->proximo;
      aux->proximo = novoItem;
    }
  }
  else printf("\nErro ao alocar memoria\n");
}

```

<br/>

<h3>Inserção no Fim</h3>

```C
void inserirNoFim(No **lista, int num)
{
  No *aux, *novoItem = malloc(sizeof(No));

  if(novoItem != NULL)
  {
    novoItem->valor = num;
    novoItem->proximo = NULL;

    if(*lista == NULL)
      *lista = novoItem;
    else
    {
      aux = *lista;
      while(aux->proximo != NULL)
        aux = aux->proximo;

      aux->proximo = novoItem;
    }
  }
  else printf("\nErro ao alocar memoria\n");
}

```
