**Aulas**:
* _18-02-2019_ - [Aula 01 - Apresentação](#aula-01)
* _21-02-2019_ - [Aula 02 - Unmanaged, ligação estática](#aula-02)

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
