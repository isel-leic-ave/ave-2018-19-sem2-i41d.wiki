**Aulas**:
* _18-02-2019_ - [Aula 01 - Apresentação](#aula-01)
* _21-02-2019_ - [Aula 02 - Unmanaged, ligação estática](#aula-02)
* _21-02-2019_ - [Aula 03 - Managed, ligação dinâmica](#aula-03)
* _25-02-2019_ - [Aula 04 - Tipos em _runtime_ (Cap 4.1)](#aula-04)
* _28-02-2019_ - [Aula 05 - Programming with Metadata (Cap 4.2)](#aula-05)
* _28-02-2019_ - [Aula 06 - Propriedades (Cap 4.3 Special Methods)](#aula-06)
* _07-03-2019_ - [Aula 07 - Metadata and Extensibility (Cap 4.4)](#aula-07)
* _07-03-2019_ - [Aula 08 - Metadata and Extensibility (Cap 4.4)](#aula-08)
* _11-03-2019_ - [Aula 10 - Reflexão Arrays](#aula-10)
* _14-03-2019_ - Aula 11 - Laboratório - dúvidas do Trabalho 1
* _14-03-2019_ - Aula 12 - Laboratório - dúvidas do Trabalho 1
* _18-03-2019_ - [Aula 13 - Tipos Valor vs Referência](#aula-13)
* _21-03-2019_ - Aula 14 - Laboratório - dúvidas do Trabalho 1
* _21-03-2019_ - Aula 15 - Laboratório - dúvidas do Trabalho 1
* _26-03-2019_ - [Aula 16 - Exercícios de Reflexão e Custom Attributes](#aula-16)
* _28-03-2019_ - [Aula 17 - Tipos em runtime e Boxing (Cap 4.1, 5.1 a 5.5)](#aula-17)
* _28-03-2019_ - [Aula 18 - Chamada a Métodos (Cap 6.1 e 6.2)](#aula-18)
* _01-04-2019_ - [Aula 19 - System.Reflection.Emit](#aula-19)
* _04-04-2019_ - Aula 20 - Laboratório - dúvidas do Trabalho 2
* _04-04-2019_ - Aula 21 - Laboratório - dúvidas do Trabalho 2
* _08-04-2019_ - [Aula 22 - `new` vs `override` (6.2)](#aula-22)
* _11-04-2019_ - Aula 23 - Laboratório - dúvidas do Trabalho 2
* _11-04-2019_ - Aula 24 - Laboratório - dúvidas do Trabalho 2
* _15-04-2019_ - Aula 25 - Laboratório - dúvidas do Trabalho 2
* _18-04-2019_ - Interrupção lectiva (Páscoa)
* _22-04-2019_ - Interrupção lectiva (Páscoa)
* _29-04-2019_ - [Aula 26 - Sequences](#aula-26)
* _02-05-2019_ - [Aula 27 - Sequences -- expressões lambda e delegates](#aula-27)
* _02-05-2019_ - [Aula 28 - Sequences -- _Lazy_](#aula-28)
* _06-05-2019_ - [Aula 29 - Sequences -- _Generics_](#aula-29)
* _09-05-2019_ - [Aula 30 - yield and generators](#aula-30)
* _09-05-2019_ - [Aula 31 - Extension Methods and Linq](#aula-31)
* _13-05-2019_ - [Aula 32 - Delegates (Cap 6.5 do Essential .Net)](#aula-32)
* _16-05-2019_ - [Aula 33 - Laboratório - dúvidas do Trabalho 3](#aula-33)
* _16-05-2019_ - Aula 34 - Laboratório - dúvidas do Trabalho 3
* _20-05-2019_ - [Aula 35 - Exercícios: reflexão, interfaces e delegates](#aula-35)
* _23-05-2019_ - Aula 36 - Laboratório - dúvidas do Trabalho 3
* _23-05-2019_ - Aula 37 - Laboratório - dúvidas do Trabalho 3
* _27-05-2019_ - [Aula 38 - GC (Cap 21 do livro CLR via C# 4th edition)](#aula-38)
* _30-05-2019_ - Aula 39 - Laboratório - dúvidas do Trabalho 3
* _30-05-2019_ - Aula 10 - Laboratório - dúvidas do Trabalho 3
* _03-06-2019_ - [Aula 41 - Finalize (Cap 21 do livro CLR via C# 4th edition)](#aula-41)
* _06-06-2019_ - Aula 42 - **Exercícios**: Sistema de Tipos, Genéricos, _Delegates Internals_ e IL
* _06-06-2019_ - Aula 43 - **Exercícios**: IL, `yield` e sequências _lazy_

**Livro de Referência**: [Essential .NET, Volume 1: The Common Language
Runtime](https://www.oreilly.com/library/view/essential-net-volume/0201734117/),

---

## <a name="aula-01">Aula 01 - Apresentação</a>
_18-02-2019_

* Regras de Avaliação 
* Bibliografia recomendada
* Ferramentas: `csc`, `ildasm`, `ilasm`, `peverify`
* Página no Github

***

* Introdução ao âmbito da disciplina de Ambientes Virtuais de Execução--**AVE**
* AVE ~ VM (_virtual machine_)
* **Foco** no AVE e não na linguagem C#
* Evolução histórica das plataformas .Net e Java
* Exemplos de linguagens para a JVM (Java, kotlin, Scala) e linguagens para .NET
  (C#, F#, VB)
* Essencial do C# semelhante à linguagem Java. E.g. `class A { static void foo()
  { }}`
* Utilização do compilador de C# de linha de comando (`csc`)
* 2 tipos de módulos em .NET: `.exe` (por omissão) e `.dll` (`csc /t:library`)
* Configuração do ambiente consola `VsDevCmd.bat`

## <a name="aula-02">Aula 02 - Unmanaged, ligação estática</a>
_21-02-2019_

* Distinção entre **especificação** de um AVE (e.g. JVM, CLI) e sua
  **implementação** (e.g. Java SE HotSpot, .Net Framework, .Net Core)
* Vantagens do **Desenvolvimento de Sw por Componentes**:
    * Redução da complexidade;
    * Promover a reutilização.
* Noção de **Componente** como uma _Peça de Software Reutilizável_
* Distinção entre os papéis do programador que **fornece** um componente e o programador que **reutiliza** esse componente para a produção de uma aplicação, ou outro componente.
* Unidade de distribuição de componentes em Java: .class e Jar (conjunto de .class).
* Ambiente **Unmanaged** `<versus>` **Managed**

***

* Cenário _unmanaged_ e componentes com código em linguagem máquina (ficheiros .obj);
* Dificuldades da reutilização de componentes em ambiente _**unmanaged**_:
    * componentes em duas partes: _header_ + _obj_
    * necessitam de um ficheiro de _header_ que descreve os tipos definidos no componente
    * necessidade de _build_ para diferentes arquitecturas
    * mudanças **estruturais** (modificação do ficheiro de _header_) obrigam à **recompilação** e **ligação** das aplicações cliente.
    * mudanças de **comportamento** dos métodos obrigam apenas à **ligação** das aplicações cliente.
* Demonstração de um componente que define um tipo `Ponto` e uma aplicação `PontoApp` que reutiliza o componente anterior.
* Ferramentas de compilação e ligação em C:
  * `cl /c /Zi` -- compila, sem ligar e gera um obj;
  * `link /DEBUG comp1.obj comp2.lib etc`
  * `devenv PontoApp.exe` -- abre o Visual Studio e permite fazer debug.

## <a name="aula-03">Aula 03 - Managed, ligação dinâmica</a>
_21-02-2019_

* Distinção entre **Ligação Estática** vs **Ligação Dinâmica** e **Tempo de
  Compilação** vs **Tempo de Execução**
* Cenário _managed_ e componentes com código em **linguagem intermédia**, e.g.
  _bytecodes_ (Java) ou IL (.net).:
   * Componentes auto-suficentes: IL + metadata (faz o papel do .h)
* Papel da Metadata na **compilação** e em **tempo de execução**---no Verifier
  do AVE--- garante "_safety_";
* **Jitter** (just-in-time compiler) -- responsável pela tradução do código
  intermédio (IL ou bytecodes) para linguagem máquina.
* **_Verifier_** -- responsável por garantir a propriedade de _safety_, e.g. não
  existem acessos inválidos a memória.
* Ferramenta `peverify`
* Utilização da ferramenta `javap` (java) e `ildasm` (.net)

***

* Detalhe da Linguagem IL;
* Modelo de execução em Stack managed;
* Tabela de argumentos e variáveis locais.
* Operadores `st...` e `ld...`;
* `call`, `callvirt` e `newobj`

## <a name="aula-04">Aula 04 - Tipos em _runtime_ (Cap 4.1)</a>
_25-02-2019_

* Resolução do TPC
* Categorias de Tipos: tipos valor e tipos referência;
* Valores vs Objectos;
* Tipo `Type` como representante de um tipo -- Tipo `Class` representante de um tipo em Java.
* método `GetType()` de `Object`.
* O resultado do `GetType()` para o mesmo tipo, retorna sempre a referência para o mesmo **representante** desse tipo -- a mesma instância de `Type`.
* A VM mantém apenas um representante (instância de `Type`) para cada tipo carregado.
* Consulta da propriedade `BaseType`
* Tipos valor estendem de `System.ValueType`
* Tipos valor não podem ser derivados.
* Teste de **igualdade** de tipos com base em `GetType`.
* `GetType()` e comparação de identidade com `typeof`
* `GetType()` vs `typeof`
* Propriedade `.class` do Java  -- operador `typeof(…)` do C#

## <a name="aula-05">Aula 05 - Programming with Metadata (Cap 4.2)</a>

* Resolução do TPC02
* Método `GetInterfaces()` de `Type`.
* **Reflexão** -- `System.Reflection` (.Net) `<=>` `java.lang.reflect` (Java)
* **Reflexão** -- API _object oriented_ sobre a _metadata_
* **Reflexão** -- segue as regras que caracterizam um _sistema de tipos_ (**CTS** em .net)
* API de Reflexão do .net (`System.Reflection` Namespace): `Type`, `FieldInfo`, `MethodInfo`, `ConstructorInfo`,  `PropertyInfo`, `EventInfo`e classe abstracta `MemberInfo` que é tipo base dos anteriores
* Correspondência com os tipos do `java.lang.reflect`: `Class`, `Member`, `Method` e `Field`.
* Tipo `Assembly` como representante da informação de um componente em .Net;
* `Assembly::LoadFrom(String path)` -- Carregamento programático de assemblies de um `path`
* `Assembly::GetTypes()` -- tipos constituintes de um Assembly;
* Informação de um tipo: `BaseType`, `GetInterfaces()`;
* `GetMembers()` e `GetMember(String)`, `GetFields()` e `GetField(String)`;
* `ParameterInfo` e propriedade `ParameterType`.

## <a name="aula-06">Aula 06 - Propriedades (Cap 4.3 Special Methods)</a>

* Definição de propriedades -- resultado da compilação e metadata.
* **Auto-Implemented Properties**
* API de Reflexão sobre propriedades
* Especificação de um `Logger` para _print_ do estado de um objecto (valor das propriedades de instância);
  * validar com os tipos `Student`, `Point` e `Account`.

## <a name="aula-07">Aula 07 - Metadata and Extensibility (Cap 4.4)</a>

* Resolução dos TPCS:
  * Realizar em Java a implementação equivalente ao programa
    [App01-hierarchy.cs](https://github.com/isel-leic-ave/ave-2018-19-sem2-i41d/blob/master/aula05-reflection/App01-hierarchy.cs)
  * Implemente a classe `Logger` com o método estático `Log(object)` para
    _print_ do valor das propriedades de instância.
* `BindingFlags`: `Public`, `NonPublic`, `Instance`, `Static`
* `MethodInfo`: `GetParameters()` e `ParameterInfo`
* Chamada a métodos via reflexão através do `Invoke(object, object[])`

***
* **Custom attributes**
* Papel dos _custom attributes_ como forma de expressão de intenções.
* Definição de novos atributos:
    * Parâmetros de atributos com e sem nome;
    * Persistência dos *custom attributes* na metadata.
* `AttributeUsageAttribute` => restrição sobre o `target` e `AllowMultiple`
* Comparação entre *custom attibutes* e anotações Java
* Inspecção de _custom attributes_ em tempo de execução
* `IsDefined()` e `GetCustomAttributes()`

## <a name="aula-08">Aula 08 - Metadata and Extensibility (Cap 4.4)</a>

* Extensão da API de `Logger` com _custom attributes_:
  * `IgnoreAttribute` -- para excluir uma propriedade do método `Log()`
  * `LayoutAttribute` -- para customização da apresentação de valor de uma propriedade.
* v1 -- passagem de uma `string` com o template de formatação do valor.
* v2 -- passagem de `Type` a `LayoutAttribute` com a estratégia de formatação -- `IFormat`.
* Reflexão: verificação de compatibilidade entre tipos (Cap 4.3 Essential .Net):
   * `IsSubclassOf` e `IsAssignableFrom`
* Criação de instância via reflexão `Activator.CreateInstance(Type)`


## <a name="aula-10">Aula 10 - Reflexão Arrays</a>

* Resolução do TPC
* !!!! Alerta aos "custos" da API Reflexão
* !!!!!Alerta para a repetição na obtenção do _custom attribute_ na chamada do método `Format()`!!!!
* **Passar a obtenção do _custom attribute_ no construtor**

***

* Suporte do `Logger` para _Arrays_
* API de Reflexão para Arrays: `Type::IsArray`,  `Type::GetElementType()`, `Array::GetValue`

## <a name="aula-13">Aula 13 - Tipos Valor vs Referência</a>

* **Tipos referência** são instanciados com o operador Csharp `new` => IL `newobj`
* Detalhe da instrução `newobj` - responsabilidade na **instanciação**: 
    1. alocação em memória do espaço necessário para alojar o objecto.
    2. inicialização do _header_ e inicialização do restante espaço a zero
    3. chamada ao construtor
* **Tipos Valor** **NÃO são instanciados**, mas apenas **inicializados**:
   * Chamada ao construtor sem parâmetros de um tipo valor gera um `initobj` (inicializa os campos a 0/null)
* Instrução IL `ldloca`
* Exemplificação de `ldloca` e `initobj`
* Sendo Point uma _struct_ então a chamada a `new Point(8, 9)` NÃO gera `initobj`, mas apenas a chamada ao construtor.
* Uma _struct_ não pode definir um construtor sem parametros, apenas **com** parâmetros.


## <a name="aula-16">Aula 16 - Exercícios de Reflexão e Custom Attributes</a>

* [Exercício 1](https://github.com/isel-leic-ave/ave-2018-19-sem2-i41d/blob/master/aula16-Exercicios/Ex01.pdf)
* [Exercício 2](https://github.com/isel-leic-ave/ave-2018-19-sem2-i41d/blob/master/aula16-Exercicios/Ex02.pdf)

## <a name="aula-17">Aula 17 - Tipos em runtime e Boxing (Cap 4.1, 5.1 a 5.5)</a>

______________________________________________________________
Tipos em runtime (Cap 4.1 Essential .Net)
______________________________________________________________

* Tipos de conversão entre tipos: **_casting_ e coerção**
* _casting_ **implicito** vs **explicito** e análise do codigo IL
* Detalhe do operador IL `castclass`:
  * recebe dois parâmetros: referência no topo do stack + token do tipo destino da conversão.
  * em caso de sucesso deixa a referência no topo do stack
  * em caso de insucesso dá excepção.
* operadores Csharp `as`
* operadores IL `isinst`
* operadores Csharp `is`
* `dr["Region"] is DBNull ? null : (string)dr["Region"]` `->` isinst + castclass `<=>` `dr["Region"] as String;` ++ eficiente , so tem isinst

***

* Conversão entre Tipos Referencia e Valor -- **boxing** e **unboxing**.
* _Overhead_ da operação de _boxing_:
   1. Alocação de memória;
   2. Inicialização do header do objecto;
   3. Cópia do valor para o _heap_;
   * ... e futura libertação de memória pelo Garbage Collector
* Detalhe da operação de _unboxing_

## <a name="aula-18">Aula 18 - Chamada a Métodos (Cap 6.1 e 6.2)</a>

* Tipo `System.Object` - métodos de instância virtuais (`ToString`, `Equals`, `GetHashCode` e `Finalize`) e não virtuais (`GetType`);
* Tabela de métodos  e COREINFO\_CLASS\_STRUCT
* Evidenciar o `this` como o 1º argumento passado a um método de instância
* Detalhe do código _assembly_ gerado para **despacho estático** (endereço do método) e **despacho dinâmico** (baseado em **offset do método**)
* Métodos de instância requerem uma referência para a instância chamada -- **target**;
* Abordagem do compilador do C# na geração de `call` ou `callvirt` -- este último sempre usado para métodos de instância para verificar se o _target_ é diferente de `null`.
* Demonstração da verificação feita por `callvirt`.


## <a name="aula-19">Aula 19 - System.Reflection.Emit</a>

* Modelo de objectos de `System.Reflection.Emit`
   *  `AssemblyBuilder`, `ModuleBuilder`, `TypeBuilder`, `MethodBuidler` e
      `ILGenerator`
* Implementação de um exemplo de geração dinâmica de uma class conforme
  [AssemblyBuilder](https://msdn.microsoft.com/en-us/library/system.reflection.emit.assemblybuilder)

***

* Implementação do _logger_ versão 4  `Logger-v4-dynamic.cs` que elimina o uso de reflexão na leitura de valores das propriedades `=>` substitui `Getter` por implementação dinâmica de `IGetter`.
* Implementar um exemplo de um `GetterStudentNr` que estende `IGetter` como guião do código IL a gerar.
* Abordagem: 
   1. Princípio do uso de Emit: “_Usar Reflexão para gerar IL_” e "**NÃO**
      _gerar IL que faz Reflexão_”.
   2. Implementar uma classe em C\# hard-coded à imagem do código que se quer
      gerar dinamicamente. Compilar e usar esse IL como base. E.g.
      `GetterStudentNr`, `GetterPointX`, ou outro.
   3. Usar ferramenta `PEVerify.exe` para validar a conformidade dos componentes
      gerados.

<a href="https://raw.githubusercontent.com/wiki/isel-leic-ave/ave-2018-19-sem2-i41d/logger-v3.png" target="_blank">
   <img src="logger-v3.png" width="550px">
</a>
<a href="https://raw.githubusercontent.com/wiki/isel-leic-ave/ave-2018-19-sem2-i41d/logger-v4-dynamic.png" target="_blank">
   <img src="logger-v4-dynamic.png" width="550px">
</a>


## <a name="aula-22">Aula 22 - `new` vs `override` (6.2)</a>

* Revisão da tradução de `call` e `callvirt` em despacho estático (DE) ou dinâmico (DD):

| |`static`|instância|`virtual`|
|----|----|----|----|
| `call` | DE | DE (struct) | DE (base)|
| `callvirt` | -- | DE | DD|


* Demonstração da chamada a um método da base virtual com a instrução
  `callvirt`, resultando num ciclo infinito.

***

* Atributos de métodos: `virtual`, `new` e `override`
* Exemplos do resultado do _layout_ da tabela de métodos com a utilização dos
  atributos anteriores
* Estudo de casos de **redifinição** (`override`) ou "**esconder**" (`new`) de
  métodos => efeitos no layout da tabela de métodos e resultado na chamada a
  esses métodos.

## <a name="aula-26">Aula 26 - Sequences</a>

* Introdução ao conceito de **Sequência**, e.g. `[]`, `IList`, `IEnumerable`, ..
* Implementação de funções utilitárias sobre sequências: _convert_ e _filter_ 
* Características de uma sequência: 
  1. _Traverse_ (e.g. `MoveNext()`) + _Access_ (e.g. `Current`)
  2. Operações: 
     * Intermédias, e.g. `map()`, `filter()`, `limit()`: `Seq -> Seq`
     * Terminais, e.g. `first()`, `max()`: `Seq -> R | void` 
  3. _Lazy_ --  elementos computados _on demand_

***

* **Exercício**: Dado um `IEnumerable` com as linhas de um ficheiro, listar o primeiro nome de todos os alunos com número superior a 42000 e primeira letra `J`.
* **Versão 1**: implementar as funções `ConvertToStudents`, `ConvertToName`, `FilterNameStartsWith` e `FilterWithNumberGreaterThan`.
* **Versão 2**: eliminar a dependência do modelo de domínio criando um único conversor e uma única filtragem:
    * `IEnumerable Convert(IEnumerable src, Function func)`
    * `IEnumerable Filter(IEnumerable src, Predicate test)`

Definição das interfaces `Function` e `Predicate`: 

    public interface Predicate {
        bool Invoke(object item);
    }
    public interface Function {
        object Invoke(object item);
    }

## <a name="aula-27">Aula 27 - Sequences -- expressões lambda e delegates</a>

* **Versão 3**: Usar **delegate** em vez de _interface_ para definição de `Function` e `Predicate`.

***

* Introdução às **Expressões Lambda** como representação de **métodos anónimos**:
   * resulta na criação de um novo método com um nome atribuído pelo compilador (**método anónimo**)
* A utilização de **expressões lambda** evidencia a **parametrização de comportamento** onde é visível a passagem explícita de **código por parâmetro**:

`Filter(..., item => ((Student) item).nr > 41000 ))`

* Separação entre **lógica de iteração** e **lógica do predicado**;
* Expressão Lambda = **expressão** que representa uma **implementação concisa** de um **método anónimo**.
* **Sintaxe** das Expressões Lambda
* **Inferência** dos parâmetros de tipo da Expressão Lambda

## <a name="aula-28">Aula 28 - Sequences -- _Lazy_</a>

* Distinção entre processamento _Eager_ e _Lazy_
* _Lazy_ `=>` _on-demand processing_
* _Lazy_ `=>` a execução de operações intermédias não processa a sequência.
* Detalhe de `IEnumerable` e `IEnumerator`
* **Versão 4**: Implementação _Lazy_ para `Converter` e `Filter`
* Análise da intercalação da execução das operações na versão _Lazy_
* Implementação de uma operação `Take()`
* Análise do número total de operações executadas.

## <a name="aula-29">Aula 29 - Sequences -- _Generics_</a>

* Genéricos:
   * Classes genéricas – classes com parâmetros de tipo
   * Métodos genéricos – métodos com **parâmetros de tipo**.
* Inferência dos **argumentos de tipo** a partir dos parâmetros actuais.
* Abordagens **diferentes** nos genéricos: 
   * Java: `A<Object>` `<=>` `A`
   * .Net: `A<Object>` `!=` `A` `--->` Tipos diferentes e **incompatíveis**;
      * _workaround_ fazer `A<T>` `----|>` `A`, ou seja `class A<T> : A {…}`

***
      
* Definição dos métodos genéricos: `Convert<T, R>()` e `Filter<T>()`
* _Delegates_: `Function<T,R>` e `Predicate<T>`
* Aplicação de EIMI na implementação de `IEnumerable<T>` e `IEnumerator<T>`
* EIMI - _Explicit Interface Method Implementations_
* Mais valias na utilização de EIMI em casos de definição dos métodos como privados.

## <a name="aula-30">Aula 30 - yield and generators</a>

* Resolução do TPC
* **Exercício**: Implementar `IEnumerable<T> generate<T>(Func<T> generator)`
* Exemplo:
```csharp
int n = 0;
generate(() => n++); // 0, 1, 2, 3, ...
```
* Sequências Inifinitas
***
* instrução `yield`

## <a name="aula-31">Aula 31 - Extension Methods and Linq</a>

* Vantagens de uma **API fluente** na legibilidade
* _Extension Methods_ `=>` **não usar nos tipos de nossa autoria**.
* Métodos utilitários de `System.Linq`

## <a name="aula-32">Aula 32 - Delegates (Cap 6.5 do Essential .Net)</a>

* Análise do código resultante da compilação da **definição** e **utilização**
  de um _delegate_
* Uma instância de um _delegate_ contém internamente um ponteiro para uma
  função.
* _Delegate_ como uma forma _type safe_ de usar um ponteiro para uma função.
* O método encapsulado num _delegate_ pode ser chamado indirectamente através
  desse _delegate_. E.g. seja `Function f` então podemos fazer `f.Invoke(n)`. 
* Em C\# escrever `f.Invoke(n)` é equivalente a `f(n)`
* Campos `_methodPtr` e `_target` herdados da classe `Delegate`
* Instrução IL `ldftn`
* Construtor de um tipo _delegate_ recebe os dois parâmetros que inicializarão
  os campos anteriores:
  * `new Function(App.Foo);` `<=>` `App.Foo`
* Diferença de instanciar um tipo _delegate_ para um método estático ou de
  instância.

## <a name="aula-33">Aula 33 - Laboratório - dúvidas do Trabalho 3</a>

<a href="https://raw.githubusercontent.com/wiki/isel-leic-ave/ave-2018-19-sem2-i41d/csv-parser.png" target="_blank">
   <img src="csv-parser.png" width="700px">
</a>

## <a name="aula-35">Aula 35 - Exercícios: reflexão, interfaces e delegates</a>

Pretende-se desenvolver uma biblioteca para definição e validação de regras
sobre propriedades de objectos. Uma regra é representada pela interface
`IValidation { bool Validate(object obj); }` (exemplos de implementações desta
interface: `Above18`, `NotNull`).

Uma instância de `Validator<T>` representa validadores para uma entidade de
domínio de tipo `T`, aos quais é possível acrescentar regras de validação para
determinadas propriedade (identificada pelo seu nome),  tal como apresentado no
exemplo seguinte:
```csharp
    class Student {
      public int Age;
      public String Name;
    } 
    Student s = new Student(); s.Age = 20; s.Name = "Anacleto";
    Validator<Student> validator = new Validator<Student>()
                    .AddValidation("Age", new Above18())
                    .AddValidation("Name", new NotNull());
    validator.Validate(s);
```
1. [1] Implemente a classe `Above18`, que retorna `true` se o valor recebido por
parâmetro for superior a 18, ou `false` caso contrário.
1. [2] Implemente a classe `Validator<T>` tendo em conta que o método `Validate`
lança a exceção `ValidationException`, se falhar alguma das regras. 
1. [2] Sem alterar o código escrito anteriormente, acrescente o necessário para
que seja suportada a adição de regras na forma de delegates do tipo `Func<W,
bool>`, conforme demonstra o exemplo seguinte. Se a propriedade indicada não for
do tipo W, então é lançada a exceção `TypeMismatchException`.
1. [2] Adicione o necessário e modifique apenas o método `AddValidation(string
name, IValidation val)` de modo a que sobre a mesma propriedade possam ser
adicionados vários validadores.

***

TPC: Realizar o [Exercício 2](https://github.com/isel-leic-ave/ave-2018-19-sem2-i41d/raw/master/aula35-exercicio-interfaces-e-delegates/Exercicio2.pdf)

## <a name="aula-38">Aula 38 - GC (Cap 21 do livro CLR via C# 4th edition)</a>

* Problemas na gestão de memória _manual_ (e.g. com `malloc()` e `free()`): _memmory leaks_ e _object corruption_
* Desvantagens: _lookup_ no malloc, Aumento do espaço de endereçamento + fragmentação.
* Gestão automática de memória. VANTAGENS:
   * SEM fragmentação;
   * RAPIDEZ na alocação de memória.
   * Working Set vai ser mais pequeno 
   * !!!! custo na libertação de memória.
* Algoritmo de GC baseado em **gerações** e **compactação**.
* **Root references**;
* classe `GC` e conjunto de métodos para controlo do Garbage Collector:
  * `GC::GetGeneration(object)`
  * `GC::Collect()`
  * `GC::Collect(int gen)` -- até à geração `gen`
  * `GC::GetTotalMemory(bool forceFullCollection)`

## <a name="aula-41">Aula 41 - Finalize (Cap 21 do livro CLR via C# 4th edition)</a>

* Tipos que representam (wrappers) para recursos nativos, tais como: ficheiros, sockets, etc, **requerem libertação dos handles para esses recursos**.
* Método `Finalize`.
* Detalhes do processo de Finalização de objectos:
    * _Finalization List_  e _Freachable list_
* `GC.WaitForPendingFinalizers`
* Interface `IDisposable` e método `Dispose()`. Analogia com a interface `Autocloseable` do Java
* Idioma com utilização do `using` do Csharp. Seu equivalente no Java com _try-with-resources_	

