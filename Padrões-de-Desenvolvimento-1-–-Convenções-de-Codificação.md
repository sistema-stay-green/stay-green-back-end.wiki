# Padrões de Desenvolvimento – Convenções de Codificação

Esta página vai abordar quais são os padrões a serem seguidos para o projeto e também quais práticas são recomendadas para uma boa integração entre os grupos e para promover um código mais robusto.

***

## Padrões no Front-end

Em relação ao código, todos os arquivos deverão:
1. Utilizar a codificação UTF-8;
2. Utilizar 2 ou 4 espaços para indentação, desde que haja consistência no arquivo (use sempre uma das duas formas por todo o arquivo);
3. Apresentar através de um comentário quem (ou qual grupo) criou aquele arquivo. Caso a alteração esteja sendo feita em um arquivo já existente, não é necessário;
4. Apresentar identificadores (_nomes de variáveis, classes, id's, etc_) descritivos e consistentes com aquilo que representam. Isso melhora a legibilidade do código;
5. Possuir comentários descrevendo algum trecho de código caso seja necessário (alguém que não participou da criação daquele código precisa entender o que ele faz).

O restante deverá ser semelhante aos códigos presentes no back-end. Se você achar interessante aplicar alguma prática da programação Java no front-end (JavaScript), muitas vezes irá se adequar bem.

## Padrões no Back-end

Há uma série de elementos que, ao serem padronizados nos códigos Java, acabam facilitando a integração entre as várias partes do projeto e também a portabilidade. Será utilizada uma convenção de desenvolvimento baseada nas especificações da Google ([Google Style](http://google.github.io/styleguide/javaguide.html)) e da própria [Oracle](https://www.oracle.com/technetwork/java/codeconvtoc-136057.html) para a linguagem Java.
Os padrões para o front-end devem ser incorporados também no back-end, exceto a tabulação. Esta precisa ser de 4 espaços (a IDE automaticamente faz isso ao pressionar TAB) por todo o código. A versão do Java utilizada é o JDK 8.

Os aspectos mais importantes para a codificação no back-end são:
1. Use linhas em branco para separar os **membros de classe** e as **divisões lógicas** presentes no código. A declaração de pacote, as importações e a classe devem estar separados por uma linha em branco, bem como os atributos, métodos outros membros internos no interior da classe pública. **Não há** linhas em branco entre uma sentença e comentários de qualquer tipo ou anotações (exceto quando isso prejudicar a legibilidade). Exemplo de código:
```java
/* Exemplo.java */
package pacote.de.exemplo;

import java.util.Scanner; // qualquer importação
// ...

/**
 * Classe de exemplo que faz nada.
 */
public class Exemplo {
  
  // divisão lógica 1:
  private String nome;
  private int idade;

  // divisão lógica 2:
  private static String endereco;
  private Scanner entrada;
  private boolean habilitado;
  // ...
  
  public void mensagem() {    
    // imprime uma mensagem:
    System.out.println("");
    // ...
  }

  private class ExemploClasseInterna {
    // ...
  }

}
```
2. Não use importações implícitas com asterisco.
```java
import java.util.*; // Errado!

import java.util.Scanner; // Correto!
// ...
```
3. Não inicialize os atributos de uma classe durante a declaração.
```java
public class Exemplo {
  
  private String nome = "William"; // Errado!
  private String nome; // Certo!

  public Exemplo() {
    nome = "William"; // inicializa em alguma outra parte do código
  }

}
```
4. Métodos sobrecarregados devem estar seguidos um do outro.
```java
public class Exemplo {

  public void mensagem() {
    System.out.println("Uma mera mensagem");
  }

  public void mensagem(String textoMensagem) {
    System.out.println("Mensagem: " + textoMensagem);
  }

}
```
5. Quando uma linha de código é muito grande e ultrapassa 80 caracteres (linha vermelha no editor do NetBeans), a não ser que seja declaração de pacote ou importação, é preciso quebrar a linha antes de algum operador (inclusive o ponto) e, na outra linha, indentar utilizando o dobro de espaço do padrão (8 espaços).
```java
public class Exemplo {

  public void mensagem(String texto) {

    String minhaMensagem = "Mensagem: " + String
        .format("%10s", texto); // quebra de linha para chamada do método

    int delay =  (int) (800 / Math.sqrt(900))
        + (40 / Math.pow(2.5)); // quebra para uma operação extensa

    Executors.newSingleThreadScheduledExecutor()
        .schedule(() -> System.out.println(minhaMensagem),
          delay, TimeUnit.MILLISECONDS); // outras quebras de linha após a primeira têm o espaço padrão

  }

  public void metodoQuePodeLancarExcecao(int numero)
      throws RuntimeException { // quebra na cláusula 'throws'

    if (numero > Math.abs(numero * numero)
        && numero < 2) { // quebra em uma estrutura de seleção/repetição
      // ...
    }

  }

}
```
6. Documente o seu código, principalmente com o [JavaDoc](https://www.oracle.com/technetwork/articles/java/index-137868.html). É preciso que classes e métodos possuam uma descrição objetiva sobre a função e o autor (tag `@author`). Nas classes é bom indicar a sua versão com a tag `@version` (se estiver sendo criada, a versão inicial é 1.0 e para os outros casos é preciso acrescentar 0.1 à versão atual). Em métodos, é necessário indicar o que cada parâmetro é e o que ele retorna através das tags `@param` e `@return`. Caso todos os métodos tenham sido criados por uma única pessoa e você tenha certeza que essa classe provavelmente não será modificada futuramente, a indicação de autor pode ser omitida nos métodos e mantida apenas na declaração de classe. Note o alinhamento vertical da descrição de cada tag no seguinte exemplo:
```java
// importações...

/**
 * Classe de exemplo para JavaDoc.
 *
 * @author Daniel
 * @version 1.6
 */
public class Exemplo {

  /**
   * Cria uma nova linha de execução. A tarefa passada como
   * parâmetro será executada nessa nova thread.
   *
   * @author       Jubileu
   * @param tarefa a tarefa a ser executada em nova thread
   * @return       um valor boolean que indica se a tarefa
   *               foi bem sucedida ou não
   */
  public boolean iniciaThread(Runnable tarefa) {
    if (tarefa == null)
      return false; // não pode trabalhar com tarefas nulas
    new Thread(tarefa).start(); // instancia e inicia a thread
    return true;
  }

}
```
7. Utilize espaços e quebras de linha para melhorar a legibilidade do código. Não pense que botar um monte de comandos em uma linha só ou não usar espaços vai melhorar o desempenho do programa. Isso é trabalho do compilador. Portanto, é bom usar espaço entre operadores (menos o _._ e o _::_) e entre palavras chaves e seus respectivos blocos. Não use espaço após abrir parênteses/colchetes ou fechar o bloco. Para blocos de apenas uma instrução, fica a seu critério usar chaves ou não, desde que seja consistente com todo o resto do código. Lembre-se de utilizar apenas um ponto e vírgula por linha.
```java
public class Exemplo {
  
  // Forma "bagunçada" e difícil de ler:
  public void errado() {
    List< String > lista=new ArrayList<>();
    lista.add( 1 ); lista.add( 2 );
    String letras[]={ "A","B","C" };
    int tamanho = letras. length;
    if(tamanho<3){
      lista.clear( );
    }
    for (String letra:letras)
      System.out.println(letra);
  }
 
  // Forma mais legível:
  public void correto() {
    List<String> lista = new ArrayList<>();
    lista.add(1);
    lista.add(2);
    
    String[] letras = {"A", "B", "C"};
    int tamanho = letras.length;

    if (tamanho < 3) {
      lista.clear();
    }
    for (String letra : letras)
      System.out.println(letra);
  }

}
```
8. Declare as variáveis o mais perto possível de onde são utilizadas. Evite declarar a maior parte delas no começo do método ou muito fora do escopo em que é usada (isso é requerido apenas para linguagens como C). Tente evitar também cadeias longas de inicialização de variáveis. Para cada variável é bom declará-la em uma linha separada.
```java
public class Exemplo {
  
  public void metodo() {
    int a, b, c, d; // ok, pois não foram inicializadas
    String s1 = "Primeira String", s2 = "Segunda String", s3 = "Terceira String"; // não é muito legível
    String s1 = "Primeira String", // separar as declarações torna o código mais organizado e legível
           s2 = "Segunda String",
           s3 = "Terceira String";

    // uso das variáveis é distante de onde foram declaradas:
    a = 2;
    b = 4;
    c = d = 6;

    // variável distante do escopo de utilização:
    boolean foraEscopo = false;
    for (int i = 0; i < 10; i++)
      for (int j = 0; j < 10; j++) {
        if (j == i)
          foraEscopo = true;
        System.out.println(foraEscopo);
      }

    // variável com escopo de utilização próximo à declaração (correto):
    for (int i = 0; i < 10; i++)
      for (int j = 0; j < 10; j++) {
        boolean dentroEscopo = false;
        if (j == i)
          dentroEscopo = true;
        System.out.println(dentroEscopo);
      }
  }
}
```
9. Sempre use modificadores de acesso mais restritos possível, aumentando o nível de acesso conforme a necessidade. A ordem do menor acesso para o mais abrangente é: `private`, `protected`, `default` (sem modificador) e `public`.
```java
private String nome; // acesso apenas dentro da classe
protected int idade;  // acesso para classes dentro do mesmo pacote e para subclasses
List<Double> lista;  // acesso apenas dentro do mesmo pacode (acesso default)
public double peso;   // acesso a qualquer classe
```
10. Distribua logicamente os membros de classe. A ordem padrão é: _(atributos) => (construtores => métodos gerais da classe, divididos por lógica => getters e setters) => (classes internas e enumerações)_.
11. Crie classes com funcionalidades de uso geral e independente. Isso reduz o acoplamento ("dependência" que uma classe tem da outra), deixa o código reutilizável e evita efeitos colaterais indesejados. Por exemplo, se um método vai precisar resgatar os patrimônios do produtor acessando o banco de dados e irá fazer a venda de um deles, é melhor criar uma classe para acesso geral ao banco de dados e outra que realiza a venda de qualquer coisa. Objetos ou métodos estáticos dessas classes podem ser utilizados para diversas funções no futuro.
12. O nome de pacotes devem ter letras todas minúsculas, sem símbolos especiais. O nome de classes, interfaces e anotações devem estar em _UpperCamelCase_, ou seja, deve começar com letra maiúscula e o resto permanece em Camel Case. O nome de variáveis, métodos, parâmetros e atributos devem estar em _lowerCamelCase_. Constantes (campos `static final`) devem ter nomes com todas as letras maiúsculas, havendo _underlines_ (_) entre as palavras que os compõe.
```java
package meu.pacote.de.exempolo;
class ClasseDeExemplo {...}
private String meuAtributo;
public static void meuMetodo() {...}
public static final int MINHA_CONSTANTE;
```

### Outras recomendações
* Faça o uso de enumerações em vez de strings ou números que nem sempre são claros quanto à função e são mutáveis. A `enums` do Java suportam quase as mesmas funcionalidades de uma classe normal;
* Sempre que estiver sobrescrevendo um método, utilize a anotação `@Override`;
* Nunca se esqueça de comentar partes do código que podem ser confusas para quem o lê pela primeira vez;
* Atente-se aos pacotes onde são colocadas as classes, pois esta divisão pode ser de extrema importância para a organização e correto funcionamento da aplicação;
* Utilize classes abstratas ou interfaces, principalmente quando uma classe normal é totalmente substituível por uma versão abstrata;
* O polimorfismo é importante para diminuir o acoplamento de funcionalidades e facilitar a manutenção de código. Portanto, sempre que for possível utilize referências de superclasse para guardar objetos de suas implementações;
* Para inicializar constantes (campos `static final`), utilize _blocos estáticos_. Exemplo:
```java
public class Exemplo {

  public static final int CONSTANTE;

  static { // bloco estático contendo código que executa durante o carregamento da classe
    CONSTANTE = 42;
  }

  // ...

}
```
* Utilize recursos do Java para evitar exceções e promover uma maior clareza do código. Entre estes recursos estão o [Optional](https://docs.oracle.com/javase/8/docs/api/java/util/Optional.html), os [Executors](https://docs.oracle.com/javase/7/docs/api/java/util/concurrent/Executors.html), os [Streams](https://www.oracle.com/technetwork/pt/articles/java/streams-api-java-8-3410098-ptb.html), a [Serialização de Objetos](https://www.devmedia.com.br/use-a-serializacao-em-java-com-seguranca/29012) e a [Reflection API](https://docs.oracle.com/javase/tutorial/reflect/index.html).

***

## Referências

Alguns links úteis:
* O que mudou no [Java 8](http://blog.caelum.com.br/o-minimo-que-voce-deve-saber-de-java-8/), no [Java 9](http://blog.caelum.com.br/o-minimo-que-voce-deve-saber-de-java-9/) e no [Java 10](http://blog.caelum.com.br/o-minimo-que-voce-deve-saber-de-java-10/);
* [Java Tutorials](https://docs.oracle.com/javase/tutorial/index.html);
* [Especificação Google Style para Java](http://google.github.io/styleguide/javaguide.html);
* [Convenções de código da Oracle](https://www.oracle.com/technetwork/java/codeconvtoc-136057.html);
* [Apostila de Desenvolvimento Web com Java](https://www.caelum.com.br/apostila-java-web/), da Caelum;
* [Apostila de POO com Java](https://www.caelum.com.br/apostila-java-orientacao-objetos/), da Caelum;
* [Apostila de Desenvolvimento Web com HTML, CSS e JS](https://www.caelum.com.br/apostila-html-css-javascript/), da Caelum;