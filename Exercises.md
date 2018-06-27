* [Web Application Development](#web-application-development)
* [Distributed Systems](#distributed-systems)  

# Web Application Development  

<b>1. When designing an HTTP based interface, what are the advantages on using idempotent methods versus non idempotent methods?</b>

| Method | Idempotent | Safe |
|--|--|--|
|OPTIONS|yes|yes|
|GET|yes|yes|  
|HEAD|yes|yes|
|PUT|yes|no|
|POST|no|no|
|DELETE|yes|no|
|PATCH|no|no| 


* `Put`  

* `Patch`  
  The difference between the PUT and PATCH requests is reflected in the way the server processes the enclosed entity to modify the resource identified by the Request-URI. In a PUT request, the enclosed entity is considered to be a modified version of the resource stored on the origin server, and the client is requesting that the stored version be replaced. With PATCH, however, the enclosed entity contains a set of instructions describing how a resource currently residing on the origin server should be modified to produce a new version. The PATCH method affects the resource identified by the Request-URI, and it also MAY have side effects on other resources; i.e., new resources may be created, or existing ones modified, by the application of a PATCH.  
  Essencialmente um patch diz que instruções devem ser feitas para alterar um determinado recurso, essas instruções podem afectar outros recursos ou criar novos. Desta forma é não idempotente e não safe.

* `Idempotency`: Métodos idempotentes podem ser repetidos que o resultado do pedido é o mesmo:  
  * `get` retorna sempre o mesmo  
  * `put` altera sempre o mesmo por isso o resultado não muda  
* `Non Idempotency`: Pedidos que utilizam métodos não idempotentes têm resultados diferentes ao serem repetidos:    
  * `post` ao ser repetido cria um recurso diferente da segunda vez que for feito por exemplo.

* `Safe`: Métodos `safe` não alteram estado de um recurso, equanto que não safe alteram.

<b>2. When using a media type speciﬁcally designed for error representations, such as problem+json, can the server always respond with a 200 status code, since the error information is contained in the representation?</b>

It can but it definetly should not. Error codes in a response allow for fast interpretation of a response and follow the standard. Although an error code or code information can be attached to body of the message this would require the user to always check the body to determine if the response was actually successfull or not. And even then mistakes could be made since a successful response could be similar to a problem+json one. Of course one could always use content-type to check the type of the answer instead of the code but once again, that is not the standar and would require proper documentation specifying such implementation otherwise most api users would no easily pick of on this implementation detail.  

<b>3. Describe two advantages of hypermedia usage on HTTP APIs.</b>  
* Hypermedia is flexible. It allows resource representation modification or even extensibility without - if used correctly by the client - breaking backwards compatibility.
* High api discoverability. Most of the api information resides in it self. The fact that hypermedia resources link to another resources and can describe actions, embedded resource and more permits api transversing in a dynamic fashion.

<b>4. What does does the Collection+JSON media type deﬁne that isn’t available in the Siren media type?</b>
Query templates.

<b>5. Why can’t the javascript ﬁle that deﬁnes a NPM module be used directly on a browser, via a script element? What are the transformations done by Webpack that enable this usage?</b>

The problem with modules and the browser resides in the fact that the browser doesn't know how to interpret `require()` and as such cannot build a dependency graph or list of the application. Webpack does exactly that, it builds a dependency graph of all the application modules and bundles them up in one or more browser friendly bundle files. These files can be javascript code, css or whatever the code built needs to run effectively.

<b>6. In order to use browser-side routing (e.g. using react-router), how should the server-side routing be conﬁgured?</b>

<b>7. Implement a React component that receives the following properties: an URL, a time interval, and a callback function. This component performs a periodic GET request on the provided URL, using the deﬁned time interval, and presents the last 10 response status codes (or errors) in the DOM, sorted from the most recent to the least recent. If the status code doesn’t represent success (or a response is not received), then the callback function must also be called.</b>

<b>Solution</b> : []()

<b>8. In the OpendID Connect speciﬁcation, what is the speciﬁed way for the Authorization Server (AS) to authenticate the user?</b>  

<b>Resources</b> : [Authorization Server Authenticates User](http://openid.net/specs/openid-connect-core-1_0.html#Authenticates)  

If the request is valid, the Authorization Server attempts to Authenticate the End-User or determines whether the End-User is Authenticated, depending upon the request parameter values used. 

The methods used by the Authorization Server to Authenticate the End-User (e.g. username and password, session cookies, etc.) are beyond the scope of this specification.

The Authorization Server MUST attempt to Authenticate the End-User in the following cases:  

* The End-User is not already Authenticated.
* The Authentication Request contains the prompt parameter with the value login. In this case, the Authorization Server MUST reauthenticate the End-User even if the End-User is already authenticated.

The Authorization Server MUST NOT interact with the End-User in the following case:  

* The Authentication Request contains the prompt parameter with the value none. In this case, the Authorization Server MUST return an error if an End-User is not already Authenticated or could not be silently Authenticated.

<b>9. When using the MITREId Connect server, describe in detail the mechanim used by the Resource Server (RS) to obtain the information associated to an access token, including the structure of this information.</b>  

<b>Resources</b> : [MitreId Github](https://github.com/mitreid-connect/OpenID-Connect-Java-Spring-Server/wiki)

<b>10. In an HTTP request message, what are the diﬀerences between the target URI and the method?</b>  

<b>11. In the HTTP protocol, what are the diﬀerences between the POST and PUT methods? Describe in which circumstances should each one be used.</b>  

<b>12. In the HTTP protocol, if a response has a non-2xx status code, is the client still allowed to extract any information from the response body?</b>

It depends on the code that is used. Some codes, like 200 (Ok) :  

Aside from responses to CONNECT, a 200 response always has a payload, though an origin server MAY generate a payload body of zero length.  

If no payload is desired, an origin server ought to send 204 (No Content) instead. 205 (Reset Content) and 201 (Created) are also no payload responses.



<b>13. What is the purpose and structure of the Link HTTP header? In which circumstances should it be used?</b>  
The Link: header in HTTP allows the server to point an interested client to another resource containing metadata about the requested resource. It allows for the metadata to be given without actually touching the resource in question, even if it is a movie or a photograph. Typical uses of the linked metadata file may be to express:

* A map of different language, content-type and version-specific URIs.
* Licensing, such as Creative Commons.
* Information about how to edit the file.
* Policy information about appropriate use and/or distribution of the data.

<b>14. Describe the semantics and usefulness of the self link relation. Present one usage example.</b>  
The value "self" signifies that the URI in the value of the href attribute identifies a resource equivalent to the containing element. One usage might be, if one requests the product orders of a product management api on the target uri http://productmanagementapi.com/orders
```
"self" : {
    "href" : "http://productmanagementapi.com/orders"
}
```



<b>15. Implement the javascript function statusForAll(urls) that receives an array of URLs and performs a GET request on each one. It returns a promise that: 
* is fulﬁlled with an array of status codes, if all requests produced a response with a non-error status code;  

* is rejected when any request fails to produce a response, or the response has an error status code. </b>

<b>16. Present the javascript code produced by the following JSX expression.</b>  
```
<List a="b" c="5" e={a+b}> 
    <Item>aaaa</Item> 
    <Item>
        bbb
        <span>ccc</span>
        ddd
    </Item> 
</List>  
```

<b>17. Consider an application using the HAL media type to represent two resource types: student groups and students. The group representation contains links to each of the group’s students, using the member relation. The student name is represented in the name ﬁeld. Implement a React component that receives the URL for a group and presents the names of all it’s student members. This component should present a spinner image while loading the information.</b>  

<b>18. Consider a Single Page Application using the OpenID Connect (OIDC) protocol and the oidc-client library. What should the application’s server return on a GET request to the conﬁgured redirect uri?</b>  



# Distributed Systems

1) [2 val] Numa aplicação distribuída, baseada no modelo cliente/servidor, quais as vantagens e desvantagens de usar como intermediário entre cliente e servidor um middleware de espaço partilhado (tuple space).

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
Se o modo de activação fosse SingleCall então o servidor não materia estado entre chamadas a métodos, o que não permitiria por exemplo a inserção de um livro e imediatamente depois obtenção do mesmo. SingleCall criaria uma nova instância entre chamadas. Singleton é a activação a usar, que permite a vários clientes usar a informação do servidor.~
A classe Book deve ser [serializable]

3) <b>Justifique a vantagem, em .NET Remoting, de uma aplicação cliente invocar assincronamente múltiplas operações com elevado tempo de execução, num servidor implementado com um objeto remoto em modo SingleCall? </b>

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
 
<b>6) Uma das situações em que se usam algoritmos de eleição na implementação de sistemas distribuídos é no tratamento de falhas do processo coordenador. Explique como essa situação pode ser facilmente implementada quando se usa um middleware de comunicação por grupos, por exemplo o toolkit Spread? </b>
 
<b>7) [1 val] Indique a consequência de definir um serviço WCF, como se indica de seguida, no caso de existirem muitos clientes do serviço a acederem em concorrência ao mesmo.</b>  
```
[ServiceBehavior (InstanceContextMode=InstanceContextMode.Single, ConcurrencyMode = ConcurrencyMode.Single)]           
public class SomeService : ISomeContract { …. }
```      

