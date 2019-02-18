**Aulas**:
* _18-02-2019_ - [Aula 01 - Apresentação](#aula-01)
* _21-02-2019_ - [Aula 02](#aula-02)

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

## <a name="aula-01">Aula 02</a>
_21-02-2019_

* Distinção entre **especificação** de um AVE (e.g. JVM, CLI) e sua
  **implementação** (e.g. Java SE HotSpot, .Net Framework, .Net Core)
* **Jitter** (just-in-time compiler) -- responsável pela tradução do código
  intermédio (IL ou bytecodes) para linguagem máquina.
* Paradigma de programação
* Aspectos do **paradigma funcional** introduzidos em linguagens de programação
  como o Java e o C# (e.g. lambda)
* Vantagens do **Desenvolvimento de Sw por Componentes**:
    * Redução da complexidade;
    * Promover a reutilização.
* Noção de **Componente** como uma _Peça de Software Reutilizável_
* Exemplos de repositórios centrais de componentes: Maven (Java), Nuget (.net),
  NPM (node js)
