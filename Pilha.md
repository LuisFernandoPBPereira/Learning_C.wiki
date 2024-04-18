<div align="center">
      <h1>Como criar uma Pilha em C?</h1>
</div>

<br/>

<div align="center">
      <h2>Conceito:</h2>
</div>

<p>
    A melhor abstração de uma pilha, é uma pilha de pratos em uma pia. Cada vez que inserimos um prato na pilha, sempre o colocamos no topo, 
    pois seria complicado colocá-lo na parte de baixo. <br/> A mesma coisa funciona para a remoção de um prato, sempre tiramos o prato de cima.
    Podemos compreender a pilha com dois termos: 
    <ul>
         <li>First In, Last Out (FILO -> O primeiro que entra, é o último a sair)</li>
         <li>Last In, First Out (LIFO -> O último que entra, é o primeiro a sair)</li>    
    </ul>
</p>

<br/>

<div align="center">
      <h2>Passo a passo:</h2>
</div>

<br/>

<h3>Para criarmos uma pilha, devemos seguir alguns passos:</h3>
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
     <li>Criar uma função que retorna um ponteiro da struct Nó:</li>
</ul>

```C
No* empilhar(*topo){
	No* novoItem = malloc(sizeof(No));
	if(novoItem){
		novoItem->valor = // Atribuição de valor;
		novoItem->proximo = topo;
		return novoItem;
	}
	else printf("Erro ao alocar memória");

	return NULL;
}
```

<br/>

<ul>
     <li>Criar uma função para desempilhar que retorna um ponteiro de struct Nó:</li>
</ul>

```C
No* desempilhar (No **topo){
	if(*topo != NULL){
		No *remover = *topo;
		*topo = remover->proximo;

		return remover;
	}
	else printf("pilha vazia\n");

	return NULL;
}
```

<br/>

<ul>
     <li>Para imprimir a pilha:</li>
</ul>

```C
void imprimirPilha(No *topo){
	while(topo != NULL){
		//Imprima aqui usando a variável topo
		topo = topo->proximo;
	}
}	
```

<h3>Pronto, temos uma pilha criada, apenas resta printar os dados da pilha.</h3>