Nesta definição há dois aspectos a considerar, o `InstanceContextMode` e o `ConcurrencyMode`.
* `Instance Context Mode` : visto que se encontra definido como single, apenas há uma instância partilhada por todos os clientes do servidor. Todos eles têm um proxy para esta instância. Se fosse per call o problema não seria tão grave, pois cada cliente podia fazer as chamadas que quisesse sem ter de esperar por outros. 
* `Concurrency Mode` : no caso de ser multiple o modo de concorrência poderia haver vários clientes a aceder ao serviço que não haveria problema. Juntamente com o problema da instância ter um contexto single o facto de concurrência ser single obriga a que cada cliente que tente aceder ao serviço teria que esperar pela sua vez (bloqueante) no caso de outro cliente estar a usá-lo. 


<b>8) [3 val] Pretende-se implementar um sistema distribuído em .NET Remoting, que disponibiliza um jogo de aventura, onde existem N cavernas (uma em cada máquina) com endereços do tipo tcp://caverna:8000/caverna[1..N]. Para além de um monstro feroz, cada caverna tem um tesouro de pedras preciosas que é composto por uma caixa, que tem associada uma chave secreta (string). Cada jogador, através de uma aplicação User, tenta colecionar tesouros comunicando em simultâneo com tantas cavernas quantas quiser. Jogar consiste em submeter o avatar do jogador constituído por um valor de chave (tentativa de acertar num tesouro) e um objeto callback para receção das respostas. Se o avatar contiver a chave correta, a resposta é a caixa com o tesouro ou, em caso contrário, a resposta é uma exception indicando que o monstro devorou o avatar do jogador forçando o mesmo a terminar de jogar.  
Proponha o esboço em C# das interfaces e classes que implementam o sistema, tanto do lado da aplicação Caverna como da aplicação User, incluindo a realização de uma jogada, bem como as informações que ache importantes para serem incluídas nos ficheiros de configuração. (Note que não é necessário escrever o XML dos ficheiros de configuração).</b>  
 
 
9) [3 val] Os vários serviços da Administração Publica compram frequentemente a múltiplos fornecedores produtos consumíveis, por exemplo papel, lápis etc.. Assim obrigou todos os fornecedores a implementar um serviço WCF com os contratos indicados à direita, que permite ao estado fazer consultas e encomendas de produtos. Existe também uma central de compras que disponibiliza um serviço WCF como indicado do lado esquerdo que permite obter todos os URLs dos fornecedores previamente registados, bem como um URL onde pode ser obtida a metadata associada aos contratos do serviço implementado por todos os fornecedores. 
 
