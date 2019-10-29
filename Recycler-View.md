Faz a reciclagem de views (componentes), deixando só carregados o que o usuário vê na tela, e o resto ir carregando de acordo com a tela.

## Adapter

Responsável por gerenciar e adaptar as views. Ele é responsável em criar uma view para cada item do conjunto de dados. Vai verificar o tamanho da lista, inflar o layout, ele também determina a quantidade da lista. O adapter não é usado só no Recycler View.

**Tipos de lista**
- ListView (linhas)
- GridView (colunas)

### Recycler View

- RecyclerView
- LayoutManager
- Adapter
- ViewHolder
- classe modelo

## Relacionamento 

### Layout

- Recycler View sempre vai ser usado em uma activity
- São dois layouts: uma para a lista inteira(main_activity), outra para cada item da lista(item_recyclerView)

![Layout RecyclerView](https://github.com/ninalofrese/androidcore/blob/master/ComponentsActivities/listaalunos/recyclerView1.jpg)

### Java

![Layout RecyclerView](https://github.com/ninalofrese/androidcore/blob/master/ComponentsActivities/listaalunos/recyclerView2.jpg)

**Modelo (Contato, neste caso)**
- tem os atributos do modelo, construtores, getters e setters


**Adapter**
- Extends a RecyclerView.Adapter<ContatoAdapter.ViewHolder> e criar a classe ViewHolder dentro do Adapter, só pelo "choro" do ViewHolder, que pede para sobrescrever 3 métodos
- Atributo do tipo List
- Construtor para a classe específico
- Sobrescrever os métodos: 
1. onCreateViewHolder(infla o layout do item)

```
View view = LayoutInflater.from(parent.getContext()).inflate(R.layout.item_aluno, parent, false);
return new ViewHolder(view);
```

2. onBindViewHolder(cria uma instância da classe modelo, que recebe a posição do item da lista - é tipo um for para popular a lista)

```
onBindViewHolder(@NonNull ViewHolder holder, int position){
Contato contato = lista.get(position);
holder.onBind(contato);
}
```

3. getItemCount(é o tamanho da lista)  

**ViewHolder**
- Declarar os componentes da view
- Extends RecyclerView.ViewHolder
- Sobrescrever o construtor
- Faz o findViewbyId
- Declara o método onBind(Modelo modelo) - ele que é chamado no onBindViewHolder, no Adapter

```
public void onBind(Contato contato){
textViewNome.setText(contato.getNome());
textView.setText(contato.getTelefone());
}
```

**MainActivity**
- Declarar o componente e a classe Adapter
- Declarar a lista do modelo, já inicializando (como ArrayList, no caso)
- No onCreate, setar:
1. Seta a lista na classe Adapter, porque ela sempre tem um construtor específico, que recebe uma lista. Neste caso a lista está em um método que retorna uma lista.
2. Adapter no RecyclerView com o `recyclerView.setAdapter(adapter)`
3. Seta LayoutManager no RecyclerView (define como a lista vai ser, se vai ser linha, grid, mosaico, etc.)

```
recyclerView = findViewById(R.id.recycler_alunos);
adapter = new AlunoAdapter(retornarLista());
recyclerView.setAdapter(adapter);
//muda para o layout que preferir LinearLayoutManager, GridLayoutManager, etc.
recyclerView.setLayoutManager(new LinearLayoutManager(this));
```

## Listener

Quando se quer levar de um item da lista para uma nova activity, precisa adicionar um listener ao contexto.

![RecyclerView com Listener](https://github.com/ninalofrese/androidcore/blob/master/ComponentsActivities/revisaorecycler/recyclerListener.jpg)

### Interface
Só criar a interface e um método que ficará a cargo da ação de click

### MainActivity (activity do elemento RecyclerView)

- Implementa a interface e sobrescreve o método passando o objeto por uma intent, dentro de um bundle.

### Adapter
- Cria um atributo para o listener do tipo da Interface
- Chama o método da interface dentro da ação do click do CardView

```
holder.itemView.setOnClickListener(new View.OnClickListener() {
    @Override
    public void onClick(View view) {
        listener.onClick(produto);
    }
});
```

***

- [Link útil de recycler que mostra como adicionar, alterar e remover itens](https://medium.com/android-dev-br/listas-com-recyclerview-d3f41e0d653c)
- [Outro método de implementar o adapter](https://hackernoon.com/android-recyclerview-onitemclicklistener-getadapterposition-a-better-way-3c789baab4db)
- [Adicionando dividers, horizontal scrolling, swipe delete, etc, em Recycler View](https://www.androidhive.info/2016/01/android-working-with-recycler-view/)
- [Modo de seleção de itens de uma recycler view](https://www.grokkingandroid.com/statelistdrawables-for-recyclerview-selection/)