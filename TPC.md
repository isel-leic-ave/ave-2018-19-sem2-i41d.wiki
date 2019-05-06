## <a name="tpc-01">TPC 01</a> ##

1. Instalar Visual Studio 2017 em **INGLÊS**
  * [ISEL MSDNAA](https://eid.isel.pt/pInst/eISEL/LoginMSDNAA.php)
  * [Microsoft_Azure_Education](https://azureforeducation.microsoft.com/devtools)
2. Configurar o ambiente .Net Framework de linha de comando.
3. Testar a compilação de programas C# na linha de comando (i.e. `csc`)

## <a name="tpc-02">TPC 02 -- IL</a> ##

* Use o comando: `ilasm App.il` para gerar um módulo `App.exe` a partir do código fonte IL
  definido no ficheiro `App.il` da pasta
  [aula03-TPC](https://github.com/isel-leic-ave/ave-2018-19-sem2-i41d/tree/master/aula03-TPC).
* Verifique a execução de `App.exe` que deve produzir o seguinte _output_:

```
12, 6, 3, 10, 5, 16, 8, 4, 2, 1,
19, 58, 29, 88, 44, 22, 11, 34, 17, 52, 26, 13, 40, 20, 10, 5, 16, 8, 4, 2, 1,
```

* Implemente no ficheiro `Program.cs` a class `App` definida em C# equivalente à
  definição IL de `App.il`.
* Referência a algumas instruções IL usadas em `App.il`:
  * `bne.un.s` -- [bne_un_s](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.emit.opcodes.bne_un_s)
  * `brtrue.s` -- [brtrue.s](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.emit.opcodes.brtrue_s)

## <a name="tpc-03">TPC 03</a> ##

Alterar a implementação de `PrintHierarchy` para que escreva toda a hierarquia
até ao tipo raíz `Object`.

## <a name="tpc-04">TPC 04</a> ##

Realizar em Java a implementação equivalente ao programa [App01-hierarchy.cs](https://github.com/isel-leic-ave/ave-2018-19-sem2-i41d/blob/master/aula05-reflection/App01-hierarchy.cs)

Ignore a definição de `struct` que não tem tradução para Java.

## <a name="tpc-05">TPC 05</a> ##

Implemente a classe `Logger` com o método estático `Log(object)` para _print_ do
estado de um objecto (valor das propriedades de instância). As seguintes utilizações:

```cs
Point p = new Point(7, 9);
Student s = new Student(154134, "Ze Manel", 5243, "ze");
Account a = new Account(1024);
Logger.log(p);
Logger.log(s);
Logger.log(a);
```

devem produzir:

```
Point: X=7, Y=9,
Student: Nr=154134, Name=Ze Manel, Group=5243, GithubId=ze,
Account: Balance=1024,
```

## <a name="tpc-06">TPC 06 -- _custom attributes_</a> ##

1. Analise a forma como é feita a verificação de compatibilidade entre o
   parâmetro do construtor de `LayoutAttribute` e o tipo `IFormatter`.
2. Implemente o método `Format(object val)` de `LayoutAttribute` que usa uma
   instância de `klass` (parâmetro do construtor de `LayoutAttribute`) para
   formatar o valor `val`.

## <a name="tpc-07">TPC 07 -- Logger suporte para Arrays</a> ##

Completar a implementação de `Log()` de `Logger` para que apresente
o conteúdo dos seus elementos.


## <a name="tpc-08">TPC 08</a> ##

Implemente o método `BuildGetter(Type klass, PropertyInfo prop)` de
`Logger-v4-dynamic.cs` que constrói dinamicamente uma implementação de `IGetter`
para um tipo de objecto `klass` com uma propriedade `prop`.
Deve basear-se no código IL equivalente do exemplo `GetterStudentNr` generalizando para 
qualquer classe representada por `Type` e uma propriedade `PropertyInfo`.

## <a name="tpc-09">TPC 09</a> ##

Implementar a operação `Distinct` de forma _lazy_ em `Queries4-lazy.cs`.

## <a name="tpc-09">TPC 10</a> ##

Com base na implementação de `Distinct` de  `Queries4-lazy.cs` faça a implementação genérica em `Queries5-generics.cs`