[ServiceContract] public interface IFornecedores {   [OperationContract]   string[] getAllFornec(string codPr); } 
 
Este serviço está disponibilizado no  Url=http://CentralCompras/allFornec 
 
Obtenção da metadada associada aos contratos do serviço de encomenda disponibilizado por todos os fornecedores: Url=http://CentralCompras/metadata 
[ServiceContract] public interface IVendas {   [OperationContract]   Proposta getProposta(string codPr, int quant);   [OperationContract]   void encomendar(int numProposta); } [DataContract] public class Proposta {     [DataMember]     public int numProposta;     [DataMember]     public string codPr;     [DataMember]     public float unitPrice; } Considerando que o ISEL o incumbiu de realizar uma aplicação para comprar consumíveis, descreva os pressupostos do processo de desenvolvimento da aplicação, bem como um esboço de código C# que ilustre como encomendaria, ao menor preço unitário, 500 resmas de papel A4 (codProd=”RPA4”). 
 
 
10) [3 val] Tendo como referência o ficheiro WSDL (Web Service Definition Language) de um serviço WCF, fornecido em anexo, apresente o esboço em C# dos contratos do serviço descritos no ficheiro WSDL, bem como o troço de código de uma aplicação cliente que acede ao serviço WCF para invocar a(s) operação/operações que ele disponibiliza. 

