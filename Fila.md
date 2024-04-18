<div align="center">
      <h1>Como criar uma Fila em C?</h1>
</div>

<br/>

<div align="center">
      <h2>Conceito:</h2>
</div>

<p>
    A melhor abstração de uma fila, é basicamente qualquer tipo de fila da vida real. O primeiro que chega, é o primeiro a sair, também conhecido como:
    <ul>
         <li>First In, First Out (FIFO)</li>
         <li>Last In, Last Out (LILO -> O último que chega, é o último a sair)</li>
    </ul>
</p>

<br/>

<div align="center">
      <h2>Passo a passo:</h2>
</div>

<br/>

<h3>Para criarmos uma fila, devemos seguir alguns passos:</h3>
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

<ul>
     <li>Para inserir na fila, devemos criar a seguinte função:</li>
</ul>

```C
void inserirNaFila(No **fila, int num){
	No *aux, *novoItem = malloc(sizeof(No));

	if(novoItem != NULL){
		novoItem->valor = num;
		novoItem->proximo = NULL;

		if(*fila == NULL){
			*fila = novoItem;
		}
		else{
			aux = *fila;

			while(aux->proximo != NULL){
				aux = aux->proximo;	
			}
			aux->proximo = novoItem;
		}
	}
	else printf("Erro ao alocar memória\n");
}

```

<br/>

<ul>
     <li>Para remover da fila:</li>
</ul>

```C
No *removerDaFila(No **fila){
	No *remover = NULL;
	
	if(*fila != NULL){
		remover = *fila;
		*fila = remover->proximo;
	}
	else printf("\nFila vazia\n");

	return remover;
}
```

<br/>

<ul>
     <li>Para imprimir:</li>
</ul>

```C
void imprimirFila(No *fila){
	while(fila != NULL){
		printf("%d\n", fila->valor);
		fila = fila->proximo;
	}
}
```

<h3>Pronto, temos uma pilha criada, apenas resta printar os dados da fila.</h3>
