* SingleCall and Singleton  
* Marshal by value and Marshal by reference
* [Exercises](#exercises)

## SingleCall and Singleton

The difference between SingleCall and Singleton is that, for SingleCall , every incoming request will get a new instance of the defined type created to handle that call. Each instance will have its own memory space and instance variables, but they can still share static and global variables, external resources, files, network connections, etc. If the SingleCall class is coded to access any shared memory state in a thread-unsafe manner, then you will have issues.

A Singleton, on the other hand, only gets one instance created for all incoming requests, so by definition, every instance variable in use within that singleton is, in fact, shared among all incoming requests.

# Exercises  


<b>1) Numa aplicação distribuída, baseada no modelo cliente/servidor, quais as vantagens e desvantagens de usar como intermediário entre cliente e servidor um middleware de espaço partilhado (tuple space).</b>

Vantagens:  
* Não é necessário os clientes e servidores estarem activos em simultâneo. 
* Balanceamento de carga e tolerância a falhas implícito, pois é possível adicionar servidores de forma transparente para os clientes.
* Desenho de aplicações mais simples com persistência, acesso concorrente e transaccional garantidos pelo Space.

Desvantagens:  
* Overhead devido à indirecção (acessos ao Space) da comunicação entre clientes e servidores.
* Overhead devido à indirecção (acessos ao Space) da comunicação entre clientes e servidores.
* Bottleneck no acesso ao Space.
* Dificuldade de manter consistência entre múltiplos Spaces, ou mesmo ter a noção de Tuple Space distribuído.  
 
<b>2) Considere que tem as classes apresentadas e que pretende usá-las num servidor em .NET Remoting. Que alterações tinha de efetuar e qual o modo de ativação (SingleCall ou Singleton) que usaria na configuração do servidor?.  (Note que não precisa de implementar os métodos) </b>
 
 ```
public class Server  {    
     void insert(Book bk)            { // insere um novo Book numa BD }    
     Book getBook(string isbn)       { // Pesquisa um Book numa BD } 
} 
 
public class Book {    public string titulo;    public string isbn; } 
 ``` 
Inicialmente pode haver uma separação de implementação e interface exposta, IServer com os métodos expostos e Server com as implementações e estado.
A classe Server deve extender MarshalByRefObject (o estado tem que ser partilhado entre clientes logo o valor apenas não ajuda), implementar IServer e ter algum estado onde guardar os livros recebidos em insert.
Se o modo de activação fosse SingleCall então o servidor não materia estado entre chamadas a métodos, o que não permitiria por exemplo a inserção de um livro e imediatamente depois obtenção do mesmo. SingleCall criaria uma nova instância entre chamadas. Singleton é a activação a usar, que permite a vários clientes usar a informação do servidor. A classe Book deve ser [serializable].  


<b>3) Justifique a vantagem, em .NET Remoting, de uma aplicação cliente invocar assincronamente múltiplas operações com elevado tempo de execução, num servidor implementado com um objeto remoto em modo SingleCall? </b>

Em modo Singleton podia bloquear o servidor para outros clientes quanto que em SingleCall há uma instância para cada uma das chamadas assíncronas.
 
<b>4) Em .NET Remoting, se na chamada de um método, de um servidor, tiver um parâmetro que é um objeto MarshalByRefObject, quais os cuidados a ter na configuração do canal do lado do servidor? </b>

Neste caso é necessário mudar de low (nível de deserialização automática predefinido) a para full.
 
<b>5) Considere um sistema distribuído, constituído por 4 processos (p0,p1,p2,p3), que utiliza comunicação por multicast fiável e um mecanismo baseado em relógios vetoriais que garante ordenação causal de mensagens.  O estado dos relógios locais é: p0=[7,2,5,1] ; p1=[7,2,4,1] ; p2=[6,2,5,1]  ; p3=[7,2,5,2]. Considerando que p0 vai enviar uma mensagem multicast, apresente qual o vetor de relógios que será enviado na mensagem e justifique o que acontece na receção dessa mensagem em p1, p2 e p3.  </b>

The conditions that guarantee causal ordering are: 

```
j - emiting process
1 - Vm[j] = Vk[j]+1
2 - Vm[i] <= Lk[i] for every i != j
```

The ordered vectors are:  

|P0|P1|P2|P3|
|--|--|--|--|
|7 |7 |6 |7 |
|2 |2 |2 |2 |
|5 |4 |5 |5 |  
|1 |1 |1 |2 |

Because P0 is the sender process its coordenate is incremented to 8. The new table is then:  

|P0|P1|P2|P3|
|--|--|--|--|
|8 |7 |6 |7 |
|2 |2 |2 |2 |
|5 |4 |5 |5 |  
|1 |1 |1 |2 |

P1 : Message on hold, because `4 > 5` and that breaks rule 2.  
P2 : Message on hold because `6 + 1 < 8`, breaks rule 1.  
P3 : Is ok.  
 
<b>6) Indique a consequência de definir um serviço WCF, como se indica de seguida, no caso de existirem muitos clientes do serviço a acederem em concorrência ao mesmo.</b>  
```
[ServiceBehavior (InstanceContextMode=InstanceContextMode.Single, ConcurrencyMode = ConcurrencyMode.Single)]           
public class SomeService : ISomeContract { …. }
```      

Nesta definição há dois aspectos a considerar, o `InstanceContextMode` e o `ConcurrencyMode`.
* `Instance Context Mode` : visto que se encontra definido como single, apenas há uma instância partilhada por todos os clientes do servidor. Todos eles têm um proxy para esta instância. Se fosse per call o problema não seria tão grave, pois cada cliente podia fazer as chamadas que quisesse sem ter de esperar por outros. 
* `Concurrency Mode` : no caso de ser multiple o modo de concorrência poderia haver vários clientes a aceder ao serviço que não haveria problema. Juntamente com o problema da instância ter um contexto single o facto de concurrência ser single obriga a que cada cliente que tente aceder ao serviço teria que esperar pela sua vez (bloqueante) no caso de outro cliente estar a usá-lo. 

