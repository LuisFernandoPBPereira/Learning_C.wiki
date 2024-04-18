<div align="center">
      <h1>O que são headers em C?</h1>
</div>

<p>
    <ul>
         <li>Headers são arquivos criados manualmente e/ou bibliotecas da linguagem C que podem ser importadas para o arquivo com extensão ".c".</li>
         <li>A extensão dos arquivos headers são ".h".</li>
         <li>Existem 2 tipos de importações para diferentes finalidades:</li>
         <ul>
              <li><strong>#include &lt;stdio.h&gt;</strong>: essa importação com os caracteres "&lt;&gt;" são usadas para importar bibliotecas, como o exemplo dado com a stdio.h.</li>
              <li><strong>#include "arquivo.h"</strong>: essa importação com aspas, funcionam para arquivos criados manualmente.</li>
         </ul>
 </ul>

<br/>

<div align="center">
      <h2>Como funciona os arquivos header?</h2>
</div>
<ul>
    <li>Primeiro criamos o arquivo com o nome desejado com a extensão ".h" -> nome.h</li>
    <li>Com o arquivo criado, ele deverá estar neste formato:</li>
    
```C
    #ifndef PILHA_H
    #define PILHA_H

    typedef struct no {
       int valor;
       struct no *proximo;
    } No;

    No *empilhar(No *pilha, int num);

    No *desempilhar(No **pilha);
 
    void imprimirPilha(No *pilha);

    #endif 
```

> [!IMPORTANT]
> <li>
>     <strong>#ifndef PILHA_H e #define PILHA_H</strong>: podemos ler como "Se não estiver definido (if not defined), se torna PILHA_H". 
>     Este trecho de código faz com que o conteúdo do arquivo seja aplicado apenas uma vez, evitando erros.
> </li>
> <li>
>     <strong>Funções</strong>: Bem parecido com as interfaces em POO, aqui declaramos as funções, mas não definimos suas instruções, apenas retorno, nome e parâmetros
> </li>
> <li>
>     <strong>endif</strong>: Garante que o conteúdo do arquivo foi incluído apenas uma vez.
> </li>
> </ul>

<br/>

<div align="center">
      <h2>Como usar o código de um arquivo header?</h2>
</div>

<ul>
     <li>
         Usamos o <strong>#include "nome.h"</strong> para um arquivo ".c" para única e exclusivamente definir o comportamento do código escrito no
         arquivo header
     </li>
     <li>
          Abaixo temos um exemplo de um código que define o comportamento de uma função definida no header:
     </li>
</ul>

```C
#include "nome.h"


No *empilhar(No *pilha, int num) {
  No *novoItem = malloc(sizeof(No));

  if (novoItem != NULL) {
    novoItem->valor = num;
    novoItem->proximo = pilha;

    return novoItem;
  } else {
    printf("Erro ao alocar memória...\n");
  }
  return NULL;
}
```

<br/>

> [!NOTE]
> <ul>
>      <li>
>          Após definir o comportamento de todas as funções, podemos importar o arquivo "nome.h" em qualquer outro arquivo ".c" para reutilizar código.
>          Apenas usando o comando #include "nome.h".
>      </li>
> </ul>
   
</p>