```
<wsdl:definitions     . . .             xmlns:tns="http://SD.EXAME/"  targetNamespace="http://SD.EXAME/" >     <wsdl:types>        <xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema"  elementFormDefault="qualified"  targetNamespace="http://tempuri.org/">   <xs:element name="PubMsg">      <xs:complexType>    <xs:sequence>       <xs:element mlns:q1="http://schemas.datacontract.org/2004/07/"                            minOccurs="0" name="newMsg" nillable="true" type="q1:Msg"/>    </xs:sequence>      </xs:complexType>   </xs:element>   <xs:element xmlns:q2="http://schemas.microsoft/Serialization/Arrays"                                 name="previous" nillable="true" type="q2:ArrayOfint"/>  </xs:schema>   <xs:schema xmlns:xs="http://www.w3.org/XMLSchema"                     elementFormDefault="qualified"                   targetNamespace="http://schemas.datacontract.or/">   <xs:complexType name="Msg">      <xs:sequence>         <xs:element                          xmlns:q1="http://schemas.microsoft/Serialization/Arrays"                          minOccurs="0" name="lines"                                           nillable="true" type="q1:ArrayOfstring"/>    <xs:element minOccurs="0" name="nMsg" type="xs:int"/>      </xs:sequence>   </xs:complexType>   <xs:element name="Msg" nillable="true" type="tns:Msg"/>   <xs:complexType name="Error">      <xs:sequence>    <xs:element minOccurs="0" name="detail"                                                 nillable="true" type="xs:string"/>    <xs:element minOccurs="0" name="num" type="xs:int"/>      </xs:sequence>   </xs:complexType>   <xs:element name="Error" nillable="true" type="tns:Error"/>  </xs:schema>  <xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema"                   xmlns:tns="http://schemas.microsoft/Serialization/Arrays"                    elementFormDefault="qualified"                   targetNamespace="http://schemas.microsoft/Serialization/Arrays">   <xs:complexType name="ArrayOfstring">      <xs:sequence>     <xs:element minOccurs="0" maxOccurs="unbounded"                                  name="string" nillable="true" type="xs:string"/>      </xs:sequence>   </xs:complexType>   <xs:element name="ArrayOfstring" nillable="true"                                                        type="tns:ArrayOfstring"/>   <xs:complexType name="ArrayOfint">      <xs:sequence>         <xs:element minOccurs="0" maxOccurs="unbounded"                                                        name="int" type="xs:int"/>      </xs:sequence>   </xs:complexType>   <xs:element name="ArrayOfint" nillable="true"                           type="tns:ArrayOfint"/>  </xs:schema> </wsdl:types>
```